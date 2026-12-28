---
layout: single
title: "\"전국 단위 쿼리인데 지도 서버부터 올려야 하나요\" — GeoParquet 2.0이 바꾸는 서버리스 공간 쿼리 설계"
date: 2026-12-28 12:45:00 +0530
categories: gis
tags: ["geoparquet", "duckdb", "클라우드네이티브지오", "postgis", "공간쿼리"]
toc: true
toc_sticky: true
excerpt: "2026년 11월 공개된 GeoParquet 2.0은 geometry를 Parquet 네이티브 타입으로 올리고 row-group 단위 공간 통계를 붙여, 상시 PostGIS 서버 없이 오브젝트 스토리지 위 파일을 바로 쿼리하게 한다. row-group 레벨 pruning의 한계와 실제 마이그레이션 순서를 정리했다."
---

## 왜 지금 이 이야기인가

2026년 11월, OGC의 GeoParquet 작업그룹이 **GeoParquet 2.0**을 정식 릴리스했다. 1.1까지는 geometry를 WKB로 인코딩한 뒤 일반 바이트 배열 컬럼에 욱여넣고, 공간 필터링을 돕기 위해 별도의 bbox 커버링 컬럼을 선택적으로 추가하는 구조였다. 2.0은 이걸 바꿔서 Parquet 자체가 새로 지원하는 네이티브 **GEOMETRY·GEOGRAPHY 논리 타입**을 쓰도록 요구한다. 그 결과 Parquet 엔진이 이미 갖고 있는 **row-group 단위 통계(바운딩 박스, geometry 타입 코드)**를 공간 컬럼에도 그대로 적용할 수 있게 됐다. 별도 컬럼 없이도 DuckDB·Sedona 같은 쿼리 엔진이 "이 row-group은 질의 범위와 안 겹치니 통째로 건너뛴다"는 판단을 파일 메타데이터만 보고 내릴 수 있다는 뜻이다.

이게 왜 설계 판단에 영향을 주는가. 지금까지 "공간 쿼리"라고 하면 거의 자동으로 PostGIS나 GeoServer 같은 상시 구동 서버를 띄우는 그림이 먼저 떠올랐다. 그런데 분석 쪽 요구는 점점 "특정 리전 범위, 특정 기간만 한 번 긁어서 보고 싶다"는 비정기적 질의가 많다. 이럴 때마다 서버를 상시로 띄워 두는 건 과하다. GeoParquet 2.0 + DuckDB spatial 조합은 S3 같은 오브젝트 스토리지에 파일만 올려 두고, 쿼리 엔진이 필요한 순간에만 떠서 row-group을 골라 읽는 **서버리스 공간 쿼리**를 현실적인 선택지로 만든다. 다만 이 pruning이 row-group 단위에서 멈춘다는 점, 그리고 아직 생태계 전반의 지원이 고르지 않다는 점은 설계에 그대로 반영해야 한다.

## 요구사항이 번역되는 지점

"분석가가 특정 지역 범위로 전체 데이터를 조회하고 싶어 하는데, 매번 DB 서버에 올려야 하나요"라는 요구는 다음 질문들로 번역된다.

1. **이 쿼리가 상시성이 필요한가, 비정기적인가** — 실시간 웹 지도처럼 응답 지연이 중요하면 여전히 PostGIS·GeoServer 같은 인덱스 상주 서버가 맞다. 배치성 분석이라면 서버리스 쪽이 운영 비용을 줄인다.
2. **row-group 레벨 pruning만으로 충분한가, page 레벨까지 필요한가** — 네이티브 통계는 row-group 단위라서, 매칭되는 row-group 안에 실제로는 범위 밖인 행이 섞여 있어도 그 row-group 전체를 읽어야 한다. 더 세밀한 skip이 필요하면 1.1의 bbox 커버링 컬럼을 2.0에서도 유지해 page 레벨 pruning을 보조로 쓰는 선택지가 있다.
3. **내가 쓰는 쿼리 엔진·라이터가 2.0 통계를 실제로 활용하는가** — 포맷이 2.0을 쓴다고 자동으로 빨라지는 게 아니다. 라이터가 통계를 기록해도 리더가 그걸 읽어서 pruning에 쓰지 않으면 아무 이득이 없다.

이 구분 없이 "GeoParquet 2.0으로 올리면 쿼리가 빨라진다"고만 접근하면, 실시간 서비스에 서버리스 구조를 잘못 끼워 넣거나, 리더가 통계를 안 쓰는 줄 모르고 전체 스캔을 계속 돌리는 상황이 생긴다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2026-12-28-geoparquet-2-row-group-pruning-serverless-query-design-post-1.svg" alt="GeoParquet 2.0 row-group pruning 기반 서버리스 공간 쿼리 흐름도" style="width:100%;">

원천 데이터(위성 영상 메타데이터, 필지, 센서 로그 등)는 적재 시점에 GeoParquet 2.0 포맷으로 변환되어 오브젝트 스토리지에 쌓인다. 분석가나 애플리케이션이 쿼리를 던지면, 쿼리 엔진(DuckDB·Sedona 등)이 먼저 각 파일의 **footer 메타데이터**만 읽어 row-group별 바운딩 박스·geometry 타입을 확인하고, 질의 범위와 겹치지 않는 row-group은 아예 다운로드하지 않는다. 매칭되는 row-group만 HTTP range request로 필요한 바이트만 끌어와 실제 geometry 연산을 수행한다. 이 경로 전체에 상시 구동되는 공간 DB 서버가 없다 — 쿼리가 들어올 때만 엔진이 뜨고, 결과만 돌려주고 끝난다. 반면 실시간 지도 타일 서빙처럼 매 요청마다 밀리초 단위 응답이 필요한 영역은 여전히 PostGIS·GeoServer가 담당하고, 이 둘은 공존하는 구조로 설계해야 한다.

```text
[원천 데이터] → (적재 시 GeoParquet 2.0 변환) → [오브젝트 스토리지]
                                                      │
                                       쿼리 발생 시점에만
                                                      ▼
                                   [쿼리 엔진: footer 메타데이터 확인]
                                                      │
                          row-group bbox가 질의 범위와 안 겹침 → 스킵
                          row-group bbox가 겹침 → range request로 해당 바이트만 로드
                                                      ▼
                                              [결과 반환, 엔진 종료]

(참고) 실시간 타일 서빙 경로는 별도로 PostGIS/GeoServer가 상시 구동 담당
```

## 선택의 트레이드오프

| 방식 | 강점 | 구조적 한계 |
|---|---|---|
| PostGIS / GeoServer 상시 서버 | 실시간 응답, GiST 인덱스로 세밀한 공간 질의, 운영 경험 풍부 | 상시 구동 비용, 비정기 분석 쿼리에도 서버를 띄워 둬야 함 |
| GeoParquet 2.0 + DuckDB/Sedona (서버리스) | 상시 서버 불필요, 오브젝트 스토리지 비용만 발생, 쿼리 시에만 컴퓨트 사용 | pruning이 row-group 단위까지만, 실시간 응답에는 부적합, 쿼리 엔진마다 통계 활용 여부가 다름 |
| GeoParquet 2.0 + bbox 커버링 컬럼 병행 | row-group 레벨 한계를 page 레벨 pruning으로 보완 | 커버링 컬럼 유지 비용, 1.1과의 과도기 호환성 관리 필요 |

실시간 웹 지도나 사용자 요청마다 즉시 응답해야 하는 서비스라면 여전히 PostGIS·GeoServer가 정답이다. 반면 "이번 달 특정 리전 전체를 한 번 긁어서 분석하고 싶다"는 식의 비정기 배치 분석, 혹은 데이터 레이크에 쌓인 대용량 위성·센서 데이터를 가끔 조회하는 용도라면 GeoParquet 2.0 서버리스 쪽이 운영 비용을 눈에 띄게 줄인다. 다만 사용 중인 쿼리 엔진·라이터 버전이 2.0 통계를 실제로 읽고 쓰는지부터 확인해야 한다 — 쓰기만 하고 읽지 않는 조합이면 전체 스캔과 다를 바 없다.

## 실제 프로젝트 진행 순서

1. **지금 PostGIS에 올라가 있는 데이터 중 "비정기 배치 분석용"과 "실시간 서빙용"을 먼저 분리한다.** 전자만 GeoParquet 2.0 전환 후보로 삼는다.
2. **쿼리 엔진·라이터의 2.0 지원 수준을 먼저 작은 샘플로 검증한다.** 라이터가 통계를 쓰는지, 리더가 그 통계로 실제 pruning을 수행하는지 EXPLAIN으로 확인하지 않으면 전환 효과를 보장할 수 없다.
3. **1.1에서 쓰던 bbox 커버링 컬럼을 당장 제거하지 말고 병행 유지한다.** row-group 레벨 pruning만으로 성능이 충분한지 측정한 뒤에 제거 여부를 결정한다.
4. **row-group 크기를 질의 패턴에 맞춰 튜닝한다.** row-group이 너무 크면 pruning 효과가 줄고, 너무 작으면 메타데이터 오버헤드가 커진다.
5. **컬럼 순서가 테이블 스키마와 다를 때 통계가 엉뚱한 컬럼에 매핑되는 알려진 버그 케이스를 확인한다.** 쓰고 있는 엔진 버전에서 이 문제가 패치됐는지 먼저 점검하고 전환한다.

```sql
-- DuckDB에서 GeoParquet 2.0 파일을 서버 없이 바로 공간 쿼리
INSTALL spatial; LOAD spatial;
SELECT id, name
FROM read_parquet('s3://bucket/parcels-2026.parquet')
WHERE ST_Intersects(geometry, ST_MakeEnvelope(126.9, 37.4, 127.1, 37.6));
-- footer의 row-group bbox 통계를 보고 범위 밖 row-group은 다운로드 자체를 건너뛴다
```

## 마무리 요약

- GeoParquet 2.0은 geometry를 Parquet 네이티브 타입으로 올려 row-group 단위 공간 통계를 기본 제공하고, 이를 통해 상시 서버 없는 서버리스 공간 쿼리를 현실적으로 만든다.
- pruning은 row-group 단위에서 멈추므로, 더 세밀한 skip이 필요하면 1.1의 bbox 커버링 컬럼을 병행 유지하는 게 안전하다.
- 실시간 서빙은 여전히 PostGIS·GeoServer의 영역이고, GeoParquet 2.0은 비정기 배치 분석 쪽을 대체하는 구조로 설계해야 두 경로가 서로의 자리를 지킨다.

## 참고 자료

- [Cloud Native Geospatial Forum — GeoParquet 2.0 Released](https://cloudnativegeo.org/blog/2026/11/geoparquet-2-0-released/)
- [GeoParquet — Release v2.0.0 사양](https://geoparquet.org/releases/v2.0.0/)
- [Apache Sedona — GeoParquet 문서](https://sedona.apache.org/latest/tutorial/files/geoparquet-sedona-spark/)
