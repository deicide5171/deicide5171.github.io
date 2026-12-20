---
layout: single
title: "\"위젯 하나 넣는데 번들 용량이 너무 커요\" — Preact 11이 안정화된 지금, React 대신 쓸 수 있는가"
date: 2026-12-20 12:40:00 +0530
categories: stack
tags: ["Preact", "React", "번들크기", "프론트엔드스택", "preact/compat"]
toc: true
toc_sticky: true
excerpt: "고객사 사이트에 끼워 넣는 임베드 위젯 하나 때문에 React 런타임 전체를 번들에 포함시켜야 하는 상황은 흔하다. 2026년 9월 Preact 11이 정식 안정화되면서 Hydration 2.0과 기본 ref 전달 같은 변화가 들어온 지금, 언제 React 대신 Preact를 고를 수 있는지, 그리고 preact/compat이 메워주지 못하는 부분은 무엇인지 정리했다."
---

## 왜 지금 이 판단이 불거지는가

"이 배너/챗봇 위젯, 우리 고객사 사이트 아무 곳에나 한 줄만 넣으면 뜨게 해주세요." 임베드 위젯이나 사이드 패널처럼 "호스트 페이지에 얹혀 돌아가는" 프론트엔드를 만들어 본 적이 있다면 이 요구가 생각보다 까다롭다는 걸 안다. 호스트 페이지는 이미 자기 프레임워크를 쓰고 있을 수도 있고, 네트워크 환경이 느린 사용자도 있을 수 있는데, 위젯 하나 때문에 React 런타임(수십 KB)을 통째로 더 내려받게 만들면 그 자체가 민원이 된다. 이럴 때 흔히 꺼내는 카드가 Preact다 — 같은 Virtual DOM·훅 API를 거의 그대로 쓰면서 런타임 크기는 React의 몇 분의 1 수준이기 때문이다.

다만 지금까지 Preact를 선뜻 못 고른 이유 중 하나는 메이저 버전 전환기의 불안정함과 `preact/compat` 호환 레이어의 한계였다. 이 상황이 최근 바뀌었다. 2026년 9월 29일 Preact 11이 정식으로 stable 릴리스됐고(11.0.0 태그는 다음 날 올라왔다), 약 1년의 베타 기간을 거친 끝에 Hydration 2.0, 기본 ref 전달(별도 forwardRef 없이 ref prop이 바로 전달됨), ESM 전용 번들링이라는 세 가지 핵심 변화가 안정 버전에 그대로 반영됐다. 베타 시절 가이드들이 지적했던 "`preact/compat`이 React 19의 `use()` 훅 같은 최신 기능은 아직 못 받쳐준다"는 한계가 stable에서 얼마나 메워졌는지는 라이브러리별로 직접 검증이 필요하지만, 적어도 "아직 베타라 프로덕션엔 못 쓴다"는 이유는 더 이상 유효하지 않다. 그래서 지금이 "이 프로젝트, Preact로 가도 되는가"를 다시 판단해 볼 시점이다.

## 요구사항을 기술 문제로 번역하기

"위젯 번들 용량을 줄여주세요"는 겉보기엔 "더 가벼운 라이브러리로 바꿔주세요"처럼 들리지만, 실제로는 **React 생태계 라이브러리 의존성을 유지하면서 런타임만 교체할 수 있는가**라는 문제로 번역된다. 단순히 새 프로젝트를 Preact로 시작하는 것과, 이미 React 라이브러리(상태 관리, UI 컴포넌트 킷, 폼 라이브러리 등)에 의존하는 기존 코드베이스를 Preact로 옮기는 것은 완전히 다른 난이도다. 후자는 번들러에서 `react`와 `react-dom`을 `preact/compat`으로 별칭(alias) 처리해, 코드는 그대로 두고 런타임만 바꿔치기하는 전략에 기댄다. 이 전략이 통하는 범위가 바로 이번 판단의 핵심이다 — 쓰고 있는 라이브러리가 `preact/compat`이 커버하는 React API만 쓴다면 전환은 설정 한 줄로 끝나지만, 최신 훅이나 Concurrent 기능에 깊게 의존한다면 라이브러리 단위로 호환성을 하나하나 검증해야 한다.

## 선택 기준 비교

| 기준 | React | Preact 11 |
|---|---|---|
| 런타임 크기 | 수십 KB(react+react-dom) | 수 KB대(core), 가볍게 유지 |
| 생태계 | 가장 넓음, 대부분 라이브러리 1차 지원 | `preact/compat` 경유, 최신 React 기능은 지연·일부 미지원 |
| Server Components | 공식 지원 발전 중 | 미지원(SSR은 별도 방식) |
| 적합한 대상 | 대형 애플리케이션, 장기 유지보수 조직 | 임베드 위젯, 번들 크기가 KPI인 서비스, 엣지 렌더링 |
| 팀 채용·러닝커브 | React 경험자 풀이 가장 큼 | React와 API 유사해 러닝커브 낮음 |
| 전환 리스크 | 해당 없음 | 의존 라이브러리의 compat 호환 여부에 좌우 |

가르는 축은 "번들 크기가 실제로 제품 지표(로딩 실패율, 전환율)에 영향을 주는가"와 "의존 중인 React 라이브러리가 최신 기능에 얼마나 깊게 묶여 있는가"다. 사용자가 느린 네트워크·저사양 기기에서 접속하는 임베드형 제품이라면 번들 크기 절감이 체감 성능으로 바로 이어지지만, 이미 React 전용 생태계(디자인 시스템, Server Components 기반 아키텍처)에 깊게 투자한 대형 앱이라면 Preact 전환의 이득보다 호환성 검증 비용이 훨씬 크다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2026-12-20-preact-11-stable-react-alternative-decision-1.svg" alt="React 코드를 유지하면서 Preact 런타임으로 교체하는 빌드·배포 흐름도" style="width:100%;">

위젯처럼 호스트 페이지에 얹히는 프론트엔드에서 런타임 선택은 "빌드 단계"와 "배포된 번들이 호스트 페이지 안에서 격리돼 동작하는 방식" 두 곳에 영향을 준다. 빌드 단계에서는 번들러 설정에 `alias: { react: "preact/compat", "react-dom": "preact/compat" }`를 넣어 기존 React 의존 코드를 그대로 두고 런타임만 바꿔친다. 배포 단계에서는 Preact 런타임이 포함된 위젯 번들이 호스트 페이지의 다른 스크립트와 전역 네임스페이스를 공유하지 않도록 IIFE나 모듈 스코프로 격리해야 한다 — 이건 React를 쓰든 Preact를 쓰든 임베드 위젯이라면 동일하게 신경 써야 하는 지점이다.

## 적용 예시

```js
// vite.config.js — React 코드를 그대로 두고 런타임만 Preact로 교체
import { defineConfig } from "vite";

export default defineConfig({
  resolve: {
    alias: {
      "react": "preact/compat",
      "react-dom": "preact/compat",
      "react-dom/client": "preact/compat/client",
    },
  },
});
```

```js
// 기본 ref 전달 확인 — Preact 11부터는 forwardRef 없이도 ref가 그대로 전달됨
function Button({ ref, children, ...props }) {
  return <button ref={ref} {...props}>{children}</button>;
}
```

## 실무 포인트

가장 먼저 해야 할 일은 "전환하고 보니 안 됐다"를 막기 위해 실제 의존 라이브러리 목록을 뽑아 `preact/compat` 호환 여부를 하나씩 확인하는 것이다. 특히 React 19 이후 등장한 훅(`use()` 등)에 의존하는 라이브러리는 베타 시절 가이드 기준으로 아직 완전히 받쳐지지 않았다는 보고가 있으므로, stable 릴리스에서 실제로 동작하는지 직접 테스트 환경에서 검증해야 한다. 두 번째로, Signals(`@preact/signals`)는 Preact 코어와 별개의 선택적 패키지라는 점을 혼동하지 말아야 한다 — Preact로 전환한다고 자동으로 Signals 기반 상태 관리를 써야 하는 것은 아니다. 세 번째로, Hydration 2.0 같은 내부 변화는 SSR을 쓰는 프로젝트에서 동작 차이가 생길 수 있으므로, SSR 경로가 있다면 전환 전 반드시 별도로 검증해야 한다.

## 실제 프로젝트 진행 순서

1. 번들 크기가 실제로 제품 지표에 영향을 주는지부터 데이터로 확인한다(로딩 실패율, 저사양 기기 비중 등).
2. 의존 중인 React 라이브러리 목록을 뽑고, 각 라이브러리가 쓰는 React API 수준(클래식 훅 vs 최신 Concurrent 기능)을 확인한다.
3. 개발 환경에서 번들러 alias만 바꿔 빠르게 호환성을 시험해 본다.
4. 깨지는 라이브러리가 나오면 그 라이브러리만 대체 가능한지, 아니면 Preact 전환 자체를 보류할지 결정한다.
5. SSR 경로가 있다면 Hydration 2.0 동작을 별도로 검증한 뒤 단계적으로 배포한다.

## 마무리 요약

- "번들 용량을 줄여주세요"는 React 생태계 의존성을 유지한 채 런타임만 교체할 수 있는가의 문제로 번역된다.
- Preact 11 stable 릴리스로 베타 시절의 불안정성 문제는 해소됐지만, 최신 React 기능에 깊게 의존하는 라이브러리는 여전히 라이브러리 단위 검증이 필요하다.
- 번들 크기가 실제 지표에 영향을 주는 임베드·엣지형 제품에 적합하고, Server Components 기반 대형 앱에는 아직 맞지 않는다.

## 참고 자료

- [Preact 11 공식 블로그 — Preact X에서 11로](https://preactjs.com/blog/preact-x)
- [Preact 11 stable 릴리스 소식 (InfoQ)](https://infoq.com/news/2026/12/preact-11-stable)
- [@preact/signals 체인지로그](https://cdn.jsdelivr.net/npm/@preact/signals@2.9.0/CHANGELOG.md)
