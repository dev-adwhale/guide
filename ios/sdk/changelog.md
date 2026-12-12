# 6. Changelog

## Version 1.1.1(2026.12.12)

\[주요 변경 사항]

* 광고 노출 콜백 안정성 개선
  * 광고를 화면에 띄우지 못하면 노출 실패(`didFailToShowWithError`) 전달, 노출 콜백은 광고가 실제로 화면에 표시된 뒤 전달
  * 광고가 표시된 동안 같은 광고 객체로 다시 로드해도 표시 중인 광고의 닫힘·노출 실패·보상 콜백 전달
  * AdMob 미디에이션 Cauly 커스텀 이벤트의 노출 실패 전달
* 광고 로드 콜백 안정성 개선
  * 로드 실패 콜백은 `loadAd()` 호출이 끝난 뒤 전달(실패 콜백에서 바로 다시 로드해도 안전)
  * `destroy()` 호출 뒤에는 로드 결과를 전달하지 않음
* Cauly 광고 노출 실패 뒤 Cauly 광고 요청이 멈추던 문제 수정(Cauly SDK 3.1.26)

\[SDK 업데이트]

* AdMob SDK 13.11.0
* Cauly SDK 3.1.26 updated
* AdFit SDK 3.21.24
* Admize SDK 0.0.1
* LevelPlay SDK 9.6.1

## Version 1.1.0(2026.11.18)

\[주요 변경 사항]

* iOS 27 및 iPhone Duo 대응
* 진단 로그 수집 기능 추가 (기본값 수집하지 않음) — [주요공지 및 안내사항](notice.md) 참고
* Cauly 보상형 광고 지원
* AdMob 미디에이션용 Cauly 커스텀 이벤트 추가 (`AdWhaleAdMobCaulyEvent`)
* 광고 로드 안정성 개선
* 광고 로드 실패(300) 메시지에 실패 원인 추가

\[SDK 업데이트]

* AdMob SDK 13.11.0 updated
* Cauly SDK 3.1.25 updated
* AdFit SDK 3.21.24
* Admize SDK 0.0.1
* LevelPlay SDK 9.6.1 updated

## Version 1.0.0(2026.09.30)&#x20;

\[주요 변경 사항]

* AdWhale Mediation iOS SDK 최초 릴리스
* 지원 광고 형식 — 배너, 전면, 보상형, 네이티브, 앱 오프닝, 팝업
* 지원 네트워크 — AdMob, AdFit, Admize, Cauly, LevelPlay
* 최소 지원 버전 — iOS 15.0

\[SDK 업데이트]

* AdMob SDK 13.0.0 updated
* Cauly SDK 3.1.24 updated
* AdFit SDK 3.21.24 updated
* Admize SDK 0.0.1 updated
* LevelPlay SDK 9.5.0 updated
