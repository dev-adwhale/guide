# 오퍼월

{% hint style="info" %}
오퍼월은 앱 사용자가 앱 설치·실행, 회원가입 같은 여러 광고에 참여하고 포인트를 적립하는 광고 형식입니다. ADwhale Mediation SDK는 PointClick 오퍼월을 엽니다. SDK 2.7.13부터 지원하며, PointClick 어댑터가 필요합니다.
{% endhint %}

#### **1. 주요특징**

* 로드 단계 없이 `showOfferwall()` 한 번으로 오퍼월을 엽니다.
* 광고 목록, 참여, 적립 내역 화면은 PointClick 오퍼월이 제공합니다.
* 보상 적립은 PointClick 서버가 매체 서버로 보내는 포스트백으로 받습니다.
* 결과 콜백은 오퍼월을 열지 못했을 때만 전달됩니다.

#### 2. 연동 준비

1. [1.3 프로젝트 빌드 설정](../1./1.3-build.gradle.md)에 따라 PointClick SDK 저장소와 jitpack 저장소를 추가하고, PointClick 어댑터 의존성을 추가합니다. 두 저장소 중 하나라도 빠지면 빌드가 실패합니다.
2. 릴리스 빌드에 난독화를 쓰면 [1.4 난독화(proguard) 설정](../1./1.4-proguard.md)의 오퍼월·PointClick 어댑터 항목을 추가합니다.
3. 앱 시작 시 [SDK 초기화](../2.-sdk/README.md)(`AdWhaleMediationAds.init`)를 먼저 호출합니다.
4. 오퍼월 지면(placement uid)과 적립 포스트백 주소 등록은 AdWhale 담당자에게 문의해 주세요.

{% hint style="info" %}
PointClick SDK 초기화, 사용자 설정, 앱 설치 감지 등록은 ADwhale SDK가 처리합니다. 앱에서 PointClick SDK를 직접 초기화하지 않아도 됩니다.
{% endhint %}

#### 3. 기본 구현 샘플코드

`AdWhaleMediationOfferwall` 클래스를 사용하여 오퍼월을 여는 기본적인 구현 방법입니다.

{% tabs %}
{% tab title="Java" %}
```java
private AdWhaleMediationOfferwall offerwall;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    // 1. 인스턴스 생성 (placementUid)
    offerwall = new AdWhaleMediationOfferwall("발급받은 오퍼월 placement uid 값");

    // 2. 오퍼월 열기 버튼
    findViewById(R.id.btn_offerwall).setOnClickListener(v -> showOfferwall());
}

private void showOfferwall() {
    // 3. 사용자 ID 설정 (필수)
    offerwall.setUserId("로그인한 사용자 ID");

    // 4. 오퍼월 열기 (SDK 초기화 뒤에 호출)
    offerwall.showOfferwall(this, new AdWhaleMediationOfferwallListener() {
        @Override
        public void onOfferwallShowFailed(int statusCode, String message) {
            // 오퍼월을 열지 못함 (statusCode: 1001~1011)
        }
    });
}

@Override
protected void onResume() {
    super.onResume();
    // 오퍼월에서 돌아오면 호출됩니다. 포인트 잔액 등은 여기서 매체 서버에서 다시 받아 오세요.
}

@Override
protected void onDestroy() {
    if (offerwall != null) {
        // 5. 폐기
        offerwall.destroy();
        offerwall = null;
    }
    super.onDestroy();
}
```
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
private var offerwall: AdWhaleMediationOfferwall? = null

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)

    // 1. 인스턴스 생성 (placementUid)
    offerwall = AdWhaleMediationOfferwall("발급받은 오퍼월 placement uid 값")

    // 2. 오퍼월 열기 버튼
    findViewById<Button>(R.id.btn_offerwall).setOnClickListener { showOfferwall() }
}

private fun showOfferwall() {
    val ad = offerwall ?: return

    // 3. 사용자 ID 설정 (필수)
    ad.setUserId("로그인한 사용자 ID")

    // 4. 오퍼월 열기 (SDK 초기화 뒤에 호출)
    ad.showOfferwall(this, object : AdWhaleMediationOfferwallListener {
        override fun onOfferwallShowFailed(statusCode: Int, message: String?) {
            // 오퍼월을 열지 못함 (statusCode: 1001~1011)
        }
    })
}

override fun onResume() {
    super.onResume()
    // 오퍼월에서 돌아오면 호출됩니다. 포인트 잔액 등은 여기서 매체 서버에서 다시 받아 오세요.
}

override fun onDestroy() {
    // 5. 폐기
    offerwall?.destroy()
    offerwall = null
    super.onDestroy()
}
```
{% endtab %}

{% tab title="Compose" %}
```kotlin
@Composable
private fun OfferwallScreen(
    placementUid: String,
    userId: String?
) {
    var isInited by remember { mutableStateOf(false) }

    val context = LocalContext.current
    val activity = context as? ComponentActivity
    val lifecycleOwner = LocalLifecycleOwner.current

    // 1. SDK 초기화
    LaunchedEffect(Unit) {
        AdWhaleMediationAds.init(
            context,
            object : AdWhaleMediationOnInitCompleteListener {
                override fun onInitComplete(statusCode: Int, message: String) {
                    Log.i("OfferwallScreen", "onInitComplete($statusCode, $message)")
                    isInited = true
                }
            }
        )
    }

    // 2. 인스턴스 생성 (placementUid)
    val offerwall = remember(placementUid) { AdWhaleMediationOfferwall(placementUid) }

    // 3. dispose 시 destroy
    DisposableEffect(offerwall) {
        onDispose {
            offerwall.destroy()
        }
    }

    // 4. 오퍼월에서 돌아온 뒤 처리 (ON_RESUME)
    DisposableEffect(lifecycleOwner) {
        val observer = LifecycleEventObserver { _, event ->
            if (event == Lifecycle.Event.ON_RESUME) {
                // 포인트 잔액 등은 여기서 매체 서버에서 다시 받아 오세요.
            }
        }
        lifecycleOwner.lifecycle.addObserver(observer)
        onDispose {
            lifecycleOwner.lifecycle.removeObserver(observer)
        }
    }

    // UI
    Button(
        onClick = {
            activity?.let {
                // 5. 사용자 ID 설정 (필수) 후 오퍼월 열기
                offerwall.setUserId(userId)
                offerwall.showOfferwall(it, object : AdWhaleMediationOfferwallListener {
                    override fun onOfferwallShowFailed(statusCode: Int, message: String?) {
                        Log.e("OfferwallScreen", "onOfferwallShowFailed($statusCode, $message)")
                    }
                })
            }
        },
        enabled = isInited && activity != null
    ) {
        Text("오퍼월 열기")
    }
}
```
{% endtab %}
{% endtabs %}

#### 4. API 설명

{% tabs %}
{% tab title="Java" %}
**AdWhaleMediationOfferwall 클래스 API 설명**

```java
public AdWhaleMediationOfferwall(String placementUid)
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>String</td><td>오퍼월 placementUid 값(발급 필요)</td></tr></tbody></table>

```java
public void setUserId(String userId) // 필수. 오퍼월을 열 때 전달할 사용자 ID
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>String</td><td>로그인한 사용자를 구분하는 ID. 조건은 아래 「5. 사용자 ID」를 참고하세요. 전달한 사용자 ID는 PointClick 서버로 전송되어 적립 포스트백에 실립니다. null이거나 비어 있으면 오퍼월을 열지 않고 <mark style="color:red;"><code>1006</code></mark>을 전달합니다.</td></tr></tbody></table>

```java
public void setTitle(String title) // 선택. 오퍼월 제목
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>String</td><td>오퍼월 제목. 설정하지 않으면 앱 이름을 씁니다. 현재 오퍼월 화면에는 표시되지 않을 수 있습니다.</td></tr></tbody></table>

```java
public void showOfferwall(Activity activity, AdWhaleMediationOfferwallListener listener) // 오퍼월 열기
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>android.app.Activity</td><td>오퍼월을 여는 화면의 Activity. Fragment에서는 <code>requireActivity()</code></td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationOfferwallListener</td><td>오퍼월을 열지 못했을 때 결과를 받는 리스너. null이면 결과를 받지 않습니다.</td></tr></tbody></table>

```java
public String getPlacementUid() // 생성할 때 넣은 placementUid
```

```java
public void destroy() // onDestroy() 시 호출 혹은 더 이상 오퍼월을 열지 않을 때 호출
```

\
**AdWhaleMediationOfferwallListener 클래스 API 설명**

```java
public void onOfferwallShowFailed(int statusCode, String message) // 오퍼월을 열지 못했을 때
```

<table data-header-hidden><thead><tr><th width="123.40234375">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>int</td><td><mark style="color:red;"><code>1001</code></mark> ~ <mark style="color:red;"><code>1011</code></mark> = 실패 코드(아래 「8. 실패 코드」)</td></tr><tr><td>String</td><td>실패 메시지</td></tr></tbody></table>
{% endtab %}

{% tab title="Kotlin" %}
**AdWhaleMediationOfferwall 클래스 API 설명**

```kotlin
AdWhaleMediationOfferwall(placementUid: String)  // 오퍼월 placementUid 값(발급 필요)
fun setUserId(userId: String?)                   // 필수. 로그인한 사용자 ID. null이거나 비어 있으면 1006
fun setTitle(title: String?)                     // 선택. 오퍼월 제목(설정하지 않으면 앱 이름). 현재 오퍼월 화면에는 표시되지 않을 수 있음
fun showOfferwall(activity: Activity, listener: AdWhaleMediationOfferwallListener?)  // 오퍼월 열기
val placementUid: String                         // 생성할 때 넣은 placementUid
fun destroy()                                    // onDestroy() 시 호출 혹은 더 이상 오퍼월을 열지 않을 때 호출
```

**AdWhaleMediationOfferwallListener 클래스 API 설명**

```kotlin
fun onOfferwallShowFailed(statusCode: Int, message: String?)  // 오퍼월을 열지 못했을 때 (statusCode: 1001~1011)
```

전달한 사용자 ID는 PointClick 서버로 전송되어 적립 포스트백에 실립니다. 사용자 ID 조건은 아래 「5. 사용자 ID」를 참고하세요.
{% endtab %}

{% tab title="Compose" %}
Compose에서도 Kotlin 탭과 같은 API를 사용합니다.

```kotlin
AdWhaleMediationOfferwall(placementUid: String)  // 오퍼월 placementUid 값(발급 필요)
fun setUserId(userId: String?)                   // 필수. 로그인한 사용자 ID. null이거나 비어 있으면 1006
fun setTitle(title: String?)                     // 선택. 오퍼월 제목(설정하지 않으면 앱 이름). 현재 오퍼월 화면에는 표시되지 않을 수 있음
fun showOfferwall(activity: Activity, listener: AdWhaleMediationOfferwallListener?)  // 오퍼월 열기
val placementUid: String                         // 생성할 때 넣은 placementUid
fun destroy()                                    // DisposableEffect 의 onDispose 에서 호출
```

```kotlin
fun onOfferwallShowFailed(statusCode: Int, message: String?)  // 오퍼월을 열지 못했을 때 (statusCode: 1001~1011)
```
{% endtab %}
{% endtabs %}

#### 5. 사용자 ID

* **필수입니다.** `showOfferwall()`을 호출하기 전에 `setUserId()`로 로그인한 사용자의 ID를 설정해 주세요. 없으면 `1006`으로 실패합니다.
* SDK는 사용자 ID를 바꾸지 않고(해싱 등) 그대로 PointClick에 전달합니다. 전달한 사용자 ID는 PointClick 서버로 전송되어 적립 포스트백에 실립니다.
* 사용자 ID 조건
  * 최대 64자
  * 사용자마다 고유한 값
  * 바뀌지 않는 값
  * 이메일 주소, 전화번호 같은 민감한 개인정보를 쓰지 마세요.
* 로그아웃한 상태에서는 `setUserId(null)`로 비우세요. 오퍼월을 열지 않고 `1006`을 전달하므로 로그인 화면으로 안내할 수 있습니다.

#### 6. 보상 적립과 오퍼월에서 돌아온 뒤

* 보상 적립은 PointClick 서버가 매체 서버로 보내는 **포스트백**으로 받습니다. 앱에는 적립 콜백이 없습니다.
* 포스트백 주소 등록과 요청 형식은 AdWhale 담당자에게 문의해 주세요.
* 오퍼월에서 돌아온 뒤 할 일(포인트 잔액 갱신 등)은 오퍼월을 연 화면의 `onResume`에서 처리해 주세요. 오퍼월이 닫혔다는 콜백은 없습니다.

#### 7. 매니페스트에 합쳐지는 항목

PointClick 어댑터를 추가하면 PointClick SDK의 매니페스트 설정이 앱에 합쳐집니다.

| 항목 | 내용 |
| --- | --- |
| 권한 | `READ_PHONE_STATE`, `WRITE_EXTERNAL_STORAGE`, `INTERNET`, `ACCESS_WIFI_STATE`, `ACCESS_NETWORK_STATE`, `AD_ID`. `WRITE_EXTERNAL_STORAGE` 때문에 매니페스트 병합 때 `READ_EXTERNAL_STORAGE`도 함께 추가됩니다. PointClick SDK는 실행 중에 권한을 요청하지 않습니다 |
| `<queries>` | 런처 앱 조회. 설치형 광고의 참여 확인에 씁니다 |
| `<application>` | `android:usesCleartextTraffic="true"` |
| 오퍼월 화면 | 세로로 고정됩니다 |

{% hint style="warning" %}
앱 매니페스트의 `<application>`에 `android:usesCleartextTraffic="false"`를 직접 적어 두었다면 매니페스트 병합 오류가 날 수 있습니다. 이때는 `<application>`에 `tools:replace="android:usesCleartextTraffic"`를 추가해 앱에 적은 값을 쓰도록 지정할 수 있습니다.
{% endhint %}

#### 8. 실패 코드

`onOfferwallShowFailed`로 전달되는 코드입니다. 상수는 `ADWHALE_OFFERWALL_RESULT_CODE`에 있습니다.

| 코드 | String 값 | 원인 | 조치 |
| --- | --- | --- | --- |
| `1001` | `Offerwall show is already in progress.` | 같은 객체의 이전 `showOfferwall()`이 아직 오퍼월을 여는 중 | 이전 호출이 끝난 뒤 다시 호출 |
| `1002` | `placementUid is required.` | placementUid가 없음 | 생성자에 발급받은 placementUid 전달 |
| `1003` | `Activity is null or finishing.` | Activity가 null이거나 종료 중 | 화면이 보이는 상태에서 호출 |
| `1004` | `AdWhale SDK is not initialized.` | SDK 초기화 전 | `AdWhaleMediationAds.init()`을 먼저 호출 |
| `1005` | `Offerwall is not available for child-directed apps.` | 아동 대상 설정(`setCoppa(true)`)이 켜져 있음 | 아동 대상 앱에서는 오퍼월을 쓸 수 없음 |
| `1006` | `userId is required.` | 사용자 ID가 없음 | `setUserId()`로 로그인한 사용자 ID 설정 |
| `1007` | `Failed to get offerwall config.` | 오퍼월 설정을 받지 못함(네트워크 오류 등) | 잠시 뒤 다시 시도 |
| `1008` | `No offerwall network in config.` | 지면에 오퍼월 설정이 없음 | placementUid와 지면 설정을 AdWhale 담당자에게 확인 |
| `1009` | `Offerwall adapter not found.` | PointClick 어댑터가 앱에 없음 | PointClick 어댑터 의존성과 난독화 설정 확인 |
| `1011` | `Failed to show offerwall.` | 오퍼월을 여는 중 오류 | 로그를 확인하고 AdWhale 담당자에게 문의 |

{% hint style="info" %}
다른 광고 형식은 광고 설정을 받지 못하면 `300`을 전달하지만, 오퍼월은 `1007`을 전달합니다. 메시지는 원인 분석용이며 내용이 바뀔 수 있습니다. 결과 판단은 메시지 문자열이 아니라 코드로 해 주세요.
{% endhint %}

#### **9. 주의사항**

**결과 콜백**

* `onOfferwallShowFailed`는 SDK가 오퍼월을 열기 전에 알 수 있는 실패만 전달합니다. 오퍼월이 열렸거나 닫혔다는 콜백은 없습니다.
* 다음 경우에는 오퍼월이 열리지 않아도 실패 콜백이 오지 않습니다.
  * 광고 추적이 제한된 기기: PointClick 안내 화면만 표시됩니다.
  * 네트워크 연결이 불안정한 경우: PointClick 안내 메시지만 표시됩니다.

**SDK 초기화**

* 오퍼월을 열기 전에 `AdWhaleMediationAds.init()`을 호출해 주세요. 호출하지 않으면 `1004`로 실패합니다.
* 오퍼월 안의 동영상 광고도 앱에서 SDK 초기화를 먼저 호출해야 정상 동작합니다.

**아동 대상 앱**

* 아동 대상 설정(`setCoppa(true)`)이 켜져 있으면 오퍼월을 열지 않고 `1005`를 전달합니다. 설정 방법은 [2.3 타겟팅 설정](../2.-sdk/2.3.md)을 참고하세요.

**호출 스레드**

* `showOfferwall()`, `destroy()`는 다른 스레드에서 호출해도 SDK가 메인 스레드로 넘겨 처리합니다.
* 실패 콜백(`onOfferwallShowFailed`)은 메인 스레드로, `showOfferwall()` 호출이 반환된 뒤에 전달됩니다. `showOfferwall()` 한 번에 최대 한 번 전달됩니다.

**다시 열기**

* 같은 객체로 오퍼월을 여러 번 열 수 있습니다.
* `showOfferwall()`을 호출하면 오퍼월 설정을 받은 뒤 오퍼월이 열립니다. 그 사이에 같은 객체로 다시 호출하면 `1001`을 전달합니다.

**리소스 해제**

* `onDestroy()`에서 `destroy()`를 호출하세요.
* `destroy()`를 호출하면 열기 준비 중이던 요청은 취소되고 결과도 전달되지 않습니다. 이후 `showOfferwall()` 호출은 무시됩니다. 이미 열린 오퍼월은 닫지 않습니다.

**테스트**

* 테스트용 오퍼월 지면은 AdWhale 담당자에게 문의해 주세요.
