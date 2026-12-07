# 앱 종료

{% hint style="info" %}
앱종료광고(Exit Popup Ad)는 사용자가 앱을 종료하려 할 때(예: 백키 입력) 노출되는 팝업형 광고입니다. 종료 확인 다이얼로그 대신 또는 함께 사용하여 이탈 전 마지막 노출 기회를 제공합니다.
{% endhint %}

#### **1. 주요특징**

* 앱 종료 시점(백키 등)에 노출되는 팝업형 광고
* 메인/보조 버튼 텍스트 및 설명 문구 커스터마이징 지원 (일부 광고 소스에만 적용되며, 타게팅 설정을 지원하지 않는 경우 적용되지 않을 수 있습니다.)
* 다양한 옵션 설정 지원 (placementName, region, gcoder)
* 로드, 표시, 닫힘 등 이벤트 기반 콜백 시스템으로 광고 상태 추적 가능

#### 2. 기본 구현 샘플코드 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

`AdWhaleMediationExitPopupAd` 클래스를 사용하여 앱 종료 광고를 로드하고 표시하는 기본적인 구현 방법입니다.

{% tabs %}
{% tab title="Java" %}
```java
private AdWhaleMediationExitPopupAd exitPopupAd;
private boolean isLoaded = false;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    // 1. 인스턴스 생성 (placementUid)
    exitPopupAd = new AdWhaleMediationExitPopupAd("발급받은 placement uid 값");

    // 2. 리스너 등록
    exitPopupAd.setAdWhaleMediationExitPopupAdListener(new AdWhaleMediationExitPopupAdListener() {
        @Override public void onAdLoaded() { 
            // 로드 성공
            isLoaded = true;
        }
        
        @Override public void onAdLoadFailed(int statusCode, String message) { 
            // 로드 실패 
            isLoaded = false;
        }
        
        @Override public void onAdShowed() { 
            // 표시됨
            isLoaded = false;
        }
        
        @Override public void onAdShowFailed(int statusCode, String message) { 
            // 표시 실패
            isLoaded = false;
        }
        
        @Override public void onAdClicked() { 
            // 클릭 
            isLoaded = false;
        }
        
        @Override public void onAdClosed(ADWHALE_POPUP_AD_CLOSE_REASON reason) { 
            // 닫힘 (사유 포함)
            isLoaded = false;
        }
    });

    // 3. 로드
    exitPopupAd.loadAd();
}

@Override
public boolean onKeyDown(int keyCode, KeyEvent event) {
    if (keyCode == KeyEvent.KEYCODE_BACK) {
        if(isLoaded){
            // 4. 표시 (onAdLoaded 이후, 예: 백키 입력 시)
            exitPopupAd.showAd(activity, getSupportFragmentManager());        
        }
        return true;
    }
    return super.onKeyDown(keyCode, event);
}

@Override
protected void onResume() {
    if (exitPopupAd != null)
        exitPopupAd.resume(this); // 필수 호출
    super.onResume();
}

@Override
protected void onDestroy() {
    if (exitPopupAd != null) {
        // 5. 폐기
        exitPopupAd.destroy();
        exitPopupAd = null;
    }
    super.onDestroy();
}
```
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
private var exitPopupAd: AdWhaleMediationExitPopupAd? = null
private var isLoaded: Boolean = false
    
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    // 1. 인스턴스 생성
    exitPopupAd = AdWhaleMediationExitPopupAd("발급받은 placement uid 값")

    // 2. 리스너 등록
    exitPopupAd?.setAdWhaleMediationExitPopupAdListener(
        object : AdWhaleMediationExitPopupAdListener {

            override fun onAdLoaded() {
                isLoaded = true
            }

            override fun onAdLoadFailed(statusCode: Int, message: String?) {
                isLoaded = false
            }

            override fun onAdShowed() {
                isLoaded = false
            }

            override fun onAdShowFailed(statusCode: Int, message: String?) {
                isLoaded = false
            }

            override fun onAdClicked() {
                isLoaded = false
            }

            override fun onAdClosed(reason: ADWHALE_POPUP_AD_CLOSE_REASON?) {
                isLoaded = false
            }
        }
    )

    // 3. 로드
    exitPopupAd?.loadAd()
}

override fun onKeyDown(keyCode: Int, event: KeyEvent?): Boolean {
    if (keyCode == KeyEvent.KEYCODE_BACK) {
        if (isLoaded) {
            // 4. 광고 표시
            exitPopupAd?.showAd(this, supportFragmentManager)
        } else {
            finish()
        }
        return true
    }
    return super.onKeyDown(keyCode, event)
}

override fun onResume() {
    super.onResume()
    exitPopupAd?.resume(this) // 필수 호출
}

override fun onDestroy() {
    exitPopupAd?.destroy()
    exitPopupAd = null
    super.onDestroy()
}
```
{% endtab %}

{% tab title="Compose" %}
```kotlin
@Composable
fun ExitPopupAdSample() {

    val context = LocalContext.current
    val activity = context as Activity
    val fragmentManager = (activity as AppCompatActivity).supportFragmentManager

    var isLoaded by remember { mutableStateOf(false) }

    // recomposition 방지
    val exitPopupAd = remember {
        // 1. 인스턴스 생성 (placementUid)
        AdWhaleMediationExitPopupAd("발급받은 placement uid 값")
    }

    DisposableEffect(Unit) {

        // 2. 리스너 등록
        exitPopupAd.setAdWhaleMediationExitPopupAdListener(
            object : AdWhaleMediationExitPopupAdListener {

                override fun onAdLoaded() {
                    isLoaded = true
                }

                override fun onAdLoadFailed(statusCode: Int, message: String?) {
                    isLoaded = false
                }

                override fun onAdShowed() {
                    isLoaded = false
                }

                override fun onAdShowFailed(statusCode: Int, message: String?) {
                    isLoaded = false
                }

                override fun onAdClicked() {
                    isLoaded = false
                }

                override fun onAdClosed(reason: ADWHALE_POPUP_AD_CLOSE_REASON?) {
                    isLoaded = false
                }
            }
        )

        // 3. 로드
        exitPopupAd.loadAd()

        onDispose {
            // 5. 폐기
            exitPopupAd.destroy()
        }
    }

    // Compose 방식 Back 처리
    BackHandler {
        if (isLoaded) {
            // 4. 표시
            exitPopupAd.showAd(activity, fragmentManager)
        } else {
            activity.finish()
        }
    }
}
```
{% endtab %}
{% endtabs %}

#### 3. API 설명 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

{% tabs %}
{% tab title="Java" %}
**AdWhaleMediationExitPopupAd 클래스 API 설명**

```java
public AdWhaleMediationExitPopupAd(String placementUid)
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>String</td><td>placementUid 값(발급 필요)</td></tr></tbody></table>

```java
public void setAdWhaleMediationExitPopupAdListener(AdWhaleMediationExitPopupAdListener listener)
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td><p>net.adwhale.sdk.mediation.ads.</p><p>AdWhaleMediationExitPopupAdListener</p></td><td>앱 종료 미디에이션 광고 호출 콜백 리스너</td></tr></tbody></table>

```java
public void loadAd() // 미디에이션 앱 종료 광고로드
```

```java
public void showAd(Activity activity, FragmentManager fragmentManager) // 미디에이션 앱 종료 광고로드 후 표시할 때 호출
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>android.app.Activity</td><td>Android Activity 클래스</td></tr><tr><td>androidx.fragment.app.FragmentManager</td><td>Android FragmentManager 클래스</td></tr></tbody></table>

```java
public void setCustomizeButtonText(String primaryButtonText, String secondaryButtonText)
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>String</td><td>종료 팝업의 메인 버튼 텍스트에 넣을 커스텀 문구. 앱 종료 버튼 문구를 넣으세요. 이 버튼을 누르면 <code>onAdClosed</code>에 <code>PRIMARY_BUTTON</code>이 전달됩니다.</td></tr><tr><td>String</td><td>종료 팝업의 보조 버튼 텍스트에 넣을 커스텀 문구</td></tr></tbody></table>

```java
public void setCustomDescription(String descriptionText)
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>String</td><td>종료 팝업의 설명 텍스트에 넣을 커스텀 문구</td></tr></tbody></table>

```java
public void resume() // onResume() 시 호출
```

```java
public void destroy() // onDestroy() 시 호출 혹은 더 이상 광고를 요청하지 않고 싶을 때 호출
```

\
**AdWhaleMediationExitPopupAdListener 클래스 API 설명**

```java
public void onAdLoaded() // 미디에이션 앱 종료 광고요청 성공 시
```

```java
public void onAdLoadFailed(int statusCode, String message) // 미디에이션 앱 종료 광고요청 실패 시
```

<table data-header-hidden><thead><tr><th width="130.953125">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>int</td><td><p><mark style="color:red;"><code>200</code></mark> = 연동 오류(placementUid 오설정 등)</p><p>또는</p><p><mark style="color:red;"><code>300</code></mark> = 광고를 채우지 못함(워터폴 모두 소진)</p></td></tr><tr><td>String</td><td><p><mark style="color:red;"><code>placementUid is required.</code></mark> = 연동 오류 메시지</p><p>또는</p><p><mark style="color:red;"><code>No ad mediation network found.</code></mark> = 광고를 채우지 못함(워터폴 모두 소진). SDK 2.7.10부터 메시지 뒤에 실패한 네트워크별 원인이 붙습니다(예: [admob: timeout 10s] [levelplay: code=509, message=No ads to show]). 결과 판단은 메시지가 아니라 코드(300)로 해 주세요.</p></td></tr></tbody></table>

```java
public void onAdShowed() // 미디에이션 앱 종료 광고표시 후
```

```java
public void onAdShowFailed(int statusCode, String message) // 미디에이션 앱 종료 광고표시 실패 시
```

{% hint style="info" %}
**onAdShowFailed  후처리 가이드**

* 광고 표시 실패 시 onAdShowFailed가 콜백됩니다. **`showAd()` 를 호출했으나 표시할 광고가 준비되지 않은 경우에도 발생합니다.**
* 화면이 종료 중이거나 광고 네트워크가 광고를 표시하지 못한 경우에도 발생합니다. 이때 `onAdShowed`는 오지 않으며, 노출 실패는 노출 1번에 1번만 전달됩니다.
*   표시할 광고가 준비되지 않은 상태에서 `showAd(activity, fragmentManager)` 를 호출하면 **`onAdShowFailed` 가 발생합니다.**

    ```
    statusCode : 200
    message    : "No exit popup ad is ready to show."
    ```

    앱 종료 광고는 노출에 실패해도 앱의 흐름은 계속 진행되어야 합니다. 이 콜백에서 원래 하려던 동작(앱 종료 / 화면 이동)을 이어서 수행하세요.

    ```java
    @Override
    public void onAdShowFailed(int statusCode, String message) {
        Log.w("Ad", "show failed: " + statusCode + " " + message);
        proceedWithoutAd();   // 광고 없이 원래 흐름 진행
    }
    ```
{% endhint %}

<table data-header-hidden><thead><tr><th width="125.84375">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>int</td><td><p><mark style="color:red;"><code>200</code></mark> = 아직 로딩 중에 show 호출 시</p><p>또는</p><p><mark style="color:red;"><code>300</code></mark> = 광고를 채우지 못함(워터폴 모두 소진)</p></td></tr><tr><td>String</td><td>연동 오류 메시지</td></tr></tbody></table>

```java
public void onAdClosed(ADWHALE_POPUP_AD_CLOSE_REASON adwhaleExitPopupAdCloseReason) // 미디에이션 앱 종료 광고닫기. 닫힘 사유 전달
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td><p>net.adwhale.sdk.mediation.ads.</p><p>ADWHALE_POPUP_AD_CLOSE_REASON</p></td><td>닫힘 사유 (사유 종류: UNKNOWN, PRIMARY_BUTTON, SECONDARY_BUTTON, OUTSIDE_TOUCH, BACK_PRESS, TODAY_DISMISS, AMBIGUOUS_CANCEL)<br><strong>* 닫힘 사유 콜백 시 파라미터값은 광고 소스, 광고 네트워크 마다 조금씩 상이할 수 있습니다.</strong></td></tr></tbody></table>



```java
public void onAdClicked() // 미디에이션 앱 종료 광고클릭 시
```
{% endtab %}

{% tab title="Kotlin" %}
**AdWhaleMediationExitPopupAd 클래스 API 설명**

```kotlin
AdWhaleMediationExitPopupAd(placementUid : String)
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>String</td><td>placementUid 값(발급 필요)</td></tr></tbody></table>

```kotlin
fun setAdWhaleMediationExitPopupAdListener(listener : AdWhaleMediationExitPopupAdListener) : Unit
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td><p>net.adwhale.sdk.mediation.ads.</p><p>AdWhaleMediationExitPopupAdListener</p></td><td>앱 종료 미디에이션 광고 호출 콜백 리스너</td></tr></tbody></table>

```kotlin
fun loadAd() : Unit // 미디에이션 앱 종료 광고로드
```

```kotlin
fun showAd(activity : Activity, fragmentManager : FragmentManager) : Unit // 미디에이션 앱 종료 광고로드 후 표시할 때 호출
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>android.app.Activity</td><td>Android Activity 클래스</td></tr><tr><td>androidx.fragment.app.FragmentManager</td><td>Android FragmentManager 클래스</td></tr></tbody></table>

```kotlin
fun setCustomizeButtonText(primaryButtonText : String, secondaryButtonText : String) : Unit
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>String</td><td>종료 팝업의 메인 버튼 텍스트에 넣을 커스텀 문구. 앱 종료 버튼 문구를 넣으세요. 이 버튼을 누르면 <code>onAdClosed</code>에 <code>PRIMARY_BUTTON</code>이 전달됩니다.</td></tr><tr><td>String</td><td>종료 팝업의 보조 버튼 텍스트에 넣을 커스텀 문구</td></tr></tbody></table>

```kotlin
fun setCustomDescription(descriptionText : String) : Unit
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>String</td><td>종료 팝업의 설명 텍스트에 넣을 커스텀 문구</td></tr></tbody></table>

```kotlin
fun resume() : Unit // onResume() 시 호출
```

```kotlin
fun destroy() : Unit // onDestroy() 시 호출 혹은 더 이상 광고를 요청하지 않고 싶을 때 호출
```

\
**AdWhaleMediationExitPopupAdListener 클래스 API 설명**

```kotlin
fun onAdLoaded() : Unit // 미디에이션 앱 종료 광고요청 성공 시
```

```kotlin
fun onAdLoadFailed(statusCode : Int, message : String) : Unit // 미디에이션 앱 종료 광고요청 실패 시
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>int</td><td><p>광고로드 결과 코드</p><p>(<mark style="color:red;">200 또는 300</mark>)</p></td></tr><tr><td>String</td><td><p>광고로드 결과 메시지</p><p>(<mark style="color:red;">"Internal error occurred..." 또는 "Mediation network error occurred..."</mark>)</p></td></tr></tbody></table>

```kotlin
fun onAdShowed() : Unit // 미디에이션 앱 종료 광고표시 후
```

```kotlin
fun onAdShowFailed(statusCode : Int, message : String) : Unit // 미디에이션 앱 종료 광고표시 실패 시
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>int</td><td><p>광고표시 결과 코드</p><p>(<mark style="color:red;">200 또는 300</mark>)</p></td></tr><tr><td>String</td><td><p>광고표시 결과 메시지</p><p>(<mark style="color:red;">"Internal error occurred..." 또는 "Mediation network error occurred..."</mark>)</p></td></tr></tbody></table>

```kotlin
fun onAdClosed(adwhaleExitPopupAdCloseReason : ADWHALE_POPUP_AD_CLOSE_REASON) // 미디에이션 앱 종료 광고닫기. 닫힘 사유 전달
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td><p>net.adwhale.sdk.mediation.ads.</p><p>ADWHALE_POPUP_AD_CLOSE_REASON</p></td><td>닫힘 사유 (사유 종류: UNKNOWN, PRIMARY_BUTTON, SECONDARY_BUTTON, OUTSIDE_TOUCH, BACK_PRESS, TODAY_DISMISS, AMBIGUOUS_CANCEL)<br><strong>* 닫힘 사유 콜백 시 파라미터값은 광고 소스, 광고 네트워크 마다 조금씩 상이할 수 있습니다.</strong></td></tr></tbody></table>

```kotlin
fun onAdClicked() : Unit // 미디에이션 앱 종료 광고클릭 시
```
{% endtab %}

{% tab title="Compose" %}
**AdWhaleMediationExitPopupAd 클래스 API 설명**

```kotlin
AdWhaleMediationExitPopupAd(placementUid : String)
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>String</td><td>placementUid 값(발급 필요)</td></tr></tbody></table>

```kotlin
fun setAdWhaleMediationExitPopupAdListener(listener : AdWhaleMediationExitPopupAdListener) : Unit
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td><p>net.adwhale.sdk.mediation.ads.</p><p>AdWhaleMediationExitPopupAdListener</p></td><td>앱 종료 미디에이션 광고 호출 콜백 리스너</td></tr></tbody></table>

```kotlin
fun loadAd() : Unit // 미디에이션 앱 종료 광고로드
```

```kotlin
fun showAd(activity : Activity, fragmentManager : FragmentManager) : Unit // 미디에이션 앱 종료 광고로드 후 표시할 때 호출
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>android.app.Activity</td><td>Android Activity 클래스</td></tr><tr><td>androidx.fragment.app.FragmentManager</td><td>Android FragmentManager 클래스</td></tr></tbody></table>

```kotlin
fun setCustomizeButtonText(primaryButtonText : String, secondaryButtonText : String) : Unit
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>String</td><td>종료 팝업의 메인 버튼 텍스트에 넣을 커스텀 문구. 앱 종료 버튼 문구를 넣으세요. 이 버튼을 누르면 <code>onAdClosed</code>에 <code>PRIMARY_BUTTON</code>이 전달됩니다.</td></tr><tr><td>String</td><td>종료 팝업의 보조 버튼 텍스트에 넣을 커스텀 문구</td></tr></tbody></table>

```kotlin
fun setCustomDescription(descriptionText : String) : Unit
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>String</td><td>종료 팝업의 설명 텍스트에 넣을 커스텀 문구</td></tr></tbody></table>

```kotlin
fun resume() : Unit // onResume() 시 호출
```

```kotlin
fun destroy() : Unit // onDestroy() 시 호출 혹은 더 이상 광고를 요청하지 않고 싶을 때 호출
```

\
**AdWhaleMediationExitPopupAdListener 클래스 API 설명**

```kotlin
fun onAdLoaded() : Unit // 미디에이션 앱 종료 광고요청 성공 시
```

```kotlin
fun onAdLoadFailed(statusCode : Int, message : String) : Unit // 미디에이션 앱 종료 광고요청 실패 시
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>int</td><td><p>광고로드 결과 코드</p><p>(<mark style="color:red;">200 또는 300</mark>)</p></td></tr><tr><td>String</td><td><p>광고로드 결과 메시지</p><p>(<mark style="color:red;">"Internal error occurred..." 또는 "Mediation network error occurred..."</mark>)</p></td></tr></tbody></table>

```kotlin
fun onAdShowed() : Unit // 미디에이션 앱 종료 광고표시 후
```

```kotlin
fun onAdShowFailed(statusCode : Int, message : String) : Unit // 미디에이션 앱 종료 광고표시 실패 시
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>int</td><td><p>광고표시 결과 코드</p><p>(<mark style="color:red;">200 또는 300</mark>)</p></td></tr><tr><td>String</td><td><p>광고표시 결과 메시지</p><p>(<mark style="color:red;">"Internal error occurred..." 또는 "Mediation network error occurred..."</mark>)</p></td></tr></tbody></table>

```kotlin
fun onAdClosed(adwhaleExitPopupAdCloseReason : ADWHALE_POPUP_AD_CLOSE_REASON) // 미디에이션 앱 종료 광고닫기. 닫힘 사유 전달
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td><p>net.adwhale.sdk.mediation.ads.</p><p>ADWHALE_POPUP_AD_CLOSE_REASON</p></td><td>닫힘 사유 (사유 종류: UNKNOWN, PRIMARY_BUTTON, SECONDARY_BUTTON, OUTSIDE_TOUCH, BACK_PRESS, TODAY_DISMISS, AMBIGUOUS_CANCEL)<br><strong>* 닫힘 사유 콜백 시 파라미터값은 광고 소스, 광고 네트워크 마다 조금씩 상이할 수 있습니다.</strong></td></tr></tbody></table>

```kotlin
fun onAdClicked() : Unit // 미디에이션 앱 종료 광고클릭 시
```
{% endtab %}
{% endtabs %}

#### 4. 닫힘 사유 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

{% hint style="info" %}
&#x20;닫힘 사유 콜백 시 파라미터값은 광고 소스, 광고 네트워크 마다 조금씩 상이할 수 있습니다.
{% endhint %}

<table><thead><tr><th width="425.625">값</th><th>설명</th></tr></thead><tbody><tr><td><code>ADWHALE_POPUP_AD_CLOSE_REASON.UNKNOWN</code></td><td>알 수 없음</td></tr><tr><td><code>ADWHALE_POPUP_AD_CLOSE_REASON.PRIMARY_BUTTON</code></td><td>메인 버튼 터치</td></tr><tr><td><code>ADWHALE_POPUP_AD_CLOSE_REASON.SECONDARY_BUTTON</code></td><td>보조 버튼 터치</td></tr><tr><td><code>ADWHALE_POPUP_AD_CLOSE_REASON.OUTSIDE_TOUCH</code></td><td>영역 외 터치</td></tr><tr><td><code>ADWHALE_POPUP_AD_CLOSE_REASON.BACK_PRESS</code></td><td>백키 입력</td></tr><tr><td><code>ADWHALE_POPUP_AD_CLOSE_REASON.TODAY_DISMISS</code></td><td>당일 일회 노출 등으로 닫힘</td></tr><tr><td><code>ADWHALE_POPUP_AD_CLOSE_REASON.AMBIGUOUS_CANCEL</code></td><td>기타 취소</td></tr></tbody></table>

#### 5. 옵션 설정 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

{% tabs %}
{% tab title="Java" %}
```java
exitPopupAd.setRegion("서울시 강남구"); // 지역 타게팅 전용 API(옵션)
exitPopupAd.setGcoder(37.5665, 126.9780); // 지역 타게팅 전용 API(옵션)
```

{% hint style="info" %}
AdWhale SDK는 Cauly 네트워크를 지원하며, 광고 지역 타게팅을 위해 지역정보(Region, Gcoder)를 선택적으로 입력받고 있습니다. setRegion() 과 setGcoder() 관련 자세한 구현 방법은 아래 링크를 참고하세요.

[https://adwhale.gitbook.io/sdk-android-appendix/adwhale](https://adwhale.gitbook.io/sdk-android-appendix/adwhale)
{% endhint %}

```java
exitPopupAd.setPlacementName("app_exit_main");
```

{% hint style="info" %}
AdWhale SDK는 LevelPlay 네트워크를 지원하며, 각 Placement 별로 광고 노출을 구분하고자 할 때, `setPlacementName()` API를 통해 설정할 수 있습니다.
{% endhint %}

{% hint style="warning" %}
LevelPlay 콘솔에서 설정한 Placement 이름을 지정하면, 해당 Placement에 설정된 **보상 금액, 노출 제한 등의 설정이 적용된 광고**가 노출됩니다.\
설정하지 않으면 기본 Placement(Default Placement)가 사용됩니다.

***

배너 광고에는 **보상 조건, 제한 조건 등의 설정이 적용되지 않으며**, Placement는 **광고 위치 구분 및 분석 용도**로만 사용됩니다.
{% endhint %}
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
exitPopupAd.setRegion("서울시 강남구") // 지역 타게팅 전용 API(옵션)
exitPopupAd.setGcoder(37.5665, 126.9780) // 지역 타게팅 전용 API(옵션)
```

{% hint style="info" %}
AdWhale SDK는 Cauly 네트워크를 지원하며, 광고 지역 타게팅을 위해 지역정보(Region, Gcoder)를 선택적으로 입력받고 있습니다. setRegion() 과 setGcoder() 관련 자세한 구현 방법은 아래 링크를 참고하세요.

[https://adwhale.gitbook.io/sdk-android-appendix/adwhale](https://adwhale.gitbook.io/sdk-android-appendix/adwhale)
{% endhint %}

```kotlin
exitPopupAd.setPlacementName("app_exit_main") // 레벨플레이 placement name 연동 전용 API (옵션)
```

{% hint style="info" %}
AdWhale SDK는 LevelPlay 네트워크를 지원하며, 각 Placement 별로 광고 노출을 구분하고자 할 때, `setPlacementName()` API를 통해 설정할 수 있습니다.
{% endhint %}

{% hint style="warning" %}
LevelPlay 콘솔에서 설정한 Placement 이름을 지정하면, 해당 Placement에 설정된 **보상 금액, 노출 제한 등의 설정이 적용된 광고**가 노출됩니다.\
설정하지 않으면 기본 Placement(Default Placement)가 사용됩니다.

***

배너 광고에는 **보상 조건, 제한 조건 등의 설정이 적용되지 않으며**, Placement는 **광고 위치 구분 및 분석 용도**로만 사용됩니다.
{% endhint %}
{% endtab %}

{% tab title="Compose" %}
```kotlin
exitPopupAd.setRegion("서울시 강남구") // 지역 타게팅 전용 API(옵션)
exitPopupAd.setGcoder(37.5665, 126.9780) // 지역 타게팅 전용 API(옵션)
```

{% hint style="info" %}
AdWhale SDK는 Cauly 네트워크를 지원하며, 광고 지역 타게팅을 위해 지역정보(Region, Gcoder)를 선택적으로 입력받고 있습니다. setRegion() 과 setGcoder() 관련 자세한 구현 방법은 아래 링크를 참고하세요.

[https://adwhale.gitbook.io/sdk-android-appendix/adwhale](https://adwhale.gitbook.io/sdk-android-appendix/adwhale)
{% endhint %}

```kotlin
exitPopupAd.setPlacementName("app_exit_main") // 레벨플레이 placement name 연동 전용 API (옵션)
```

{% hint style="info" %}
AdWhale SDK는 LevelPlay 네트워크를 지원하며, 각 Placement 별로 광고 노출을 구분하고자 할 때, `setPlacementName()` API를 통해 설정할 수 있습니다.
{% endhint %}

{% hint style="warning" %}
LevelPlay 콘솔에서 설정한 Placement 이름을 지정하면, 해당 Placement에 설정된 **보상 금액, 노출 제한 등의 설정이 적용된 광고**가 노출됩니다.\
설정하지 않으면 기본 Placement(Default Placement)가 사용됩니다.

***

배너 광고에는 **보상 조건, 제한 조건 등의 설정이 적용되지 않으며**, Placement는 **광고 위치 구분 및 분석 용도**로만 사용됩니다.
{% endhint %}
{% endtab %}
{% endtabs %}

#### 6. 앱 종료 광고 샘플코드 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

다음은 안드로이드에서 앱 종료 광고를 구현하는 완전한 예시입니다.

{% tabs %}
{% tab title="Java" %}
```java
import android.os.Bundle;
import android.util.Log;
import android.view.KeyEvent;
import androidx.appcompat.app.AppCompatActivity;
import androidx.fragment.app.FragmentManager;
import net.adwhale.sdk.mediation.ads.ADWHALE_POPUP_AD_CLOSE_REASON;
import net.adwhale.sdk.mediation.ads.AdWhaleMediationAds;
import net.adwhale.sdk.mediation.ads.AdWhaleMediationExitPopupAd;
import net.adwhale.sdk.mediation.ads.AdWhaleMediationExitPopupAdListener;
import net.adwhale.sdk.mediation.ads.AdWhaleMediationOnInitCompleteListener;
import net.adwhale.sdk.utils.AdWhaleLog;

public class MainActivity extends AppCompatActivity {

    private AdWhaleMediationExitPopupAd exitPopupAd;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        AdWhaleLog.setLogLevel(AdWhaleLog.LogLevel.None);

        AdWhaleMediationAds.init(this, new AdWhaleMediationOnInitCompleteListener() {
            @Override
            public void onInitComplete(int statusCode, String message) {
                Log.i("MainActivity", "onInitComplete(" + statusCode + ", " + message + ")");
                createAndLoadExitPopupAd();
            }
        });
    }

    private void createAndLoadExitPopupAd() {
        exitPopupAd = new AdWhaleMediationExitPopupAd("발급받은 placement uid 값");
        exitPopupAd.setCustomizeButtonText("종료", "취소");
        exitPopupAd.setCustomDescription("한 번 더 눌러 종료");
        exitPopupAd.setAdWhaleMediationExitPopupAdListener(new AdWhaleMediationExitPopupAdListener() {
            @Override
            public void onAdLoaded() {
                Log.i("MainActivity", "onAdLoaded()");
            }
            @Override
            public void onAdLoadFailed(int statusCode, String message) {
                Log.e("MainActivity", "onAdLoadFailed(" + statusCode + ", " + message + ")");
            }
            @Override
            public void onAdShowed() {
                Log.i("MainActivity", "onAdShowed()");
            }
            @Override
            public void onAdShowFailed(int statusCode, String message) {
                Log.e("MainActivity", "onAdShowFailed(" + statusCode + ", " + message + ")");
            }
            @Override
            public void onAdClicked() {
                Log.i("MainActivity", "onAdClicked()");
            }
            @Override
            public void onAdClosed(ADWHALE_POPUP_AD_CLOSE_REASON reason) {
                Log.i("MainActivity", "onAdClosed(" + reason.getCloseReasonTypeString() + ")");
            }
        });
        exitPopupAd.loadAd();
    }

    @Override
    protected void onResume() {
        super.onResume();
        if (exitPopupAd != null) exitPopupAd.resume(this);
    }

    @Override
    public boolean onKeyDown(int keyCode, KeyEvent event) {
        if (keyCode == KeyEvent.KEYCODE_BACK) {
            if (exitPopupAd != null) {
                exitPopupAd.showAd(this, getSupportFragmentManager());
            }
            return true;
        }
        return super.onKeyDown(keyCode, event);
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        if (exitPopupAd != null) {
            exitPopupAd.destroy();
            exitPopupAd = null;
        }
    }
}
```
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
import android.os.Bundle
import android.util.Log
import android.view.KeyEvent
import androidx.appcompat.app.AppCompatActivity
import net.adwhale.sdk.mediation.ads.ADWHALE_POPUP_AD_CLOSE_REASON
import net.adwhale.sdk.mediation.ads.AdWhaleMediationAds
import net.adwhale.sdk.mediation.ads.AdWhaleMediationExitPopupAd
import net.adwhale.sdk.mediation.ads.AdWhaleMediationExitPopupAdListener
import net.adwhale.sdk.mediation.ads.AdWhaleMediationOnInitCompleteListener
import net.adwhale.sdk.utils.AdWhaleLog

class MainActivity : AppCompatActivity() {

    private var exitPopupAd: AdWhaleMediationExitPopupAd? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // 1. 로거 설정
        AdWhaleLog.setLogLevel(AdWhaleLog.LogLevel.None)

        // 2. 초기화 코드
        AdWhaleMediationAds.init(this, object : AdWhaleMediationOnInitCompleteListener {
            override fun onInitComplete(statusCode: Int, message: String) {
                Log.i("MainActivity", "onInitComplete($statusCode, $message)")
                createAndLoadExitPopupAd()
            }
        })
    }

    private fun createAndLoadExitPopupAd() {
        // 3. 인스턴스 생성 (placementUid)
        val ad = AdWhaleMediationExitPopupAd("발급받은 placement uid 값").apply {
            setRegion("서울시 강남구")            // 지역 타게팅 전용 API(옵션)
            setGcoder(37.5665, 126.9780)       // 지역 타게팅 전용 API(옵션)
            setPlacementName("exit_popup_main") // 레벨플레이 placement name 연동 전용 API (옵션)

            setCustomizeButtonText("종료", "취소")       // (옵션)
            setCustomDescription("한 번 더 눌러 종료")   // (옵션)

            // 4. 리스너 등록
            setAdWhaleMediationExitPopupAdListener(object : AdWhaleMediationExitPopupAdListener {
                override fun onAdLoaded() {
                    Log.i("MainActivity", "onAdLoaded()")
                }

                override fun onAdLoadFailed(statusCode: Int, message: String) {
                    Log.e("MainActivity", "onAdLoadFailed($statusCode, $message)")
                }

                override fun onAdShowed() {
                    Log.i("MainActivity", "onAdShowed()")
                }

                override fun onAdShowFailed(statusCode: Int, message: String) {
                    Log.e("MainActivity", "onAdShowFailed($statusCode, $message)")
                }

                override fun onAdClicked() {
                    Log.i("MainActivity", "onAdClicked()")
                }

                override fun onAdClosed(reason: ADWHALE_POPUP_AD_CLOSE_REASON) {
                    Log.i("MainActivity", "onAdClosed(${reason.getCloseReasonTypeString()})")
                    if (reason == ADWHALE_POPUP_AD_CLOSE_REASON.SECONDARY_BUTTON) finish()
                }
            })
        }

        exitPopupAd = ad

        // 5. 로드
        ad.loadAd()
    }

    override fun onResume() {
        super.onResume()
        exitPopupAd?.resume(this)
    }

    override fun onKeyDown(keyCode: Int, event: KeyEvent?): Boolean {
        if (keyCode == KeyEvent.KEYCODE_BACK) {
            // 6. 표시 (종료 시도 시점)
            exitPopupAd?.showAd(this, supportFragmentManager)
            return true
        }
        return super.onKeyDown(keyCode, event)
    }

    override fun onDestroy() {
        // 7. 폐기
        exitPopupAd?.destroy()
        exitPopupAd = null
        super.onDestroy()
    }
}
```
{% endtab %}

{% tab title="Compose" %}
```kotlin
import android.os.Bundle
import android.util.Log
import androidx.activity.ComponentActivity
import androidx.activity.compose.BackHandler
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.DisposableEffect
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import net.adwhale.sdk.mediation.ads.ADWHALE_POPUP_AD_CLOSE_REASON
import net.adwhale.sdk.mediation.ads.AdWhaleMediationAds
import net.adwhale.sdk.mediation.ads.AdWhaleMediationExitPopupAd
import net.adwhale.sdk.mediation.ads.AdWhaleMediationExitPopupAdListener
import net.adwhale.sdk.mediation.ads.AdWhaleMediationOnInitCompleteListener
import net.adwhale.sdk.utils.AdWhaleLog

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // 1. 로거 설정
        AdWhaleLog.setLogLevel(AdWhaleLog.LogLevel.None)

        setContent {
            ExitPopupScreen(
                placementUid = "발급받은 placement uid 값",
                placementName = "exit_popup_main",
                region = "서울시 강남구",
                gcoderLat = 37.5665,
                gcoderLng = 126.9780
            )
        }
    }
}

@Composable
private fun ExitPopupScreen(
    placementUid: String,
    placementName: String? = null,
    region: String? = null,
    gcoderLat: Double? = null,
    gcoderLng: Double? = null
) {
    // init 완료 여부
    var isInited by remember { mutableStateOf(false) }

    // 광고 인스턴스
    var exitPopupAd by remember { mutableStateOf<AdWhaleMediationExitPopupAd?>(null) }

    // 2. SDK 초기화: Composable이 최초 구성될 때 한 번
    LaunchedEffect(Unit) {
        // 주의: init은 보통 Activity에서 1회만 하는 게 권장.
        AdWhaleMediationAds.init(
            LocalContext.current,
            object : AdWhaleMediationOnInitCompleteListener {
                override fun onInitComplete(statusCode: Int, message: String) {
                    Log.i("MainActivity", "onInitComplete($statusCode, $message)")
                    isInited = true
                }
            }
        )
    }

    val activity = LocalContext.current as? ComponentActivity

    LaunchedEffect(isInited) {
        if (!isInited || activity == null) return@LaunchedEffect

        // 3. 인스턴스 생성 (placementUid)
        val ad = AdWhaleMediationExitPopupAd(placementUid).apply {
            if (region != null) setRegion(region)                                         // 지역 타게팅 전용 API(옵션)
            if (gcoderLat != null && gcoderLng != null) setGcoder(gcoderLat, gcoderLng)   // 지역 타게팅 전용 API(옵션)
            if (placementName != null) setPlacementName(placementName)                    // 레벨플레이 placement name 연동 전용 API (옵션)

            setCustomizeButtonText("종료", "취소") // (옵션)
            setCustomDescription("한 번 더 눌러 종료") // (옵션)

            // 4. 리스너 등록
            setAdWhaleMediationExitPopupAdListener(object : AdWhaleMediationExitPopupAdListener {
                override fun onAdLoaded() {
                    Log.i("MainActivity", "onAdLoaded()")
                }

                override fun onAdLoadFailed(statusCode: Int, message: String) {
                    Log.e("MainActivity", "onAdLoadFailed($statusCode, $message)")
                }

                override fun onAdShowed() {
                    Log.i("MainActivity", "onAdShowed()")
                }

                override fun onAdShowFailed(statusCode: Int, message: String) {
                    Log.e("MainActivity", "onAdShowFailed($statusCode, $message)")
                }

                override fun onAdClicked() {
                    Log.i("MainActivity", "onAdClicked()")
                }

                override fun onAdClosed(reason: ADWHALE_POPUP_AD_CLOSE_REASON) {
                    Log.i("MainActivity", "onAdClosed(${reason.getCloseReasonTypeString()})")
                    if (reason == ADWHALE_POPUP_AD_CLOSE_REASON.SECONDARY_BUTTON) activity.finish()
                }
            })
        }

        exitPopupAd = ad

        // 5. 로드
        ad.loadAd()
    }

    // 백키에서 표시
    BackHandler(enabled = isInited && activity != null && exitPopupAd != null) {
        activity?.let { act ->
            exitPopupAd?.showAd(act, act.supportFragmentManager)
        }
    }

    // dispose에서 destroy
    DisposableEffect(Unit) {
        onDispose {
            // 7. 폐기
            exitPopupAd?.destroy()
            exitPopupAd = null
        }
    }

    // 간단 UI (수동 show 버튼)
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(20.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text(text = if (isInited) "SDK 초기화 완료" else "SDK 초기화 중...")
        Button(
            onClick = {
                activity?.let { act ->
                    exitPopupAd?.showAd(act, act.supportFragmentManager)
                }
            },
            enabled = isInited && activity != null && exitPopupAd != null
        ) {
            Text("ExitPopupAd 표시")
        }
        Button(
            onClick = { exitPopupAd?.loadAd() },
            enabled = isInited && exitPopupAd != null
        ) {
            Text("다시 로드")
        }
    }
}
```
{% endtab %}
{% endtabs %}

#### **7. 주의사항**

**광고 로드 타이밍**

* 광고는 로드가 완료된 후에만 표시할 수 있습니다.
* `onAdLoaded()` 이후에만 `showAd(activity, fragmentManager)`를 호출하세요.

**광고 표시 조건**

* 백키 입력 등 앱 종료 시도 시점에 노출하는 것을 권장합니다. 과도한 노출은 이용 경험을 해칠 수 있습니다.
* 중복 표시: 팝업이 떠 있는 동안 같은 광고 객체로 `showAd()`를 다시 호출하지 마세요. 다시 호출하면 `onAdShowFailed`(`300`)가 전달됩니다. 그 뒤 동작은 광고 네트워크에 따라 다릅니다. 떠 있던 팝업이 닫히고 닫힘 콜백(`onAdClosed`)이 전달되지 않거나, 팝업이 그대로 남아 닫을 때 `onAdClosed`가 전달됩니다. `onAdShowFailed`와 `onAdClosed`에서 모두 앱 종료를 처리한다면 종료 처리가 두 번 실행될 수 있으니, 버튼 연타 등으로 `showAd()`가 두 번 불리지 않게 해 주세요. 로드 중에 호출하면 노출되지 않고 `onAdShowFailed`가 전달됩니다.
* **FragmentManager**: `showAd(activity, fragmentManager)`에는 팝업을 띄울 FragmentActivity(예: `AppCompatActivity`)와 그 Activity의 `getSupportFragmentManager()`(또는 `supportFragmentManager`)를 넘겨 주세요.
* 팝업을 띄울 수 없는 상태이면 팝업을 띄우지 않고 `onAdShowFailed`를 1번 전달합니다(`statusCode` `200`, 메시지 `showAd failed: <원인>`). 예: 화면이 종료 중이거나 종료됨. 광고 네트워크에 따라 FragmentActivity가 아님, FragmentManager가 없거나 종료됨, 화면이 백그라운드로 가서 상태가 저장된 뒤에도 해당합니다. 결과 판단은 메시지가 아니라 코드(`200`)로 해 주세요.

**리스너 정리**

* 컴포넌트가 언마운트될 때 등록한 이벤트 리스너를 반드시 제거해야 합니다.

**리소스 해제**

* `onDestroy()`에서 반드시 `destroy()`를 호출하세요.

**호출 스레드**

* 광고 객체의 메서드는 메인(UI) 스레드에서 호출하는 것을 권장합니다.
* `loadAd()`, `showAd()`, `destroy()`는 다른 스레드에서 호출해도 SDK가 메인 스레드로 넘겨 처리합니다. 호출은 바로 반환됩니다.
* 같은 스레드에서 호출한 순서는 그대로 지켜집니다. 예를 들어 `loadAd()` 직후 `destroy()`를 호출하면 광고를 로드하지 않습니다.
* 로드 결과 콜백(`onAdLoaded`, `onAdLoadFailed`)은 메인 스레드로 전달됩니다.
* 설정 메서드(`set`으로 시작하는 메서드)와 `resume()`은 호출한 스레드에서 바로 실행됩니다. 다른 스레드에서 호출한다면 `loadAd()`·`destroy()`와의 순서를 앱에서 맞춰 주세요.

**에러 처리**

* `onAdLoadFailed`와 `onAdShowFailed` 이벤트에서 적절한 에러 처리를 구현하세요.
* 에러 코드와 메시지를 로깅하여 문제를 추적할 수 있습니다.
* 앱 종료 광고의 노출 단계 실패는 `onAdShowFailed`로 전달됩니다. `onAdLoadFailed`에서 앱 종료를 진행하도록 구현했다면 `onAdShowFailed`에도 같은 처리를 넣어 주세요.
* 광고 네트워크가 광고를 표시하지 못해 노출에 실패하면 SDK가 다시 로드하므로, `onAdShowFailed` 뒤에 `onAdLoaded` 또는 `onAdLoadFailed`가 올 수 있습니다. `onAdShowFailed`와 `onAdLoadFailed`에서 모두 앱 종료를 처리한다면 종료 처리가 두 번 실행되지 않게 해 주세요. `onAdShowFailed` 안에서 `destroy()`를 호출하면 SDK는 다시 로드하지 않습니다.

**onAdShowFailed  후처리 가이드**

* 광고 표시 실패 시 onAdShowFailed가 콜백됩니다. **`showAd()` 를 호출했으나 표시할 광고가 준비되지 않은 경우에도 발생합니다.**
* 화면이 종료 중이거나 광고 네트워크가 광고를 표시하지 못한 경우에도 발생합니다. 이때 `onAdShowed`는 오지 않으며, 노출 실패는 노출 1번에 1번만 전달됩니다.
*   표시할 광고가 준비되지 않은 상태에서 `showAd(activity, fragmentManager)` 를 호출하면 **`onAdShowFailed` 가 발생합니다.**

    ```
    statusCode : 200
    message    : "No exit popup ad is ready to show."
    ```

    앱 종료 광고는 노출에 실패해도 앱의 흐름은 계속 진행되어야 합니다. 이 콜백에서 원래 하려던 동작(앱 종료 / 화면 이동)을 이어서 수행하세요.

    ```java
    @Override
    public void onAdShowFailed(int statusCode, String message) {
        Log.w("Ad", "show failed: " + statusCode + " " + message);
        proceedWithoutAd();   // 광고 없이 원래 흐름 진행
    }
    ```

**테스트**

* 개발 환경에서는 테스트용 placement UID를 사용하세요.
* 실제 배포 전에 다양한 시나리오에서 테스트하세요.

