---
layout: single
title: "\"메타프레임워크 버전만 올리면 되는 거 아니었어요\" — SolidStart 2가 스스로를 코어에 흡수하며 바뀐 판단"
date: 2026-11-29 12:40:00 +0530
categories: stack
tags: ["solidjs", "solidstart", "vite", "메타프레임워크", "프론트엔드마이그레이션"]
toc: true
toc_sticky: true
excerpt: "SolidJS 2.0이 안정화되며 SSR·서버 함수 같은 SolidStart의 핵심 기능이 별도 메타프레임워크가 아니라 Solid 코어의 Vite 플러그인 'start mode'로 흡수됐다. Vinxi·Nitro를 걷어내고 Vite Environment API 위로 다시 지어진 이 구조 변화가, 지금 SolidStart 1.x로 운영 중인 서비스에 왜 '버전 업' 이상의 판단을 요구하는지 정리했다."
---

## 왜 지금 이 판단이 필요한가

"SolidStart 2 나왔다는데, 그냥 package.json 버전만 올리면 되죠?" 메타프레임워크 메이저 업그레이드를 다뤄본 팀이라면 이 질문이 얼마나 위험한지 안다. 2026년 11월 16일 SolidJS 2.0이 정식 안정화되면서, SolidStart의 위치 자체가 바뀌었다. SolidStart 2는 더 이상 Solid 코어 위에 얹힌 별도 메타프레임워크가 아니라, Solid 2.0의 Vite 플러그인이 제공하는 "start mode"로 흡수됐다 — 창시자 Ryan Carniato의 말을 빌리면 "Start mode가 SolidStart를 대체한다."

이 변화의 실질은 빌드 레이어 교체다. 기존 SolidStart는 Vinxi라는 중간 빌드 추상화 위에서 Nitro 서버 런타임을 통해 SSR과 서버 함수를 처리했다. SolidStart 2는 이 두 레이어를 걷어내고 Vite의 Environment API 위에 직접 SSR·서버 함수를 구현했다. 즉 "메타프레임워크가 알아서 해주던 빌드 파이프라인"이 "코어 프레임워크가 Vite와 직접 대화하는 구조"로 한 단계 내려온 것이다. 공식 문서와 업계 보도가 "유지보수 모드일 뿐 종료는 아니다"와 "별도 메타프레임워크로서는 사실상 은퇴"라는 서로 다른 표현을 쓰는 것도 이 때문이다 — 이름은 남아도 그 이름이 가리키는 아키텍처 층 자체가 사라졌다.

이 블로그가 이미 다룬 Remix 3의 "React를 들어낸 재설계", Vite+ 1.0의 "통합 툴체인" 사례와 이번 건은 다른 각도의 판단을 요구한다. 저 둘은 "새 프레임워크를 받아들일지"의 문제였다면, 이번은 "지금 쓰고 있는 메타프레임워크가 스스로의 아키텍처 층을 흡수해 사라질 때, 그 위에서 돈 운영 서비스를 어떻게 옮길지"의 문제다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2026-11-29-solidstart-2-core-absorption-meta-framework-decision-1.svg" alt="SolidStart 1.x와 Solid 2.0 start mode 빌드 레이어 구조 비교" style="width:100%;">

SolidStart 1.x에서 요청 하나가 처리되는 경로는 "애플리케이션 코드 → SolidStart → Vinxi(빌드 추상화) → Nitro(서버 런타임) → 실제 배포 타깃(Node·Vercel·Cloudflare 등)"으로 네 겹을 거쳤다. 각 겹마다 설정 파일과 어댑터가 따로 있었고, 배포 타깃을 바꾸려면 Nitro 프리셋을 바꾸는 식으로 대응했다.

Solid 2.0의 start mode에서는 이 경로가 "애플리케이션 코드 → Solid Vite 플러그인(SSR·서버 함수 직접 구현) → Vite Environment API → 배포 타깃"으로 줄어든다. Vinxi와 Nitro라는 두 겹이 통째로 사라지고, 그 자리를 Vite가 자체적으로 제공하는 다중 환경(멀티 environment) 빌드 기능이 대신한다. 전체 시스템에서 보면 이건 "메타프레임워크의 빌드 책임이 어디로 옮겨가는가"의 문제다 — 전에는 Vinxi·Nitro라는 서드파티 레이어가 지고 있던 책임을, 이제는 Vite 자체와 Solid 코어가 나눠 진다. 책임 소재가 바뀌면 장애가 났을 때 디버깅해야 할 레이어도 바뀐다.

## 선택의 트레이드오프

| 선택지 | 장점 | 단점 | 언제 쓰면 안 되는가 |
|---|---|---|---|
| SolidStart 1.x 유지 | 당장 마이그레이션 비용 없음, 안정적으로 돌고 있는 운영 서비스 그대로 | 유지보수 모드 진입, 신규 기능·생태계 발전은 2로 쏠림 | 서드파티 패키지가 아직 v2 미대응인데 신규 기능이 급한 경우 |
| Solid 2.0 + start mode로 전환 | Vite 생태계와 직접 통합, 빌드 레이어 단순화 | Node.js 24 요구, Vinxi 기반 커스텀 설정 전부 재작성 필요 | 레거시 Node 런타임 제약이 있거나 서드파티 패키지 호환성 미검증 시 |
| 마이그레이션 어시스턴트(`npx solid-migration-assistant`)로 단계적 전환 | 1.x 패턴을 자동 스캔해 전환 포인트를 미리 보여줌 | 어시스턴트가 모든 커스텀 Vinxi 설정까지 커버하지 못함 | 어시스턴트 스캔 결과를 사람이 검증할 여유가 전혀 없는 일정일 때 |

가장 흔한 착각은 "메이저 버전이 하나 올라간 것"으로만 보는 것이다. 실제로는 빌드 추상화 계층 자체가 교체되는 아키텍처 변화라서, Vinxi 설정 파일에 커스텀 로직을 넣어둔 프로젝트일수록 전환 비용이 비선형적으로 커진다. 반대로 SolidStart를 거의 기본 설정 그대로 써온 프로젝트는 전환이 상대적으로 가볍다. 그래서 판단 기준은 "SolidStart 버전"이 아니라 "Vinxi·Nitro 설정을 얼마나 커스터마이즈했는가"가 돼야 한다.

## 실제 진행 순서

1. `npx solid-migration-assistant`로 프로젝트를 스캔해 1.x 전용 패턴(Vinxi 커스텀 설정, Nitro 프리셋 의존)이 몇 군데인지부터 수치로 확인한다.
2. Node.js 24 요구사항을 먼저 검증한다 — CI 베이스 이미지, 배포 타깃의 런타임 버전이 이 요구를 만족하는지가 선행 조건이다.
3. 핵심 서드파티 패키지(인증, 결제, 분석 SDK 등) 각각의 v2 호환성을 공식 이슈 트래커에서 확인한다. 미대응 패키지가 핵심 경로에 있으면 전환을 미룬다.
4. 운영 서비스가 아니라 신규 사이드 프로젝트나 스테이징 환경에서 먼저 start mode로 빌드해보고, 배포 타깃(Vercel·Cloudflare 등)에서 SSR·서버 함수가 기존과 동일하게 동작하는지 검증한다.
5. 검증이 끝난 뒤에만 운영 서비스를 전환하되, Vinxi 설정에 커스텀 로직이 있던 부분은 마이그레이션 가이드와 1:1 대조하며 수동으로 옮긴다 — 자동 변환 도구가 전부 커버하지 못한다는 점을 전제로 일정을 잡는다.

## 마무리 요약

- SolidStart 2는 버전업이 아니라 **빌드 레이어(Vinxi·Nitro)가 Vite Environment API로 교체되는 아키텍처 변화**다.
- 전환 비용을 가르는 건 SolidStart 버전이 아니라 지금까지 Vinxi·Nitro 설정을 얼마나 커스터마이즈했는가다.
- 운영 서비스는 마이그레이션 어시스턴트 스캔과 스테이징 검증을 먼저 끝낸 뒤, Node 24·서드파티 호환성을 확인하고 전환한다.

## 참고 자료

- [SolidStart v2 Migration Guide — docs.solidjs.com](https://docs.solidjs.com/solid-start/v2/migrating-from-v1)
- [Solid v2.0.0 Beta Release Notes — GitHub](https://github.com/solidjs/solid/releases/tag/v2.0.0-beta.0)
- [SolidStart v2 is Now Stable — GitHub Discussions](https://github.com/solidjs/solid-start/discussions/2281)
- [Solid Start V2 — InfoQ](https://www.infoq.com/news/2026/09/solid-start-v2/)
