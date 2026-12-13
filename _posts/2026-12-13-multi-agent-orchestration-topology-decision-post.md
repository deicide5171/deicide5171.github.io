---
layout: single
title: "\"리서치하고, 검증하고, 보고서까지 한 번에 돌아가는 에이전트 만들어주세요\" — 멀티에이전트, 몇 개로 어떻게 나눌 것인가"
date: 2026-12-13 12:40:00 +0530
categories: dev-strategy
tags: ["멀티에이전트", "오케스트레이션", "에이전트아키텍처", "옵저버빌리티", "토폴로지선택"]
toc: true
toc_sticky: true
excerpt: "2026년 들어 업계는 멀티에이전트 오케스트레이션을 sequential·concurrent·orchestrator-worker·hierarchical 같은 몇 가지 이름 있는 토폴로지로 정리해 가고 있다. 그런데 정작 많은 프로젝트가 넘어지는 지점은 토폴로지 선택이 아니라 '애초에 에이전트를 여러 개로 나눠야 했는가'라는 더 앞선 질문이다. 그 판단 기준과 관측가능성을 먼저 지어야 하는 이유를 정리했다."
---

## 왜 지금 이 판단이 필요한가

"리서치하고, 사실 검증하고, 보고서까지 한 번에 돌아가는 에이전트 만들어주세요." 2026년 들어 이런 요청은 더 이상 실험이 아니다. 에이전트 하나로 모든 걸 처리하던 초기 단계를 지나, 이제는 여러 에이전트가 역할을 나눠 협업하는 구조를 실무에 적용하는 팀이 흔해졌다. 그 결과 업계도 이 구조를 몇 가지 이름 있는 패턴으로 정리하기 시작했다 — Microsoft의 Azure 아키텍처 가이드는 순서대로 실행되는 **sequential**과 같은 작업을 동시에 처리하는 **concurrent**를 핵심으로 구분하고, Dataiku는 여기에 group chat·handoff·hierarchical까지 더해 다섯 가지로, Zencoder는 중앙 에이전트가 작업을 쪼개 워커에게 배분하는 **orchestrator-worker** 패턴을 따로 설명한다. AWS의 빌더 가이드는 여덟 가지 패턴과 의사결정 플로우차트까지 제공한다.

문제는 이 패턴 목록을 외워도 실제 프로젝트가 넘어지는 지점을 못 피한다는 것이다. 한 업계 글은 멀티에이전트 파일럿의 상당수(종종 40% 안팎으로 인용되지만 2차 출처 간 반복 인용이라 직접 검증된 수치는 아니다)가 6개월 안에 중단된다고 지적하면서, 원인을 "틀린 패턴을 골라서"가 아니라 "패턴을 고르기도 전에 실패 모드를 이해하지 못한 채 에이전트 수부터 늘려서"라고 짚는다. DZone도 파일럿에서 프로덕션으로 넘어가는 가장 큰 장벽은 새 패턴이 아니라 **관측가능성과 평가(eval) 커버리지의 부재**라고 본다. 즉 진짜 선행 질문은 "어떤 토폴로지를 쓸까"가 아니라 "애초에 이 작업을 에이전트 여러 개로 쪼개야 하는가"다.

## 전체 시스템에서의 위치

이 판단은 모델 선택이나 개별 에이전트의 프롬프트·도구 설계보다 한 층 위에 있다. 모델을 고르고 도구를 정의하는 건 "에이전트 하나가 얼마나 잘 일하는가"의 문제이고, 토폴로지 선택은 "이 작업을 에이전트 몇 개로, 어떤 관계로 나눌 것인가"라는 분해(decomposition) 문제다. 이 분해 결정이 잘못되면 그 아래 있는 모델·도구를 아무리 잘 골라도 전체 시스템은 느리고, 비싸고, 디버깅이 불가능해진다.

<img src="/assets/images/posts/2026-12-13-multi-agent-orchestration-topology-decision-1.svg" alt="단일 에이전트 베이스라인에서 출발해 작업 성격에 따라 pipeline, fan-out, orchestrator-worker, hierarchical 중 하나로 갈라지는 의사결정 구조도" style="width:100%;">

그림에서 보듯, 모든 결정은 "단일 에이전트로 충분한가"라는 베이스라인에서 출발해야 한다. 여기서 바로 여러 패턴으로 건너뛰는 것이 가장 흔한 실수다 — 단일 에이전트가 실패하는 **구체적인 지점**(컨텍스트 과부하인지, 역할 혼재로 품질이 떨어지는지, 단순히 느린지)을 먼저 기록해야, 그다음에 어떤 토폴로지가 그 실패를 실제로 해결하는지 판단할 수 있다.

## 선택의 트레이드오프

| 토폴로지 | 적합한 작업 성격 | 디버깅 난이도 | 비용 배수 | 언제 쓰면 안 되는가 |
|---|---|---|---|---|
| 단일 에이전트 (베이스라인) | 컨텍스트가 한 턴 안에 충분히 들어감 | 낮음 | 1배 | — (항상 먼저 시도할 기준점) |
| Sequential (pipeline) | 단계 간 순서·의존성이 명확함 | 중간 — 단계별 추적 가능 | 단계 수만큼 | 단계 간 의존성이 없는데도 순서를 강제할 때 |
| Concurrent (fan-out) | 하위 작업이 서로 독립적, 병렬 가능 | 중간 — 병합 지점이 핵심 | 병렬 수만큼(지연은 줄지만 비용은 늘어남) | 하위 작업이 사실은 서로 의존적일 때 |
| Orchestrator-worker | 하위 작업 분할 자체를 실행 중에 판단해야 함 | 높음 — 분할 로직도 디버깅 대상 | 오케스트레이터 호출 + 워커 수만큼 | 작업이 애초에 정적으로 분할 가능할 때(이러면 sequential/concurrent가 더 단순) |
| Hierarchical / group chat | 여러 역할이 서로 합의·검토를 반복해야 함 | 매우 높음 — 대화 턴 자체가 추적 대상 | 합의 라운드 수만큼 증폭 | 명확한 정답이 있어 합의 과정이 불필요할 때 |

이 표에서 가장 중요한 건 첫 줄이다. 토폴로지를 비교하기 전에 "단일 에이전트가 왜 안 되는가"를 수치나 구체적 실패 사례로 답할 수 없다면, 아직 여러 에이전트로 나눌 준비가 안 된 것이다. 나머지 네 토폴로지는 그 답에 따라 기계적으로 좁혀진다 — 독립적 병렬이면 concurrent, 순서 의존이면 sequential, 분할 경계가 실행 전에 안 정해지면 orchestrator-worker, 역할 간 반복 합의가 필요하면 hierarchical이다.

```python
# 토폴로지 선택 개념 의사코드
def choose_topology(single_agent_failure):
    if single_agent_failure is None:
        return "single_agent"  # 아직 안 나눠도 됨
    if single_agent_failure == "independent_subtasks":
        return "concurrent_fanout"
    if single_agent_failure == "ordered_stages":
        return "sequential_pipeline"
    if single_agent_failure == "split_boundary_unknown_until_runtime":
        return "orchestrator_worker"
    if single_agent_failure == "needs_repeated_consensus":
        return "hierarchical_group_chat"
```

## 실무 포인트 / 주의사항

- **에이전트 수는 곧 LLM 호출 수다.** fan-out이나 hierarchical 패턴은 지연 시간을 줄여 주지만 비용은 오히려 늘어난다. 토폴로지를 바꾸기 전에 비용 배수를 미리 계산해 두어야 한다.
- **관측가능성을 에이전트 수보다 먼저 지어야 한다.** 어떤 노드가 무엇을 입력받아 무엇을 냈는지 추적할 수 없는 상태에서 에이전트를 늘리면, 문제가 생겨도 어느 노드가 원인인지 알 수 없다.
- **합의형 패턴(hierarchical, group chat)의 턴 수는 과소평가되기 쉽다.** 역할 간 반복 검토가 수렴하지 않고 턴만 늘어나는 경우를 대비해 최대 라운드 수 같은 하드 리밋을 처음부터 넣어야 한다.
- **"40% 실패" 류의 수치는 2차 출처 반복 인용인 경우가 많다.** 의사결정에 숫자를 인용할 때는 1차 출처(설문·보고서 원문)를 직접 확인하는 습관이 필요하다.

## 실제 프로젝트 진행 순서

1. 먼저 단일 에이전트로 구현하고, 실패가 발생하면 그 실패를 "컨텍스트 과부하"·"역할 혼재"·"단순 지연" 중 무엇인지 구체적으로 분류해 기록한다.
2. 실패 유형에 따라 위 표의 기준으로 토폴로지를 하나만 고른다. 두 가지 이상을 동시에 도입하지 않는다 — 각 토폴로지가 어떤 문제를 해결했는지 분리해서 검증해야 하기 때문이다.
3. 선택한 토폴로지의 각 노드마다 실패 격리와 재시도 정책을 먼저 설계한다. 한 노드의 실패가 전체를 막는지, 다른 노드로 격리되는지를 명시한다.
4. 에이전트 수를 늘리기 전에 각 노드의 입출력을 추적할 로그·관측가능성 레이어부터 구축한다.
5. 단일 에이전트 베이스라인 대비 실측 비용·지연·품질을 비교해, 이 분해가 실제로 그만한 값어치가 있는지 재확인한다.

## 마무리 요약

- 2026년 업계는 멀티에이전트 오케스트레이션을 sequential·concurrent·orchestrator-worker·hierarchical 같은 이름 있는 토폴로지로 정리했지만, 더 앞선 질문은 "애초에 에이전트를 나눠야 했는가"다.
- 토폴로지 선택은 단일 에이전트의 구체적인 실패 지점(독립 병렬 가능성, 순서 의존성, 분할 경계의 불확실성, 반복 합의 필요성)에 따라 기계적으로 좁혀진다.
- 에이전트 수를 늘리는 건 비용과 디버깅 난이도를 함께 늘리는 일이므로, 관측가능성과 실패 격리 설계를 에이전트 수 확장보다 먼저 지어야 한다.

## 참고 자료

- [AI agent design patterns — Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/ai-ml/guide/ai-agent-design-patterns)
- [Agent orchestration explained — Dataiku](https://www.dataiku.com/blog/agent-orchestration-explained)
- [Building multi-agent applications: orchestration patterns — AWS Builder](https://builder.aws.com/content/3AtvWf5Z0DfZLINb0E4iVFHWzeG/building-multi-agent-applications-orchestration-patterns)
