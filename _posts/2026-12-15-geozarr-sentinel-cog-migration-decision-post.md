---
layout: single
title: "\"위성영상 포맷을 통째로 바꾼다고요?\" — ESA가 Sentinel을 GeoZarr로 다시 쓰는 지금, COG를 버려야 하는가"
date: 2026-12-15 12:45:00 +0530
categories: gis
tags: ["geozarr", "cog", "zarr", "sentinel", "ogc", "클라우드네이티브지오"]
toc: true
toc_sticky: true
excerpt: "ESA가 Sentinel 아카이브를 EOPF Zarr로 재처리하고 OGC가 GeoZarr 표준화 그룹을 띄운 지금, 기존 COG 파이프라인을 언제 GeoZarr로 옮겨야 하는지 판단 기준을 정리한다."
---

## 왜 지금 이 판단이 필요한가

"위성영상 수백 장을 한 번에 조회해서, 시간에 따라 어떻게 바뀌었는지 분석하게 해주세요." 이 요구사항은 몇 년 전만 해도 COG(Cloud Optimized GeoTIFF) 하나로 받아낼 수 있었다. 장면 하나하나를 타일 피라미드로 쪼개 저장하고, 필요한 장면만 그때그때 HTTP Range 요청으로 가져오면 됐기 때문이다. 그런데 "시간에 따라"라는 말이 "밴드마다, 시점마다, 센서마다"로 확장되는 순간 COG의 한계가 드러난다. COG는 애초에 **단일 밴드 2차원 래스터**를 겨냥해 설계된 포맷이라, N차원 배열을 하나의 논리적 단위로 다뤄야 하는 데이터큐브 작업에는 밴드 수만큼 파일을 열고 합치는 우회가 필요하다.

ESA는 이 문제에 실제로 베팅을 걸었다. Copernicus Sentinel-1·2·3 아카이브 전체를 Zarr 기반 EOPF(Earth Observation Processing Framework) 포맷으로 재처리하는 작업이 진행 중이고, OGC는 2026년 이 구조를 정식 표준으로 다듬기 위한 GeoZarr 표준화 워킹그룹을 결성했다. EOPF 자체 FAQ에 공개된 벤치마크에서는 같은 데이터를 불러오는 데 Zarr가 약 19초, 유럽 밖에 호스팅된 COG가 약 2분 걸렸다고 보고한다(호스팅 위치 차이가 섞여 있어 포맷만의 차이로 단정하기는 어렵다는 단서가 붙어 있다). 중요한 건 숫자 자체가 아니라, **대형 위성 아카이브 운영 기관이 포맷을 교체할 만큼 데이터큐브 접근 패턴이 흔해졌다**는 신호다.

## 요구사항을 기술 문제로 번역하기

"시계열 전체를 분석하게 해주세요"라는 말은 사실 저장 포맷에 두 가지를 동시에 요구한다. 첫째, 밴드·시점·타일을 하나의 배열로 인덱싱할 수 있어야 한다. 둘째, 분석에 필요한 축(시간 축이든 공간 축이든)을 따라 효율적으로 슬라이싱할 수 있어야 한다. COG는 둘째 요구는 공간 타일 단위로 잘 풀지만, 첫째 요구 앞에서는 파일 하나당 밴드 하나라는 전제가 발목을 잡는다. GeoZarr는 처음부터 N차원 배열과 임의 청킹(chunking)을 전제로 설계됐기 때문에, "이 지역의 지난 1년치 NDVI를 한 번에 계산해주세요" 같은 질의에 자연스럽게 들어맞는다.

## 전체 시스템에서의 위치

이 선택은 포맷 하나를 바꾸는 문제가 아니라, 원본 데이터가 전처리를 거쳐 어떤 소비처로 흘러가는지를 다시 그리는 문제다.

<img src="/assets/images/posts/2026-12-15-geozarr-sentinel-cog-migration-decision-1.svg" alt="위성 원시 데이터가 전처리를 거쳐 COG와 GeoZarr로 분기되고 각각 타일 서버와 시계열 분석 엔진으로 흘러가는 파이프라인 구조도" style="width:100%;">

여기서 핵심은 "COG냐 GeoZarr냐"가 양자택일이 아니라는 점이다. 웹 지도에 장면 하나를 빠르게 띄워야 하는 소비처(WMS/WMTS 타일 서버)와, 수백 장을 배열로 묶어 분석해야 하는 소비처(xarray, DuckDB, Dask)는 요구하는 접근 패턴 자체가 다르다. 같은 전처리 단계에서 두 포맷을 동시에 파생시켜 소비처별로 나눠 서빙하는 것이 현실적인 중간 지점이다.

## 선택의 트레이드오프

| 기준 | COG | GeoZarr |
|---|---|---|
| 차원 | 2D 단일 밴드 중심 | N차원(밴드·시간·공간) 네이티브 |
| 청킹 | 고정 내부 타일 그리드 | 축별 임의 청킹 설계 가능 |
| 생태계 호환성 | GDAL·QGIS·거의 모든 GIS 도구 | GDAL 지원 1단계 완료(v3.12), 도구별 격차 존재 |
| 표준화 상태 | OGC 커뮤니티 표준으로 안정 | OGC GeoZarr 표준화 워킹그룹 진행 중(미확정) |
| 버전 안정성 | 포맷 자체가 수년간 고정 | Zarr v2 운용 중, v3 마이그레이션 예정 |
| 최적 접근 패턴 | 장면 단위 타일 렌더링 | 시계열·다중 밴드 배열 연산 |
| 리스크 | 다차원 분석 시 파일 다중 오픈 필요 | 스펙 변경·도구 미성숙으로 인한 조기 도입 리스크 |

이 표에서 가장 눈여겨볼 줄은 "표준화 상태"와 "버전 안정성"이다. GeoZarr는 아직 정식 OGC 표준이 아니고, 기반이 되는 Zarr 포맷 자체도 v2에서 v3로 넘어가는 과도기다. 지금 전면 전환하면 표준이 확정되기 전에 저장 레이아웃을 다시 마이그레이션해야 할 가능성을 떠안는 셈이다.

## 실제로 열어보는 예시

xarray로 GeoZarr 스토어를 여는 기본 패턴은 기존 COG를 열던 코드와 크게 다르지 않다.

```python
import xarray as xr

# GeoZarr 스토어 열기 — 청크 단위로 지연 로딩된다
ds = xr.open_zarr(
    "https://zarr.eopf.copernicus.eu/sentinel-2/tile_33TTG.zarr",
    consolidated=True,
)

# 밴드·시간 축을 한 번에 슬라이싱 — COG였다면 파일을 여러 개 열어야 했다
ndvi_timeseries = (
    (ds["B08"] - ds["B04"]) / (ds["B08"] + ds["B04"])
).sel(time=slice("2026-06-01", "2026-09-01"))

ndvi_timeseries.mean(dim=["x", "y"]).compute()
```

반대로 단일 장면을 웹 지도에 빠르게 올려야 하는 타일 서버 쪽은 여전히 COG를 그대로 쓰는 것이 유리하다. GeoServer나 TiTiler가 GeoZarr를 COG만큼 성숙하게 서빙하지 못하는 지금 시점에는 특히 그렇다.

## 실무에서 막히는 지점

- **청킹 전략을 잘못 잡으면 역효과가 난다.** EOPF의 현재 청킹은 공간 축 위주(타일 하나를 6×6 청크로 분할)이고, 스펙트럴(밴드) 축 청킹은 아직 실험 단계다. 분석 쿼리 패턴과 청크 경계가 어긋나면 오히려 COG보다 느려질 수 있다.
- **도구 생태계가 고르지 않다.** GDAL의 Zarr 드라이버 지원은 단계적으로 들어오는 중이라, QGIS나 레거시 GIS 스택에서 바로 GeoZarr를 열 수 있다고 가정하면 안 된다.
- **v2 → v3 마이그레이션 비용을 미리 계산해야 한다.** 지금 쌓는 GeoZarr 아카이브가 Zarr v3 전환 시 그대로 읽히는지, 재작성이 필요한지는 프로젝트 시작 전에 확인할 항목이다.

## 진행 순서

1. 실제 사용 패턴을 먼저 감사한다. 장면 단위 조회가 대부분이면 GeoZarr 도입 자체가 불필요하다.
2. 시계열 분석이 실제로 반복된다면, 전체 아카이브가 아니라 가장 자주 쓰는 데이터셋 하나로 GeoZarr 청킹 전략을 프로토타입한다.
3. 기존 COG 소비처(타일 서버)는 그대로 두고, 분석 소비처에만 GeoZarr를 병행 제공한다.
4. 몇 달간 두 파이프라인을 함께 운영하며 쿼리 성능과 저장 비용을 실측한 뒤에만 전면 전환을 판단한다.

## 마무리

- COG와 GeoZarr는 경쟁 관계가 아니라 접근 패턴이 다른 두 포맷이다 — 장면 단위냐 배열 단위냐로 가른다.
- ESA의 Sentinel 재처리와 OGC 워킹그룹 결성은 신호이지, 지금 당장 전면 전환해야 한다는 뜻은 아니다. 표준과 도구 생태계가 아직 안정화되지 않았다.
- 전환은 전체 아카이브가 아니라 분석 소비처부터, 기존 COG 파이프라인과 병행 운영하며 점진적으로 검증한다.

## 참고 자료

- [OGC — OGC forms new GeoZarr Standards Working Group](https://www.ogc.org/announcement/ogc-forms-new-geozarr-standards-working-group-to-establish-a-zarr-encoding-for-geospatial-data/)
- [EOPF — Why Zarr for EOPF?](https://discourse.eopf.copernicus.eu/t/why-zarr-for-eopf/509)
- [EOPF Toolkit — Best practices and chunking optimisation](https://eopf-toolkit.github.io/eopf-101/32_zarr_chunking_strat.html)
