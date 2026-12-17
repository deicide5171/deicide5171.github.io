---
layout: single
title: "\"프로덕션 에이전트 파이프라인에 LangGraph 0.4를 쓰고 있었는데요\" — LangChain·LangGraph 레거시 메인터넌스 종료가 묻는 마이그레이션 판단"
date: 2026-12-17 12:50:00 +0530
categories: ai
tags: ["langchain", "langgraph", "agent-framework", "migration", "llm-agent"]
toc: true
toc_sticky: true
excerpt: "LangChain 0.3·LangGraph 0.4의 공식 메인터넌스가 2026년 12월로 끝나면서, 이 위에 올려둔 프로덕션 에이전트 파이프라인을 1.0으로 옮길지 다른 프레임워크로 갈아탈지 실제로 결정해야 하는 조직이 많아졌다. create_react_agent 폐기 하나만 봐도 단순 버전업이 아니다."
---

## 왜 지금 이 판단이 필요한가

"에이전트 기능 자체는 잘 돌아가는데요, 프레임워크만 보안 패치가 끊긴다고요?" 1~2년 전 LangChain·LangGraph로 에이전트 파이프라인을 짜 둔 조직이라면 지금 이 질문과 마주친다. LangChain의 공식 릴리스 정책은 0.3 계열과 LangGraph 0.4 계열을 메인터넌스 모드로 분류하고, 지원 종료 시점을 2026년 12월로 못 박아 뒀다. 메인터넌스 모드 동안에는 보안 패치와 치명적 버그 수정만 들어가고 신규 기능은 없다가, 이 시점을 지나면 그마저도 멈춘다. "일단 돌아가니 그대로 둔다"가 통하던 시기가 끝나는 것이다.

문제는 이게 라이브러리 버전 하나 올리는 일이 아니라는 데 있다. LangChain·LangGraph 1.0은 안정성을 공식 약속하며 나온 LTS 라인이지만, 그 안정성을 얻기 위해 0.x 시절의 핵심 진입점을 갈아엎었다. 특히 가장 널리 쓰이던 `create_react_agent` prebuilt가 LangGraph v1에서 공식적으로 폐기(deprecated)되고, 대신 LangChain 쪽의 `create_agent`로 옮겨가라고 안내한다. 에이전트를 만드는 표준 진입점 자체가 바뀌는 셈이라, "메인터넌스 끝나기 전에 버전만 맞추면 된다"는 가정이 먼저 깨진다.

## 에이전트 프레임워크가 전체 시스템에서 서 있는 자리

<img src="/assets/images/posts/2026-12-17-langchain-langgraph-eol-migration-decision-1.svg" alt="LLM 프로바이더부터 에이전트 프레임워크, 오케스트레이션 레이어, 서빙 API까지의 구조" style="width:100%;">

에이전트 프레임워크는 스택의 중간 허리에 있다. 아래에는 LLM 프로바이더 API(Anthropic·OpenAI·오픈소스 모델 서빙)가 있고, 그 위에서 프레임워크가 프롬프트 조립·도구 호출·상태 관리·미들웨어를 담당한다. 그 위에는 이걸 실제 서비스로 내보내는 서빙 레이어(API 서버, 큐, 체크포인터)가 있고, 맨 위에는 운영팀이 보는 관측·평가 도구가 붙는다. 프레임워크를 바꾼다는 건 허리를 갈아 끼우는 일이라, 위아래 레이어와 맺은 계약(도구 호출 시그니처, 상태 스키마, 스트리밍 이벤트 포맷)이 전부 영향을 받는다. 이번 전환에서 특히 주목해야 할 지점은 동적 모델 선택 로직이다. 0.x에서는 `model` 파라미터에 콜러블을 넘겨 런타임에 모델을 바꾸는 패턴이 흔했는데, 1.0에서는 이 책임이 전부 미들웨어 인터페이스로 옮겨갔다. 따라서 모델 선택을 분기하던 코드가 있다면 그 자체를 미들웨어로 다시 짜야 한다.

## 선택지와 트레이드오프

| 선택지 | 강점 | 약점 | 적합한 경우 |
|---|---|---|---|
| LangChain 1.0 / LangGraph 1.0으로 전환 | 기존 코드 재사용 폭이 크고 생태계·문서가 가장 두꺼움 | `create_agent` 미들웨어 패턴 학습, Python 3.10+ 강제 | 이미 LangGraph 기반 체크포인터·그래프 구조에 깊이 투자했을 때 |
| 메인터넌스 종료 이후에도 0.x 유지(버전 고정) | 당장 코드 변경 없음, 단기 비용 최소 | 보안 패치 중단, 의존성(모델 SDK) 최신화 시 호환성 리스크 누적 | 단종 예정 PoC거나 수개월 내 퇴역 확정인 파이프라인일 때 |
| 타 프레임워크로 전면 이전(Microsoft Agent Framework, Vercel eve 등) | 프레임워크 락인 자체를 끊어내는 기회 | 그래프·체크포인터·도구 호출 로직 전부 재작성 | 애초에 LangGraph 특화 기능(서브그래프, 체크포인터 영속화)을 깊이 안 썼을 때 |
| 프레임워크 없이 직접 구현으로 축소 | 의존성 리스크 자체를 제거 | 재시도·스트리밍·상태 관리를 전부 직접 유지보수 | 에이전트 로직이 단순해 프레임워크 오버헤드가 더 클 때 |

핵심 질문은 "LangGraph의 그래프·체크포인터·서브그래프 기능에 얼마나 깊이 의존하고 있는가"다. 단순히 도구 호출 루프 정도만 쓰고 있었다면 타 프레임워크나 직접 구현으로 전환하는 비용이 생각보다 낮을 수 있다. 반대로 장기 실행 상태를 체크포인터에 영속화하고 서브그래프로 작업을 분기해 온 파이프라인이라면, 1.0으로의 전환이 가장 현실적인 선택지다.

## 적용 예시

```python
# Before (0.x, LangGraph prebuilt)
from langgraph.prebuilt import create_react_agent

agent = create_react_agent(
    model=select_model,  # 콜러블로 런타임 모델 분기
    tools=tools,
    prompt="너는 ...",
)

# After (1.0, LangChain create_agent + 미들웨어)
from langchain.agents import create_agent
from langchain.agents.middleware import ModelSelectorMiddleware

agent = create_agent(
    model="anthropic:claude-sonnet-5",
    tools=tools,
    system_prompt="너는 ...",
    middleware=[ModelSelectorMiddleware(select_model)],
)
```

```text
# 전환 전 점검 체크리스트
1. Python 런타임 버전 확인 — 1.0 전체가 Python 3.10+ 요구
2. create_react_agent, 동적 model 콜러블 사용 지점 전수 조사
3. 커스텀 체크포인터/서브그래프가 v1 스트리밍 이벤트 포맷과 호환되는지 스테이징에서 검증
4. 프롬프트 평가 스위트로 마이그레이션 전후 응답 품질 회귀 비교
```

## 실무 포인트

가장 흔한 실수는 "마이그레이션 가이드대로 import 경로만 바꾸면 끝"이라고 가정하는 것이다. `prompt` 파라미터가 `system_prompt`로 이름이 바뀐 것처럼 겉보기엔 사소해 보이는 변경도 전체 코드베이스에서 일관되게 반영하지 않으면 런타임에야 발견된다. 또한 LangChain 측은 "1.0부터는 2.0 전까지 파괴적 변경 없음"을 공식 약속했지만, 이는 앞으로의 안정성이지 지금의 전환 비용을 없애주지 않는다. 전환 자체는 한 번에 몰아서 하지 말고, 신규 기능 개발 브랜치부터 1.0으로 먼저 올리고 검증한 뒤 레거시 파이프라인을 순차적으로 옮기는 편이 리스크를 줄인다.

## 실제 프로젝트 진행 순서

1. 현재 파이프라인이 LangGraph의 그래프·체크포인터·서브그래프에 얼마나 깊이 의존하는지 목록화한다.
2. Python 버전, `create_react_agent` 호출 지점, 동적 모델 선택 콜러블을 코드 전수 검색으로 찾는다.
3. 신규 기능 브랜치부터 1.0으로 올려 미들웨어 패턴에 익숙해진다.
4. 기존 프롬프트 평가 스위트로 1.0 전환 전후 응답 품질·지연 시간을 비교한다.
5. 영향도가 큰 파이프라인부터 역순으로(가장 단순한 것부터) 순차 전환하고, 메인터넌스 종료 시점 전까지 완료 목표를 역산한다.

## 마무리 요약

- LangChain 0.3·LangGraph 0.4의 메인터넌스 종료는 단순 버전업이 아니라 에이전트 진입점(`create_react_agent` → `create_agent`)과 모델 선택 구조(미들웨어화)가 바뀌는 전환이다.
- 판단 기준은 "그래프·체크포인터 기능에 얼마나 의존하는가"이지 "어느 프레임워크가 더 좋은가"가 아니다.
- 신규 기능부터 1.0으로 올려 익숙해진 뒤 레거시 파이프라인을 순차 전환하는 편이 전체 리스크를 낮춘다.

## 참고 자료

- [LangChain v1 Migration Guide](https://docs.langchain.com/oss/python/migrate/langchain-v1)
- [LangGraph v1 Migration Guide](https://docs.langchain.com/oss/python/migrate/langgraph-v1)
- [LangChain/LangGraph 1.0 Announcement](https://www.langchain.com/blog/langchain-langgraph-1dot0)
