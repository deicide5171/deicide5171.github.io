---
layout: single
title: "\"프롬프트가 데이터센터 밖으로 한 발짝도 나가면 안 됩니다\" — AWS AI Factories로 Claude를 온프레미스에 놓는다는 것의 실체"
date: 2026-12-06 12:50:00 +0530
categories: ai
tags: ["aws", "anthropic", "온프레미스", "데이터주권", "에이전트인프라"]
toc: true
toc_sticky: true
excerpt: "2026년 12월 1일 AWS re:Invent에서 AWS와 Anthropic이 Claude를 고객 데이터센터 안에서 직접 구동하는 AI Factories를 공개했다. Nitro v7 격리로 모델 제공자도 AWS 자신도 프롬프트를 볼 수 없다고 주장하는 이 구조가 기존 VPC 경유 접근과 실제로 무엇이 다른지, 온프레미스를 선택할 때 치러야 하는 트레이드오프를 정리했다."
---

## 왜 지금 이 판단이 필요한가

"저희 쪽 규제 때문에 프롬프트가 해외 리전으로 단 한 바이트도 나가면 안 됩니다. 그래도 최신 Claude 모델은 쓰고 싶어요." 금융·공공·의료 분야 고객을 상대하다 보면 이 요구는 더 이상 예외가 아니라 기본값에 가까워지고 있다. 지금까지 이 요구에 대한 답은 세 가지뿐이었다 — 국내 리전의 Bedrock을 쓰거나, PrivateLink로 트래픽을 감추거나, 아니면 자체 호스팅 오픈소스 모델로 타협하거나. 셋 다 "그래도 결국 AWS 리전 어딘가를 거친다"거나 "최신 프런티어 모델 성능은 포기한다"는 전제를 깔고 있었다.

2026년 12월 1일 re:Invent에서 AWS와 Anthropic이 공개한 **AI Factories**는 이 전제 자체를 바꾼다. 고객이 자기 데이터센터의 공간과 전력만 제공하면, AWS가 Trainium 가속기와 NVIDIA GPU로 구성된 전용 하드웨어를 그 안에 직접 설치·운영하고, 그 위에서 Claude Opus·Sonnet·Haiku가 완전히 고객 시설 내부에서 추론을 수행한다. 여기에 더해 고객 인프라 안에서 Claude 에이전트를 직접 구동하는 **Managed Agents for Bedrock**도 함께 프리뷰로 공개됐다. "온프레미스에 최신 모델을 놓아주세요"라는 요구가 이제 가상의 시나리오가 아니라 실제 구매 가능한 선택지가 된 것이다. 문제는 이게 기존 VPC 경유 접근과 뭐가 다르고, 언제 이 비용과 복잡도를 감수할 가치가 있는가다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2026-12-06-aws-ai-factories-claude-onpremises-isolation-design-1.svg" alt="일반 Bedrock API 호출, PrivateLink 경유, AI Factories 온프레미스 세 가지 경로에서 프롬프트가 지나가는 경계가 어떻게 다른지 비교하는 구조도" style="width:100%;">

기존 두 경로는 결국 같은 곳에서 갈린다 — 요청이 사내망을 떠나 AWS가 운영하는 물리 시설(퍼블릭 리전이든 PrivateLink 전용 엔드포인트든)까지 도달해야 모델을 만난다. PrivateLink는 인터넷 구간을 감추고 트래픽을 사설망처럼 보이게 할 뿐, 프롬프트가 물리적으로 고객 건물 밖으로 나간다는 사실 자체는 바뀌지 않는다.

AI Factories는 이 경계를 고객의 건물 안으로 통째로 옮긴다. 전용 랙이 고객 데이터센터에 물리적으로 설치되고, 추론은 그 랙 안에서 끝난다. 이걸 가능하게 하는 핵심이 새 버전의 Nitro 하드웨어인 **Nitro v7**이다 — 모델 가중치와 추론 연산을 암호화된 엔클레이브 안에 가둬, 모델 제공자(Anthropic)도 AWS 운영자 자신도 고객의 프롬프트·출력·업로드 데이터에 접근할 수 없다고 주장한다. 이 위에 얹히는 **Managed Agents for Bedrock**은 에이전트 오케스트레이션 자체도 고객 인프라 안에서 돌게 해, "추론은 온프레미스인데 에이전트 상태 관리는 클라우드"라는 어정쩡한 분리를 없앤다.

## 선택의 트레이드오프

| 기준 | 퍼블릭 Bedrock API | PrivateLink 경유 Bedrock | AI Factories 온프레미스 | 자체 오픈소스 모델 |
|---|---|---|---|---|
| 데이터 물리적 위치 | AWS 리전 | AWS 리전(사설 경로) | 고객 데이터센터 내부 | 고객 데이터센터 내부 |
| 모델 성능 | 최신 Claude 그대로 | 최신 Claude 그대로 | 최신 Claude 그대로 | 자체 파인튜닝·오픈모델 한계 |
| 초기 비용 | 사실상 없음(사용량 과금) | 낮음 | 매우 높음(전용 하드웨어·공간·전력) | 높음(GPU 구매·운영 인력) |
| 모델 업데이트 주기 | 즉시 반영 | 즉시 반영 | AWS 출하 주기에 종속, 지연 가능 | 전적으로 자체 통제 |
| 운영 부담 | AWS 전담 | AWS 전담 | AWS가 설치·운영하지만 공간·전력은 고객 | 고객이 전부 운영 |
| 격리 증명 책임 | AWS 신뢰 | AWS 신뢰 | Nitro v7 격리 주장을 고객이 직접 검증해야 함 | 고객이 스스로 설계 |

핵심 분기점은 "모델 제공자도 접근할 수 없어야 한다"는 요구가 **진짜로** 있는가다. 단순히 "리전을 국내로 한정하면 된다"는 수준의 규제라면 PrivateLink 경유로 충분하고, AI Factories의 전용 하드웨어 투자는 과잉이다. 반대로 프롬프트의 물리적 소재지 자체가 감사 대상이거나, 클라우드 사업자조차 신뢰 당사자에서 제외해야 하는 규제(국방·일부 금융 규제)라면 AI Factories가 유일하게 "최신 프런티어 모델 성능을 포기하지 않는" 선택지가 된다. 단, 이 선택은 모델 업데이트가 AWS의 하드웨어 출하·설치 주기에 묶인다는 대가를 치른다 — 퍼블릭 API라면 다음 날 쓸 수 있는 모델 개선이 온프레미스에서는 분기 단위로 지연될 수 있다.

## 실제 프로젝트 진행 순서

1. **규제 요구사항을 "리전 제한"과 "제공자 접근 금지"로 먼저 분리한다.** 대부분의 요구는 전자이고, 이 경우 PrivateLink만으로 끝난다. AI Factories는 후자가 명확히 확인될 때만 검토 대상에 올린다.
2. **Nitro v7의 격리 주장을 제3자 검증 가능한 수준으로 확인한다.** "접근할 수 없다"는 벤더 설명을 그대로 수용하지 말고, 감사 인증(SOC 2 등)과 레퍼런스 고객(Akbank·Petrobras 등 공개된 초기 도입 사례)의 실제 검증 범위를 확인한다.
3. **공간·전력·용량을 먼저 산정한다.** Trainium·NVIDIA GPU 전용 랙이 요구하는 전력·냉각·물리 보안 요건은 일반 서버실 증설과 다르다 — 시설팀과의 조율이 소프트웨어 설계보다 먼저 선행돼야 한다.
4. **Managed Agents는 프리뷰임을 전제하고 파일럿 워크로드부터 올린다.** 전사 핵심 업무를 바로 얹지 말고, 격리 요구가 가장 엄격한 단일 워크로드 하나로 먼저 검증한다.
5. **모델 업데이트 지연을 감수할 SLA를 사전에 합의한다.** 온프레미스를 택하는 순간, "최신 모델을 바로 쓸 수 없을 수도 있다"는 조건을 비즈니스 측과 먼저 합의해야 나중에 기대와 현실의 괴리가 생기지 않는다.

## 배치 결정 체크리스트 예시

```yaml
# 내부 아키텍처 리뷰용 결정 체크리스트 (예시)
deployment_decision:
  requirement: "regulator requires provider itself cannot access prompts"
  candidates:
    - name: public_bedrock_api
      meets_requirement: false
      reason: "AWS 리전을 경유하며 제공자 접근 배제 불가"
    - name: privatelink_bedrock
      meets_requirement: false
      reason: "경로만 사설화, 물리적 소재지는 AWS 리전"
    - name: ai_factories_onprem
      meets_requirement: true
      reason: "Nitro v7 엔클레이브로 제공자·AWS 접근 자체를 차단한다고 주장"
      follow_up:
        - "SOC 2 등 제3자 인증 범위 확인"
        - "전력·공간·물리보안 요건 시설팀과 조율"
        - "모델 업데이트 지연 SLA 사전 합의"
    - name: self_hosted_oss_model
      meets_requirement: true
      reason: "완전 자체 통제, 단 프런티어 성능 포기"
  decision: pilot_on ai_factories_onprem
```

## 실무 포인트 / 주의사항

- **"격리됐다"는 주장과 "검증 가능하다"는 사실을 구분한다.** Nitro v7의 엔클레이브 설계는 AWS의 자체 설명이며, 실제 감사·인증 문서로 확인되기 전까지는 영업 자료 수준으로 다뤄야 한다.
- **Claude Fable 등 일부 모델은 국가별 가용성이 다르다.** 전사 표준 모델을 아직 확정하지 않았다면, 온프레미스 도입 전에 도입하려는 국가에서 그 모델이 실제로 서비스되는지부터 확인한다.
- **전용 하드웨어 투자는 되돌리기 어렵다.** 공간·전력 계약과 하드웨어 설치가 끝난 뒤 요구사항이 바뀌면(예: 규제가 완화되거나 다른 모델 제공자로 전환해야 하면) 전환 비용이 소프트웨어 설계 변경보다 훨씬 크다는 점을 미리 의사결정권자에게 알려야 한다.

## 마무리 요약

- AI Factories는 "프롬프트의 물리적 위치"와 "모델 제공자 접근 가능 여부"를 기존 PrivateLink로는 풀 수 없던 수준까지 끌어내려 고객 데이터센터 안으로 옮긴 구조다.
- 선택 기준은 규제가 "리전 제한"인지 "제공자 접근 금지"인지를 먼저 가르는 데 있다 — 전자라면 PrivateLink로 충분하고 전용 하드웨어 투자는 과잉이다.
- 도입 순서는 요구사항 분리 → 격리 주장의 제3자 검증 → 공간·전력 산정 → 파일럿 워크로드 → 모델 업데이트 지연 SLA 합의 순으로 진행해야 되돌리기 어려운 투자 실수를 피할 수 있다.

## 참고 자료

- [AWS and Anthropic bring Claude on-premises via AI Factories — AWS News](https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents)
- [Claude in AWS AI Factories — Anthropic](https://ai-tldr.dev/releases/anthropic-claude-aws-ai-factories/)
- [AWS re:Invent 2026 announcements — AWS Builder Center](https://builder.aws.com/content/3MoX4km30yIhiTVcOq8uGzH5Qbf/my-favorite-launches-of-aws-reinvent-2026)
