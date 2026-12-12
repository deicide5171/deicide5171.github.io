---
layout: single
title: "Model Tiler가 12월 18일부로 완전히 빠진다 — 3D Tiles 2.0 Tech Preview, 지금 올라타도 되는가"
date: 2026-12-12 12:45:00 +0530
categories: gis
tags: ["Cesium", "3DTiles", "CesiumIon", "디지털트윈", "마이그레이션"]
toc: true
toc_sticky: true
excerpt: "Cesium이 12월 4일 릴리스 노트에서 Model Tiler의 종료일을 9월 1일에서 12월 18일로 한 번 더 늦췄지만 이번엔 Self-Hosted 버전에서도 실제로 제거된다. 같은 시점 3D Tiles 2.0 출력이 Tech Preview로 열리면서, 지금 쓰던 업로드 경로를 무엇으로 바꾸고 신규 포맷은 언제 올라타야 하는지 정리했다."
---

## 왜 지금 이 판단이 필요한가

"드론으로 찍은 설비 하나만 스캔해서, 업로드하면 바로 지도에 얹히게 해주세요." 이런 요구에 그동안 가장 손쉬운 답은 Cesium ion의 Model Tiler였다. glTF·OBJ 같은 단일 모델 파일을 그냥 끌어다 놓으면 3D Tiles로 바꿔 줬기 때문에, 데이터 종류를 깊이 따지지 않고도 빠르게 결과물을 낼 수 있었다. 그런데 Cesium이 12월 4일 릴리스 노트에서 Model Tiler의 종료일을 올해 9월 1일에서 12월 18일로 다시 미뤘다고 밝혔다. 이미 한 번 연기된 일정이라 "또 늦춰지겠지"라고 넘기기 쉽지만, 이번엔 조건이 다르다. Cesium ion Self-Hosted의 12월 릴리스가 Model Tiler를 포함하는 마지막 버전이고, 그 뒤 릴리스부터는 아예 빠진다고 못 박았다.

같은 릴리스 노트에서 Cesium ion 타일러들이 선택적으로 3D Tiles 2.0을 출력하는 기능도 Tech Preview로 열렸다. 9월에 미리 보인 벡터 타일 지원이 2.0으로 가는 디딤돌이었고, I/ITSEC 2026(11월 30일~12월 3일)에서는 임무 계획·훈련 시뮬레이션용으로 2.0을 쓰는 사례가 발표됐다. 요구사항이 "그냥 파일 하나 올려서 3D Tiles로 변환"에서 "어떤 타일러로, 어떤 버전으로 변환할지부터 다시 정해야 하는" 판단 문제로 바뀐 셈이다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2026-12-12-cesium-model-tiler-eol-3d-tiles-2-0-migration-decision-1.svg" alt="원본 데이터 종류에 따라 Model Tiler 대신 BIM/CAD 타일러나 Reality 타일러로 갈라지고, 출력이 3D Tiles 1.1 또는 Tech Preview 2.0으로 나뉘어 런타임에 들어가는 구조도" style="width:100%;">

지금까지는 "원본 데이터 → Model Tiler → 3D Tiles 1.1 → Cesium ion 스토리지 → CesiumJS 런타임 로드"라는 단일 경로였다. 12월 18일 이후에는 이 경로의 두 번째 단계가 데이터 성격에 따라 갈라진다. 설계 도면 기반 BIM·CAD 모델은 "BIM/CAD (3D Tiles)" 타일러로, 사진측량 기반 현실 캡처 데이터는 Reality 타일러로 보내야 한다. Cesium은 이 두 전용 타일러가 같은 포맷을 다뤄도 Model Tiler보다 결과물이 낫다고 공지했다. 뒷단에서는 출력 버전이 또 한 번 갈라진다 — 기존 3D Tiles 1.1은 지금 런타임 코드 그대로 로드되지만, Tech Preview인 2.0은 런타임·생태계 지원이 아직 완성되지 않은 상태로 들어간다.

## 선택의 트레이드오프

| 경로 | 적합한 데이터 | 출력 버전 | 현재 상태 |
|---|---|---|---|
| Model Tiler (기존) | 임시방편으로 아무 모델이나 업로드 | 3D Tiles 1.1 | 12월 18일 cloud 종료, Self-Hosted도 12월 릴리스 이후 제거 |
| BIM/CAD (3D Tiles) 타일러 | 설계 도면 기반 BIM·CAD 모델 | 3D Tiles 1.1 | 정식 지원, Model Tiler 대체 1순위 |
| Reality 타일러 | 사진측량·레이저 스캔 현실 캡처 | 3D Tiles 1.1 | 정식 지원, 타일링 속도·용량 개선판 |
| 3D Tiles 2.0 출력 옵션 | 벡터 타일·임무 시뮬레이션 등 신규 유스케이스 | 3D Tiles 2.0 | Tech Preview — 사양 변경 가능성 있음 |

축은 두 가지다. 데이터 종류에 맞는 전용 타일러로 옮기는 건 선택이 아니라 기한 있는 필수 작업이고, 2.0으로 넘어가는 건 아직 여유를 두고 지켜봐도 되는 별개의 판단이다. 이 둘을 한 번에 처리하려다 Tech Preview의 불안정성까지 기존 파이프라인 전환에 끌어들이면 안 된다.

## 실제 프로젝트 진행 순서

1. 지금 자동화 스크립트나 ion REST API 호출에서 Model Tiler를 지정하는 지점을 전수 조사한다.
2. 데이터 타입별로 BIM/CAD 타일러 또는 Reality 타일러로 매핑을 바꾸고, 출력이 여전히 3D Tiles 1.1인지 확인한다.
3. 기존 CesiumJS 런타임 로드 코드가 새 타일러의 출력물을 그대로 읽는지 스테이징에서 검증한다.
4. Self-Hosted 운영자는 12월 릴리스를 Model Tiler가 포함된 마지막 버전으로 간주하고, 다음 업그레이드 전에 전환을 끝낸다.
5. 3D Tiles 2.0은 별도 사이드 PoC에서만 먼저 켜 보고, Tech Preview 딱지가 떨어지기 전까지는 운영 파이프라인에 들이지 않는다.

```text
# 전환 체크리스트(개념적 표현)
1. 업로드 경로 전수 조사: Model Tiler 지정 지점 찾기
2. 데이터 타입별 타일러 재매핑: BIM/CAD vs Reality
3. 출력 버전 확인: 반드시 3D Tiles 1.1 유지
4. Self-Hosted: 12월 릴리스 = Model Tiler 포함 마지막 버전
5. 3D Tiles 2.0: PoC 한정, 운영 파이프라인 보류
```

## 실무 포인트 / 주의사항

- 종료일이 한 번 연기된 전적만 믿고 다시 미룰 거라 가정하면 안 된다. 이번 공지는 Self-Hosted 릴리스 버전 번호까지 명시해 더 구체적이다.
- Self-Hosted 운영자가 패치 노트를 꼼꼼히 안 읽고 그냥 다음 버전으로 업그레이드하면, 코드 변경 없이도 업로드 파이프라인이 조용히 끊길 수 있다.
- Tech Preview 단계의 3D Tiles 2.0 포맷은 정식 사양이 아니므로, 지금 만든 2.0 타일을 나중에 다시 만들어야 할 가능성을 열어 둬야 한다.

## 마무리 요약

- Cesium Model Tiler는 12월 18일부로 cloud에서 종료되고, Self-Hosted도 12월 릴리스 이후로는 아예 빠진다.
- 데이터 성격에 맞는 BIM/CAD 타일러·Reality 타일러로의 전환은 기한이 있는 필수 작업이고, 3D Tiles 2.0 채택은 Tech Preview 딱지가 남아 있는 한 별개로 미뤄도 된다.
- 진행 순서는 업로드 경로 전수 조사 → 타일러 재매핑 → 출력 버전 검증 → Self-Hosted 업그레이드 전 전환 완료 → 2.0은 PoC로 분리다.

## 참고 자료

- [Cesium Releases in December 2026](https://cesium.com/blog/2026/12/04/cesium-releases-in-december-2026/)
- [Cesium Releases in June 2026](https://cesium.com/blog/2026/06/01/cesium-releases-in-june-2026/)
- [Vector Tiles Technology Preview: Cesium and 3D Tiles](https://cesium.com/blog/2026/09/02/vector-tiles-technology-preview-cesium-and-3d-tiles/)
