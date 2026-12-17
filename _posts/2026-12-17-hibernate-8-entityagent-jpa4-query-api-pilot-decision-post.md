---
layout: single
title: "\"Hibernate 8은 아직 베타니까 안 봐도 되죠?\" — EntityAgent와 JPA 4.0 쿼리 API 개편이 Hibernate 7 패턴을 또 깨뜨리는 지점"
date: 2026-12-17 12:40:00 +0530
categories: stack
tags: ["hibernate", "jpa", "jakarta-persistence", "orm", "spring-boot"]
toc: true
toc_sticky: true
excerpt: "Hibernate 8.0은 아직 베타지만, StatelessSession을 표준화하는 EntityAgent와 쿼리를 Selection/Statement로 쪼개는 Jakarta Persistence 4.0 API 개편을 이미 담고 있다. Hibernate 7로 올라가며 겪은 detached 엔티티·배치 패턴 재설계가, 8에서 또 한 번 반복될 지점을 미리 짚었다."
---

## 왜 지금 이 판단이 필요한가

"Hibernate 8은 아직 베타니까 지금은 안 봐도 되는 거 아니에요?" 맞는 말이면서 동시에 위험한 말이다. Hibernate 7로 올라가면서 detached 엔티티 재연결 방식이 조용히 바뀌고, StatelessSession에 명시적 배치 API가 새로 생기는 변화를 겪은 팀이라면 기억할 것이다 — 메이저 버전의 핵심 변경은 GA 노트가 아니라 베타·마일스톤 단계에서 이미 방향이 정해진다. Hibernate 8.0은 Jakarta Persistence 4.0을 구현하는 버전으로, 지금 베타4까지 나온 상태에서 이미 두 가지 굵직한 변화를 확정해 뒀다. 하나는 StatelessSession을 표준 인터페이스 `EntityAgent`로 승격시키는 것이고, 다른 하나는 쿼리 API를 조회(Selection)와 변경(Statement)으로 명확히 쪼개는 것이다.

이게 왜 "베타니까 나중에 봐도 된다"가 아닌가 하면, Hibernate 7 전환에서 StatelessSession의 `insertMultiple`·`updateMultiple`을 대량 적재 설계에 이미 들여온 팀이라면 이번에는 그 인터페이스 자체가 표준 스펙으로 바뀌는 영향을 받기 때문이다. 벤더 종속 API 위에 지었던 코드가, 이번에는 표준 스펙 위로 옮겨가며 시그니처가 또 한 번 달라진다. 지금 베타 단계에서 변경 방향만 파악해 둬도, GA 이후 실제 전환 작업량을 미리 가늠할 수 있다.

## Hibernate가 전체 영속성 계층에서 서 있는 자리

<img src="/assets/images/posts/2026-12-17-hibernate-8-entityagent-jpa4-query-api-pilot-decision-1.svg" alt="애플리케이션 서비스 코드에서 JPA 표준 API, Hibernate 구현체, JDBC·DB까지의 구조와 8.0이 바꾸는 지점" style="width:100%;">

애플리케이션 서비스 코드는 보통 Jakarta Persistence 표준 API(EntityManager, TypedQuery)를 통해 영속성 계층에 접근하고, 그 아래에서 Hibernate가 실제 구현체로 동작하며, 다시 그 아래에 JDBC 드라이버와 데이터베이스가 있다. 이번 개편은 이 표준 API 레이어 자체를 건드린다 — 지금까지 `Query` 하나로 조회든 수정이든 뭉뚱그려 쓰던 것을, 조회 전용 `TypedQuery`(Selection)와 변경 전용 `Statement` 계약으로 분리한다. Hibernate가 이미 내부적으로 써 오던 `SelectionQuery`·`MutationQuery` 구분을 표준 스펙 레벨로 끌어올리는 셈이라, Hibernate 입장에서는 자연스러운 정리지만 순수 JPA 표준 API만 써 온 코드에는 쿼리 실행 방식을 둘로 나눠야 하는 변화다.

## 선택지와 트레이드오프

| 선택지 | 강점 | 약점 | 적합한 경우 |
|---|---|---|---|
| 지금 베타를 사이드 프로젝트에 파일럿 | GA 전에 변경 방향·마이그레이션 범위 파악 | 베타 API는 GA 전까지 깨질 수 있음, 운영 투입 불가 | 다음 분기 내 Hibernate 8 전환을 계획 중일 때 |
| GA까지 대기, Hibernate 7 유지 | 안정성 확보, 불필요한 재작업 없음 | GA 시점에 변경 폭을 한 번에 흡수해야 함 | 당장 전환 계획이 없고 7로 충분할 때 |
| StatelessSession 사용 지점부터 선제 정리 | EntityAgent 전환 시 영향 범위 최소화 | 지금 당장은 투자 대비 효과가 안 보일 수 있음 | 이미 StatelessSession 기반 대량 적재를 운영 중일 때 |

판단 기준은 "지금 StatelessSession이나 뭉뚱그린 Query API에 얼마나 의존하고 있는가"다. Hibernate 7에서 StatelessSession 배치 적재를 이미 들여온 조직이라면, 베타 단계에서 EntityAgent 시그니처 변화를 미리 읽어 두는 것이 GA 이후 급하게 몰아서 대응하는 것보다 훨씬 싸게 먹힌다. 반대로 StatelessSession을 아직 안 쓰고 있다면 GA까지 기다려도 손해가 크지 않다.

## 적용 예시

```java
// Hibernate 7, StatelessSession 벤더 API 직접 사용
try (StatelessSession session = sessionFactory.openStatelessSession()) {
    session.insertMultiple(entities);   // Hibernate 고유 메서드
    session.updateMultiple(changed);
}

// Hibernate 8 베타, EntityAgent(JPA 4.0 표준) 경유 — 메서드명이 스펙에 맞춰 조정
try (StatelessSession session = sessionFactory.openStatelessSession()) {
    session.insert(entities);  // EntityAgent 표준 시그니처로 정리
    session.fetch(ids);        // update 쪽도 표준 동사 체계로 이동
}
```

```text
# 베타 파일럿 체크리스트
1. 현재 StatelessSession 사용 지점을 코드 전수 검색으로 찾는다
2. 순수 JPA Query API로 조회+변경을 섞어 쓰는 메서드가 있는지 확인한다
3. 사이드 프로젝트 모듈에 8.0 베타를 올려 컴파일 에러부터 수집한다
4. Jakarta Persistence 4.0 마일스톤 문서의 변경 로그를 베타 릴리스마다 추적한다
```

## 실무 포인트

흔한 실수는 "베타는 테스트 환경에서도 건드리지 않는다"는 과잉 보수다. 운영에 올리라는 게 아니라, 변경 폭을 가늠하기 위한 정찰이 목적이다. 특히 Query API가 Selection/Statement로 갈라지면, 지금 한 메서드 안에서 조회와 벌크 업데이트를 섞어 쓰는 코드가 있는지부터 찾아 둬야 한다. 이런 패턴은 코드 검색으로 금방 드러나지만, GA 당일에야 찾기 시작하면 릴리스 일정에 쫓기게 된다. 또한 Hibernate 8의 호환 매트릭스가 Java 17·21·25·27을 명시하고 있으므로, JDK 업그레이드 계획과 Hibernate 전환 계획을 따로 세우지 말고 같은 타임라인에 묶어 검토하는 편이 낫다.

## 실제 프로젝트 진행 순서

1. StatelessSession, 뭉뚱그린 Query 사용 지점을 코드베이스 전수 검색으로 목록화한다.
2. 사이드 프로젝트나 샌드박스 모듈에 최신 베타를 올려 컴파일·런타임 에러를 수집한다.
3. Jakarta Persistence 4.0 마이그레이션 가이드와 베타 릴리스 노트를 교차 확인해 변경 범위를 문서화한다.
4. JDK 업그레이드 일정과 Hibernate 8 GA 전환 일정을 같은 로드맵에 배치한다.
5. GA 공지가 나오면 이미 정리해 둔 목록을 기준으로 전환 PR을 단계적으로 쪼개 올린다.

## 마무리 요약

- Hibernate 8의 핵심 변경(EntityAgent, Selection/Statement 분리)은 베타 단계에서 이미 방향이 확정돼 있다.
- StatelessSession 기반 대량 적재를 이미 운영 중이라면 지금 베타를 정찰해 두는 쪽이 GA 이후보다 싸다.
- Query API 분리에 대비해 조회·변경을 한 메서드에 섞은 코드부터 지금 찾아 두는 게 실질적인 선행 작업이다.

## 참고 자료

- [Hibernate ORM 8.0 What's New](https://docs.hibernate.org/orm/8.0/whats-new/)
- [Hibernate ORM 8.0 Migration Guide](https://docs.hibernate.org/orm/8.0/migration-guide/)
- [Jakarta Persistence 4.0 Specification](https://jakarta.ee/specifications/persistence/4.0/)
