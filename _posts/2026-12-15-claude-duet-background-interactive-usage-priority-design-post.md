---
layout: single
title: "\"백그라운드에서 알아서 모니터링하라면서, 대화할 때는 답답하면 안 되잖아요\" — Claude Duet이 던지는 상시 에이전트·대화형 세션 사용량 우선순위 설계"
date: 2026-12-15 12:50:00 +0530
categories: ai
tags: ["claude-duet", "상시에이전트", "레이트리밋", "우선순위스케줄링", "qos", "사용량쿼터"]
toc: true
toc_sticky: true
excerpt: "Claude Duet의 백그라운드 작업이 대화형 세션과 같은 사용량 풀을 쓴다는 사실에서, 동기·비동기 요청을 한 쿼터 안에서 어떻게 우선순위로 분리할지 설계한다."
---

## 왜 지금 이 얘기를 해야 하는가

Anthropic이 2026년 10월 연구 프리뷰로 내놓은 Claude Duet은 "먼저 말을 거는" 에이전트다. 연결된 메일함·캘린더·결제 수단을 몇 시간 간격으로 확인하고, 처리할 게 보이면 사용자 승인을 받아 움직인다. 겉으로는 평범한 상시 자동화처럼 보이지만, 공개된 운영 정책을 보면 설계자가 반드시 마주치는 문제 하나가 숨어 있다. 이 백그라운드 점검 작업이 사용자의 일반 대화 사용량과 **같은 플랜 한도**를 깎아먹는다는 것이다. 복잡한 백그라운드 작업 하나가 평범한 대화 세션보다 더 많은 호출량을 쓸 수 있다는 보고도 있다.

이건 Claude Duet만의 이야기가 아니다. "자동으로 뭔가를 계속 지켜봐 주세요"라는 요구사항을 받아본 빌더라면 누구나 같은 구조적 질문에 부딪힌다. 모델 호출 용량, 토큰 쿼터, API 레이트리밋은 결국 유한한 자원이다. 그 자원을 사용자가 지금 눈으로 보고 있는 대화형 요청과, 사용자가 보지 않는 백그라운드 점검 요청이 나눠 써야 한다면 — 둘을 어떻게 가를 것인가.

## 요구사항을 기술 문제로 번역하기

기획자나 사용자의 말은 보통 이렇게 들어온다. "연결된 서비스들, 몇 시간마다 자동으로 확인해서 문제 생기면 알려주세요. 근데 제가 채팅할 땐 평소처럼 빠르게 답해야 해요." 이 한 문장 안에 상충하는 두 요구가 동시에 들어 있다.

- 백그라운드 점검은 **주기적으로, 사용자가 안 보는 사이에** 모델을 호출해야 한다 — 가용성 요구.
- 대화형 응답은 **사용자가 기다리는 동안** 지연 없이 와야 한다 — 응답성 요구.

두 요구가 유한한 호출 용량(토큰/분, 요청/시간, 또는 플랜 단위 쿼터)을 공유한다면, 설계자는 "누가 먼저 쓸 것인가"를 코드로 결정해야 한다. 이걸 그냥 선착순 큐 하나로 처리하면, 새벽에 돌린 백그라운드 점검이 쿼터를 다 쓴 상태에서 사용자가 오전에 채팅을 열었을 때 느려지거나 거절당하는 사고가 난다. 실제로 Claude 생태계에서도 사용량이 예상보다 빨리 소진된다는 사용자 보고가 반복적으로 올라온다.

## 전체 시스템에서의 위치

이 문제는 단일 함수 최적화가 아니라 **스케줄러를 어디에 두느냐**의 아키텍처 결정이다. 대화형 클라이언트와 백그라운드 워커가 같은 모델 백엔드 앞에서 만나는 지점에, 요청에 우선순위 클래스를 매기고 쿼터를 나눠 지급하는 계층이 필요하다.

<img src="/assets/images/posts/2026-12-15-claude-duet-background-interactive-usage-priority-design-1.svg" alt="대화형 세션과 백그라운드 에이전트가 우선순위 스케줄러를 거쳐 공유 모델 백엔드에 도달하는 구조도" style="width:100%;">

핵심은 화살표 방향이다. 백그라운드 큐에서 쿼터 부족 신호가 올라오면, 그 신호는 대화형 큐를 침범하지 않고 백그라운드 작업 자체의 폴링 주기나 작업량을 줄이는 쪽으로만 흘러야 한다. 반대로 대화형 큐가 밀리면 즉시 배경 작업을 억제해 자원을 양보시켜야 한다. 이 비대칭성이 설계의 전부라고 해도 과언이 아니다.

## 선택지와 트레이드오프

| 방식 | 응답성 보장 | 구현 복잡도 | 비용 효율 | 적합한 경우 |
|---|---|---|---|---|
| **완전 공유 풀 (선착순)** | 낮음 — 백그라운드가 선점 가능 | 매우 낮음 | 높음 (낭비 없음) | 백그라운드 작업이 거의 없는 초기 단계 |
| **완전 분리 쿼터** | 높음 — 상호 간섭 없음 | 낮음 | 낮음 (각 풀에 여유분 필요) | 과금 모델이 이미 사용 목적별로 나뉜 경우 |
| **우선순위 큐 + 공유 풀** | 높음 — 대화형이 항상 선점 | 중간~높음 | 중간 | 대부분의 실서비스, Claude Duet과 같은 구조 |
| **적응형 백오프 백그라운드** | 중간 — 지연은 있지만 차단은 없음 | 높음 | 높음 | 폴링 간격 자체를 조정할 수 있는 점검성 작업 |

완전 분리 쿼터가 가장 구현하기 쉬워 보이지만, 트래픽이 몰리지 않는 시간대에 분리된 백그라운드 풀이 통째로 노는 비효율이 생긴다. 반대로 우선순위 큐는 구현이 까다롭지만 자원 활용률과 응답성을 동시에 챙길 수 있어서, 사용자 수가 늘어나는 시점부터는 사실상 유일한 선택지가 된다.

## 최소 구현 예시

우선순위 클래스를 둔 토큰 버킷은 생각보다 단순하게 시작할 수 있다.

```python
import time
from dataclasses import dataclass

@dataclass
class Bucket:
    capacity: int
    tokens: float
    refill_per_sec: float
    last_refill: float

    def refill(self):
        now = time.time()
        elapsed = now - self.last_refill
        self.tokens = min(self.capacity, self.tokens + elapsed * self.refill_per_sec)
        self.last_refill = now

class PriorityScheduler:
    def __init__(self, shared_capacity: int, refill_per_sec: float):
        self.shared = Bucket(shared_capacity, shared_capacity, refill_per_sec, time.time())
        self.background_reserve_ratio = 0.3  # 백그라운드가 쓸 수 있는 상한 비율

    def try_consume(self, cost: int, priority: str) -> bool:
        self.shared.refill()
        if priority == "interactive":
            if self.shared.tokens >= cost:
                self.shared.tokens -= cost
                return True
            return False
        # background: 공유 풀의 일정 비율 이상은 건드리지 않는다
        reserved_floor = self.shared.capacity * (1 - self.background_reserve_ratio)
        if self.shared.tokens - cost >= self.shared.capacity - reserved_floor:
            self.shared.tokens -= cost
            return True
        return False
```

실제 프로덕션에서는 이 위에 "백그라운드가 N회 연속 거절당하면 다음 폴링까지의 간격을 지수적으로 늘린다"는 적응형 로직을 얹는다. Claude Duet이 몇 시간 간격으로만 점검을 도는 것도 같은 맥락이다 — 매 분마다 확인하는 대신 간격을 넓혀서 공유 자원에 대한 압박 자체를 구조적으로 줄인 것이다.

## 실무에서 막히는 지점

- **우선순위 태그가 호출 경로 끝까지 전달되는가.** 백그라운드 작업이 내부적으로 서브 에이전트를 또 호출하면, 그 서브 호출에도 `priority=background` 태그가 전파돼야 한다. 중간에 태그가 끊기면 서브 호출이 interactive 취급을 받아 쿼터를 또 깎아먹는다.
- **거절과 지연을 구분해야 한다.** 백그라운드 작업이 거절당했을 때 바로 재시도하면 의미가 없다. 다음 정기 폴링까지 미루는 "조용한 실패"로 처리해야 사용자가 체감하는 혼란이 없다.
- **사용자에게 잔여 쿼터를 노출할지 결정한다.** Claude Duet처럼 플랜 한도를 공유한다면, 설정 화면에 "백그라운드 작업이 이번 주 한도의 몇 %를 썼는지"를 보여주는 것만으로 문의가 크게 줄어든다.

## 진행 순서

1. 기존 호출 경로에 `interactive` / `background` 태그부터 심는다. 스케줄링 로직보다 이 계측이 먼저다.
2. 공유 토큰 버킷에 백그라운드 상한 비율을 두는 가장 단순한 버전부터 배포하고, 실제 트래픽에서 대화형 지연이 늘어나는지 관찰한다.
3. 의도적으로 백그라운드 작업을 폭주시켜 대화형 세션의 체감 지연이 실제로 영향받지 않는지 부하 테스트로 검증한다.
4. 마지막으로 사용자 대상 쿼터 노출 UI를 붙인다. 이건 스케줄러가 안정된 뒤에 해도 늦지 않다.

## 마무리

- 상시 에이전트와 대화형 세션이 같은 사용량 풀을 쓴다면, 우선순위 스케줄링은 선택이 아니라 필수다.
- 비대칭이 핵심이다 — 백그라운드는 대화형을 절대 침범하지 않고, 대화형이 밀리면 백그라운드가 즉시 양보한다.
- 폴링 간격을 적응형으로 넓히는 것만으로도 공유 자원에 대한 구조적 압박을 크게 줄일 수 있다.

## 참고 자료

- [Introducing Claude Duet](https://claude.com/blog/claude-duet)
- [Anthropic Help Center — About Team and Enterprise plan usage](https://support.claude.com/en/articles/9267304-about-team-and-enterprise-plan-usage)
- [Anthropic — Higher usage limits for Claude](https://www.anthropic.com/news/higher-limits-spacex)
