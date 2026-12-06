---
layout: single
title: "\"DuckDB 쓰고는 싶은데 그 인스턴스는 누가 돌보나요\" — Athena가 DuckDB를 서버리스로 감싸며 바뀌는 분석 레이어 선택"
date: 2026-12-06 12:40:00 +0530
categories: system-design
tags: ["aws", "athena", "duckdb", "서버리스분석", "아키텍처결정"]
toc: true
toc_sticky: true
excerpt: "2026년 12월 1일 AWS re:Invent에서 공개된 'Athena powered by DuckDB'는 AWS 최초로 DuckDB 엔진 위에 지어진 분석 서비스다. 임베디드 DuckDB를 직접 운영하거나 ClickHouse로 분리하던 기존 선택지에, '서버리스로 완전히 맡긴다'는 세 번째 축이 더해지며 바뀌는 분석 레이어 설계 판단을 정리했다."
---

## 왜 지금 이 판단이 필요한가

"대시보드에 집계 쿼리 좀 빠르게 돌게 해주세요. 근데 저희는 운영 인력이 없어서 서버는 안 늘리고 싶어요." 분석 레이어를 설계해본 사람이라면 이 요구가 얼마나 흔하면서도 까다로운지 안다. DuckDB를 임베디드로 붙이면 운영 부담은 적지만 그 프로세스가 살아있는 인스턴스 자체는 누군가 띄워야 하고, ClickHouse로 분리하면 동시성과 분산 서빙은 얻지만 클러스터 운영이라는 새 짐이 생긴다. 지금까지 이 둘 사이의 선택은 "직접 운영할 것인가"라는 전제를 공유했다.

2026년 12월 1일 AWS re:Invent에서 공개된 **Athena powered by DuckDB**(프리뷰)는 이 전제를 깬다. AWS가 자사 분석 서비스에 DuckDB 엔진을 직접 얹은 첫 사례로, Athena의 기존 서버리스 실행 모델 위에서 DuckDB가 쿼리를 처리한다. 5개 리전에서 프리뷰로 열렸고, AWS는 같은 엔진을 EMR에도 들여오고 Redshift에도 내장할 계획이라고 밝혔다. "DuckDB를 쓰고는 싶은데 그 인스턴스는 누가 돌보나"라는 질문에 처음으로 "아무도 안 돌봐도 된다"는 답이 생긴 셈이다. 문제는 이게 기존 셀프호스트 DuckDB·ClickHouse 선택지를 완전히 대체하는가다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2026-12-06-athena-duckdb-managed-serverless-analytics-decision-1.svg" alt="S3·Iceberg에 적재된 데이터가 셀프호스트 DuckDB, ClickHouse 클러스터, Athena-DuckDB 서버리스 세 경로 중 하나로 분석 레이어를 거쳐 대시보드·에이전트에 도달하는 구조를 비교하는 다이어그램" style="width:100%;">

세 경로 모두 데이터가 S3(또는 Iceberg 테이블)에 쌓이는 지점은 같다. 셀프호스트 DuckDB는 이 데이터를 분석 프로세스 안으로 끌어와 임베디드로 처리한다 — 가볍지만 그 프로세스를 담는 서버·컨테이너의 생명주기는 누군가 관리해야 한다. ClickHouse는 별도 분산 클러스터가 데이터를 자체 포맷으로 적재하거나 외부 테이블로 참조해, 다수의 동시 쿼리를 서빙하는 역할을 전담한다. Athena-DuckDB는 이 둘의 중간이 아니라 아예 다른 층위에 있다 — 서버도 클러스터도 없이, 쿼리 요청이 올 때만 AWS가 관리하는 DuckDB 실행 환경이 뜨고 끝나면 사라진다. 대시보드나 에이전트 입장에서는 세 경로 모두 "SQL을 보내면 결과가 온다"는 인터페이스가 같지만, 그 뒤에서 누가 무엇을 상시로 띄워두고 있는지가 완전히 다르다.

## 선택의 트레이드오프

| 기준 | 셀프호스트 DuckDB(임베디드) | ClickHouse(분산 클러스터) | Athena powered by DuckDB(서버리스) |
|---|---|---|---|
| 운영 부담 | 프로세스·호스트 수명주기 직접 관리 | 클러스터 운영·샤딩·복제 관리 | AWS 전담, 운영 거의 없음 |
| 동시 쿼리 처리 | 단일 프로세스 한계, 수평 확장 직접 구현 | 설계상 다중 동시 쿼리에 강함 | 쿼리별 격리 실행, 동시성은 서비스 쿼터에 종속 |
| 콜드스타트 | 없음(상시 프로세스) | 없음(상시 클러스터) | 쿼리마다 실행 환경 기동 지연 가능 |
| 비용 모델 | 인스턴스 상시 과금 | 클러스터 상시 과금 | 쿼리 단위 과금(미사용 시 비용 없음) |
| 데이터 포맷 종속 | 로컬 파일·Parquet 자유 | 자체 포맷 또는 외부 테이블 | Iceberg 등 AWS 분석 스택과의 통합 전제 |
| 성숙도 | 수년간 검증된 라이브러리 | 수년간 검증된 프로덕션 사례 다수 | 2026년 12월 프리뷰, 운영 사례 없음 |
| 가용 리전 | 제약 없음 | 제약 없음 | 프리뷰 5개 리전 한정 |

핵심 분기점은 "쿼리 빈도"와 "기존 AWS 데이터 스택과의 결합도"다. 쿼리가 간헐적이고 피크 때만 몰리는 대시보드·임시 분석이라면, 상시 비용이 드는 임베디드·ClickHouse보다 쿼리 단위로만 과금되는 서버리스 모델이 비용 면에서 유리하다. 반대로 초당 수십 건씩 지속적으로 들어오는 실시간 집계 서빙이라면, 콜드스타트가 있을 수 있는 서버리스 모델보다 상시 띄워둔 ClickHouse가 지연 시간 면에서 안전하다. 또한 이미 Iceberg 테이블 포맷으로 데이터 레이크를 운영 중인 조직이라면 Athena-DuckDB로의 전환 마찰이 작지만, 독자 포맷이나 다른 클라우드에 데이터가 있다면 이 통합의 이점을 그대로 누리기 어렵다.

## 실제 프로젝트 진행 순서

1. **쿼리 패턴부터 분류한다.** 간헐적·탐색적 쿼리인지, 상시 트래픽을 받는 서빙 레이어인지에 따라 서버리스와 상시 클러스터 중 유리한 쪽이 갈린다.
2. **이미 셀프호스트 DuckDB를 쓰고 있다면, 전체 전환이 아니라 워크로드 일부만 파일럿으로 옮긴다.** 프리뷰 단계 서비스에 핵심 대시보드 전체를 거는 것은 이르다.
3. **데이터가 Iceberg 포맷으로 S3에 있는지 먼저 확인한다.** 그렇지 않다면 Athena-DuckDB 도입 전에 포맷 전환이라는 별도 프로젝트가 선행돼야 한다.
4. **리전 가용성과 조직의 데이터 거주 요구사항을 먼저 대조한다.** 프리뷰가 5개 리전에 한정돼 있으므로, 특정 리전에 묶여야 하는 조직이라면 이번 프리뷰 자체가 선택지에서 빠질 수 있다.
5. **동시성·콜드스타트를 실제 트래픽 패턴으로 부하 테스트한다.** 서버리스 모델의 쿼리당 기동 지연이 대시보드의 체감 응답 시간 요구사항을 만족하는지 먼저 측정 없이 전환하지 않는다.

## 쿼리 레이어 선택 결정 스니펫 예시

```python
# 분석 레이어 선택을 위한 간단한 판단 로직 (예시)
def choose_query_layer(query_frequency, data_format, region_ok, needs_subsecond_latency):
    if needs_subsecond_latency and query_frequency == "constant":
        return "clickhouse_cluster"  # 상시 트래픽, 지연시간 최우선
    if data_format == "iceberg_on_s3" and region_ok and query_frequency in ("intermittent", "bursty"):
        return "athena_duckdb_serverless"  # 간헐적 쿼리, 비용 효율 우선
    if query_frequency == "low" and not region_ok:
        return "self_hosted_duckdb_embedded"  # 가볍게, 리전 제약 없이
    return "evaluate_further"
```

## 실무 포인트 / 주의사항

- **프리뷰 단계 서비스에 프로덕션 핵심 경로를 바로 얹지 않는다.** AWS는 EMR·Redshift 통합까지 2027년에 걸쳐 확장한다고 밝혔으므로, 인터페이스나 쿼터가 바뀔 여지를 감안해야 한다.
- **"서버리스니까 무조건 싸다"는 가정을 검증 없이 받아들이지 않는다.** 쿼리 빈도가 높고 지속적이라면 쿼리 단위 과금이 오히려 상시 클러스터보다 비쌀 수 있다.
- **Iceberg 포맷 종속을 미리 인지한다.** 이 서비스의 이점은 AWS 분석 스택(S3·Iceberg·Glue 카탈로그)과의 통합에서 나오므로, 다른 생태계로 이전할 가능성이 있다면 포맷 종속을 설계 단계에서부터 고려해야 한다.

## 마무리 요약

- Athena powered by DuckDB는 "직접 운영하는 임베디드 DuckDB"와 "분산 클러스터 ClickHouse" 사이에, "아무것도 상시로 띄우지 않는 서버리스"라는 세 번째 축을 더한다.
- 선택 기준은 쿼리 빈도와 지연 시간 요구, 그리고 이미 Iceberg 기반 데이터 레이크를 쓰고 있는지에 달려 있다 — 상시 고빈도 트래픽엔 여전히 ClickHouse류가, 간헐적 쿼리엔 서버리스가 유리하다.
- 도입 순서는 쿼리 패턴 분류 → 워크로드 일부 파일럿 전환 → 데이터 포맷·리전 제약 확인 → 동시성·콜드스타트 부하 테스트 순으로 가야 프리뷰 서비스에 성급하게 핵심 경로를 거는 실수를 피할 수 있다.

## 참고 자료

- [Why DuckDB, Amplify and Context made headlines at AWS re:Invent 2026 — TechTarget](https://www.techtarget.com/news/why-duckdb-amplify-and-context-made-headlines-at-aws-reinvent-2026/876328/)
- [AWS re:Invent 2026: A wider audience for DuckDB — query.farm](https://query.farm/blog/aws-reinvent-2026-duckdb/)
- [My favorite launches of AWS re:Invent 2026 — AWS Builder Center](https://builder.aws.com/content/3MoX4km30yIhiTVcOq8uGzH5Qbf/my-favorite-launches-of-aws-reinvent-2026)
