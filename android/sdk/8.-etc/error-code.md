# Error code

ADwhale Mediation SDK에서 정의하는 Error code는 다음과 같습니다.

<table data-header-hidden><thead><tr><th width="94.28125">Code</th><th>상수</th><th>설명</th></tr></thead><tbody><tr><td>Code</td><td>상수</td><td>설명</td></tr><tr><td>100</td><td>INTERNAL_SUCCESS</td><td>성공(SDK 초기화 성공/광고 로드 성공)</td></tr><tr><td>200</td><td>INTERNAL_ERROR</td><td>연동 오류 - 파라미터 오설정이나 광고 준비가 안된 상태에서 표시 요청한 경우, 앱 종료·앱 내 화면 전환 광고를 표시할 수 없는 상태(화면 종료 중 등)에서 표시 요청한 경우, 로드 중 SDK 내부 오류가 난 경우(전면·보상형·앱 오프닝·앱 종료·앱 내 화면 전환)</td></tr><tr><td>300</td><td>MEDIATION_NETWORK_ERROR</td><td>광고 미충족 - 응답이 무효하거나, 모든 광고 네트워크에서 광고를 받지 못한 경우, 광고 네트워크가 광고를 표시하지 못한 경우(광고 네트워크에 따라 300 대신 그 네트워크의 오류 코드가 전달될 수 있음)</td></tr></tbody></table>

#### 광고 로드 실패 메시지

대상: 전면, 보상형, 앱 오프닝, 앱 종료, 앱 내 화면 전환 광고의 `onAdLoadFailed` String 값

| 코드    | String 값                                                              | 의미                                |
| ----- | --------------------------------------------------------------------- | --------------------------------- |
| `200` | `placementUid is required.`                                           | 연동 오류 (placementUid 미설정)          |
| `300` | `No ad mediation network found.` + 실패 원인                              | 광고를 채우지 못함 (설정된 네트워크 모두 실패)       |
| `300` | `Failed to load Mediation Ad Config Info. Network error. [config: …]` | 광고 설정 조회 실패 (네트워크 오류, 저장된 설정도 없음) |
| `300` | `Failed to load Mediation Ad Config Info. HTTP <상태>.` | 광고 설정 서버가 오류로 응답함 (저장된 설정도 없음, SDK 2.7.13 이상) |
| `300` | `Failed to load Mediation Ad Config Info. Timed out after 10s.` + `[config: …]`(앞선 시도가 실패했을 때만) | 광고 설정 응답이 10초 안에 오지 않음 (저장된 설정도 없음, SDK 2.7.12 이상) |
| `200` | `internal exception occurred.` + 원인 | 로드 중 SDK 내부 오류 (SDK 2.7.12 이상) |

**실패 원인 표기 (SDK 2.7.10 이상)**

실패한 네트워크마다 메시지 뒤에 원인이 붙습니다.

| 원인            | 표기 예                                |
| ------------- | ----------------------------------- |
| 시간 초과         | `[ADMOB: timeout 10s]`              |
| 광고 네트워크 오류 응답 | `[ADMOB: code=3, message=No fill.]` |
| 예외 · 설정 항목 오류로 건너뜀 | `[LEVELPLAY: error, …]`             |
| 이전에 받은 광고 설정으로 진행 (SDK 2.7.13 이상) | `[config: cache (network)]` |
| 진단 로그가 전송되는 로드 (SDK 2.7.13 이상) | `[load_id: …]` (메시지 끝) |

AdMob·AdManager의 오류 응답에는 하위 네트워크별 오류가 함께 붙습니다(SDK 2.7.13 이상). 예: `[ADMOB: code=3, message=No fill. (sources: …)]`

예: `No ad mediation network found. [ADMOB: timeout 10s] [LEVELPLAY: code=509, message=No ads to show]`

{% hint style="info" %}
메시지는 원인 분석용이며 내용이 바뀔 수 있습니다. 결과 판단은 메시지 문자열이 아니라 코드(`300`)로 해 주세요.
배너 계열의 광고 영역 처리는 `onAdLoaded`(네이티브는 `onNativeAdLoaded`)를 받은 적이 있는지로 판단해 주세요.
{% endhint %}

#### 배너 · 프리로드 배너 · 네이티브 광고 로드 실패 메시지

대상: 배너 `onAdLoadFailed`, 프리로드 배너 `onAdLoadFailed`, 네이티브 `onNativeAdFailedToLoad`의 String 값

| 코드 | String 값 | 의미 |
| --- | --- | --- |
| `200` | `placementUid is required.` 등 | 연동 오류 (필수 설정 누락) |
| `300` | `No ad mediation network found.` + 실패 원인 | 첫 로드에서 광고를 채우지 못함 |
| `300` | `No ad mediation network found. Previous ad is still showing.` + 실패 원인 | 갱신 중 광고를 채우지 못함. 이전 광고 노출 유지, 자동 갱신 멈춤 |
| `300` | `Failed to load Mediation Ad Config Info. Network error. [config: …]` 또는 `Failed to load Mediation Ad Config Info. HTTP <상태>.` | 광고 설정 조회 실패 (통신 오류·서버 오류, SDK 2.7.13 이상) |
| `300` | `Failed to parse Mediation Ad Config Info.`로 시작 | 광고 설정 응답의 내용이 올바르지 않음 |
| `300` | `internal exception occurred.` + 원인 | 로드 중 SDK 내부 오류 |

SDK 2.7.13부터 배너 · 프리로드 배너 · 네이티브에도 실패한 네트워크별 원인이 붙습니다(표기는 위 「실패 원인 표기」와 같음). 이전 광고가 노출 중이면 원인은 `Previous ad is still showing.` 뒤에 붙습니다.

처리 방법은 [배너](../4./undefined-1.md) 페이지의 「onAdLoadFailed 후처리 가이드」를 참고하세요.

#### 오퍼월 표시 실패 코드

오퍼월(`onOfferwallShowFailed`)은 위 코드 대신 `1001` ~ `1011`을 사용합니다. 코드별 원인과 조치는 [오퍼월](../3./offerwall.md) 페이지의 「8. 실패 코드」를 참고하세요.
