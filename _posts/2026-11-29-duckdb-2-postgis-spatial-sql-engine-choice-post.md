---
layout: single
title: "\"분석팀이 공간 데이터를 파케이로 쌓아뒀는데, 쿼리는 어디서 돌려야 하나요\" — DuckDB 2.0 vs PostGIS 3.7 공간 SQL 엔진 선택"
date: 2026-11-29 12:45:00 +0530
categories: gis
tags: ["duckdb", "postgis", "geoparquet", "공간sql", "분석엔진선택"]
toc: true
toc_sticky: true
excerpt: "GeoParquet으로 쌓인 공간 데이터를 분석팀이 애드혹으로 조회하겠다는 요구는, 서비스가 쓰는 PostGIS에 그대로 질의를 더 얹을지 DuckDB 2.0을 별도 분석 엔진으로 들일지의 선택으로 번역된다. GEOMETRY가 내장 타입이 된 DuckDB 2.0과 PostGIS 3.7을 같은 질문에 놓고, 서빙 계층과 분석 계층을 어디서 가를지 정리했다."
---

## 왜 지금 이 판단이 필요한가

"서비스 DB에 영향 안 주고, 분석팀이 지난 1년치 매장 반경 데이터를 자유롭게 들여다볼 수 있게 해주세요." 이 요구가 들어오면 가장 쉬운 답은 "읽기 전용 복제본을 하나 더 띄우고 PostGIS에 그대로 질의하게 한다"다. 하지만 분석팀이 쓰는 데이터가 이미 GeoParquet 파일로 S3나 데이터 레이크에 쌓여 있다면, 매번 그 파일을 PostGIS로 적재하는 ETL을 또 짜야 한다는 새 문제가 따라온다.

2026년 10월 21일 나온 DuckDB 2.0은 이 지점을 정면으로 겨냥한다. GEOMETRY가 더 이상 별도 익스텐션이 아니라 DuckDB 자체의 내장 타입으로 승격됐고, S3 비동기 I/O와 COPY ... (FORMAT GEOJSON) 같은 공간 데이터 입출력이 코어 레벨에서 빨라졌다. 핵심은 DuckDB가 파일(Parquet·GeoParquet) 위에서 바로 SQL을 돌리는 서버리스 분석 엔진이라는 점이다 — 데이터를 옮겨 적재할 필요 없이, 쌓여 있는 그 자리에서 질의한다. 공교롭게도 같은 달 PostGIS 3.7.0도 나왔고, 두 릴리스를 같은 벤치마크에 놓은 비교 글에서는 "PostGIS가 네 가지 질의 모두에서 DuckDB를 앞질렀다"(기본 공간 조인 하나는 6초 대 43초)는 결과도 나왔다.

이 두 사실을 같이 보면 질문이 분명해진다 — "DuckDB 2.0이 PostGIS를 대체하는가"가 아니라 "공간 SQL을 어느 계층에서, 무슨 데이터 위에서 돌릴 것인가"다. 이 블로그에서 이미 다룬 GeoParquet 2.0 저장 포맷 전환과 짝을 이루는 질문이기도 하다 — 포맷을 GeoParquet으로 정했다면, 그 위에서 쿼리를 돌릴 엔진도 서비스 DB와 분리해서 판단해야 한다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2026-11-29-duckdb-2-postgis-spatial-sql-engine-choice-1.svg" alt="PostGIS 서빙 계층과 DuckDB 분석 계층의 데이터 흐름 비교" style="width:100%;">

PostGIS는 애플리케이션 서버가 실시간으로 "이 반경 안 매장 보여주세요" 같은 트랜잭션성 질의를 던지는 **서빙 계층**에 있다. 공간 인덱스(GiST)가 디스크에 영속화돼 있고, 쓰기·갱신이 수시로 일어나는 운영 DB의 일부로 동작한다. 클라이언트-서버 구조라 커넥션 풀, 권한 관리, 트랜잭션 격리 수준까지 운영 DB가 가진 모든 책임을 그대로 진다.

DuckDB는 이와 다른 자리에 선다 — 데이터 레이크에 쌓인 GeoParquet·CSV·Iceberg 파일을 그 자리에서 읽어 애드혹 분석 질의를 돌리는 **임베디드 분석 엔진**이다. 서버 프로세스가 없고, 노트북이나 배치 잡 안에서 라이브러리처럼 뜬다. 데이터가 들어오는 경로도 다르다 — PostGIS는 애플리케이션이 쓰기 트랜잭션으로 채우고, DuckDB는 이미 레이크에 쌓인 파일을 거의 그대로 읽는다. 전체 파이프라인에서 보면 "운영 서비스가 바로 참조하는 공간 인덱스"와 "분석가가 수시로 바뀌는 질문을 던지는 파일 위 쿼리"는 애초에 다른 SLA와 다른 쓰기 패턴을 가진 별개의 계층이고, 이 둘을 한 DB에 억지로 합치면 분석 쿼리 하나가 서비스 응답 지연을 끌어올리는 사고로 이어진다.

## 선택의 트레이드오프

| 기준 | PostGIS 3.7 | DuckDB 2.0 |
|---|---|---|
| 적합한 워크로드 | 실시간 트랜잭션성 공간 질의, 반복되는 서빙 쿼리 | 애드혹 분석, 파일 위 일회성·탐색적 질의 |
| 데이터 적재 방식 | 테이블로 적재(ETL·쓰기 트랜잭션 필요) | 레이크의 Parquet·GeoParquet을 그 자리에서 직접 읽음 |
| 공간 인덱스 | GiST 영속 인덱스, 반복 질의에 유리 | 인메모리 처리 중심, 반복 서빙엔 상대적으로 불리 |
| 운영 부담 | 서버·커넥션 풀·백업 등 DB 운영 전체 | 서버 없음, 노트북·배치 잡에 라이브러리로 삽입 |
| 언제 쓰면 안 되는가 | 쌓여 있는 파일 위 일회성 분석을 매번 적재해서 풀 때 | 응답 지연이 중요한 실시간 서비스 질의를 대체하려 할 때 |

실제 벤치마크(기본 공간 조인 6초 대 43초)가 보여주듯, "DuckDB가 더 빠르다"는 것은 일반적으로 참이 아니다. 두 엔진은 애초에 다른 질문에 최적화돼 있다 — PostGIS는 영속 인덱스로 같은 질의를 반복해서 빠르게 받아내는 데, DuckDB는 매번 다른 애드혹 질의를 파일 위에서 바로 받아내는 데 최적화됐다. 그래서 "어느 게 더 빠른가"로 고르면 잘못된 비교가 되고, "이 질의가 반복되는 서빙 질의인가, 일회성 분석 질의인가"로 고르는 것이 맞는 기준이다.

## 실제 진행 순서

```sql
-- DuckDB: 적재 없이 S3의 GeoParquet을 바로 질의
LOAD spatial;
SELECT store_id, ST_Distance(geom, ST_Point(127.0, 37.5)) AS dist
FROM read_parquet('s3://bucket/stores/*.parquet')
WHERE ST_DWithin(geom, ST_Point(127.0, 37.5), 0.01)
ORDER BY dist LIMIT 20;
```

1. 지금 분석팀이 던지는 질의가 서비스 DB 테이블을 그대로 복제해서 쓰는지, 레이크의 파일을 거쳐 쓰는지부터 확인한다. 파일 기반이라면 PostGIS에 또 적재하는 대신 DuckDB를 먼저 검토한다.
2. 분석팀의 대표 질의 5~10개를 골라 DuckDB로 직접 돌려보고, 응답 시간과 결과가 기존 PostGIS 질의와 일치하는지 검증한다.
3. 반복되는 질의(매일 아침 같은 리포트)는 DuckDB가 아니라 여전히 PostGIS 서빙 테이블이나 별도 집계 테이블로 옮긴다 — DuckDB는 일회성 탐색 질의에 맞는 도구다.
4. 서비스 DB 복제본에 분석 쿼리가 섞여 들어가는 경로가 있다면, 그 경로를 DuckDB+레이크 경로로 먼저 걷어낸다. 서빙 DB의 응답 지연이 분석 쿼리 때문에 흔들리는 사고를 막는 게 1차 목표다.
5. GEOMETRY가 DuckDB 코어 타입이 된 지 얼마 안 됐으므로, 쓰는 공간 함수가 spatial 익스텐션에서 신규 타입용으로 특화됐는지 함수별로 확인한다 — 전부 지원되는 건 아니다.

## 마무리 요약

- DuckDB 2.0과 PostGIS 3.7은 경쟁 관계가 아니라 **서빙 계층과 분석 계층**이라는 서로 다른 자리를 맡는 엔진이다.
- "어느 게 더 빠른가"가 아니라 "이 질의가 반복되는 서빙 질의인가, 파일 위 일회성 분석인가"로 선택 기준을 세워야 한다.
- 서비스 DB에 분석 쿼리가 섞여 들어가는 경로부터 DuckDB+레이크 경로로 분리하는 것이 가장 안전한 출발점이다.

## 참고 자료

- [Gems of DuckDB 2.0.0 — DuckDB Blog](https://duckdb.org/2026/10/26/gems-of-duckdb-200)
- [DuckDB Spatial Extension Overview](https://duckdb.org/docs/preview/core_extensions/spatial/overview)
- [Should My Spatial SQL Live in DuckDB 2.0 or PostGIS 3.7? — Level Up Coding](https://levelup.gitconnected.com/should-my-spatial-sql-live-in-duckdb-2-0-or-postgis-3-7-68be032ee6c9)
- [PostGIS 3.7.0 Release Notes](https://access.crunchydata.com/documentation/postgis/latest/release_notes.html)
