---
layout: single
title: "같은 Cesium ion 데이터인데 — 브라우저냐 게임엔진이냐, 지리공간 디지털 트윈의 렌더링 스택 선택"
date: 2026-12-31 12:45:00 +0530
categories: gis
tags: ["cesium", "cesiumjs", "unreal", "unity", "디지털트윈"]
toc: true
toc_sticky: true
excerpt: "'도시 디지털 트윈을 만들어 주세요'라는 요구 하나가 CesiumJS·Cesium for Unreal·Cesium for Unity·Cesium for Omniverse 중 전혀 다른 선택으로 번역된다. 2026년 12월 Cesium for Unreal 2.32·Unity 1.27이 나오고 ion이 네 플랫폼에 동시에 3D Tiles 2.0을 내보내기 시작한 지금, 같은 데이터를 어느 클라이언트 스택에 올릴지 판단하는 기준을 정리했다."
---

## 왜 지금 이 이야기인가

"지리공간 데이터로 디지털 트윈 만들어 주세요"라는 요구는 겉으로는 하나의 문장이지만, 실제
구현 단계에서는 완전히 다른 네 갈래 길로 갈린다. Cesium 생태계 자체가 이 갈림을 공식
구조로 인정하고 있다. 2026년 12월 4일 Cesium은 월간 릴리스 요약에서 Cesium for Unreal
v2.32.0과 Cesium for Unity v1.27.0을 동시에 발표했고, 두 플러그인 모두 핵심 엔진인
cesium-native를 v0.66에서 v0.67로 끌어올렸다. 같은 발표에서 더 중요한 변화도 나왔다 —
Cesium ion이 이제 CesiumJS·Cesium for Unreal·Cesium for Unity·Cesium for Omniverse
네 플랫폼 모두에 **3D Tiles 2.0** 출력을 지원한다는 것이다. 즉 데이터를 올리는 저장소는
하나(ion)인데, 그걸 내려받아 그리는 클라이언트는 넷으로 갈라져 있고, 그 넷은 서로 다른
언어·배포 방식·팀 역량을 요구한다.

이 블로그는 지금까지 three.js+OpenLayers 수동 합성과 Giro3D·iTowns 같은 전용 프레임워크
사이의 선택, 그리고 Google Photorealistic 3D Tiles를 Cesium ion에 들일지 말지의 라이선스
판단을 다뤘다. 이번엔 한 단계 더 앞선 질문이다 — **애초에 브라우저로 보여줄 것인가, 게임
엔진으로 보여줄 것인가.** 이 선택이 틀리면 뒤에 오는 프레임워크·라이선스 논의 자체가
무의미해진다.

## 요구사항이 번역되는 지점

"도시 전체를 3D로 보여주세요"라는 말을 듣고 바로 CesiumJS부터 떠올리면 절반만 맞다.
실제로는 요구사항 뒤에 숨은 조건이 플랫폼을 가른다.

1. **"아무나 링크만 눌러서 바로 보게 해주세요"** — 설치나 다운로드 없이 URL 하나로
   접속해야 한다는 조건이면 브라우저 기반인 CesiumJS 외에는 사실상 선택지가 없다.
2. **"침수·화재 확산을 물리적으로 정밀하게 시뮬레이션하고 체험하게 해주세요"** — 유체
   역학이나 VR/XR 몰입 체험까지 들어가면, 브라우저 WebGL의 한계를 넘는 게임 엔진(Cesium
   for Unreal)이 필요해진다.
3. **"여러 부서가 각자 다른 운영체제에서 쓰는 사내 도구로 만들어 주세요"** — 크로스플랫폼
   배포가 핵심이면 Cesium for Unity 쪽이 빌드 파이프라인 관리가 수월하다.
4. **"공장 설비 BIM/CAD 데이터와 엔지니어링 협업 도구에서 같이 보게 해주세요"** — USD
   생태계와 연동이 전제라면 Cesium for Omniverse가 자연스러운 선택이 된다.

같은 "3D로 보여주세요"라도 접속 장벽, 시뮬레이션 정밀도, 배포 대상, 협업 생태계라는
네 축 중 무엇이 우선인지에 따라 답이 갈린다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2026-12-31-cesium-web-vs-game-engine-rendering-stack-decision-post-1.svg" alt="Cesium ion 데이터가 네 클라이언트로 갈라지는 구조도" style="width:100%;">

구조는 하나의 저장소에서 네 개의 서로 다른 소비자로 갈라지는 팬아웃(fan-out) 형태다.
Cesium ion이 원본 지형·영상·3D Tiles 데이터를 호스팅하고 타일링하면, 각 클라이언트는
이 데이터를 자신의 렌더링 파이프라인에 맞게 스트리밍해 그린다. 중요한 건 이 네 소비자가
**같은 포맷 지원 수준을 공유하지 않는다**는 점이다. ion이 3D Tiles 2.0을 내보내기
시작했다고 해서 모든 클라이언트가 즉시 그걸 완전히 그릴 수 있는 건 아니다. cesium-native가
엔진별 플러그인 릴리스에 묶여 움직이기 때문에(이번 0.66→0.67 업데이트처럼), 신규 포맷의
실제 지원 성숙도는 클라이언트마다 따로 확인해야 한다.

```csharp
// Cesium for Unity — ion 자산을 CesiumTileset 컴포넌트로 불러오는 설정 예
var tileset = gameObject.AddComponent<Cesium3DTileset>();
tileset.ionAssetID = 123456;      // CesiumJS와 동일한 ion 자산 ID를 그대로 재사용
tileset.ionAccessToken = ionToken; // 플랫폼이 달라도 데이터 소스는 공유된다
```

## 선택의 트레이드오프

| 스택 | 접근성 | 강점 | 비용 / 한계 |
|---|---|---|---|
| CesiumJS | URL 접속, 설치 無 | 가장 넓은 도달 범위, 웹 프론트 인력 그대로 활용 | WebGL 한계, 복잡한 물리 시뮬레이션엔 부적합 |
| Cesium for Unreal | 빌드·설치 필요 | 최고 수준 그래픽·물리, VR/XR 통합 성숙 | C++/Blueprint 숙련 인력 필요, 빌드 배포 파이프라인 부담 |
| Cesium for Unity | 빌드·설치 필요 | 크로스플랫폼(모바일·PC·콘솔) 배포 수월 | 대규모 지형 렌더링 성능은 Unreal보다 보수적 |
| Cesium for Omniverse | 설치형, USD 생태계 전제 | BIM/CAD·엔지니어링 협업 도구와 자연스러운 연동 | 생태계가 좁아 범용 GIS 인력 구하기 어려움 |

접근성이 최우선이면 CesiumJS가 기본값이고, 나머지 셋은 "접근성을 포기하는 대신 무엇을
얻는가"의 질문이다. 한 프로젝트 안에서 웹 공개용과 내부 정밀 시뮬레이션용을 동시에
요구받는 경우도 흔한데, 이때는 ion을 공통 데이터 계층으로 두고 두 클라이언트를 병행
구축하는 쪽이 데이터를 두 번 따로 가공하는 것보다 낫다.

## 실제 프로젝트 진행 순서

1. **먼저 "접속 장벽 0"이 요구사항에 명시돼 있는지부터 확인한다.** 이게 참이면 다른
   세 선택지는 더 따질 필요가 없다 — CesiumJS로 시작한다.
2. **접속 장벽이 중요하지 않다면, 몰입도·물리 정밀도와 배포 대상(단일 OS vs 멀티
   플랫폼)으로 Unreal과 Unity 사이를 가른다.**
3. **어느 쪽을 고르든 cesium-native 버전과 엔진 플러그인 버전의 호환 매트릭스를 먼저
   확인한다.** 신규 포맷(3D Tiles 2.0 등)을 쓸 계획이면 해당 플랫폼의 지원 상태를
   별도로 검증해야 한다 — ion 지원과 클라이언트 지원은 다른 질문이다.
4. **여러 클라이언트를 병행해야 한다면 ion 자산 ID·토큰 체계를 플랫폼 공통으로
   설계한다.** 플랫폼마다 별도 데이터 파이프라인을 두면 유지보수가 두 배로 는다.
5. **팀 역량을 마지막이 아니라 세 번째 기준으로 넣는다.** 웹 프론트 중심 팀에 Unreal을
   강제하면 러닝커브가 프로젝트 일정 전체를 늦춘다.

## 마무리 요약

- "3D 디지털 트윈 만들어 주세요"는 접속 장벽·물리 정밀도·배포 대상·엔지니어링 연동
  중 무엇이 우선인지에 따라 CesiumJS·Unreal·Unity·Omniverse로 답이 갈리는 질문이다.
- Cesium ion이 공통 데이터 계층이어도, 신규 포맷의 실제 지원 성숙도는 클라이언트마다
  따로 확인해야 한다 — cesium-native 버전이 엔진 플러그인 릴리스에 묶여 움직인다.
- 여러 클라이언트를 동시에 써야 하는 프로젝트라면, ion 자산 체계를 공통으로 설계해
  데이터 파이프라인을 플랫폼별로 이중화하지 않는 것이 유지보수 비용을 줄인다.

## 참고 자료

- [Cesium — Cesium Releases in December 2026](https://cesium.com/blog/2026/12/04/cesium-releases-in-december-2026/)
- [CesiumGS/cesium-unreal — Releases](https://github.com/CesiumGS/cesium-unreal/releases)
- [Cesium — Cesium for Unity 공식 문서](https://cesium.com/platform/cesium-for-unity/)
- [Cesium — Cesium for Omniverse 공식 문서](https://cesium.com/platform/cesium-for-omniverse/)
