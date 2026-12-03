---
layout: single
title: "\"서버 운영할 사람 없이 우리 공간 데이터, 여러 기관과 공유하게 해주세요\" — Portolan이 제안하는 서버리스 공간 데이터 인프라"
date: 2026-12-03 12:45:00 +0530
categories: gis
tags: ["portolan", "geoparquet", "pmtiles", "stac", "서버리스gis"]
toc: true
toc_sticky: true
excerpt: "'지도 서버 하나 새로 띄울 사람이 없는데, 여러 기관과 공간 데이터를 계속 공유해야 해요'라는 요구 앞에서 2026년 9월 공개된 Portolan은 GeoServer·API 서버 없이 GeoParquet·PMTiles·COG를 STAC 카탈로그로 묶어 오브젝트 스토리지에서 바로 서빙하는 길을 연다. CARTO가 이 스펙을 자사 SDI 전략의 축으로 들고 나온 지금, 전통적 WMS/WFS 서버와 갈라지는 경계와 실제 도입 순서를 정리했다."
---

## 왜 지금 이 판단이 필요한가

"여러 지자체·협력 기관이 우리 공간 데이터를 계속 받아 쓰는데, 서버 운영할 인력은 없어요." GIS 담당자가 자주 듣는 이 요구는 지금까지 두 가지 답만 있었다 — GeoServer·PostGIS를 세워 WMS/WFS로 서빙하거나, 아니면 그냥 셰이프파일을 이메일이나 FTP로 넘기는 것이다. 전자는 운영 부담이 그대로 남고, 후자는 받는 쪽이 다시 변환·적재를 반복해야 한다.

2026년 9월 CloudNativeGeo 블로그가 공개한 **Portolan**은 세 번째 길을 제안한다. 서버도, 데이터베이스도, API도 없이 오브젝트 스토리지(S3·GCS·Azure Blob)에 정적 파일로 공간 데이터 카탈로그를 발행하는 오픈 스펙과 CLI다. 같은 달 CARTO가 "Spatial Data Infrastructure, Rebuilt for the Age of AI"라는 제목으로 이 스펙을 자사 SDI 전략의 축으로 끌어안았다는 점이 중요하다 — 이게 한 개발자의 실험 프로젝트에서 끝나지 않고 업계 표준 후보로 떠오르고 있다는 신호이기 때문이다. GeoParquet·PMTiles·COG를 따로따로 써본 팀이라면, 이걸 "발견 가능한 카탈로그"로 묶는 레이어가 왜 필요했는지 지금 판단해야 한다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2026-12-03-portolan-serverless-spatial-data-infrastructure-1.svg" alt="원본 데이터가 GeoParquet·PMTiles·COG로 변환되어 Portolan CLI로 오브젝트 스토리지에 발행되고 STAC 카탈로그와 레지스트리를 거쳐 브라우저·QGIS·DuckDB가 직접 읽는 구조와, 이를 전통적 GeoServer·PostGIS 서버 경로와 대비한 구조도" style="width:100%;">

데이터가 들어오는 지점은 전통적 스택과 같다 — 측량·드론·행정 데이터가 원본으로 들어온다. 갈라지는 건 그다음이다. GeoServer 경로는 PostGIS에 적재하고 레이어를 퍼블리시해 WMS/WFS 엔드포인트로 노출한다. Portolan 경로는 벡터는 GeoParquet·PMTiles로, 래스터는 COG로 변환한 뒤 `portolan-cli push`로 오브젝트 스토리지에 그대로 올리고, STAC 기반 카탈로그 메타데이터(소유자, 라이선스, 스키마, 생명주기 상태)를 git으로 버전 관리한다.

서빙 쪽도 구조가 다르다. GeoServer는 모든 요청이 서버를 거쳐 동적으로 렌더링·쿼리된다. Portolan은 카탈로그가 가리키는 정적 파일을 CDN이 직접 캐시해 클라이언트(MapLibre, QGIS, DuckDB)에 내려준다 — 요청이 늘어도 서버 프로세스가 아니라 CDN 캐시 적중률의 문제가 된다. 한 번 발행된 카탈로그는 Portolan 레지스트리(여러 조직의 카탈로그를 모은 색인)에 등록돼, 레지스트리 자체가 사라져도 각 카탈로그는 독립적으로 계속 동작한다 — 중앙 서버 의존성이 발행 시점이 아니라 발견(discovery) 시점에만 걸리는 구조다.

## 선택의 트레이드오프

| 기준 | GeoServer + PostGIS | Portolan(정적 SDI) |
|---|---|---|
| 서버 운영 부담 | 지속 — 패치·장애 대응·스케일링 필요 | 없음 — 오브젝트 스토리지·CDN만 |
| 동적 쿼리(CQL 필터 등) | 지원 | 미지원 — 발행 시점 데이터만 |
| 쓰기·실시간 갱신 | 즉시 반영 | 재발행(push) 필요, 준실시간 |
| 세밀한 접근 제어 | 레이어·속성 단위 인가 가능(ACL 플러그인 등) | 스토리지 버킷 단위가 한계, 세밀한 ACL은 별도 설계 필요 |
| 대규모 동시 읽기 비용 | 서버 인스턴스 증설 필요 | CDN이 흡수, 비용 선형 증가 완만 |
| 발견 가능성(다른 기관이 찾아 쓰기) | 기관별 엔드포인트를 따로 알아야 함 | STAC 카탈로그 + 레지스트리로 검색 가능 |

표에서 가장 먼저 짚어야 할 경계는 "쓰기 빈도"와 "접근 제어 세밀도"다. 민원 접수처럼 실시간 쓰기가 일어나는 레이어나, 사용자마다 보이는 피처가 달라야 하는 서비스는 Portolan 혼자로는 안 된다. 반대로 월 1회 갱신되는 행정구역 경계, 공개 가능한 인프라 현황처럼 "읽기 위주·공개 전제"인 데이터는 서버를 아예 들어내는 쪽이 운영 비용을 구조적으로 줄인다. 실무에서는 둘을 같이 두는 경우가 많다 — 쓰기·세밀 인가가 필요한 레이어는 GeoServer에 남기고, 공개용 배포본만 주기적으로 Portolan 카탈로그로 내보내는 하이브리드다.

## 실제 프로젝트 진행 순서

1. **이미 공개 중인, 쓰기가 없는 데이터셋 하나로 파일럿을 시작한다.** 행정구역 경계나 공공 시설 목록처럼 리스크가 낮은 레이어를 골라 `portolan-cli`로 변환·발행까지 전체 흐름을 먼저 손에 익힌다.
2. **기존 WFS 소비자와의 호환성을 먼저 점검한다.** 이미 WFS로 이 데이터를 받아가는 외부 시스템이 있다면, Portolan 전환이 그 소비자의 통합 방식을 바꾸게 되는지부터 확인해야 한다.
3. **갱신 주기와 재발행 파이프라인을 CI에 넣는다.** "정적 파일"이라는 말이 "수동 갱신"을 뜻하지 않는다 — 원본 데이터가 바뀌면 자동으로 변환·push까지 이어지는 파이프라인이 없으면 카탈로그가 금방 낡는다.
4. **쓰기·세밀 인가가 필요한 레이어는 처음부터 전환 대상에서 제외한다.** 모든 레이어를 한 번에 옮기려 하지 말고, "읽기 전용·공개 가능" 기준으로 먼저 선을 긋는다.

## Portolan CLI로 카탈로그 발행하기

```bash
# GeoParquet·PMTiles로 변환 후 오브젝트 스토리지에 카탈로그 발행
portolan init my-org-catalog
portolan add ./boundaries.geoparquet --title "행정구역 경계" --license "CC-BY-4.0"
portolan add ./landuse.tif --as cog --title "토지이용 현황"
portolan build   # STAC GeoParquet 인덱스, PMTiles, MapLibre 스타일 생성
portolan push s3://my-org-geodata-bucket
```

## 실무 포인트 / 주의사항

- **"서버리스"를 "비용 제로"로 오해하지 않는다.** 오브젝트 스토리지·CDN 비용은 여전히 발생하며, 트래픽이 급증하는 레이어라면 CDN 캐시 설정을 제대로 하지 않을 경우 비용이 예상보다 커질 수 있다.
- **프로젝트가 아직 초기 단계임을 로드맵에서 그대로 밝히고 있다.** 브레이킹 체인지가 예고돼 있고, PMTiles를 overview가 있는 GeoParquet으로 대체하는 안까지 검토 중이므로, 지금 도입한다면 스펙 변경을 흡수할 여지를 설계에 남겨야 한다.
- **레지스트리와 카탈로그를 분리해서 이해한다.** 레지스트리가 죽어도 카탈로그 자체(오브젝트 스토리지의 정적 파일)는 계속 동작하지만, "다른 기관이 우리 데이터를 찾는" 발견 경로는 레지스트리에 의존한다.

## 마무리 요약

- Portolan은 GeoParquet·PMTiles·COG를 STAC 카탈로그로 묶어 서버 없이 오브젝트 스토리지에서 직접 서빙하는 오픈 스펙으로, 2026년 9월 CARTO가 SDI 전략에 끌어안으며 업계 표준 후보로 떠올랐다.
- 읽기 위주·공개 전제 데이터는 서버를 들어내는 쪽이 유리하지만, 쓰기·세밀 접근 제어가 필요한 레이어는 여전히 GeoServer·PostGIS가 맡아야 하는 하이브리드 설계가 현실적이다.
- 도입은 전체 데이터를 한 번에 옮기는 게 아니라, 리스크가 낮은 공개 데이터셋 하나로 변환·발행·재발행 파이프라인부터 검증하는 순서로 진행해야 한다.

## 참고 자료

- [Introducing Portolan: A serverless spatial data infrastructure — CloudNativeGeo](https://cloudnativegeo.org/blog/2026/09/introducing-portolan/)
- [Spatial Data Infrastructure, Rebuilt for the Age of AI — CARTO Blog](https://carto.com/blog/introducing-portolan-and-carto-sdi)
- [Portolan Specification & Docs](https://www.portolan-sdi.org/)
