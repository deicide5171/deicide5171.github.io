---
layout: single
title: "\"주변 매장 3곳만 가까운 순으로 보여주세요\" — DuckDB 2.0 NEAREST JOIN과 PostGIS KNN, 어디서 풀 것인가"
date: 2026-12-11 12:45:00 +0530
categories: gis
tags: ["duckdb", "postgis", "knn", "geoparquet", "최근접-이웃"]
toc: true
toc_sticky: true
excerpt: "같은 '가까운 순 3곳' 요구사항도 매장 데이터가 운영 DB에 있는지 데이터 레이크에 있는지에 따라 답이 달라진다. DuckDB 2.0의 NEAREST JOIN과 PostGIS의 성숙한 KNN 연산자를 어떤 기준으로 가를지 정리했다."
---

## 왜 지금 이 판단이 필요한가

기획자가 "지도에서 내 위치 기준으로 가까운 매장 3곳만 정렬해서 보여주세요"라고 말하면, 이건 공간 데이터베이스가 전통적으로 잘 풀어온 **최근접 이웃(KNN) 질의**로 바로 번역된다. 지금까지 이 질문에 대한 사실상 표준 답은 PostGIS의 GiST 인덱스와 `<->` 연산자였다. 매장 좌표가 운영 데이터베이스 안에 있고, 사용자 요청마다 실시간으로 답해야 하는 API라면 이 조합을 의심할 이유가 없었다.

문제는 매장·POI 데이터가 점점 더 운영 DB가 아니라 S3 같은 객체 스토리지 위 GeoParquet 형태로 쌓이는 경우가 늘고 있다는 점이다. 분석팀이 매주 "상권별로 경쟁 매장과의 거리 분포를 다시 뽑아 달라"고 요청할 때마다 그 데이터를 다시 PostGIS로 적재하는 건 배관 비용이 크다. 2026년 10월 출시된 DuckDB 2.0.0 LTS는 이 지점을 정면으로 건드린다. 벡터·임베딩 유사도 검색을 겨냥해 top-k 질의를 조인 구문 하나로 표현하는 **NEAREST JOIN**을 코어에 추가했고, 이 구문은 거리 함수만 바꾸면 지오메트리 거리에도 그대로 적용된다. 여기에 S3 비동기 읽기가 기본으로 켜지면서 객체 스토리지 위 데이터를 직접 읽는 속도도 눈에 띄게 빨라졌다. "KNN 질의는 항상 운영 DB에서 푼다"는 전제를 다시 물어야 할 이유가 생긴 것이다.

## 전체 시스템에서의 위치

같은 "가까운 순 3곳" 요구사항이라도 데이터가 어디서 들어오고 어디로 나가는지에 따라 전혀 다른 두 경로를 탄다. 한쪽은 앱 서버가 사용자 요청을 받아 PostGIS에 실시간 질의를 던지고 GiST 인덱스를 타고 들어가 결과를 바로 응답으로 돌려주는 경로다. 다른 한쪽은 배치나 분석 잡이 S3 위 GeoParquet를 DuckDB로 직접 읽어 집계·리포트를 만들어내는 경로다. 두 경로는 데이터 원천(운영 DB vs 객체 스토리지)과 소비자(실시간 API vs 분석 대시보드)가 처음부터 다르다.

<img src="/assets/images/posts/2026-12-11-duckdb-nearest-join-postgis-knn-design-1.svg" alt="PostGIS 실시간 경로와 DuckDB 분석 경로가 매장 데이터를 각각 운영 DB와 S3 GeoParquet에서 읽어 최근접 이웃 질의를 처리하는 구조 비교" style="width:100%;">

이 그림에서 핵심은 두 경로가 경쟁 관계가 아니라는 점이다. 매장 좌표가 갱신되면 운영 DB에 먼저 쓰이고, 그 스냅샷이 주기적으로 GeoParquet로 내보내져 분석 경로로 흘러간다. 같은 "가까운 매장 찾기" 로직이라도 실시간 API 응답에 쓰는가, 분석 리포트에 쓰는가에 따라 질의 엔진 자체를 다르게 골라야 한다.

## 선택의 트레이드오프

| 기준 | PostGIS `<->` + GiST | DuckDB 2.0 NEAREST JOIN |
|---|---|---|
| 데이터 위치 | 운영 데이터베이스 안 | 객체 스토리지 위 GeoParquet/Parquet |
| 질의 성격 | 사용자 요청당 실시간 응답 | 배치·분석·리포트성 집계 |
| 인덱스 성숙도 | GiST, 수십 년간 검증된 공간 인덱스 | NEAREST JOIN은 2.0에 갓 들어온 신규 구문 |
| 동시 트래픽 | OLTP 수준의 동시 요청을 감당하도록 설계 | 단일 노드 분석 엔진, 동시 다중 사용자 응답용이 아님 |
| 정확도 | 인덱스 기반 정확 결과 | `EXACT` 지정 시 정확, 아니면 근사 전략도 고려 가능 |
| 운영 부담 | DB 서버·인덱스 유지보수 필요 | 서버 없이 파일만 읽어도 동작 |

이 표에서 가장 먼저 확인할 축은 "이 질의가 사용자 요청마다 실시간으로 돌아야 하는가"다. 그렇다면 PostGIS를 의심할 이유가 없다. 반대로 분석팀이 가끔 돌리는 집계성 질의를 위해 매번 PostGIS에 데이터를 밀어넣고 있었다면, 이미 데이터 레이크에 있는 원본을 DuckDB로 바로 읽는 쪽이 배관을 하나 줄여 준다.

```sql
-- PostGIS: 특정 지점에서 가까운 순 3곳 (GiST 인덱스 활용)
SELECT name, geom <-> ST_SetSRID(ST_MakePoint(:lon, :lat), 4326) AS dist
FROM stores
ORDER BY geom <-> ST_SetSRID(ST_MakePoint(:lon, :lat), 4326)
LIMIT 3;
```

```sql
-- DuckDB 2.0: NEAREST JOIN으로 top-k 거리 조인 표현 (개념 예시, 문법은 버전마다 바뀔 수 있음)
SELECT s.name, ST_Distance(s.geom, p.geom) AS dist
FROM stores AS s
NEAREST 3 JOIN points_of_interest AS p
ON TRUE
ORDER BY dist;
```

두 번째 블록은 공개된 2.0 프리뷰 자료를 바탕으로 한 개념적 예시임을 밝혀둔다. NEAREST JOIN은 원래 벡터·임베딩 유사도 검색을 겨냥해 추가된 구문이라 지오메트리 거리 함수와 조합하는 패턴은 아직 커뮤니티 수준의 활용 사례가 더 많고, 정식 문법은 릴리스가 거듭되며 조정될 여지가 있다.

## 실제 프로젝트 진행 순서

1. **질의의 성격부터 가른다.** 사용자 요청마다 실시간으로 응답해야 하는 API 경로인지, 야간 배치나 분석 리포트인지를 먼저 분리한다.
2. **실시간 API 경로는 PostGIS를 기본값으로 유지한다.** GiST 인덱스와 운영 도구가 이미 검증돼 있어 굳이 새 엔진으로 바꿀 이유가 약하다.
3. **데이터가 이미 데이터 레이크에 있다면 DuckDB 경로를 소규모로 먼저 검증한다.** 같은 매장 샘플에 대해 PostGIS KNN 결과와 DuckDB NEAREST JOIN 결과를 나란히 비교해, 정확도와 성능 차이를 수치로 확인한다.
4. **신규 SQL 구문은 버전을 고정하고 회귀 테스트를 둔다.** LTS 릴리스라도 이렇게 갓 추가된 구문은 다음 마이너 버전에서 세부 동작이 바뀔 수 있으므로, 업그레이드 전 기존 질의 결과가 달라지지 않는지 자동으로 검증하는 단계를 넣는다.
5. **두 경로를 병행한다면 데이터 동기화 주기를 명확히 문서화한다.** 운영 DB와 GeoParquet 스냅샷 사이의 지연이 분석 결과와 실시간 결과의 불일치로 이어질 수 있다는 점을 미리 합의해 둔다.

## 마무리 요약

- "가까운 순 3곳"이라는 같은 요구사항도 데이터 위치와 질의 성격에 따라 PostGIS와 DuckDB 중 전혀 다른 답으로 갈린다.
- 사용자 요청당 실시간 응답은 여전히 PostGIS GiST가 기본값이고, DuckDB NEAREST JOIN은 데이터 레이크 위 분석·배치 경로에서 배관을 줄여주는 쪽에 가깝다.
- 신규 SQL 구문은 LTS 릴리스에 들어왔다고 해도 버전 고정과 회귀 테스트 없이 프로덕션 실시간 경로에 바로 올리지 않는다.

## 참고 자료

- [DuckDB 2.0 Highlights](https://duckdb.org/2026/08/17/duckdb-20-highlights.html) — NEAREST JOIN과 async I/O 소개
- [Announcing DuckDB 2.0.0 LTS](https://duckdb.org/2026/10/21/announcing-duckdb-200) — 공식 릴리스 공지
- [PostGIS Documentation — Nearest-Neighbour Searching](https://postgis.net/docs/) — `<->` 연산자와 GiST 인덱스
