---
layout: single
title: "\"베이스 이미지 JDK 버전만 올리면 되는 거 아니었어요?\" — Java 27의 G1 전역 기본화가 Spring Boot 컨테이너를 흔드는 이유"
date: 2026-12-05 12:40:00 +0530
categories: stack
tags: ["java27", "g1gc", "compactobjectheaders", "springboot", "jvm튜닝"]
toc: true
toc_sticky: true
excerpt: "Java 27은 G1을 모든 환경의 기본 GC로 삼고 Compact Object Headers도 기본값으로 켰다. Spring Boot 버전은 그대로 두고 베이스 이미지의 JDK만 27로 올렸다가, 메모리 한도가 빠듯한 컨테이너에서 OOMKilled가 늘어나는 사고로 이어질 수 있다. 두 기본값 변경이 실제로 무엇을 바꾸는지, 업그레이드를 어떤 순서로 검증해야 하는지 정리했다."
---

## 왜 지금 이 판단이 필요한가

"Spring Boot는 그대로 두고 베이스 이미지 JDK 버전만 최신으로 올려주세요." 보안 패치 사이클을 맞추려는 팀이라면 자주 받는 요청이다. 프레임워크 버전을 안 건드리니 리스크가 작다고 생각하기 쉽지만, 2026년 9월 15일 나온 Java 27은 이 가정을 깨는 두 가지 기본값 변경을 담고 있다 — JEP 523(모든 환경에서 G1을 기본 GC로)과 JEP 534(Compact Object Headers 기본 활성화)다.

지금까지 HotSpot은 서버급 머신에서만 G1을 고르고, 메모리가 적거나 CPU 코어가 하나뿐인 환경에서는 Serial GC로 떨어졌다. 작은 쿠버네티스 파드에서 돌아가는 Spring Boot 마이크로서비스 상당수가 바로 이 "Serial로 떨어지는" 조건에 해당한다. Java 27부터는 이 분기가 사라지고 커맨드라인에 GC를 명시하지 않는 한 무조건 G1이 선택된다. 여기에 Compact Object Headers까지 기본으로 켜지면서 객체 헤더가 96비트에서 64비트로 줄어든다 — 힙 사용량은 줄어드는 방향이지만, 기존 레이아웃에 의존하던 네이티브 코드나 프로파일링 도구와는 마찰이 생길 수 있다. "프레임워크는 안 건드렸으니 안전하다"는 전제가 JVM 레이어에서 조용히 무너지는 지점이다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2026-12-05-java-27-g1-compact-headers-spring-boot-upgrade-decision-1.svg" alt="컨테이너 메모리 한도 안에서 Spring Boot 애플리케이션 힙 아래에 JVM 네이티브 오버헤드가 자리하고, Java 27의 G1 전역 기본화로 그 네이티브 오버헤드가 커지며 메모리 한도에 더 가까워지는 구조도" style="width:100%;">

Spring Boot 애플리케이션 코드와 컨테이너 메모리 한도(cgroup limit) 사이에는 늘 JVM 런타임 오버헤드가 끼어 있다. 이 오버헤드는 힙(-Xmx로 상한을 잡는 영역)과 별개로, GC가 쓰는 네이티브 메모리(카드 테이블, 리전 메타데이터 등)로 구성된다. Serial GC는 이 네이티브 구조가 단순해서 오버헤드가 작고, G1은 리전 기반 구조와 병행 처리를 위한 메타데이터 때문에 오버헤드가 더 크다 — 공개된 측정 사례로는 Serial 약 1.7MB 대 G1 약 43MB 수준의 차이가 보고된 바 있다(2차 출처라 수치 자체는 자사 워크로드로 직접 검증이 필요하다).

컨테이너 메모리 한도가 256~512Mi처럼 타이트하게 잡혀 있던 서비스라면, 이 차이가 "여유 공간"을 그대로 깎아 먹는다. 힙 크기는 그대로인데 네이티브 오버헤드만 늘어나면, 평소엔 안 터지던 메모리 한도 근처에서 OOMKilled가 발생하기 시작한다. 즉 이 변화는 애플리케이션 레이어 위에서는 전혀 보이지 않고, JVM과 컨테이너 런타임 사이의 경계에서만 드러난다 — 그래서 Spring Boot 버전 업그레이드 체크리스트만 봐서는 이 리스크를 못 잡는다.

## 선택의 트레이드오프

| 선택지 | 네이티브 메모리 오버헤드 | 전환 리스크 | 장기 유지보수 |
|---|---|---|---|
| Java 27 업그레이드 + 기본값 그대로 수용 | G1 기준으로 증가 | 메모리 타이트한 컨테이너에서 OOMKilled 가능성 | 가장 단순, 미래 JDK와 정합성 좋음 |
| Java 27 업그레이드 + `-XX:+UseSerialGC` 명시 | 기존 수준 유지 | 전환 리스크 거의 없음 | Serial GC는 계속 지원되므로 당장은 안전 |
| Java 25/26에 당분간 머무름 | 변화 없음 | 없음(단, 최신 패치 지연) | 보안 패치 사이클과 별개로 버전 고립 리스크 누적 |
| Compact Object Headers 비활성화(`-XX:-UseCompactObjectHeaders`) | 기존 12바이트 헤더 유지 | 네이티브 코드·프로파일러 호환성 리스크 회피 | **한시적** — 이 플래그는 향후 버전에서 제거 예정 |

가장 눈여겨봐야 할 줄은 마지막 옵션이다. Compact Object Headers의 opt-out 플래그는 "당장 쓸 수 있는 도피처"이지 "영구 선택지"가 아니다. JEP 초안 자체가 구 레이아웃을 deprecated로 명시하고 있으므로, 지금 비활성화로 버티는 팀도 결국 몇 버전 안에 네이티브 코드·프로파일링 도구 쪽 호환성 문제를 정면으로 풀어야 한다. 반대로 GC 선택은 `-XX:+UseSerialGC`로 명시하는 한 당분간 안정적인 회피책이 된다 — Serial GC 자체가 제거되는 건 아니기 때문이다.

## 실제 프로젝트 진행 순서

1. **메모리 한도가 타이트한 서비스부터 목록화한다.** 컨테이너 메모리 limit과 현재 `-Xmx` 설정의 여유 공간이 100MB 미만인 서비스를 우선순위 맨 위에 둔다. 이런 서비스가 G1 기본화의 첫 피해자가 될 가능성이 가장 크다.
2. **스테이징에서 Java 27 기본값 그대로 올려 네이티브 메모리를 실측한다.** `-XX:NativeMemoryTracking=summary`로 Serial 대비 G1의 실제 오버헤드 차이를 자사 워크로드 기준으로 측정한다. 공개된 벤치마크 수치를 그대로 믿지 않는다.
3. **네이티브 코드·프로파일러 의존성을 먼저 점검한다.** JNI를 호출하거나 객체 헤더 레이아웃을 가정하는 APM 에이전트·프로파일러를 쓰고 있다면, Compact Object Headers와의 호환성을 별도로 검증한다.
4. **메모리 여유가 없는 서비스는 GC를 명시적으로 고정한 채 먼저 올린다.** `-XX:+UseSerialGC`를 Dockerfile에 박아 두고 JDK 버전만 27로 올리는 "부분 업그레이드"로 리스크를 분리한 뒤, 메모리 한도 조정이나 비용 검토를 거쳐 나중에 G1 기본값으로 전환한다.
5. **여유가 있는 서비스부터 기본값 수용 롤아웃을 시작한다.** 카나리 비율을 낮게 잡고 OOMKilled·GC 로그를 모니터링하며 점진적으로 확대한다.

## 전환기 Dockerfile 예시

```dockerfile
# 1단계: JDK만 27로 올리되 GC는 기존 동작으로 고정해 리스크 분리
FROM eclipse-temurin:27-jre
ENV JAVA_TOOL_OPTIONS="-XX:+UseSerialGC -Xlog:gc:stdout:time,level,tags"
COPY target/app.jar /app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

이 설정은 영구적인 답이 아니라 "JDK 버전업과 GC 기본값 변경을 같은 배포에 묶지 않기 위한" 중간 단계다. 네이티브 메모리 실측과 호환성 점검이 끝난 뒤에는 `-XX:+UseSerialGC` 줄을 지우고, 그때부터 G1 기본값을 받아들이는 쪽으로 넘어가는 게 안전하다.

## 실무 포인트 / 주의사항

- **"프레임워크는 안 바꿨다"는 변경 영향 평가에서 JVM 기본값 변경을 빠뜨리기 쉽다.** 베이스 이미지 버전업도 릴리스 노트 검토 대상에 반드시 포함시킨다.
- **G1 네이티브 오버헤드 수치는 출처마다 다르게 보고된다.** 블로그·벤치마크 글에 나온 숫자를 그대로 용량 계획에 반영하지 말고, 반드시 자사 워크로드로 재측정한다.
- **opt-out 플래그에 기댄 임시방편은 만료일이 있다고 가정하고 로드맵에 올려 둔다.** "지금 당장 안 깨지니 괜찮다"가 아니라 "언제까지 이 플래그 없이 전환할지"를 팀 캘린더에 박아 둬야 한다.

## 마무리 요약

- Java 27은 G1을 모든 환경의 기본 GC로 삼고 Compact Object Headers도 기본으로 켜면서, Spring Boot 버전을 그대로 둔 "JDK만 올리는" 업그레이드도 더 이상 무위험이 아니게 됐다.
- 메모리 한도가 타이트한 컨테이너일수록 G1의 더 큰 네이티브 오버헤드가 OOMKilled로 직결될 수 있으므로, 실측 없이 공개 벤치마크 수치만 믿고 용량 계획을 세우면 안 된다.
- GC 기본값 변경은 `-XX:+UseSerialGC`로 당분간 회피 가능하지만, Compact Object Headers의 opt-out은 한시적이므로 두 변경을 같은 일정으로 다루면 안 된다.

## 참고 자료

- [JEP 523: Make G1 the Default Garbage Collector in All Environments](https://openjdk.org/jeps/523)
- [JEP draft: Compact Object Headers by Default (JDK-8361187)](https://openjdk.org/jeps/8361187)
- [Oracle: The Arrival of Java 27](https://blogs.oracle.com/java/post/the-arrival-of-java-27)
