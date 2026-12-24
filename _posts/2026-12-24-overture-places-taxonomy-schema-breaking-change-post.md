---
layout: single
title: "\"잘 쓰던 categories 필드가 통째로 사라졌다\" — Overture Maps 스키마 2.0이 보여주는 외부 데이터셋 의존 설계"
date: 2026-12-24 12:45:00 +0530
categories: gis
tags: ["overture", "스키마", "taxonomy", "데이터파이프라인", "anti-corruption-layer"]
toc: true
toc_sticky: true
excerpt: "'매장 데이터는 Overture Places 갖다 쓰고 카테고리로 필터링해주세요'라는 평범한 요구가, 2026년 하반기 Overture 스키마 2.0이 categories 필드를 완전히 제거하고 taxonomy로 바꾸면서 조용히 깨진다. 내가 운영하지 않는 오픈 데이터셋의 브레이킹 체인지를 흡수하는 설계를 정리했다."
---

## 왜 지금 이 이야기인가

"매장 데이터는 Overture Places 갖다 쓰고, 카테고리로 필터링해서 보여주세요." 자체 POI를
수집할 여력이 없는 팀이라면 Overture Maps의 Places 테마를 그대로 쓰는 경우가 흔하다. 데이터가
공짜로, 꾸준히 갱신되니 당연한 선택이다. 그런데 2026년 9월 릴리스부터 11월 릴리스까지 이어진
Overture 스키마 2.0 전환 과정에서, 지금까지 `categories.primary`·`categories.alternate`로
필터링하던 코드가 조용히 깨지는 사고가 늘고 있다.

Overture는 이 필드를 완전히 제거하고 `taxonomy.primary`·`taxonomy.hierarchy`·
`taxonomy.alternates`로 바꿨다. 동시에 스키마 자체를 Pydantic 기반 Python 패키지
(`overture-schema`)로 재발행하면서, 더 이상 단순한 평면 문자열이 아니라 구조화된 객체로
카테고리를 표현하게 됐다. 이 글은 "Overture가 뭔가요"가 아니라, **내가 통제하지 않는 외부
오픈 데이터셋이 스키마를 바꿀 때, 그 변화가 내 서비스까지 전파되지 않게 어떻게 설계하는가**를
다룬다.

## 요구사항이 번역되는 지점

"카테고리로 필터링해주세요"라는 말은 기존에는 단순했다. `WHERE categories.primary =
'italian_restaurant'` 같은 평면적 동등 비교 한 줄이면 끝났다. taxonomy 체계에서는 이 질문이
더 이상 평면 비교가 아니다. `taxonomy.hierarchy`는 `["food_and_beverage", "restaurant",
"italian_restaurant"]`처럼 계층 경로를 배열로 담고 있어서, "이탈리안 레스토랑만"이 아니라
"음식점 전체"를 묻는 질의는 배열 포함 관계를 따져야 한다.

레거시 호환을 위해 `basic_category`라는 요약 필드가 남아 있긴 하지만, 이건 taxonomy를
단순화한 파생값일 뿐 기존 categories 필드와 1:1로 매핑된다는 보장이 없다. "필드 이름만
바뀐 것"으로 보고 문자열만 치환하면, 계층 구조를 요구하는 질의에서 결과가 조용히 줄어드는
사고로 이어진다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2026-12-24-overture-places-taxonomy-schema-breaking-change-1.svg" alt="Overture 스키마 브레이킹 체인지를 흡수하는 계층 구조도" style="width:100%;">

Overture 릴리스는 내가 통제할 수 없는 외부 입력이다. 이걸 그대로 서비스 API까지 끌고 가면,
Overture가 스키마를 바꿀 때마다 검색·필터·지도 렌더링 코드를 동시에 고쳐야 한다. 그래서
ETL 단계와 서비스 단계 사이에 **내가 소유하는 내부 정규화 카테고리 테이블**을 두고, 이
경계를 anti-corruption layer로 삼는 게 핵심이다. Overture 원본 필드가 바뀌어도 ETL 쪽만
다시 매핑하면 되고, 검색 API·지도 레이어는 내부 계약이 그대로이므로 영향을 받지 않는다.

이 경계가 없으면 "스키마 버전"이라는 외부 변수가 내 서비스 계약의 일부가 돼 버린다. 즉
Overture의 릴리스 주기가 내 배포 주기를 강제하는 구조가 생긴다.

## 선택의 트레이드오프

| 방식 | 설명 | 장점 | 단점 |
|---|---|---|---|
| 원본 필드 직접 노출 | ETL 없이 Overture 필드명을 그대로 서비스 API까지 전달 | 초기 구현 빠름 | 업스트림 변경 시 서비스까지 즉시 깨짐 |
| 내부 정규화 계층(anti-corruption layer) | ETL에서 Overture 필드를 내부 카테고리 체계로 매핑 후 노출 | 업스트림 변경이 ETL 안에서 흡수됨 | 초기 매핑 비용 + 지속적 유지보수 필요 |
| 버전 핀 고정 | 특정 Overture 릴리스에 맞춰 두고 수동 주기로만 업그레이드 | 변경 타이밍을 직접 통제 | 신규 피처·데이터 최신성 지연 |

소비자가 내부 서비스 한둘뿐이고 변경 빈도가 낮다면 원본 직접 노출도 단기적으로는 버틸 만하다.
하지만 검색·필터처럼 카테고리 의미에 직접 의존하는 기능이 여러 곳에 퍼져 있다면, 매핑 비용을
감수하더라도 내부 정규화 계층을 두는 쪽이 장기적으로 싸다. 버전 핀 고정은 두 방식과 병행
가능한 보완책이지, 단독 해법은 아니다 — 언젠가는 핀을 올려야 하고, 그때 다시 같은 문제를
만난다.

## 실제 프로젝트 진행 순서

1. **현재 파이프라인이 Overture의 어떤 원본 필드에 의존하는지 전수 조사한다.** `categories`,
   `basic_category` 등 코드 전체에서 참조하는 지점을 grep으로 찾아 목록화한다.
2. **taxonomy.hierarchy 구조를 작은 샘플로 먼저 파싱해본다.** 기존 categories 매핑 테이블과
   1:1 대조해, 어떤 카테고리가 계층 포함 관계로 바뀌는지 확인한다.
3. **내부 정규화 테이블/API 계약을 Overture 원본과 분리해서 설계한다.** 서비스 코드는 이
   내부 계약만 바라보게 하고, Overture 필드명을 직접 참조하는 코드를 걷어낸다.
4. **릴리스 노트 변경을 자동으로 감지하는 체크를 CI에 추가한다.** 스키마 버전 bump를 사람이
   수동으로 추적하지 않아도 되게 만든다.
5. **스테이징에서 신규 스키마로 먼저 ETL을 돌려 레코드 수·카테고리 분포 diff를 확인한 뒤
   전환한다.** 계층 구조 매핑 실수는 레코드 수가 조용히 줄어드는 형태로 나타나는 경우가 많다.

## 마무리 요약

- Overture Places의 categories 필드가 taxonomy로 완전히 교체되면서, 평면 문자열 비교가
  계층 포함 관계 질의로 바뀌었다 — 필드명만 바꾼다고 끝나지 않는다.
- 내가 통제하지 않는 오픈 데이터셋을 쓸 때는, ETL과 서비스 사이에 내부 정규화 계층을 두어
  업스트림 스키마 변경이 서비스 계약까지 전파되지 않게 설계해야 한다.
- 변경 자동 감지(CI 체크)와 스테이징 diff 검증을 먼저 세팅해두면, 다음 브레이킹 체인지는
  사고가 아니라 예정된 작업이 된다.

## 참고 자료

- [Overture Maps — Release Notes](https://docs.overturemaps.org/release-notes/)
- [Overture Maps — Schema Documentation](https://docs.overturemaps.org/schema/)
- [Overture Maps Foundation — 2026-11-18.0 Release](https://docs.overturemaps.org/blog)
