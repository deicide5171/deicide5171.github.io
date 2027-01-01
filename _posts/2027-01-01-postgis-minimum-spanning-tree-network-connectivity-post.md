---
layout: single
title: "끊어진 도로망 조각을 자동으로 찾아주세요 — PostGIS 3.7 ST_MinimumSpanningTree로 공간 연결성 검증하기"
date: 2027-01-01 12:45:00 +0530
categories: gis
tags: ["postgis", "st_minimumspanningtree", "공간데이터품질", "네트워크분석", "geos315"]
toc: true
toc_sticky: true
excerpt: "'수입한 도로·상하수관 네트워크가 실제로 다 연결돼 있는지 검증해주세요'라는 요구는 단순 공간 조인으로는 풀리지 않는다. 2026년 10월 GA된 PostGIS 3.7의 ST_MinimumSpanningTree가 이 연결성 검증을 SQL 윈도우 함수 한 줄로 어떻게 바꾸는지, DBSCAN·버퍼 기반 접근과 무엇이 다른지 정리했다."
---

## 왜 지금 이 이야기인가

2026년 10월 29일 PostGIS 3.7.0이 PostgreSQL 19, GEOS 3.15.0과 짝을 맞춰 정식 출시됐다.
이 릴리스는 이미 이 블로그에서 두 번 다뤘다 — 행정구역 경계를 갭 없이 단순화하는
`ST_CoverageSimplify`, 그리고 핵심 배포판에서 분리된 Tiger Geocoder. 하지만 GEOS
3.15가 들여온 기능 중 조용히 묻힌 것이 하나 더 있다. **`ST_MinimumSpanningTree`** —
입력된 지오메트리 집합에 최소 신장 트리(Minimum Spanning Tree) 알고리즘을 적용해,
서로 연결된 조각들을 트리 ID로 묶어주는 윈도우 함수다.

왜 이게 빌더에게 중요한가. GIS 프로젝트에서 "외부에서 받은 네트워크 데이터(도로, 상하수관,
전력선)를 우리 시스템에 넣어주세요"라는 요구는 거의 항상 숨은 전제를 하나 깔고 있다 —
**그 네트워크가 실제로 하나로 연결돼 있다는 전제.** 현실은 다르다. 측량 오차, 좌표계
변환 과정의 반올림, 서로 다른 출처 데이터를 병합하는 과정에서 선분 끝점이 1mm만 어긋나도
토폴로지 엔진은 그걸 "연결 안 됨"으로 본다. 이 틈을 사람이 QGIS로 하나하나 찾아다니는
건 수천 개 선분 규모에서는 현실적인 방법이 아니다. 지금까지는 이 연결성 검증을 위해
`pgRouting`을 따로 설치하거나, 직접 그래프를 메모리에 올려 Union-Find를 짜야 했다.
`ST_MinimumSpanningTree`는 이 작업을 PostGIS 안에서 SQL 한 줄로 끝낸다.

## 요구사항이 번역되는 지점

"네트워크 데이터 가져왔는데, 빠진 연결이 있는지 확인해주세요"라는 말은 실제로 세 갈래
질문으로 번역된다.

1. **"연결돼 있다"의 기준이 거리 기반인가, 위상(topology) 기반인가** — 근처에 있으면
   같은 그룹으로 볼지(DBSCAN류), 아니면 끝점이 정확히 맞닿아야만 연결로 볼지(그래프
   기반)에 따라 쓸 함수 자체가 달라진다.
2. **끊어진 조각이 있다면, "어디서" 끊겼는지까지 알아야 하는가, 아니면 "끊긴 게 있다
   없다"만 알면 되는가** — 후자는 연결 컴포넌트 개수만 세면 끝나지만, 전자는 트리에서
   제외된 개별 엣지까지 좌표와 함께 뽑아내야 한다.
3. **이 검증을 데이터 적재 파이프라인의 어느 단계에 넣을 것인가** — 적재 직후 배치로
   한 번 돌릴지, 매번 신규 데이터가 들어올 때마다 증분으로 돌릴지에 따라 쿼리 비용
   설계가 달라진다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2027-01-01-postgis-minimum-spanning-tree-network-connectivity-post-1.svg" alt="공간 네트워크 연결성 검증 파이프라인 구조도" style="width:100%;">

이 검증은 데이터 수입(import) 파이프라인에서 **적재와 서비스 사이**에 끼어드는 단계다.
상류에는 측량팀이나 외부 공급자가 넘긴 Shapefile·GeoJSON이 있고, 하류에는 이 네트워크를
실제로 쓰는 라우팅 엔진이나 GeoServer WFS 레이어가 있다. 연결성 검증을 건너뛰고 바로
서비스에 올리면, 라우팅 엔진이 "경로를 찾을 수 없음"을 반환하는 원인이 알고리즘 버그가
아니라 데이터 자체의 단절이었다는 걸 운영 중에야 알게 된다.

```sql
-- edges 테이블: id, geom(LineString)
-- 연결된 선분들을 tree_id로 묶는다. tree_id = 0이면 고립되거나 트리에서 제외된 엣지.
SELECT id, geom,
       ST_MinimumSpanningTree(geom) OVER (ORDER BY id) AS tree_id
FROM edges;

-- 고립된(연결 안 된) 엣지만 뽑아 좌표와 함께 확인
SELECT id, geom
FROM (
  SELECT id, geom,
         ST_MinimumSpanningTree(geom) OVER (ORDER BY id) AS tree_id
  FROM edges
) t
WHERE tree_id = 0;
```

`tree_id`가 1, 2, 3처럼 양수로 매겨진 엣지들은 같은 연결 그룹(트리)에 속한다. 0은
그래프 어디에도 연결점을 공유하지 못해 트리에서 제외된 엣지다. 이 한 줄의 결과만으로
"네트워크 안에 몇 개의 분리된 섬(island)이 있는가"와 "구체적으로 어느 선분이 문제인가"를
동시에 얻는다.

## 선택의 트레이드오프

| 방식 | 기준 | 장점 | 단점 / 언제 쓰면 안 되는가 |
|---|---|---|---|
| `ST_ClusterDBSCAN` | 거리(반경) 기반 | 끝점이 정확히 안 맞아도 근접하면 묶음 | "연결"이 아니라 "근접"만 보므로 실제 단절을 놓칠 수 있다 |
| `ST_ClusterIntersecting` | 교차/접촉 여부 | 설정값 없이 바로 그룹화 | 그룹 개수만 알고, 트리 구조·제외 엣지는 알 수 없다 |
| `pgRouting` 그래프 분석 | 완전한 그래프 알고리즘 | 최단경로 등 확장 분석까지 가능 | 별도 확장 설치·그래프 토폴로지 사전 구축 필요, 오버헤드 큼 |
| `ST_MinimumSpanningTree` | 그래프 기반 + 트리 ID 부여 | 설치 추가 없이 PostGIS 코어만으로, 제외 엣지까지 특정 | GEOS 3.15 이상 필수, 대규모(수백만 엣지) 시 메모리 사용량 검증 필요 |

단순히 "몇 덩어리로 나뉘어 있나"만 알면 되는 빠른 QA라면 `ST_ClusterIntersecting`으로도
충분하다. 하지만 "어느 선분이 끊겨 있는지"까지 좌표로 뽑아 수정 작업으로 연결해야 한다면
`ST_MinimumSpanningTree`가 유일하게 그 정보를 한 쿼리로 준다. 이미 `pgRouting`으로
라우팅 서비스를 돌리고 있는 프로젝트라면 해당 그래프 테이블을 그대로 재사용하는 편이
낫고, 신규로 검증 기능만 필요하다면 추가 확장 설치 없이 `ST_MinimumSpanningTree`로
시작하는 쪽이 운영 부담이 적다.

## 실제 프로젝트 진행 순서

1. **PostGIS·GEOS 버전부터 확인한다.** `SELECT postgis_geos_version();`으로 GEOS
   3.15.0 이상인지 먼저 확인한다. 낮으면 함수 호출 자체가 에러로 끝난다.
2. **작은 샘플로 먼저 돌려 본다.** 이미 연결이 보장된 것으로 알려진 작은 네트워크
   조각에 먼저 적용해 `tree_id = 0`이 실제로 안 나오는지 확인하고, 일부러 선분 하나를
   떼어낸 테스트 케이스로 검출이 되는지 검증한다.
3. **전체 네트워크에 배치로 돌려 제외 엣지 목록을 뽑는다.** 결과를 별도 QA 테이블에
   저장해 두면, 이후 같은 쿼리를 반복 실행해 수정 진행 상황을 추적할 수 있다.
4. **이 검증을 수입 파이프라인의 정식 게이트로 넣을지 결정한다.** 제외 엣지 수가
   기준치를 넘으면 자동으로 서비스 반영을 막는 식으로, 사람이 매번 수동 확인하지 않아도
   되게 만드는 것이 이 단계의 목표다.
5. **대규모 데이터에서는 실행 계획과 메모리 사용량을 먼저 측정한다.** 수백만 엣지
   규모라면 지역 단위로 나눠 배치 처리하는 것이 안전하다.

## 마무리 요약

- `ST_MinimumSpanningTree`는 "근접하면 같은 그룹"이 아니라 "실제로 연결됐는가"를 묻는
  그래프 기반 검증이며, 제외된 엣지까지 좌표로 특정해 준다.
- 거리 기반 클러스터링(DBSCAN)과 혼동하지 않아야 한다 — 둘은 답하는 질문 자체가 다르다.
- 이 검증은 데이터 수입과 서비스 사이의 게이트로 파이프라인에 편입해야 의미가 있으며,
  사람이 QGIS로 눈으로 찾는 작업을 대체하는 것이 실질적인 효과다.

## 참고 자료

- [PostGIS 3.7.0 Release Notes](https://postgis.net/2026/10/PostGIS-3.7.0/)
- [PostGIS Manual — ST_MinimumSpanningTree](https://postgis.net/docs/manual-3.7/ST_MinimumSpanningTree.html)
- [GEOS 3.15.0 Change Log](https://github.com/libgeos/geos/blob/3.15.0/NEWS.md)
- [PostGIS Manual — ST_ClusterDBSCAN](https://postgis.net/docs/manual-3.7/ST_ClusterDBSCAN.html)
