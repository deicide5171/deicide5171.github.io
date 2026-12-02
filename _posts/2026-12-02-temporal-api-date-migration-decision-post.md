---
layout: single
title: "다른 시간대 사용자한테 일정이 하루씩 밀려 보여요 — Temporal API, 지금 Date를 걷어내도 되는가"
date: 2026-12-02 12:40:00 +0530
categories: stack
tags: ["temporal api", "javascript", "타임존", "es2026", "마이그레이션전략"]
toc: true
toc_sticky: true
excerpt: "'해외 사용자한테는 일정이 하루씩 밀려 보여요'라는 버그 리포트는 결국 JS Date 객체의 구조적 한계로 귀결된다. TC39가 Temporal을 Stage 4로 올려 ES2026에 편입시키고 Node.js도 기본 지원에 들어간 지금, 이걸 신규 코드부터 쓸지 기존 Date 생태계를 유지할지, 그리고 Safari가 아직 완전히 따라오지 못한 상황에서 어떤 경계로 전환해야 하는지 정리했다."
---

## 왜 지금 이 판단이 필요한가

"해외 지사 사용자한테는 회의 일정이 하루 밀려서 보여요." 타임존을 다루는 서비스라면 반드시 한 번은 받는 버그 리포트다. 원인을 추적해보면 대개 똑같은 곳에 닿는다 — `Date` 객체가 UTC 타임스탬프 하나만 들고 있을 뿐, 그 값을 "어느 타임존 기준으로 해석해야 하는가"는 전혀 모른다는 것이다. 월이 0부터 시작하고, 객체가 가변(mutable)이라 어딘가에서 몰래 바뀌고, 파싱 규칙이 브라우저마다 미묘하게 다른 것까지 더하면, Date는 날짜·시간을 다루는 API라기보다 날짜·시간 버그를 다루는 API에 가깝다.

TC39는 이 문제를 임시방편으로 덮는 대신 아예 새 타입 체계로 교체하는 쪽을 택했다. Temporal 제안은 2026년 들어 Stage 4로 승격되며 ES2026 사양에 편입됐고, `Instant`·`PlainDate`·`ZonedDateTime`·`Duration`처럼 "무엇을 모르는지"를 타입 자체로 드러내는 구조를 들여왔다. 런타임 쪽도 따라왔다 — Node.js 26이 Temporal을 기본으로 켰고, Chrome·Edge는 버전 144(2026년 1월)에서, Firefox는 139(2025년 5월)에서 지원을 시작했다. 다만 Safari는 아직 Technology Preview 단계에서 부분 지원만 하고 있어, "지금 당장 전면 전환해도 되는가"는 여전히 판단이 필요한 질문이다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2026-12-02-temporal-api-date-migration-decision-1.svg" alt="사용자 타임존 입력부터 저장, 비즈니스 로직, 화면 표시까지 날짜·시간 데이터가 흐르는 네 단계 구조도" style="width:100%;">

타임존 버그는 대개 네 단계 중 어딘가의 경계가 흐려질 때 생긴다. 입력 단계에서는 사용자의 로컬 타임존을 받아야 하는데, 이걸 서버가 UTC로 조용히 변환만 하고 원래 타임존 정보를 버리는 경우가 흔하다. 저장 단계에서는 "이 시각이 절대적인 한 순간(Instant)인지, 특정 타임존에 묶인 벽시계 시각(ZonedDateTime)인지"를 구분하지 않고 둘 다 같은 컬럼에 욱여넣는다. 연산 단계에서는 "3일 뒤"처럼 사람이 생각하는 기간(Duration)과 "72시간 뒤"처럼 물리적 시간 간격을 혼동해 서머타임 전환 구간에서 결과가 어긋난다. 표시 단계에서야 비로소 사용자의 로케일·타임존으로 포맷하는데, 앞선 세 단계에서 타임존 정보가 이미 소실됐다면 여기서 복구할 수 없다.

Temporal은 이 네 단계 각각에 맞는 타입을 따로 둔다. 절대 시각은 `Instant`, 타임존 없는 날짜·시간은 `PlainDate`·`PlainDateTime`, 타임존이 붙은 벽시계 시각은 `ZonedDateTime`, 기간은 `Duration`이다. Date 하나로 네 가지 의미를 전부 떠안던 구조에서, 타입이 의미를 강제하는 구조로 바뀌는 셈이다.

## 선택의 트레이드오프

| 선택지 | 강점 | 약점 | 언제 쓰면 안 되는가 |
|---|---|---|---|
| Temporal 네이티브로 전면 전환 | 타임존 버그 클래스 자체가 사라짐, 네이티브라 추가 번들 없음 | Safari 구버전 사용자는 폴리필 없이는 동작 안 함 | Safari 구버전 비중이 높은 소비자 프론트엔드 |
| 기존 라이브러리(Luxon·day.js) 유지 | 생태계·플러그인 성숙, 전환 비용 없음 | 근본 원인(암묵적 타임존 가정)은 그대로 남음 | 신규 타임존 관련 버그가 반복되는 서비스 |
| `@js-temporal/polyfill`로 점진 도입 | Safari 격차를 메우며 Temporal API를 바로 쓸 수 있음 | 번들 크기 증가, 네이티브 전환 후 걷어내는 추가 작업 필요 | 번들 크기 제약이 극단적으로 빡빡한 임베디드 웹뷰 |
| 서버만 먼저 전환 | Node.js는 이미 네이티브 지원, 프론트 리스크 없이 이득 | 서버·클라이언트 간 타입 변환 어댑터가 또 하나 필요 | 서버·프론트가 같은 날짜 로직을 공유하는 모놀리식 구조 |

네 번째 선택지가 실제로는 가장 현실적인 출발점이다. Node.js 런타임은 이미 Temporal을 기본 지원하므로, 백엔드의 날짜 연산부터 `Instant`·`ZonedDateTime`으로 옮기고 API 경계에서는 여전히 ISO 문자열로 직렬화해 내보내면 프론트엔드는 당장 아무것도 바꾸지 않아도 된다. 프론트엔드는 Safari 지원 격차가 좁혀질 때까지 폴리필이나 기존 라이브러리로 버티는 것이 안전하다.

## 실제 프로젝트 진행 순서

1. **신규 코드부터, 서버 쪽에서 먼저 시작한다.** 기존 Date 기반 코드를 한 번에 바꾸지 않고, 새로 작성하는 배치·스케줄링 로직부터 `Temporal.ZonedDateTime`으로 작성한다.
2. **저장 포맷을 먼저 결정한다.** DB 컬럼에 절대 시각(Instant, UTC)만 저장할지, 원래 타임존까지 함께 저장(ZonedDateTime 직렬화)할지는 "나중에 그 시각을 그 타임존 기준으로 재해석할 일이 있는가"로 가른다. 예를 들어 "매주 월요일 오전 9시(현지 시각) 알림"은 Instant로 저장하면 서머타임 전환 때 깨진다.
3. **레거시 Date와의 경계를 어댑터 함수로 명시한다.** `Date` 객체를 받는 외부 라이브러리와 맞닿는 지점마다 `Temporal.Instant.from(...)`/`.toZonedDateTimeISO(...)` 변환을 한 곳에 모아두지 않으면, 변환 누락 지점이 코드베이스 곳곳에 흩어진다.
4. **프론트엔드는 폴리필로 점진 전환하되, 번들 크기를 측정한다.** `@js-temporal/polyfill`을 도입하면서 전체 번들 크기 증가분을 CI에서 추적하고, Safari 네이티브 지원이 충분히 퍼지면 폴리필을 걷어내는 일정을 미리 잡아둔다.

## 코드 예시: Date와 Temporal의 서머타임 처리 차이

```javascript
// Date: "서머타임 전환일 다음 날 같은 시각" 계산이 타임존을 모른 채 UTC 오프셋만 더해진다
const d = new Date("2026-03-08T09:00:00-05:00");
d.setDate(d.getDate() + 1); // 내부적으로 UTC 기준 덧셈 — 현지 시각이 밀릴 수 있다

// Temporal: 타임존을 ZonedDateTime이 들고 있어 "하루 뒤"가 현지 시각 기준으로 계산된다
const zdt = Temporal.ZonedDateTime.from("2026-03-08T09:00:00-05:00[America/New_York]");
const next = zdt.add({ days: 1 }); // 서머타임 전환을 반영해 현지 시각 09:00을 유지
```

## 실무 포인트 / 주의사항

- **"Temporal이 Stage 4니까 바로 전면 교체"는 성급하다.** 사양 확정과 전체 사용자 기반의 런타임 지원은 별개다. Safari 구버전 트래픽 비중을 먼저 확인한다.
- **JSON 직렬화 방식을 팀 컨벤션으로 못 박는다.** `Instant`는 ISO 8601 UTC 문자열로, `ZonedDateTime`은 타임존 이름이 포함된 확장 문자열로 직렬화되는데, 이 둘을 섞어 API 응답에 내보내면 클라이언트에서 또 혼동이 생긴다.
- **ORM·DB 드라이버의 Temporal 지원 여부를 먼저 확인한다.** 일부 드라이버는 여전히 `Date` 객체만 받으므로, 쿼리 경계에서 변환이 한 번 더 필요하다.
- **"3일 뒤"와 "72시간 뒤"를 코드에서 명시적으로 구분한다.** Duration API는 이 구분을 강제하지만, 팀이 관습적으로 섞어 쓰면 API의 이점이 사라진다.

## 마무리 요약

- Date 객체의 근본 문제는 "절대 시각·로컬 날짜·타임존 붙은 시각·기간"이라는 서로 다른 네 가지 개념을 타입 하나로 뭉뚱그린 것이고, Temporal은 이를 네 개의 타입으로 분리한다.
- 서버(Node.js 26 기본 지원)부터 먼저 전환하고, 프론트엔드는 Safari 지원 격차가 좁혀질 때까지 폴리필이나 기존 라이브러리로 버티는 것이 현실적인 전환 순서다.
- 저장 포맷(Instant vs ZonedDateTime)과 레거시 Date와의 변환 경계를 먼저 정하지 않으면, 전환 자체가 새로운 버그의 원천이 된다.

## 참고 자료

- [TC39 Temporal Proposal](https://tc39.es/proposal-temporal/docs/)
- [Temporal Reaches Stage 4 — Igalia](https://www.igalia.com/2026/03/13/Temporal-Reaches-Stage-4.html)
- [MDN — Temporal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal)
- [@js-temporal/polyfill](https://github.com/js-temporal/temporal-polyfill)
