---
layout: single
title: "\"센서 값만 보여주지 말고, 드론한테 다음 임무도 내려보내게 해주세요\" — OGC API - Connected Systems 도입 판단"
date: 2026-12-20 12:45:00 +0530
categories: gis
tags: ["OGC", "ConnectedSystems", "SensorThings", "드론", "IoT"]
toc: true
toc_sticky: true
excerpt: "하천 수위 센서 값을 지도에서 보여주는 정도는 OGC SensorThings로 충분했지만, 드론·로봇에 임무를 내려보내고 그 실행 결과를 다시 받아야 하는 요구가 오면 SensorThings만으로는 모자라다. OGC가 정식 승인한 OGC API - Connected Systems v1.0이 '읽기'와 '제어'를 하나의 표준으로 묶는 지금, 기존 SensorThings 구축을 걷어내야 하는지 판단 기준을 정리했다."
---

## 왜 지금 이 판단이 불거지는가

"하천 수위 센서 값, 지도에서 실시간으로 보여주세요"는 이미 익숙한 요구고, OGC SensorThings API로 풀어 온 팀도 많다. 그런데 요구가 한 단계 더 나아가면 이야기가 달라진다. "드론이 순찰하다가 이상 징후를 발견하면, 그 자리에서 추가 촬영 임무를 내려보내 주세요"나 "현장 로봇한테 다음 점검 경로를 원격으로 지시하게 해주세요" 같은 요구는 센서 값을 **읽는** 문제가 아니라 장치에 **명령을 내리는** 문제다. SensorThings API는 애초에 관측값을 발행·구독하는 데 최적화된 표준이라 이런 제어·임무 지시 기능은 설계 범위 밖에 있다. 그래서 이런 요구가 들어오면 팀들은 보통 벤더 전용 드론 관제 API나 사내 전용 프로토콜을 따로 붙이는 쪽으로 가고, 결과적으로 "센서 읽기는 표준 API, 장치 제어는 제각각 사내 API"로 시스템이 쪼개진다.

OGC는 이 공백을 공식 표준으로 메웠다. **OGC API - Connected Systems Standard v1.0**이 정식 승인·공개됐고, Part 2(Tasking)까지 Approved 상태로 함께 발표됐다. 이 표준은 센서뿐 아니라 로봇·드론·위성·제어 시스템까지 "연결된 시스템"으로 아울러, 관측값을 스트리밍하는 Data Streams of Observations뿐 아니라 그 시스템에 명령을 내리는 Control Streams of Commands까지 같은 API 체계 안에 정의한다. 중요한 건 이 표준이 SensorThings를 대체하는 게 아니라 **연계**하도록 설계됐다는 점이다 — Connected Systems는 SensorThings를 "연결된 표준" 중 하나로 명시해, 기존 SensorThings로 들어오는 관측값을 Connected Systems API 하나로 함께 조회할 수 있게 한다. 그래서 질문은 "SensorThings를 버려야 하는가"가 아니라 "제어 기능이 필요해진 지금, 그 기능을 Connected Systems로 얹을 것인가, 사내 전용 API로 땜질할 것인가"다.

## 요구사항을 기술 문제로 번역하기

"드론한테 임무를 내려보내 주세요"는 실제로는 **단방향 관측값 수집 파이프라인을, 장치로의 명령 전달과 실행 결과 피드백까지 포함하는 양방향 체계로 확장하는 문제**로 번역된다. 기존 SensorThings 구조는 센서 → 플랫폼 방향의 데이터 흐름만 있으면 충분했다. 여기에 제어를 더하려면 플랫폼 → 장치 방향으로 "무엇을 하라"는 명령(Command)을 보내고, 장치가 그 명령을 수락·실행·완료했는지 상태를 다시 추적하는 완전히 새로운 흐름이 필요하다. Connected Systems의 Control Streams는 바로 이 "명령 발행 → 실행 상태 추적"이라는 흐름을 표준 리소스 모델로 정의해, 드론 벤더가 바뀌어도 "임무를 내려보내고 상태를 확인하는" 호출 방식 자체는 동일하게 유지할 수 있게 해 준다.

## 전체 시스템에서의 위치

<img src="/assets/images/posts/2026-12-20-ogc-api-connected-systems-tasking-decision-1.svg" alt="SensorThings 단방향 관측 흐름과 Connected Systems의 양방향 관측·제어 흐름을 비교하는 구조도" style="width:100%;">

SensorThings만 있는 구조에서는 센서 → SensorThings API → 지도/대시보드로 이어지는 한 방향 흐름뿐이다. 드론·로봇에 명령을 내려야 하면 이 흐름 바깥에 벤더 전용 제어 API가 별도로 존재하고, 둘은 서로 다른 인증·데이터 모델을 쓰기 때문에 "이 드론이 왜 이 경로로 갔는지"를 관측 데이터와 명령 이력을 엮어 추적하기가 어렵다. Connected Systems를 얹은 구조에서는 같은 API 계층 안에 Data Streams(관측값 읽기)와 Control Streams(명령 보내기)가 나란히 존재해, "이 시점에 이런 명령을 내렸고 그 결과 이런 관측값이 들어왔다"는 인과관계를 하나의 시스템에서 추적할 수 있다. 기존 SensorThings 소스는 연계 표준으로 그대로 붙여 두고, 제어가 필요한 장치만 Connected Systems의 Control Streams를 통해 새로 편입시키는 구조가 가능하다.

## 선택지와 트레이드오프

| 선택지 | 강점 | 약점 | 적합한 경우 |
|---|---|---|---|
| 기존 SensorThings 유지 + 벤더 전용 제어 API 별도 운영 | 당장 구현 부담 없음, 이미 익숙 | 관측-명령 인과관계 추적 어려움, 벤더 바뀌면 제어 코드 전면 재작성 | 제어 대상이 단일 벤더뿐이고 당분간 늘지 않는 경우 |
| 전체를 Connected Systems로 신규 구축 | 관측·제어 일관된 모델, 장기 벤더 중립성 | 기존 SensorThings 자산 폐기 비용, 생태계 아직 초기 | 그린필드 신규 프로젝트 |
| SensorThings 유지 + Connected Systems를 제어 전용으로 추가 | 기존 자산 보존, 제어 기능만 표준화 | 두 표준을 동시에 운영하는 복잡도 | 기존 SensorThings 구축이 있고 제어 요구가 새로 생긴 경우(가장 흔한 현실) |

가르는 축은 "지금 당장 장치 제어·임무 지시가 필요한가"와 "제어 대상 장치·벤더가 앞으로 늘어날 가능성이 있는가"다. 단일 벤더의 드론 하나만 제어하면 되는 소규모 프로젝트라면 벤더 SDK를 직접 쓰는 편이 오히려 빠르다. 하지만 여러 벤더의 드론·로봇·센서를 함께 운영하거나 그럴 계획이 있다면, 벤더마다 제어 코드를 다시 짜는 비용이 표준 도입 비용을 금방 앞지른다.

## 적용 예시

```python
# Connected Systems API — 드론에 명령(Control Stream)을 보내고 상태를 조회
import requests

def send_command(system_id, command_payload, token):
    resp = requests.post(
        f"https://cs.internal.example.com/systems/{system_id}/controlStreams/commands",
        json=command_payload,
        headers={"Authorization": f"Bearer {token}"},
    )
    return resp.json()  # {"id": "...", "status": "pending"}

def get_command_status(command_id, token):
    resp = requests.get(
        f"https://cs.internal.example.com/commands/{command_id}",
        headers={"Authorization": f"Bearer {token}"},
    )
    return resp.json()["status"]  # pending -> accepted -> completed
```

## 실무 포인트

가장 먼저 짚을 함정은 "표준을 도입했으니 모든 드론·로봇 벤더가 바로 지원할 것"이라는 가정이다. 2026년 기준 Connected Systems 구현체는 Go·Python·Java 참조 구현 수준이고, 상용 드론 플랫폼이 네이티브로 이 표준을 노출하는 경우는 아직 드물다 — 결국 벤더 SDK와 Connected Systems API 사이에 중개 어댑터를 직접 작성해야 할 가능성이 높으니 이 비용을 미리 계산해야 한다. 두 번째로, 명령의 "실행 완료"와 "실행 성공"은 다른 개념이다. 드론이 명령을 수락하고 완료 상태로 바뀌었다고 해서 그 임무가 의도한 대로 성공했다는 뜻은 아니므로, 실행 결과 검증 로직은 Control Stream과 별개로 반드시 설계해야 한다. 세 번째로, 기존 SensorThings 데이터와 Connected Systems 데이터를 같은 화면에서 보여주려면 두 표준의 리소스 모델 차이(피처 타입, 시간 표현 방식)를 흡수하는 매핑 레이어가 필요하다는 점을 과소평가하지 말아야 한다.

## 실제 프로젝트 진행 순서

1. 지금 실제로 제어가 필요한 장치 종류와 벤더 수를 먼저 정리한다 — 벤더가 하나뿐이면 표준 도입 전에 벤더 SDK 직접 사용을 먼저 검토한다.
2. 기존 SensorThings 구축 자산(관측 데이터, 대시보드)을 그대로 유지할지, Connected Systems로 전면 이관할지 결정한다 — 대부분은 유지가 합리적이다.
3. 제어가 필요한 장치부터 Connected Systems의 Control Streams로 시범 도입하고, 명령-실행 상태 추적 흐름을 먼저 검증한다.
4. 벤더 SDK와 Connected Systems API 사이의 중개 어댑터 작성 비용을 장치 종류별로 견적 낸다.
5. 관측 데이터(SensorThings)와 제어 이력(Connected Systems)을 함께 볼 수 있는 매핑 레이어를 설계한다.

## 마무리 요약

- "드론에 임무를 내려보내 주세요"는 단방향 관측 파이프라인을 명령·실행 피드백까지 포함하는 양방향 체계로 확장하는 문제로 번역된다.
- OGC API - Connected Systems는 SensorThings를 대체하지 않고 연계하도록 설계됐으므로, 기존 구축을 버릴 필요 없이 제어 기능만 추가하는 경로가 현실적이다.
- 벤더·장치 종류가 적다면 벤더 SDK 직접 사용이, 여러 벤더를 함께 운영하거나 그럴 계획이라면 표준 도입이 더 합리적이다.

## 참고 자료

- [OGC API - Connected Systems Standard 공식 발표](https://www.ogc.org/announcement/ogc-announces-publication-of-ogc-api-connected-systems-and-updates-to-supporting-standards/)
- [OGC API - Connected Systems 공식 사양 (23-001)](https://docs.ogc.org/is/23-001/23-001.html)
- [OGC API - Connected Systems Part 2: Tasking (23-002)](https://docs.ogc.org/is/23-002/23-002.html)
