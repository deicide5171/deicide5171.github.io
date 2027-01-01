---
layout: single
title: "탈취된 토큰으로도 API를 못 쓰게 해주세요 — Spring Security DPoP가 Bearer 토큰 재전송을 막는 자리"
date: 2027-01-01 12:40:00 +0530
categories: stack
tags: ["spring security", "dpop", "oauth2", "토큰탈취방지", "리소스서버"]
toc: true
toc_sticky: true
excerpt: "'로그에 토큰이 찍혀도, XSS로 탈취돼도 다른 곳에서는 못 쓰게 해주세요'는 Bearer 토큰 모델 자체로는 풀리지 않는 요구다. Spring Security의 OAuth2 리소스 서버 DPoP 지원이 어떻게 토큰을 발급받은 클라이언트 키에 묶어, 탈취만으로는 재사용을 막는지 정리했다."
---

## 왜 지금 이 이야기인가

이 블로그는 토큰 설계를 여러 번 다뤘다. MCP 서버가 여러 개로 늘어날 때의 리소스
인디케이터 바인딩, 에이전트 열 개가 API 키 하나를 공유할 때의 Workload Authorization
Grant. 이번 주제는 그 연장선이지만 질문이 하나 다르다 — **토큰이 유출됐다는 전제 위에서,
그 토큰이 다른 곳에서 재사용되는 것 자체를 막을 수 있는가.**

일반적인 Bearer 토큰은 "이 토큰을 가진 사람이 곧 정당한 호출자다"라는 가정으로
동작한다. 로그에 토큰 값이 실수로 찍히거나, 프런트엔드 XSS로 로컬스토리지의 토큰이
빠져나가거나, 프록시 로그가 평문으로 남는 사고가 일어나면, 토큰을 손에 넣은 누구든
만료 전까지 그 토큰으로 API를 그대로 호출할 수 있다. 토큰 수명을 짧게 줄이는 것도,
mTLS로 클라이언트 인증서를 강제하는 것도 각자 해법이지만 운영 복잡도가 크다. Spring
Security의 OAuth2 리소스 서버가 지원하는 **DPoP(Demonstrating Proof-of-Possession)**는
제3의 선택지다 — 토큰 자체에 "이 키를 가진 클라이언트만 이 토큰을 쓸 수 있다"는 증명을
매 요청마다 덧붙이게 강제한다. Spring Security 레퍼런스 문서의 `dpop-tokens` 페이지가
정식으로 이 흐름을 다루고 있고, 7.x 라인의 DSL에서 `oauth2ResourceServer` 설정에
`dPoP(Customizer.withDefaults())` 한 줄을 추가하는 수준까지 통합이 진행됐다.

## 요구사항이 번역되는 지점

"토큰이 새어 나가도 남이 못 쓰게 해주세요"는 실제로 세 가지 설계 결정으로 쪼개진다.

1. **클라이언트가 키 쌍을 만들고 관리할 수 있는 환경인가** — DPoP는 클라이언트가 매
   요청마다 자신의 개인키로 서명한 증명(proof JWT)을 만들어야 한다. 브라우저 SPA,
   모바일 앱, 서버 간 호출(M2M)마다 키 저장·서명 환경이 다르므로 전면 도입 여부를
   클라이언트 유형별로 따로 판단해야 한다.
2. **기존 Bearer 검증 로직과 어떻게 공존시킬 것인가** — 전체 클라이언트를 한 번에
   DPoP로 강제 전환하면 레거시 클라이언트가 즉시 깨진다. 리소스 서버가 DPoP와 일반
   Bearer를 같이 받아들이다가 점진적으로 좁히는 전환 경로가 필요하다.
3. **증명 위조·재전송을 막는 보조 장치(jti 캐시, 시계 오차 허용 범위)를 어디에 둘 것인가**
   — DPoP 자체가 완벽한 방패가 아니라, 짧은 유효기간의 proof를 재사용하지 못하게 막는
   운영 계층이 같이 있어야 완성된다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2027-01-01-spring-security-dpop-token-theft-mitigation-post-1.svg" alt="DPoP 토큰 검증 흐름 구조도" style="width:100%;">

일반 OAuth2 흐름에서는 인가 서버가 액세스 토큰을 발급하고, 리소스 서버는 그 토큰의
서명과 만료만 확인하면 끝이었다. DPoP가 끼어드는 지점은 두 군데다. 첫째, 토큰 발급
시점에 클라이언트가 자신의 공개키 지문(`jkt`)을 같이 제시해 토큰의 `cnf` 클레임에
박아 넣는다. 둘째, 실제 API 호출 시점에 클라이언트는 `Authorization: DPoP <token>`
헤더와 별도로 `DPoP: <proof>` 헤더를 추가로 보낸다. 리소스 서버는 이 proof의 서명이
토큰에 박힌 공개키와 일치하는지, proof 안의 `htm`(HTTP 메서드)·`htu`(요청 URI)가
지금 요청과 같은지, `ath`(액세스 토큰 해시)가 실제 보낸 토큰과 일치하는지를 모두
검증한 뒤에야 요청을 통과시킨다.

```java
@Bean
SecurityFilterChain resourceServer(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
        .oauth2ResourceServer(oauth2 -> oauth2
            .jwt(Customizer.withDefaults())
            .dPoP(Customizer.withDefaults())   // DPoP 증명 검증을 리소스 서버에 추가
        );
    return http.build();
}
```

이 구조에서 중요한 건 공격자가 토큰 값만 탈취해서는 아무것도 할 수 없다는 점이다.
proof는 클라이언트의 개인키로만 만들 수 있고, 개인키는 탈취 경로(로그, 프록시, XSS)에
노출되지 않는 별도 저장소(브라우저라면 WebCrypto의 non-extractable 키, 서버라면
KMS·HSM)에 둘 수 있기 때문이다. 토큰이 새어 나가도 그 토큰에 대응하는 개인키가 없으면
유효한 proof를 만들 수 없다.

## 선택의 트레이드오프

| 방식 | 막는 것 | 구현 부담 | 언제 적합한가 |
|---|---|---|---|
| 일반 Bearer 토큰 | 없음(토큰=자격) | 없음 | 짧은 토큰 수명·낮은 위협 모델이면 충분 |
| mTLS 클라이언트 인증서 바인딩 | 토큰 재전송 | 인증서 발급·회전 인프라 전체 구축 | 이미 mTLS 인프라가 있는 내부 서비스 간 통신 |
| 짧은 수명 + Refresh 회전 탐지 | 탈취 토큰의 악용 창(window) 축소 | 중간 — 재사용 탐지 로직 필요 | 토큰 수명을 줄여도 되는 저빈도 호출 환경 |
| DPoP 키 바인딩 | 토큰 재전송(키 없이는 무용) | 클라이언트 키 관리·proof 생성 로직 추가 | 브라우저·모바일처럼 토큰 유출 경로가 다양한 환경 |

mTLS는 이미 서비스 메시나 사이드카로 상호 인증서 체계를 갖춘 조직이라면 자연스러운
선택이지만, 처음부터 인증서 인프라를 새로 짓는 건 배보다 배꼽이 크다. DPoP는 별도
PKI 없이 클라이언트가 임시 키 쌍만 생성하면 되므로, SPA나 모바일 앱처럼 인증서
배포가 어려운 클라이언트에 더 현실적이다. 단, 서버 간 M2M 호출이 대부분이고 이미
네트워크 경계 자체가 신뢰 구간이라면 DPoP 도입의 실익은 크지 않다.

## 실제 프로젝트 진행 순서

1. **위협 모델부터 좁힌다.** 모든 클라이언트에 한 번에 적용하지 말고, 토큰 유출
   경로가 가장 넓은 클라이언트(공개 웹 SPA)부터 우선순위를 매긴다.
2. **리소스 서버에 DPoP와 Bearer 동시 수용 모드를 먼저 켠다.** `dPoP(Customizer
   .withDefaults())`를 추가해도 기존 Bearer 전용 클라이언트는 그대로 동작하는지
   먼저 검증한다.
3. **인가 서버 쪽에서 DPoP 지원 클라이언트에 한해 `cnf.jkt` 바인딩을 내려주도록
   설정한다.** 이 단계부터 실제로 토큰이 키에 묶이기 시작한다.
4. **proof의 `jti` 재사용을 짧은 TTL 캐시(Redis 등)로 막는 운영 계층을 추가한다.**
   DPoP 표준 자체는 재전송 탐지를 리소스 서버 구현에 맡기므로, 이 계층을 빠뜨리면
   유효기간 안에서 같은 proof를 재전송하는 공격이 남는다.
5. **우선순위가 높은 클라이언트부터 단계적으로 전환하고, Bearer 전용 호출은 로그로
   추적해 전환 완료 시점을 판단한다.**

## 마무리 요약

- DPoP는 토큰 유출 자체를 막는 기술이 아니라, **유출된 토큰만으로는 재사용할 수 없게**
  만드는 키 바인딩 기술이다.
- Spring Security는 `oauth2ResourceServer`에 `dPoP(Customizer.withDefaults())`를
  얹는 선에서 리소스 서버 쪽 검증을 표준 DSL로 흡수했다.
- proof 재전송 방지(`jti` 캐시)는 DPoP 표준 바깥의 운영 계층이며, 이걸 빠뜨리면
  토큰 바인딩의 보안 이점이 반쪽으로 끝난다.

## 참고 자료

- [Spring Security Reference — OAuth 2.0 DPoP-bound Access Tokens](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/dpop-tokens.html)
- [IETF RFC 9449 — OAuth 2.0 Demonstrating Proof-of-Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449)
- [Spring Security Reference — OAuth2 Resource Server JWT](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html)
