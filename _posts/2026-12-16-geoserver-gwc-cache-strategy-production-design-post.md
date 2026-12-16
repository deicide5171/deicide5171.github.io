---
layout: single
title: "\"지도 서비스가 트래픽만 몰리면 느려져요\" — GeoServer GWC 캐시 전략을 운영 설계로 바꾸는 법"
date: 2026-12-16 12:45:00 +0530
categories: gis
tags: ["geoserver", "gwc", "geowebcache", "wms", "tile-cache", "operations"]
toc: true
toc_sticky: true
excerpt: "GeoServer 2.27 계열의 EOL과 PostGIS 연계 보안 패치가 겹치면서 버전을 올려야 하는 지금이, GWC를 '켜 놓기만 한' 상태에서 메타타일·시딩·디스크 쿼터를 직접 설계하는 운영 체계로 바꿀 타이밍이다."
---

## 왜 지금 이 설계가 필요한가

"지도에 매장 위치 좀 뿌려주세요"로 시작한 WMS 레이어가, 어느 순간 "출시 이벤트 때 동시 접속 몰리는데 지도가 멈춰요"로 바뀌는 건 시간 문제다. GeoServer를 처음 붙일 때는 대부분 GWC(GeoWebCache)를 기본값 그대로 켜 두고 넘어간다. 캐시가 "있기는 한" 상태와 "운영이 설계된" 상태는 완전히 다른데, 대용량 요청이 몰리는 순간에야 그 차이가 드러난다.

마침 지금이 이 차이를 점검할 타이밍이다. GeoServer 2.27 시리즈는 2026년 2월 마지막 정기 유지보수 릴리스(2.27.5)로 유지보수가 종료됐고, 뒤이어 PostGIS 연계 SQL 인젝션 취약점을 막는 긴급 보안 패치(2.27.6)가 나왔다. "패치했다"는 보고를 받고 넘어가는 팀이 많지만, 버전을 올리는 작업 자체가 GWC 캐시를 재검토할 수밖에 없는 계기를 만든다. 캐시 디렉터리 구조, 메타타일 설정, 디스크 쿼터가 업그레이드 전후로 그대로 유지되는지 확인하는 과정에서, 애초에 이 설정들이 제대로 설계됐는지가 드러나기 때문이다.

## 요청이 GeoServer까지 가는 경로

클라이언트의 지도 요청이 어디를 거쳐 데이터에 닿는지부터 정리해야 캐시를 어디에 둘지 판단할 수 있다.

<img src="/assets/images/posts/2026-12-16-geoserver-gwc-cache-strategy-production-design-1.svg" alt="GeoServer WMS 직접 호출과 GWC 캐시 경유 경로 비교" style="width:100%;">

표준 WMS 엔드포인트로 들어온 요청은 매번 GeoServer 렌더링 엔진까지 도달해 PostGIS나 래스터 파일을 직접 조회한다. 반면 `/gwc/service/wms`를 거치고 `tiled=true` 파라미터가 붙은 요청은 먼저 타일 캐시를 확인한다. 히트하면 디스크나 메모리에서 바로 응답하고, 미스나면 그제서야 메타타일 단위로 렌더링 엔진을 호출한다. 이 분기점이 전체 시스템에서 GWC가 서 있는 자리다 — 클라이언트와 렌더링 엔진 사이에 끼어들어, 반복되는 동일 요청이 데이터베이스까지 내려가지 않게 막아주는 층이다.

## 캐시 전략 선택지와 트레이드오프

| 전략 | 장점 | 한계 | 언제 쓰나 |
|---|---|---|---|
| 임베디드 GWC(기본값) | 설정 없이 바로 동작 | GeoServer 인스턴스 여러 대면 캐시 불일치 | 단일 인스턴스, 소규모 |
| 독립 GWC(Standalone) | 여러 GeoServer 앞단에서 캐시 일원화 | 별도 배포·운영 부담 | 다중 인스턴스, 고가용성 구성 |
| 사전 시딩(Seeding) | 피크 트래픽 전에 캐시 미리 채움 | 시딩 자체가 서버 부하, 디스크 용량 필요 | 이벤트·발표 전 예측 가능한 트래픽 |
| 요청 시 생성(On-demand) | 디스크 절약, 설정 단순 | 첫 요청자가 느린 렌더링 그대로 체감 | 접속 패턴이 예측 불가능한 레이어 |

여기서 메타타일 크기가 핵심 변수다. 메타타일을 키우면 시딩 시간은 줄지만 메모리 소비가 커지고, 반대로 작게 잡으면 메모리는 아끼지만 타일 경계마다 렌더링 호출이 늘어난다. 또한 스타일이 라벨링이나 블렌딩처럼 전체 레이어 스택에 의존하는 경우 애초에 타일 캐시가 불가능하다는 점도 설계 초기에 확인해야 한다 — 이런 레이어는 캐시 전략이 아니라 렌더링 자체를 단순화하는 방향으로 풀어야 한다.

## 설정 예시

```yaml
# gwc-gs.xml 핵심 설정 (메타타일 + 디스크 쿼터 분리)
gridSets:
  - name: EPSG:3857
metaTilingFactor: [4, 4]   # 시딩 시간 단축, 메모리 사용량 증가 트레이드오프
diskQuota:
  enabled: true
  maxSize: 50GB            # 레이어별 쿼터로 특정 레이어가 디스크를 독점하지 않게
  cacheCleaner: LFU        # 가장 적게 쓰인 타일부터 제거
```

```bash
# 이벤트 전 사전 시딩 (피크 시간대 전에 실행)
curl -u admin:password -XPOST \
  "http://geoserver/gwc/rest/seed/stores:popup_layer.json" \
  -H "Content-Type: application/json" \
  -d '{"seedRequest":{"name":"stores:popup_layer","zoomStart":10,"zoomStop":16,"type":"seed"}}'
```

## 실무 포인트

운영 중 가장 흔한 실수는 디스크 쿼터를 레이어 전체에 하나로 묶는 것이다. 한 레이어가 갱신이 잦으면 캐시가 계속 무효화되면서 다른 레이어의 캐시 공간까지 잠식한다. 레이어별로 쿼터를 분리하고, 갱신 빈도가 높은 레이어는 애초에 캐시 TTL을 짧게 잡는 편이 낫다. 또한 접근 제한이 걸린 레이어는 사용자별로 별도 캐시가 생성되므로, 권한 체계가 복잡할수록 캐시 적중률이 떨어진다는 점도 설계에 반영해야 한다.

## 실제 프로젝트 진행 순서

1. 지금 캐시가 임베디드로 돌고 있는지, GeoServer 인스턴스가 몇 대인지부터 확인한다. 2대 이상이면 독립 GWC 전환을 먼저 검토한다.
2. 트래픽이 몰리는 레이어 상위 3~5개를 추려 메타타일 크기와 디스크 쿼터를 레이어별로 재설정한다.
3. 예측 가능한 피크(이벤트, 발표, 특정 요일)가 있다면 사전 시딩 스크립트를 CI/배포 파이프라인에 넣는다.
4. 버전 업그레이드(예: 2.27.6 보안 패치) 적용 시 캐시 디렉터리 구조가 유지되는지 스테이징에서 먼저 검증한다.
5. 캐시 적중률과 디스크 사용량을 모니터링 대시보드에 올려, 쿼터 초과로 인한 조기 삭제가 발생하는지 추적한다.

## 마무리 요약

- GWC는 클라이언트와 렌더링 엔진 사이의 게이트이며, "켜져 있다"와 "운영 설계가 됐다"는 다른 상태다.
- 메타타일 크기, 디스크 쿼터 분리, 사전 시딩 여부는 트래픽 패턴에 따라 레이어별로 다르게 결정해야 한다.
- 버전 업그레이드나 보안 패치 적용 시점이, 방치된 캐시 설정을 재검토할 수 있는 실질적인 계기가 된다.

## 참고 자료

- [Using GeoWebCache — GeoServer Docs](https://docs.geoserver.org/main/en/user/geowebcache/using.html)
- [GeoWebCache Configuration — GeoServer Docs](https://docs.geoserver.org/main/en/user/geowebcache/config/)
- [GeoServer 2.27.6 Release Announcement](https://geoserver.org/announcements/vulnerability/2026/08/14/geoserver-2-27-6-released.html)
