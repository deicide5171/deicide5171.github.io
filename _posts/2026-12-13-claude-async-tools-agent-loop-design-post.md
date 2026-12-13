---
layout: single
title: "\"테스트 20분 걸리는 동안 에이전트가 그냥 멈춰 있어요\" — Claude Async Tools가 바꾸는 에이전트 루프 설계"
date: 2026-12-13 12:50:00 +0530
categories: ai
tags: ["claude", "async-tools", "에이전트루프", "messages-api", "tool-use"]
toc: true
toc_sticky: true
excerpt: "Anthropic이 12월 9일 Messages API와 Claude Managed Agents에 Async Tools를 정식 출시했다. 느린 도구 호출 앞에서 에이전트 전체가 멈추던 동기 루프를 바꾸는 이 기능이, 실제로는 타임아웃·잡 추적까지 개발자 몫으로 남겨 둔다는 점에서 어떤 설계 판단이 필요한지 정리했다."
---

## 왜 지금 이 판단이 필요한가

"테스트 스위트 돌리는 데 20분 걸리는데, 그동안 에이전트가 그냥 멈춰 있어요. 그 사이에 다른 일이라도 좀 시켜주세요." 에이전트에게 코드를 맡겨 본 팀이라면 한 번쯤 마주치는 요구다. 지금까지 에이전트 루프의 도구 호출은 기본적으로 동기였다 — Claude가 `tool_use` 블록을 내보내면 앱이 그 도구를 실행하고, 결과가 돌아올 때까지 Claude는 다음 턴을 시작하지 못하고 기다린다. 도구가 데이터베이스 조회처럼 수백 밀리초 안에 끝나면 문제가 안 되지만, 테스트 스위트·대량 데이터 적재·복잡한 검색처럼 몇 분에서 수십 분이 걸리는 작업이면 그 시간 동안 에이전트의 추론 전체가 낭비된다.

Anthropic은 12월 9일 이 문제를 겨눈 **Async Tools**를 Messages API와 공개 베타 중인 Claude Managed Agents에 정식 출시(GA)했다. 핵심은 간단하다 — 앱이 느린 도구 호출에 즉시 "지금 실행 중"이라는 중간 응답을 돌려주면, Claude는 그 도구가 끝나길 기다리는 대신 할 수 있는 다른 작업을 계속하거나, 할 일이 없으면 새로 추가된 `wait` 도구를 호출해 대기 상태로 들어간다. 공식 예시는 20분짜리 테스트 스위트가 도는 동안 Claude가 먼저 릴리스 노트를 쓰고, 테스트 결과가 도착하면 실패 건을 검토하는 흐름이다. Opus 4.8 이상 모델에서 쓸 수 있고, Amazon Bedrock·Google Cloud·Microsoft Foundry에서는 Messages API에서만 제공되며 Managed Agents 쪽은 아직 아니다.

이 기능을 "느린 도구를 빠르게 만들어주는 최적화"로만 보면 설계를 놓친다. 실제로는 **에이전트 루프의 턴 경계 자체를 바꾸는 구조 변경**이고, API가 대신 해주지 않는 책임(타임아웃, 잡 상태 추적, 재시도)이 그대로 개발자에게 남아 있다는 점에서 본격적인 설계 판단이 필요하다.

## 전체 시스템에서의 위치

Async Tools는 에이전트 오케스트레이션 로직과 실제 외부 시스템(테스트 러너, 데이터 파이프라인, 검색 엔진) 사이, 정확히 도구 호출의 경계에 앉는다. 기존 동기 구조에서는 이 경계가 "호출 → 블로킹 → 응답"이라는 단일 왕복이었지만, 비동기 구조에서는 "호출 → 즉시 running 응답 → (Claude는 다른 작업 또는 wait) → 나중에 실제 결과 도착"이라는 두 번의 왕복으로 나뉜다. 여기서 중요한 건 API 자체는 이 중간 상태를 추적해 주지 않는다는 점이다 — 연결을 계속 열어 두지도, 타임아웃을 재지도, 지금 몇 개의 작업이 진행 중인지 알려주지도 않는다. 그 추적은 앱의 책임이다.

<img src="/assets/images/posts/2026-12-13-claude-async-tools-agent-loop-design-1.svg" alt="동기 도구 호출과 비동기 도구 호출에서 에이전트 루프, 앱 잡 추적 레이어, 외부 시스템이 맺는 관계를 비교한 구조도" style="width:100%;">

그림에서 보듯, 비동기 구조를 쓰기로 하면 "앱의 잡 추적 레이어"라는 컴포넌트가 새로 필요해진다. 이 레이어는 어떤 도구 호출이 아직 안 끝났는지, 얼마나 기다렸는지, 타임아웃이면 어떻게 할지를 책임진다. Async Tools는 이 레이어를 대체하지 않는다 — 단지 Claude 쪽에서 "기다리는 동안 멈추지 않을 수 있는 틈"을 열어 줄 뿐이다.

## 선택의 트레이드오프

| 방식 | 적합한 작업 길이 | 타임아웃·잡 추적 책임 | 구현 복잡도 | 주의할 제약 |
|---|---|---|---|---|
| 동기 도구 호출 (기존) | 수백 ms ~ 수 초 | API가 암묵적으로 처리(단순 왕복) | 낮음 | 긴 작업에 쓰면 에이전트 전체가 멈춤 |
| Async Tools (신규) | 수 분 ~ 수십 분 | **전적으로 앱 몫** — API는 추적·타임아웃 제공 안 함 | 중간 — running 응답 패턴 + wait 도구 처리 로직 필요 | Opus 4.8 이상만 지원, Managed Agents는 ZDR·HIPAA 워크로드 부적격 |
| 별도 잡 큐 + 웹훅(기존 대안) | 수 분 ~ 수 시간 이상 | 잡 큐 시스템이 책임 | 높음 — 큐·워커·콜백 인프라 전체 구축 | 에이전트 턴과 잡 완료 시점을 다시 이어 붙이는 코드가 필요 |

이 표에서 눈여겨볼 건 가운데 줄이다. Async Tools는 "쉬운 비동기"처럼 보이지만, 잡 큐를 직접 구축하는 것보다 할 일이 줄어들 뿐이지 없어지는 건 아니다. 몇 분짜리 작업에서는 Async Tools로 충분하고, 수 시간 걸리는 배치 작업이라면 여전히 별도 잡 큐·웹훅 인프라가 더 맞는 선택일 수 있다.

```python
# Async Tools 패턴 개념 예시 (Messages API)
def handle_tool_use(tool_call):
    if tool_call.name == "run_test_suite":
        job_id = start_background_job(tool_call.input)
        # 즉시 "실행 중" 응답을 돌려준다 — 결과를 기다리지 않는다
        return {"status": "running", "job_id": job_id}
    if tool_call.name == "wait":
        # Claude가 할 일이 없을 때 호출하는 신규 도구
        return poll_until_update(timeout_seconds=30)

# 잡 추적은 API가 해주지 않으므로 직접 구현해야 한다
def poll_until_update(timeout_seconds):
    job = job_store.get(current_job_id)
    if job.is_timed_out(timeout_seconds):
        return {"status": "timeout", "action": "cancel_or_retry"}
    return job.latest_status()
```

## 실무 포인트 / 주의사항

- **API는 타임아웃을 재지 않는다.** 얼마나 기다릴지, 언제 포기하고 재시도할지는 잡 추적 레이어에서 직접 정해야 한다. 정하지 않으면 영원히 `wait`만 반복하는 루프가 생길 수 있다.
- **Managed Agents 경로는 아직 ZDR·HIPAA 워크로드에 부적격이다.** 규제가 걸린 도메인이라면 Messages API 직접 연동 경로를 먼저 검토해야 한다.
- **클라우드별로 지원 범위가 다르다.** Bedrock·Google Cloud·Microsoft Foundry에서는 Messages API에서만 쓸 수 있고 Managed Agents에는 아직 없다. 멀티클라우드 배포라면 경로별로 기능 격차를 표로 정리해 둘 필요가 있다.
- **모델 버전 요건이 있다.** Opus 4.8 이상에서만 동작하므로, 오래된 모델 핀을 쓰는 파이프라인은 먼저 모델 업그레이드 경로부터 확인해야 한다.

## 실제 프로젝트 진행 순서

1. 현재 도구 목록에서 몇 초 이상 걸리는 호출을 전수 조사한다 — 테스트 실행, 대량 데이터 적재, 복잡한 검색이 1순위 후보다.
2. 그 도구들에 "즉시 running 응답 + 백그라운드 완료" 패턴을 입힌다. 기존 동기 도구는 건드리지 않는다.
3. `wait` 도구 사용 정책을 정의한다 — Claude가 언제 다른 작업을 먼저 하고, 언제 바로 기다릴지에 대한 가이드를 프롬프트나 시스템 지시에 명시한다.
4. 잡 상태 추적·타임아웃·재시도 레이어를 직접 설계한다. API가 해주지 않는 부분이므로 가장 먼저 검증해야 할 지점이다.
5. 모델 버전과 클라우드 경로의 지원 범위를 확인한 뒤, 규제 요건이 없는 영역부터 단계적으로 전환한다.

## 마무리 요약

- Async Tools는 느린 도구 호출 앞에서 에이전트 전체가 멈추던 동기 루프를 깨고, "즉시 running 응답 → 다른 작업 또는 wait → 나중에 실제 결과"라는 두 왕복 구조로 바꾼다.
- 다만 잡 상태 추적과 타임아웃은 API가 대신해 주지 않는 개발자 몫이라, 도입은 최적화가 아니라 새 컴포넌트(잡 추적 레이어)를 들이는 아키텍처 결정이다.
- 수 분 단위 작업엔 Async Tools가 적당하고, 그보다 긴 배치 작업엔 여전히 별도 잡 큐·웹훅 인프라가 더 맞을 수 있다 — 작업 길이로 먼저 선을 긋고 들어가야 한다.

## 참고 자료

- [Keep agents working while they wait for tools](https://claude.com/resources/articles/async-tools)
- [Claude Code 2.1 릴리스 동향](https://www.havoptic.com/releases/claude-code/2026/12/index.md)
