---
layout: single
title: "\"에이전트가 코드 작업을 처음부터 끝까지 알아서 끝내게 해주세요\" — Cursor Origin이 묻는 Git 호스팅 결합 설계"
date: 2026-11-29 12:50:00 +0530
categories: ai
tags: ["코딩에이전트", "git호스팅", "벤더결합", "scm아키텍처", "cursororigin"]
toc: true
toc_sticky: true
excerpt: "'에이전트가 브랜치 따고 커밋하고 PR까지 알아서 끝내게 해주세요'라는 요구에 Cursor는 자체 Git 호스팅 플랫폼 Origin으로 답했다. 에디터·에이전트·SCM을 한 회사 제품으로 묶는 이 설계가 어떤 마찰을 없애고 어떤 새 결합 리스크를 들여오는지, GitHub를 그대로 둘 때와 비교해 정리했다."
---

## 왜 지금 이 판단이 필요한가

"클라우드 에이전트한테 티켓 하나 던지면, 브랜치 따고 커밋하고 PR 열고 리뷰 코멘트까지 알아서 받아 처리하게 해주세요." 이 요구는 더 이상 특이한 주문이 아니다. 그런데 막상 구현하려면 에이전트가 GitHub API를 호출해 브랜치를 만들고, PR을 열고, 체크 상태를 폴링하고, 리뷰 코멘트를 다시 읽어 수정하는 긴 왕복을 전부 조율해야 한다. 이 왕복 하나하나가 외부 API 호출이고, 권한 모델이 다르고, 레이트리밋이 다르다.

2026년 8월 Cursor가 내놓은 Origin은 이 마찰을 다른 방식으로 없앤다 — SCM(소스 코드 관리) 자체를 에디터·에이전트와 같은 제품 안으로 끌어들인 것이다. Git 호환 저장소에 PR, 브랜치 보호, 스택 PR(Graphite 인수로 얻은 기능)까지 얹어, Cursor의 Cloud Agent가 저장소를 만들고 클론하고 브랜치를 끊고 커밋·푸시·PR 오픈까지 하나의 내부 API 호출로 끝내게 했다. 리뷰 흐름도 자동화("Automations")로 에이전트 안에 내장했다. 왕복이 외부 API 호출이 아니라 같은 플랫폼 내부 함수 호출이 되는 순간, 지연시간과 실패 지점이 함께 줄어든다.

문제는 이 설계가 "에이전트를 더 매끄럽게 만드는 기능 추가"로만 보이지 않는다는 점이다. 지금까지 이 블로그에서 다룬 벤더 결합 이슈들 — 모델 교체, Skill 포맷, MCP 플러그인 — 은 전부 에이전트가 "무엇을 호출하는가"의 층위였다. Origin은 그보다 한 단계 아래, 코드의 정본(source of truth)이 어디에 있는가를 건드린다. 이건 API 키를 바꾸는 것보다 훨씬 되돌리기 어려운 결정이다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2026-11-29-cursor-origin-agent-native-scm-coupling-1.svg" alt="GitHub 분리 구조와 Origin 결합 구조 비교" style="width:100%;">

기존 구조에서는 에디터·에이전트 런타임과 SCM(GitHub)이 서로 다른 벤더의 제품이고, 그 사이를 OAuth 토큰과 REST/GraphQL API가 잇는다. 에이전트가 브랜치를 따든 PR을 열든, 전부 공개된 API 계약을 통하고, 이 계약은 Cursor가 아니어도 Copilot이든 직접 짠 스크립트든 동일하게 쓸 수 있다. 코드의 정본과 그 위에서 도는 CI, 브랜치 보호 규칙, 접근 권한은 GitHub라는 하나의 독립된 시스템에 남아 있다.

Origin을 쓰면 이 경계가 지워진다. 저장소 자체가 Cursor 플랫폼 안에 있고, 에이전트가 저장소를 만들고 조작하는 경로가 공개 API가 아니라 내부 구현이 된다. 스택 PR처럼 Origin 네이티브 저장소에서만 되는 기능도 생긴다. 전체 시스템 그림에서 보면, "에디터 → 에이전트 → SCM"이라는 세 개의 독립된 블록이 "에디터·에이전트·SCM을 한 벤더가 수직으로 묶은 블록"으로 바뀌는 것이다. 이 수직 통합이 왕복을 줄이는 대가로, 조직의 코드 정본을 어느 플랫폼에 둘지 결정하는 책임을 지게 된다.

## 선택의 트레이드오프

| 구조 | 에이전트 왕복 효율 | CI/CD 성숙도 | 코드 정본 이동 가능성 | 언제 쓰면 안 되는가 |
|---|---|---|---|---|
| GitHub + Cursor를 클라이언트로 | 외부 API 왕복(지연·레이트리밋 존재) | GitHub Actions 등 성숙한 생태계 그대로 | 매우 높음(표준 Git, 어느 도구로도 이전) | 멀티 벤더 에이전트(Copilot·Claude Code 등)를 같이 쓸 때 |
| Origin으로 완전 이전 | 내부 호출(왕복 최소, 스택 PR 등 신기능) | 자체 CI/CD 없음, Depot·Buildkite 연동 의존 | 낮음(Origin 네이티브 기능에 의존할수록 이전 비용 상승) | CI/CD 파이프라인이 이미 GitHub Actions에 깊이 엮여 있을 때 |
| GitHub 유지 + Origin 부분 동기화 | 혼합(네이티브 기능은 Origin repo 한정) | GitHub 그대로 유지 | 중간(동기화 설정만 걷어내면 복귀 가능) | 팀 전체가 한 저장소 전략에 합의하지 못했을 때 |

표에서 가장 중요한 줄은 "코드 정본 이동 가능성"이다. GitHub는 표준 Git 프로토콜 위에 얹힌 서비스라 다른 호스팅으로 옮기는 비용이 낮다. Origin은 아직 베타 단계이고 스택 PR 같은 핵심 기능이 Origin 네이티브 저장소에서만 동작하며, 네이티브 CI/CD가 없어 외부 빌드 서비스에 의존한다. 즉 "에이전트가 더 빨리 일하게" 만드는 대가로 조직의 소스 코드 정본을 상대적으로 어린 스타트업 제품 하나에 거는 셈이다. Cursor라는 회사의 인수·합병·피벗 리스크까지 Git 저장소의 가용성 리스크로 번지는 구조다.

## 실제 진행 순서

1. 지금 에이전트가 PR을 열 때까지 걸리는 왕복 횟수와 실패 지점(레이트리밋, 권한 거부, API 타임아웃)을 먼저 측정한다. 체감 마찰이 크지 않다면 SCM을 옮길 이유가 약하다.
2. 핵심 서비스가 아닌 사이드 프로젝트나 내부 도구 레포 하나를 골라 Origin으로 먼저 옮겨 PoC를 돌린다. 전체 조직 레포를 한 번에 옮기지 않는다.
3. 스택 PR·Automations처럼 Origin 네이티브 기능에 실제로 의존하게 되는 지점을 표로 남긴다. 이 표가 길어질수록 되돌리기 비용도 함께 커진다.
4. 기존 GitHub Actions 파이프라인을 Origin의 외부 CI 연동(Depot·Buildkite)으로 옮겼을 때 빌드 시간·캐시 적중률이 어떻게 달라지는지 먼저 비교한다.
5. "GitHub를 계속 정본으로 두고 Origin은 동기화만" 모드로 일정 기간 운영해본 뒤, 완전 이전 여부를 결정한다. 처음부터 완전 이전으로 가지 않는다.

## 마무리 요약

- Cursor Origin은 에이전트의 Git 왕복 마찰을 줄이기 위해 SCM 자체를 에디터·에이전트와 같은 제품으로 수직 통합한 설계다.
- 이 통합은 모델·Skill 교체보다 훨씬 되돌리기 어려운 결정이다 — 코드의 정본이 어느 벤더의 플랫폼에 있는가를 바꾸기 때문이다.
- 아직 베타이고 네이티브 CI/CD가 없는 지금은, 핵심 레포 전체 이전이 아니라 부분 PoC와 동기화 모드로 먼저 결합도를 측정하는 것이 합리적이다.

## 참고 자료

- [Cursor Origin Changelog](https://cursor.com/en-US/changelog/origin-code-hosting)
- [What is Cursor Origin? Cursor's Git forge for the agentic era, explained — eesel AI](https://www.eesel.ai/blog/what-is-cursor-origin)
- [Cursor Origin Review: An Engineer's Perspective — Appwrite](https://appwrite.io/blog/post/cursor-origin-review-an-engineers-perspective)
- [Cursor Launches Origin Code Hosting Service to Compete With GitHub — SiliconANGLE](https://siliconangle.com/2026/08/17/cursor-launches-origin-code-hosting-service-to-compete-with-github/)
