---
layout: single
title: "\"우리 추론 서버, 그냥 로드밸런서 뒤에 여러 대 세워주세요\"가 안 통하는 이유 — Gateway API Inference Extension의 추론 인지 라우팅 설계"
date: 2026-12-03 12:40:00 +0530
categories: system-design
tags: ["kubernetes", "inference gateway", "로드밸런싱", "vllm", "추론아키텍처"]
toc: true
toc_sticky: true
excerpt: "'모델 서버 여러 대 띄웠으니 로드밸런서로 트래픽만 분산해주세요'라는 요구는 자체 호스팅 LLM 추론에서는 틀린 가정에서 출발한다. 요청마다 비용이 다르고(KV 캐시 적중 여부, LoRA 어댑터) 라운드로빈 L7 로드밸런서가 이걸 모르기 때문이다. Kubernetes SIG가 만든 Gateway API Inference Extension의 InferencePool·InferenceModel이 이 문제를 어떻게 다시 설계하는지, 언제 일반 로드밸런서로 충분한지 정리했다."
---

## 왜 지금 이 판단이 필요한가

"자체 호스팅한 LLM 추론 서버, vLLM 파드 여러 개 띄웠으니까 로드밸런서로 트래픽만 잘 분산해주세요." 사내 모델을 직접 서빙하기 시작한 팀이 인프라팀에 흔히 전달하는 요구다. 이 말은 자연스럽게 들리지만, 전제 자체가 일반 웹 서비스의 가정을 그대로 가져온 것이다 — HTTP 요청은 대체로 비용이 비슷하니 라운드로빈이나 최소 연결(least connection) 알고리즘이면 충분하다는 가정이다.

LLM 추론 서버에서는 이 가정이 깨진다. 같은 모델을 서빙하는 두 파드라도, 요청이 이전 요청과 같은 프리픽스(prefix)를 공유해 KV 캐시가 이미 올라가 있는 파드로 가느냐 아니냐에 따라 처리 비용이 몇 배씩 차이 난다. 여러 LoRA 어댑터를 붙여 한 베이스 모델로 여러 용도를 서빙한다면, 지금 요청에 맞는 어댑터가 이미 로드된 파드로 보내느냐가 지연시간을 좌우한다. 일반 L4/L7 로드밸런서는 이런 "모델 수준 상태"를 전혀 모른다. Kubernetes SIG가 밀고 있는 **Gateway API Inference Extension**은 이 간극을 메우려고 만들어진 전용 확장이다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2026-12-03-k8s-gateway-api-inference-extension-routing-design-1.svg" alt="클라이언트 요청이 일반 Ingress 라운드로빈 경로와 InferencePool 엔드포인트 피커 경로로 갈라져 각각 vLLM 파드에 도달하는 구조를 대비한 구조도" style="width:100%;">

요청이 들어오는 입구는 같다 — 클라이언트가 추론 API를 호출한다. 기존 Ingress·Service 경로에서는 kube-proxy나 L7 로드밸런서가 등록된 파드 중 하나를 라운드로빈이나 최소 연결 기준으로 고른다. 이 선택 로직은 파드 내부에서 지금 어떤 요청이 처리 중인지, KV 캐시에 무엇이 올라가 있는지 전혀 알지 못한 채 이뤄진다.

Gateway API Inference Extension은 이 선택 지점에 새 CRD 두 개를 끼워 넣는다 — 추론 서버 파드 묶음을 가리키는 `InferencePool`과, 그 안에서 서빙되는 개별 모델(베이스 모델 또는 LoRA 어댑터)을 가리키는 `InferenceModel`이다. 요청은 일반 로드밸런서처럼 바로 파드로 가지 않고, "엔드포인트 피커(endpoint picker)"라는 확장 지점을 거친다. 이 피커가 각 파드의 큐 길이, KV 캐시 상태, 로드된 LoRA 어댑터 같은 실시간 신호를 보고 요청을 보낼 파드를 고른다 — 즉 로드밸런싱 결정이 네트워크 계층에서 모델 서빙 계층으로 한 단계 내려온 것이다.

## 선택의 트레이드오프

| 기준 | 일반 L4/L7 로드밸런서 | Gateway API Inference Extension |
|---|---|---|
| 라우팅 기준 | 연결 수·라운드로빈(요청 내용 무관) | KV 캐시 적중률·LoRA 어댑터·큐 길이 |
| 적합한 워크로드 | 요청 비용이 균일한 일반 API | 긴 공유 프리픽스, 다중 LoRA 서빙 |
| 구축·운영 복잡도 | 낮음 — 기존 Ingress/Service로 충분 | 높음 — CRD·엔드포인트 피커 운영 필요 |
| GPU 비용 효율 | 캐시 적중을 고려하지 않아 낭비 발생 | 캐시 지역성 활용으로 처리량 개선 |
| 생태계 성숙도 | 안정적, 표준 | 2026년 기준 GA 이전, 빠르게 변화 중 |
| 구현체 선택지 | 어떤 Ingress 컨트롤러든 무방 | GKE Inference Gateway, NGINX Gateway Fabric 등 제한적 |

표에서 가장 먼저 봐야 할 줄은 "적합한 워크로드"다. 트래픽이 적고 LoRA 어댑터 없이 모델 하나만 서빙한다면, 일반 로드밸런서와 수평 확장만으로도 충분하다. 반대로 고객사별 LoRA 어댑터를 수십 개 얹어 한 클러스터에서 서빙하거나, 긴 시스템 프롬프트를 공유하는 요청이 많다면 캐시 지역성을 무시하는 라운드로빈은 같은 GPU 자원으로 더 적은 처리량을 내는 구조적 손해로 이어진다. 다만 이 확장은 2026년 말 기준으로도 아직 GA 이전 단계이고 구현체가 특정 벤더(GKE, NGINX Gateway Fabric 등)에 쏠려 있으므로, 표준이 완전히 굳기 전에 깊이 결합하는 리스크도 함께 판단해야 한다.

## 실제 프로젝트 진행 순서

1. **먼저 캐시 적중률과 큐 대기 시간을 지금 스택에서 측정한다.** 일반 로드밸런서로 운영 중인 현재 상태에서 파드별 KV 캐시 재사용률이 실제로 얼마나 낮은지 숫자로 확인하지 않으면, 이 확장이 풀어줄 문제가 실제로 있는지 알 수 없다.
2. **작은 InferencePool 하나로 파일럿을 시작한다.** 전체 서빙 트래픽을 한 번에 옮기지 않고, 트래픽이 적은 모델 하나에 InferencePool·InferenceModel을 먼저 적용해 엔드포인트 피커의 동작을 관찰한다.
3. **구현체를 먼저 고정한다.** GKE Inference Gateway처럼 관리형으로 쓸지, NGINX Gateway Fabric 같은 자체 호스팅 구현체를 쓸지에 따라 운영 부담과 기능 범위가 크게 달라지므로, CRD를 작성하기 전에 이 선택부터 끝낸다.
4. **기존 Ingress 경로를 당장 걷어내지 않는다.** 엔드포인트 피커 장애 시 일반 경로로 되돌아갈 수 있는 폴백을 먼저 확보한 뒤에 트래픽 비중을 단계적으로 옮긴다.

## InferencePool·InferenceModel 정의 예시

```yaml
apiVersion: inference.networking.k8s.io/v1alpha2
kind: InferencePool
metadata:
  name: llama-serving-pool
spec:
  selector:
    app: vllm-llama
  targetPortNumber: 8000
  extensionRef:
    name: endpoint-picker-service

---
apiVersion: inference.networking.k8s.io/v1alpha2
kind: InferenceModel
metadata:
  name: support-bot-lora
spec:
  modelName: support-bot-v3        # 클라이언트가 요청하는 모델/어댑터 이름
  poolRef:
    name: llama-serving-pool
  criticality: Standard
```

## 실무 포인트 / 주의사항

- **"무조건 도입"이 아니라 측정부터다.** 캐시 적중률이 이미 낮게 유지되는 구조(요청마다 완전히 다른 프롬프트)라면 이 확장이 주는 이득이 거의 없을 수 있다.
- **관리형 구현체와 자체 구축의 운영 부담 차이를 먼저 비교한다.** GKE Inference Gateway처럼 클라우드 벤더가 llm-d 라우터를 관리형으로 제공하는 경우와, NGINX Gateway Fabric을 직접 운영하는 경우는 장애 대응 책임 소재부터 다르다.
- **스펙이 아직 변동 중이라는 점을 운영 문서에 명시한다.** CRD 버전이나 필드가 바뀔 수 있으므로, 이 확장에 의존하는 매니페스트는 버전 핀을 명확히 하고 업그레이드 시 변경 로그를 반드시 확인하는 절차를 둬야 한다.

## 마무리 요약

- LLM 추론 서버는 요청마다 처리 비용이 다르기 때문에, 요청 내용을 모르는 일반 L4/L7 로드밸런서로는 GPU 자원을 구조적으로 낭비하게 된다.
- Gateway API Inference Extension은 InferencePool·InferenceModel CRD와 엔드포인트 피커로 KV 캐시 지역성·LoRA 어댑터 상태를 반영한 라우팅을 가능하게 하지만, 트래픽이 적거나 캐시 재사용이 낮은 워크로드에서는 이득이 작다.
- 도입은 전체 트래픽 이전이 아니라 현재 캐시 적중률 측정 → 작은 파일럿 → 구현체 선택 → 폴백 확보의 순서로, 아직 GA 이전 단계라는 점을 감안해 단계적으로 진행해야 한다.

## 참고 자료

- [Introducing Gateway API Inference Extension — Kubernetes Blog](https://kubernetes.io/blog/2025/06/05/introducing-gateway-api-inference-extension/)
- [Gateway API Inference Extension — GitHub](https://github.com/kubernetes-sigs/gateway-api-inference-extension)
- [About GKE Inference Gateway powered by llm-d — Google Cloud Docs](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-gke-inference-gateway)
