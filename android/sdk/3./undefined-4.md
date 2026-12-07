# 보상형

{% hint style="info" %}
보상형 광고는 사용자가 광고를 시청한 후 보상을 받는 광고 형식입니다. 게임 내 아이템, 코인, 생명 등 다양한 보상을 제공하여 높은 참여도와 수익을 얻을 수 있습니다.
{% endhint %}

#### **1. 주요특징**

* 사용자 시청 완료 후 보상 제공
* 높은 참여도와 완료율
* 다양한 보상 타입 지원 (코인, 아이템 등)
* 로드·표시·닫힘·보상 지급 등 이벤트 기반 콜백

#### 2. 기본 구현 샘플코드 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

`AdWhaleMediationRewardAd` 클래스를 사용하여 보상형 광고를 로드하고 표시하는 기본적인 구현 방법입니다.

{% tabs %}
{% tab title="Java" %}
```java
private AdWhaleMediationRewardAd rewardAd;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    // 1. 인스턴스 생성 (placementUid)
    rewardAd = new AdWhaleMediationRewardAd("발급받은 placement uid 값");

    // 2. 리스너 등록
    rewardAd.setAdWhaleMediationFullScreenContentCallback(new AdWhaleMediationFullScreenContentCallback() {
        @Override public void onFailedToShow(int statusCode, String message) {
            // 표시 실패
        }

        @Override public void onAdClicked() {
            // 클릭
        }

        @Override public void onAdDismissed() {
            // 닫힘
        }

        @Override public void onAdShowed() {
            // 표시됨
        }
    });

    // 3. 로드 (AdWhaleMediationRewardedAdLoadCallback)
    rewardAd.loadAd(new AdWhaleMediationRewardedAdLoadCallback() {
        @Override
        public void onAdLoaded(AdWhaleMediationRewardAd ad, String message) {
            // 로드 성공 → 표시 시 AdWhaleMediationUserEarnedRewardListener 전달
            ad.showAd(MainActivity.this, rewardItem -> {
                // 보상 지급 처리
            });
        }
        @Override
        public void onAdFailedToLoad(int statusCode, String message) { }
    });
}

@Override
protected void onDestroy() {
    if (rewardAd != null) {
        // 5. 폐기
        rewardAd.destroy();
        rewardAd = null;
    }
    super.onDestroy();
}
```
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
class MainActivity : AppCompatActivity() {

    private var rewardAd: AdWhaleMediationRewardAd? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // 1. 인스턴스 생성 (placementUid)
        rewardAd = AdWhaleMediationRewardAd(
            "발급받은 placement uid 값"
        )

        // 2. 리스너 등록 (FullScreenContentCallback)
        rewardAd?.setAdWhaleMediationFullScreenContentCallback(
            object : AdWhaleMediationFullScreenContentCallback {

                override fun onFailedToShow(statusCode: Int, message: String?) {
                    // 표시 실패
                }

                override fun onAdClicked() {
                    // 클릭
                }

                override fun onAdDismissed() {
                    // 닫힘
                }

                override fun onAdShowed() {
                    // 표시됨
                }
            }
        )

        // 3. 로드
        rewardAd?.loadAd(object : AdWhaleMediationRewardedAdLoadCallback {

            override fun onAdLoaded(
                ad: AdWhaleMediationRewardAd,
                message: String?
            ) {
                // 로드 성공 → 표시 시 보상 리스너 전달
                ad.showAd(this@MainActivity) { rewardItem ->
                    // 보상 지급 처리
                    // rewardItem 사용
                }
            }

            override fun onAdFailedToLoad(statusCode: Int, message: String?) {
                // 로드 실패
            }
        })
    }

    override fun onDestroy() {
        rewardAd?.destroy()
        rewardAd = null
        super.onDestroy()
    }
}
```
{% endtab %}

{% tab title="Compose" %}
```kotlin
@Composable
private fun RewardScreen(
    placementUid: String,
    placementName: String? = null,
    region: String? = null,
    gcoderLat: Double? = null,
    gcoderLng: Double? = null
) {
    var isInited by remember { mutableStateOf(false) }

    var rewardAd by remember { mutableStateOf<AdWhaleMediationRewardAd?>(null) }

    val context = LocalContext.current
    val activity = context as? ComponentActivity

    // 1. SDK 초기화
    LaunchedEffect(Unit) {
        AdWhaleMediationAds.init(
            context,
            object : AdWhaleMediationOnInitCompleteListener {
                override fun onInitComplete(statusCode: Int, message: String) {
                    Log.i("RewardScreen", "onInitComplete($statusCode, $message)")
                    isInited = true
                }
            }
        )
    }

    // 2. init 완료 후 광고 생성
    LaunchedEffect(isInited) {
        if (!isInited || activity == null) return@LaunchedEffect

        val ad = AdWhaleMediationRewardAd(placementUid).apply {

            if (region != null) setRegion(region)
            if (gcoderLat != null && gcoderLng != null) setGcoder(gcoderLat, gcoderLng)
            if (placementName != null) setPlacementName(placementName)

            // 3. FullScreen 콜백
            setAdWhaleMediationFullScreenContentCallback(
                object : AdWhaleMediationFullScreenContentCallback {

                    override fun onFailedToShow(statusCode: Int, message: String?) {
                        Log.e("RewardScreen", "onFailedToShow($statusCode, $message)")
                    }

                    override fun onAdClicked() {
                        Log.i("RewardScreen", "onAdClicked()")
                    }

                    override fun onAdDismissed() {
                        Log.i("RewardScreen", "onAdDismissed()")
                    }

                    override fun onAdShowed() {
                        Log.i("RewardScreen", "onAdShowed()")
                    }
                }
            )
        }

        rewardAd = ad

        // 4. 로드
        ad.loadAd(object : AdWhaleMediationRewardedAdLoadCallback {

            override fun onAdLoaded(
                ad: AdWhaleMediationRewardAd,
                message: String?
            ) {
                Log.i("RewardScreen", "onAdLoaded($message)")

                // 5. 표시 + 보상 리스너 전달
                ad.showAd(activity) { rewardItem ->
                    Log.i("RewardScreen", "UserEarnedReward: $rewardItem")

                    // 보상 지급 처리
                }
            }

            override fun onAdFailedToLoad(statusCode: Int, message: String?) {
                Log.e("RewardScreen", "onAdFailedToLoad($statusCode, $message)")
            }
        })
    }

    // 6. dispose 시 destroy
    DisposableEffect(Unit) {
        onDispose {
            rewardAd?.destroy()
            rewardAd = null
        }
    }

    // UI
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(20.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text(text = if (isInited) "SDK 초기화 완료" else "SDK 초기화 중...")

        Button(
            onClick = {
                activity?.let {
                    rewardAd?.showAd(it) { rewardItem ->
                        Log.i("RewardScreen", "UserEarnedReward: $rewardItem")
                    }
                }
            },
            enabled = isInited && rewardAd != null && activity != null
        ) {
            Text("RewardAd 표시")
        }

        Button(
            onClick = { rewardAd?.loadAd(object : AdWhaleMediationRewardedAdLoadCallback {
                override fun onAdLoaded(ad: AdWhaleMediationRewardAd, message: String?) {
                    Log.i("RewardScreen", "Reload success")
                }

                override fun onAdFailedToLoad(statusCode: Int, message: String?) {
                    Log.e("RewardScreen", "Reload fail: $statusCode")
                }
            }) },
            enabled = isInited && rewardAd != null
        ) {
            Text("다시 로드")
        }
    }
}
```
{% endtab %}
{% endtabs %}

#### 3. API 설명 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

{% tabs %}
{% tab title="Java" %}
**AdWhaleMediationRewardAd 클래스 API 설명**

```java
public AdWhaleMediationRewardAd(String placementUid)
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>String</td><td>placementUid 값(발급 필요)</td></tr></tbody></table>

```java
public void setAdWhaleMediationFullScreenContentCallback(AdWhaleMediationFullScreenContentCallback listener)
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationFullScreenContentCallback</td><td>보상형 미디에이션 광고 콜백 리스너</td></tr></tbody></table>

```java
public void loadAd(AdWhaleMediationRewardedAdLoadCallback listener) // 미디에이션 보상형 광고로드
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationRewardedAdLoadCallback</td><td>보상형 미디에이션 광고 로드 콜백 리스너</td></tr></tbody></table>

```java
public void showAd(Activity activity, AdWhaleMediationUserEarnedRewardListener listener) // 미디에이션 보상형 광고로드 후 표시할 때 호출
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>android.app.Activity</td><td>Android Activity 클래스</td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationUserEarnedRewardListener</td><td>보상형 미디에이션 광고 보상 지급 리스너</td></tr></tbody></table>

```java
public void destroy() // onDestroy() 시 호출 혹은 더 이상 광고를 요청하지 않고 싶을 때 호출
```

\
**AdWhaleMediationRewardedAdLoadCallback 클래스 API 설명**

```java
public void onAdLoaded(AdWhaleMediationRewardAd ad, String message) // 미디에이션 보상형 광고요청 성공 시
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationRewardAd</td><td>AdWhaleMediationRewardAd 클래스. ad로 showAd 호출 가능</td></tr><tr><td>String</td><td>로드 성공 메시지</td></tr></tbody></table>

```java
public void onAdFailedToLoad(int statusCode, String message) // 미디에이션 보상형 광고요청 실패 시
```

<table data-header-hidden><thead><tr><th width="123.40234375">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>int</td><td><p><mark style="color:red;"><code>200</code></mark> = 연동 오류(placementUid 오설정 등)</p><p>또는</p><p><mark style="color:red;"><code>300</code></mark> = 광고를 채우지 못함(워터폴 모두 소진)</p></td></tr><tr><td>String</td><td><p><mark style="color:red;"><code>placementUid is required.</code></mark> = 연동 오류 메시지</p><p>또는</p><p><mark style="color:red;"><code>No ad mediation network found.</code></mark> = 광고를 채우지 못함(워터폴 모두 소진). SDK 2.7.10부터 메시지 뒤에 실패한 네트워크별 원인이 붙습니다(예: [admob: timeout 10s] [levelplay: code=509, message=No ads to show]). 결과 판단은 메시지가 아니라 코드(300)로 해 주세요.</p></td></tr></tbody></table>

**AdWhaleMediationFullScreenContentCallback 클래스 API 설명**

```java
public void onAdShowed() // 미디에이션 보상형 광고표시 후
```

```java
public void onFailedToShow(int statusCode, String message) // 미디에이션 보상형 광고표시 실패 시
```

{% hint style="info" %}
**onFailedToShow  후처리 가이드**

* 광고 표시 실패 시 onFailedToShow가 콜백됩니다. **`showAd()` 를 호출했으나 표시할 광고가 준비되지 않은 경우에도 발생합니다.**
* 광고 네트워크가 광고를 표시하지 못한 경우에도 발생합니다. 노출 실패는 노출 1번에 1번만 전달됩니다. 단, `showAd()`에 넘긴 화면이 종료 중이거나 종료된 뒤에는 전달되지 않습니다.
*   표시할 광고가 준비되지 않은 상태에서 `showAd(activity, listener)` 를 호출하면 `AdWhaleMediationFullScreenContentCallback` 의 **`onFailedToShow` 가 발생합니다.**

    ```
    statusCode : 200
    message    : "No rewarded ad is ready to show."
    ```

    보상형은 사용자가 **"광고 보고 보상 받기"** 를 누른 직후이므로, 아무 반응이 없으면 보상이 지급되지 않은 것으로 오해합니다. 이 콜백에서 반드시 안내를 노출하세요.

    ```java
    rewardAd.setAdWhaleMediationFullScreenContentCallback(
        new AdWhaleMediationFullScreenContentCallback() {
            @Override
            public void onFailedToShow(int statusCode, String message) {
                hideLoading();
                showToast("잠시 후 다시 시도해 주세요.");
            }
            // ...
        });
    ```

    `onFailedToShow` 가 발생한 경우 **보상은 지급되지 않습니다.** `onUserRewarded` 만을 보상 지급의 기준으로 사용하세요.
{% endhint %}

<table data-header-hidden><thead><tr><th width="130.2421875">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>int</td><td><p><mark style="color:red;"><code>200</code></mark> = 아직 로딩 중에 show 호출 시</p><p>또는</p><p><mark style="color:red;"><code>300</code></mark> = 광고를 채우지 못함(워터폴 모두 소진)</p></td></tr><tr><td>String</td><td>연동 오류 메시지</td></tr></tbody></table>

```java
public void onAdDismissed() // 미디에이션 보상형 광고닫기 시
```

```java
public void onAdClicked() // 미디에이션 보상형 광고클릭 시
```

**AdWhaleMediationUserEarnedRewardListener 클래스 API 설명**

```java
public void onUserRewarded(AdWhaleMediationRewardItem rewardItem) // 미디에이션 보상형 광고 보상 지급 리스너
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationRewardItem</td><td>리워드 지급 아이템. 타입·금액 등은 rewardItem에서 조회</td></tr></tbody></table>
{% endtab %}

{% tab title="Kotlin" %}
**AdWhaleMediationRewardAd 클래스 API 설명**

```kotlin
AdWhaleMediationRewardAd(placementUid : String)
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>String</td><td>placementUid 값(발급 필요)</td></tr></tbody></table>

```kotlin
fun setAdWhaleMediationFullScreenContentCallback(listener : AdWhaleMediationFullScreenContentCallback) : Unit
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationFullScreenContentCallback</td><td>보상형 미디에이션 광고 콜백 리스너</td></tr></tbody></table>

```kotlin
fun loadAd(listener : AdWhaleMediationRewardAdLoadCallback) : Unit // 미디에이션 보상형 광고로드
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationRewardAdLoadCallback</td><td>보상형 미디에이션 광고 로드 콜백 리스너</td></tr></tbody></table>

```kotlin
fun showAd(activity : Activity, listener : AdWhaleMediationUserEarnedRewardListener) : Unit // 미디에이션 보상형 광고로드 후 표시할 때 호출
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>android.app.Activity</td><td>Android Activity 클래스</td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationUserEarnedRewardListener</td><td>보상형 미디에이션 광고 보상 지급 리스너</td></tr></tbody></table>

```kotlin
fun destroy() : Unit // onDestroy() 시 호출 혹은 더 이상 광고를 요청하지 않고 싶을 때 호출
```

\
**AdWhaleMediationRewardAdLoadCallback 클래스 API 설명**

```kotlin
fun onAdLoaded(ad : AdWhaleMediationRewardAd, message : String) : Unit // 미디에이션 보상형 광고요청 성공 시
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationRewardAd</td><td>AdWhaleMediationRewardAd 클래스. ad로 showAd 호출 가능</td></tr><tr><td>String</td><td>로드 성공 메시지</td></tr></tbody></table>

```kotlin
fun onAdFailedToLoad(statusCode : Int, message : String) : Unit // 미디에이션 보상형 광고요청 실패 시
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>int</td><td><p>광고로드 결과 코드</p><p>(<mark style="color:red;">200 또는 300</mark>)</p></td></tr><tr><td>String</td><td><p>광고로드 결과 메시지</p><p>(<mark style="color:red;">"Internal error occurred..." 또는 "Mediation network error occurred..."</mark>)</p></td></tr></tbody></table>

**AdWhaleMediationFullScreenContentCallback 클래스 API 설명**

```kotlin
fun onAdShowed() : Unit // 미디에이션 보상형 광고표시 후
```

```kotlin
fun onFailedToShow(statusCode : Int, message : String) : Unit // 미디에이션 보상형 광고표시 실패 시
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>int</td><td><p>광고표시 결과 코드</p><p>(<mark style="color:red;">200 또는 300</mark>)</p></td></tr><tr><td>String</td><td><p>광고표시 결과 메시지</p><p>(<mark style="color:red;">"Internal error occurred..." 또는 "Mediation network error occurred..."</mark>)</p></td></tr></tbody></table>

```kotlin
fun onAdDismissed() : Unit // 미디에이션 보상형 광고닫기 시
```

```kotlin
fun onAdClicked() : Unit // 미디에이션 보상형 광고클릭 시
```

**AdWhaleMediationUserEarnedRewardListener 클래스 API 설명**

```kotlin
fun onUserRewarded(rewardItem : AdWhaleMediationRewardItem) : Unit // 미디에이션 보상형 광고 보상 지급 리스너
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationRewardItem</td><td>리워드 지급 아이템. 타입·금액 등은 rewardItem에서 조회</td></tr></tbody></table>
{% endtab %}

{% tab title="Compose" %}
**AdWhaleMediationRewardAd 클래스 API 설명**

```kotlin
AdWhaleMediationRewardAd(placementUid : String)
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>String</td><td>placementUid 값(발급 필요)</td></tr></tbody></table>

```kotlin
fun setAdWhaleMediationFullScreenContentCallback(listener : AdWhaleMediationFullScreenContentCallback) : Unit
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationFullScreenContentCallback</td><td>보상형 미디에이션 광고 콜백 리스너</td></tr></tbody></table>

```kotlin
fun loadAd(listener : AdWhaleMediationRewardAdLoadCallback) : Unit // 미디에이션 보상형 광고로드
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationRewardAdLoadCallback</td><td>보상형 미디에이션 광고 로드 콜백 리스너</td></tr></tbody></table>

```kotlin
fun showAd(activity : Activity, listener : AdWhaleMediationUserEarnedRewardListener) : Unit // 미디에이션 보상형 광고로드 후 표시할 때 호출
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>android.app.Activity</td><td>Android Activity 클래스</td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationUserEarnedRewardListener</td><td>보상형 미디에이션 광고 보상 지급 리스너</td></tr></tbody></table>

```kotlin
fun destroy() : Unit // onDestroy() 시 호출 혹은 더 이상 광고를 요청하지 않고 싶을 때 호출
```

\
**AdWhaleMediationRewardAdLoadCallback 클래스 API 설명**

```kotlin
fun onAdLoaded(ad : AdWhaleMediationRewardAd, message : String) : Unit // 미디에이션 보상형 광고요청 성공 시
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationRewardAd</td><td>AdWhaleMediationRewardAd 클래스. ad로 showAd 호출 가능</td></tr><tr><td>String</td><td>로드 성공 메시지</td></tr></tbody></table>

```kotlin
fun onAdFailedToLoad(statusCode : Int, message : String) : Unit // 미디에이션 보상형 광고요청 실패 시
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>int</td><td><p>광고로드 결과 코드</p><p>(<mark style="color:red;">200 또는 300</mark>)</p></td></tr><tr><td>String</td><td><p>광고로드 결과 메시지</p><p>(<mark style="color:red;">"Internal error occurred..." 또는 "Mediation network error occurred..."</mark>)</p></td></tr></tbody></table>

**AdWhaleMediationFullScreenContentCallback 클래스 API 설명**

```kotlin
fun onAdShowed() : Unit // 미디에이션 보상형 광고표시 후
```

```kotlin
fun onFailedToShow(statusCode : Int, message : String) : Unit // 미디에이션 보상형 광고표시 실패 시
```

<table data-header-hidden><thead><tr><th width="348">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>int</td><td><p>광고표시 결과 코드</p><p>(<mark style="color:red;">200 또는 300</mark>)</p></td></tr><tr><td>String</td><td><p>광고표시 결과 메시지</p><p>(<mark style="color:red;">"Internal error occurred..." 또는 "Mediation network error occurred..."</mark>)</p></td></tr></tbody></table>

```kotlin
fun onAdDismissed() : Unit // 미디에이션 보상형 광고닫기 시
```

```kotlin
fun onAdClicked() : Unit // 미디에이션 보상형 광고클릭 시
```

**AdWhaleMediationUserEarnedRewardListener 클래스 API 설명**

```kotlin
fun onUserRewarded(rewardItem : AdWhaleMediationRewardItem) : Unit // 미디에이션 보상형 광고 보상 지급 리스너
```

<table data-header-hidden><thead><tr><th width="352">파라미터 타입</th><th>파라미터 값</th></tr></thead><tbody><tr><td>파라미터 타입</td><td>파라미터 값</td></tr><tr><td>net.adwhale.sdk.mediation.ads.AdWhaleMediationRewardItem</td><td>리워드 지급 아이템. 타입·금액 등은 rewardItem에서 조회</td></tr></tbody></table>
{% endtab %}
{% endtabs %}

#### 4. 옵션 설정 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

{% tabs %}
{% tab title="Java" %}
```java
rewardAd.setRegion("서울시 강남구"); // 지역 타게팅 전용 API(옵션)
rewardAd.setGcoder(37.5665, 126.9780); // 지역 타게팅 전용 API(옵션)
```

{% hint style="info" %}
AdWhale SDK는 Cauly 네트워크를 지원하며, 광고 지역 타게팅을 위해 지역정보(Region, Gcoder)를 선택적으로 입력받고 있습니다. setRegion() 과 setGcoder() 관련 자세한 구현 방법은 아래 링크를 참고하세요.

[https://adwhale.gitbook.io/sdk-android-appendix/adwhale](https://adwhale.gitbook.io/sdk-android-appendix/adwhale)
{% endhint %}

```java
rewardAd.setPlacementName("reward_main");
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
rewardAd.setRegion("서울시 강남구") // 지역 타게팅 전용 API(옵션)
rewardAd.setGcoder(37.5665, 126.9780) // 지역 타게팅 전용 API(옵션)
```

{% hint style="info" %}
AdWhale SDK는 Cauly 네트워크를 지원하며, 광고 지역 타게팅을 위해 지역정보(Region, Gcoder)를 선택적으로 입력받고 있습니다. setRegion() 과 setGcoder() 관련 자세한 구현 방법은 아래 링크를 참고하세요.

[https://adwhale.gitbook.io/sdk-android-appendix/adwhale](https://adwhale.gitbook.io/sdk-android-appendix/adwhale)
{% endhint %}

```kotlin
rewardAd.setPlacementName("reward_main")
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
rewardAd.setRegion("서울시 강남구") // 지역 타게팅 전용 API(옵션)
rewardAd.setGcoder(37.5665, 126.9780) // 지역 타게팅 전용 API(옵션)
```

{% hint style="info" %}
AdWhale SDK는 Cauly 네트워크를 지원하며, 광고 지역 타게팅을 위해 지역정보(Region, Gcoder)를 선택적으로 입력받고 있습니다. setRegion() 과 setGcoder() 관련 자세한 구현 방법은 아래 링크를 참고하세요.

[https://adwhale.gitbook.io/sdk-android-appendix/adwhale](https://adwhale.gitbook.io/sdk-android-appendix/adwhale)
{% endhint %}

```kotlin
rewardAd.setPlacementName("reward_main")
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

#### 5. 보상형 SSV(서버 사이드 검증) <a href="#id-2.-initialize" id="id-2.-initialize"></a>

보상형 SSV 는 서버에서 리워드 검증 및 지급을 제공하기 위한 기능입니다. 광고 네트워크가 퍼블리셔 서버로 직접 postback(콜백)을 보내며, ADWhale 은 이를 위해 `setUserId` / `setCustomData` 두 개의 API 를 제공합니다.

{% hint style="warning" %}
**지원 범위: AdMob / AdManager / Cauly (Cauly 어댑터 3.5.47.0 이상)**

보상형(Rewarded)·보상형 전면(RewardedInterstitial) 광고에서 AdMob(SSV, Server-Side Verification) 으로 동작합니다. Cauly SSV는 Cauly 어댑터 3.5.47.0 이상에서 동작합니다. \
그 외 네트워크에서 두 메서드는 **무시(no-op)** 되며 아무 동작도 하지 않습니다.
{% endhint %}

{% tabs %}
{% tab title="Java" %}
```java
HashMap<String, String> map = new HashMap<>();
map.put("custom_test_key", "custom_test_value");
map.put("os", "Android");
adWhaleMediationRewardAd.setCustomData(map); // custom data (json 직렬화 문자열 처리)
adWhaleMediationRewardAd.setUserId("test_user_id"); // 앱 사용자 id
```

{% hint style="info" %}
**호출 타이밍**

* `new AdWhaleMediationRewardAd(...)` 이후 `showAd()` 직전까지 **언제든** 호출할 수 있습니다.
* 여러 번 호출하면 **마지막 값이 적용**됩니다. (Cauly는 로드 요청 시점에 값을 실으므로 `loadAd()` 전에 설정해야 반영됩니다.)
* `showAd()` 이후 호출은 반영되지 않습니다.

***

**대시보드 사전 설정 (필수)**

대시보드의 SSV callback URL 등록이 선행되지 않으면 postback 이 발생하지 않습니다. **AdMob / AdManager 대시보드에서 해당 ad unit 별로 SSV callback URL 을 먼저 등록**해야 합니다.

* AdMob 공식 가이드: [https://developers.google.com/admob/android/ssv](https://developers.google.com/admob/android/ssv)

***

**customData JSON 직렬화 주의**

AdMob SSV 의 `custom_data` 는 **단일 문자열** 필드입니다. AdWhale 은 전달받은 `Map<String,String>` 을 JSON 으로 직렬화해 싣습니다.\
Cauly는 `Map`을 JSON 문자열(키 오름차순)로 직렬화해 `custom_data`로 보냅니다.

```java
// 내부 처리 (참고)
new JSONObject(customData).toString();
```

* 퍼블리셔 서버는 postback 의 `custom_data` 값을 **JSON 으로 파싱**해야 key/value 를 얻을 수 있습니다.
* AdMob 이 `custom_data` 길이 상한을 공식적으로 명시하진 않지만, 실무상 **200자 정도를 넘기면 잘림**이 보고된 사례가 있으니 길이에 유의하세요.
{% endhint %}
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
val map = mutableMapOf(
    "custom_test_key" to "custom_test_value",
    "os" to "Android"
)
adWhaleMediationRewardAd.setCustomData(map) // custom data (json 직렬화 문자열 처리)
adWhaleMediationRewardAd.setUserId("test_user_id") // 앱 사용자 id
```

{% hint style="info" %}
**호출 타이밍**

* `AdWhaleMediationRewardAd(...)` 이후 `showAd()` 직전까지 **언제든** 호출할 수 있습니다.
* 여러 번 호출하면 **마지막 값이 적용**됩니다. (Cauly는 로드 요청 시점에 값을 실으므로 `loadAd()` 전에 설정해야 반영됩니다.)
* `showAd()` 이후 호출은 반영되지 않습니다.

***

**대시보드 사전 설정 (필수)**

대시보드의 SSV callback URL 등록이 선행되지 않으면 postback 이 발생하지 않습니다. **AdMob / AdManager 대시보드에서 해당 ad unit 별로 SSV callback URL 을 먼저 등록**해야 합니다.

* AdMob 공식 가이드: [https://developers.google.com/admob/android/ssv](https://developers.google.com/admob/android/ssv)

***

**customData JSON 직렬화 주의**

AdMob SSV 의 `custom_data` 는 **단일 문자열** 필드입니다. AdWhale 은 전달받은 `Map<String,String>` 을 JSON 으로 직렬화해 싣습니다.

```java
// 내부 처리 (참고)
JSONObject(customData).toString()
```

* 퍼블리셔 서버는 postback 의 `custom_data` 값을 **JSON 으로 파싱**해야 key/value 를 얻을 수 있습니다.
* AdMob 이 `custom_data` 길이 상한을 공식적으로 명시하진 않지만, 실무상 **200자 정도를 넘기면 잘림**이 보고된 사례가 있으니 길이에 유의하세요.
{% endhint %}
{% endtab %}

{% tab title="Compose" %}
```kotlin
val map = mutableMapOf(
    "custom_test_key" to "custom_test_value",
    "os" to "Android"
)
adWhaleMediationRewardAd.setCustomData(map) // custom data (json 직렬화 문자열 처리)
adWhaleMediationRewardAd.setUserId("test_user_id") // 앱 사용자 id
```

{% hint style="info" %}
**호출 타이밍**

* `AdWhaleMediationRewardAd(...)` 이후 `showAd()` 직전까지 **언제든** 호출할 수 있습니다.
* 여러 번 호출하면 **마지막 값이 적용**됩니다. (Cauly는 로드 요청 시점에 값을 실으므로 `loadAd()` 전에 설정해야 반영됩니다.)
* `showAd()` 이후 호출은 반영되지 않습니다.

***

**대시보드 사전 설정 (필수)**

대시보드의 SSV callback URL 등록이 선행되지 않으면 postback 이 발생하지 않습니다. **AdMob / AdManager 대시보드에서 해당 ad unit 별로 SSV callback URL 을 먼저 등록**해야 합니다.

* AdMob 공식 가이드: [https://developers.google.com/admob/android/ssv](https://developers.google.com/admob/android/ssv)

***

**customData JSON 직렬화 주의**

AdMob SSV 의 `custom_data` 는 **단일 문자열** 필드입니다. AdWhale 은 전달받은 `Map<String,String>` 을 JSON 으로 직렬화해 싣습니다.

```java
// 내부 처리 (참고)
JSONObject(customData).toString()
```

* 퍼블리셔 서버는 postback 의 `custom_data` 값을 **JSON 으로 파싱**해야 key/value 를 얻을 수 있습니다.
* AdMob 이 `custom_data` 길이 상한을 공식적으로 명시하진 않지만, 실무상 **200자 정도를 넘기면 잘림**이 보고된 사례가 있으니 길이에 유의하세요.
{% endhint %}
{% endtab %}
{% endtabs %}

#### 6. 보상형 광고 샘플코드 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

다음은 안드로이드에서 보상형 광고를 구현하는 완전한 예시입니다.

{% tabs %}
{% tab title="Java" %}
```java
import android.os.Bundle;
import android.util.Log;
import androidx.appcompat.app.AppCompatActivity;
import net.adwhale.sdk.mediation.ads.AdWhaleMediationAds;
import net.adwhale.sdk.mediation.ads.AdWhaleMediationFullScreenContentCallback;
import net.adwhale.sdk.mediation.ads.AdWhaleMediationOnInitCompleteListener;
import net.adwhale.sdk.mediation.ads.AdWhaleMediationRewardAd;
import net.adwhale.sdk.mediation.ads.AdWhaleMediationRewardedAdLoadCallback;
import net.adwhale.sdk.utils.AdWhaleLog;

public class MainActivity extends AppCompatActivity {

    private AdWhaleMediationRewardAd rewardAd;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // 1. 로거 설정
        AdWhaleLog.setLogLevel(AdWhaleLog.LogLevel.None);

        // 2. 초기화 코드
        AdWhaleMediationAds.init(this, new AdWhaleMediationOnInitCompleteListener() {
            @Override
            public void onInitComplete(int statusCode, String message) {
                Log.i("MainActivity", "onInitComplete(" + statusCode + ", " + message + ")");
                createAndLoadRewardAd();
            }
        });
    }

    private void createAndLoadRewardAd() {
        // 3. 인스턴스 생성 (Activity, placementUid)
        rewardAd = new AdWhaleMediationRewardAd("발급받은 placement uid 값");
        rewardAd.setRegion("서울시 강남구"); // 지역 타게팅 전용 API(옵션)
        rewardAd.setGcoder(37.5, 126.9); // 지역 타게팅 전용 API(옵션)
        rewardAd.setPlacementName("reward-main"); // 레벨플레이 placement name 연동 전용 API (옵션)

        // 4. 풀스크린 콜백 (표시·닫힘·클릭·표시 실패)
        rewardAd.setAdWhaleMediationFullScreenContentCallback(new AdWhaleMediationFullScreenContentCallback() {
            @Override
            public void onAdShowed() {
                Log.i("MainActivity", "onAdShowed()");
            }

            @Override
            public void onAdDismissed() {
                Log.i("MainActivity", "onAdDismissed()");
            }

            @Override
            public void onAdClicked() {
                Log.i("MainActivity", "onAdClicked()");
            }

            @Override
            public void onFailedToShow(int statusCode, String message) {
                Log.e("MainActivity", "onFailedToShow(" + statusCode + ", " + message + ")");
            }
        });

        // 5. 로드
        rewardAd.loadAd(new AdWhaleMediationRewardedAdLoadCallback() {
            @Override
            public void onAdLoaded(AdWhaleMediationRewardAd ad, String message) {
                Log.i("MainActivity", "onAdLoaded(" + message + ")");
                if (ad != null) {
                    // 6. 표시 (시청 완료 후 onUserRewarded 호출)
                    ad.showAd(this@MainActivity) { rewardItem ->
                        Log.i("MainActivity", "onUserRewarded(" + rewardItem + ")");
                        // 코인/아이템 지급 등 처리
                    }
                }
            }

            @Override
            public void onAdFailedToLoad(int statusCode, String message) {
                Log.e("MainActivity", "onAdFailedToLoad(" + statusCode + ", " + message + ")");
            }
        });
    }

    @Override
    protected void onDestroy() {
        if (rewardAd != null) {
            // 7. 폐기
            rewardAd.destroy();
            rewardAd = null;
        }
        super.onDestroy();
    }
}
```
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
import android.os.Bundle
import android.util.Log
import androidx.appcompat.app.AppCompatActivity
import net.adwhale.sdk.mediation.ads.AdWhaleMediationAds
import net.adwhale.sdk.mediation.ads.AdWhaleMediationFullScreenContentCallback
import net.adwhale.sdk.mediation.ads.AdWhaleMediationOnInitCompleteListener
import net.adwhale.sdk.mediation.ads.AdWhaleMediationRewardAd
import net.adwhale.sdk.mediation.ads.AdWhaleMediationRewardedAdLoadCallback
import net.adwhale.sdk.utils.AdWhaleLog

class MainActivity : AppCompatActivity() {

    private var rewardAd: AdWhaleMediationRewardAd? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // 1. 로거 설정
        AdWhaleLog.setLogLevel(AdWhaleLog.LogLevel.None)

        // 2. 초기화 코드
        AdWhaleMediationAds.init(this, object : AdWhaleMediationOnInitCompleteListener {
            override fun onInitComplete(statusCode: Int, message: String) {
                Log.i("MainActivity", "onInitComplete($statusCode, $message)")
                createAndLoadRewardAd()
            }
        })
    }

    private fun createAndLoadRewardAd() {
        // 3. 인스턴스 생성 (placementUid)
        val ad = AdWhaleMediationRewardAd("발급받은 placement uid 값").apply {
            setRegion("서울시 강남구")       // 지역 타게팅 전용 API(옵션)
            setGcoder(37.5, 126.9)          // 지역 타게팅 전용 API(옵션)
            setPlacementName("reward-main")  // 레벨플레이 placement name 연동 전용 API (옵션)

            // 4. 풀스크린 콜백 (표시·닫힘·클릭·표시 실패)
            setAdWhaleMediationFullScreenContentCallback(object : AdWhaleMediationFullScreenContentCallback {
                override fun onAdShowed() {
                    Log.i("MainActivity", "onAdShowed()")
                }

                override fun onAdDismissed() {
                    Log.i("MainActivity", "onAdDismissed()")
                }

                override fun onAdClicked() {
                    Log.i("MainActivity", "onAdClicked()")
                }

                override fun onFailedToShow(statusCode: Int, message: String) {
                    Log.e("MainActivity", "onFailedToShow($statusCode, $message)")
                }
            })
        }

        rewardAd = ad

        // 5. 로드
        ad.loadAd(object : AdWhaleMediationRewardedAdLoadCallback {
            override fun onAdLoaded(ad: AdWhaleMediationRewardAd, message: String) {
                Log.i("MainActivity", "onAdLoaded($message)")
                // 6. 표시 (시청 완료 후 onUserRewarded 호출)
                ad.showAd(this@MainActivity) { rewardItem ->
                    Log.i("MainActivity", "onUserRewarded($rewardItem)")
                    // 코인/아이템 지급 등 처리
                }
            }

            override fun onAdFailedToLoad(statusCode: Int, message: String) {
                Log.e("MainActivity", "onAdFailedToLoad($statusCode, $message)")
            }
        })
    }

    override fun onDestroy() {
        // 7. 폐기
        rewardAd?.destroy()
        rewardAd = null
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
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.compose.ui.platform.LocalContext
import net.adwhale.sdk.mediation.ads.AdWhaleMediationAds
import net.adwhale.sdk.mediation.ads.AdWhaleMediationFullScreenContentCallback
import net.adwhale.sdk.mediation.ads.AdWhaleMediationOnInitCompleteListener
import net.adwhale.sdk.mediation.ads.AdWhaleMediationRewardAd
import net.adwhale.sdk.mediation.ads.AdWhaleMediationRewardedAdLoadCallback
import net.adwhale.sdk.utils.AdWhaleLog

class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // 1. 로거 설정
        AdWhaleLog.setLogLevel(AdWhaleLog.LogLevel.None)

        setContent {
            RewardScreen(
                placementUid = "발급받은 placement uid 값",
                placementName = "reward-main",
                region = "서울시 강남구",
                gcoderLat = 37.5,
                gcoderLng = 126.9
            )
        }
    }
}

@Composable
private fun RewardScreen(
    placementUid: String,
    placementName: String? = null,
    region: String? = null,
    gcoderLat: Double? = null,
    gcoderLng: Double? = null
) {
    // init 완료 여부
    var isInited by remember { mutableStateOf(false) }

    // 광고 인스턴스
    var rewardAd by remember { mutableStateOf<AdWhaleMediationRewardAd?>(null) }

    // 2. SDK 초기화: Composable이 최초 구성될 때 한 번
    LaunchedEffect(Unit) {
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

    LaunchedEffect(isInited) {
        if (!isInited) return@LaunchedEffect

        // 3. 인스턴스 생성 (placementUid)
        val ad = AdWhaleMediationRewardAd(placementUid).apply {
            if (region != null) setRegion(region)                               // 지역 타게팅 전용 API(옵션)
            if (gcoderLat != null && gcoderLng != null) setGcoder(gcoderLat, gcoderLng) // 지역 타게팅 전용 API(옵션)
            if (placementName != null) setPlacementName(placementName)         // 레벨플레이 placement name 연동 전용 API(옵션)

            // 4. 풀스크린 콜백 (표시·닫힘·클릭·표시 실패)
            setAdWhaleMediationFullScreenContentCallback(object : AdWhaleMediationFullScreenContentCallback {
                override fun onAdShowed() { Log.i("MainActivity", "onAdShowed()") }
                override fun onAdDismissed() { Log.i("MainActivity", "onAdDismissed()") }
                override fun onAdClicked() { Log.i("MainActivity", "onAdClicked()") }
                override fun onFailedToShow(statusCode: Int, message: String) {
                    Log.e("MainActivity", "onFailedToShow($statusCode, $message)")
                }
            })
        }

        rewardAd = ad

        // 5. 로드
        ad.loadAd(object : AdWhaleMediationRewardedAdLoadCallback {
            override fun onAdLoaded(ad: AdWhaleMediationRewardAd, message: String) {
                Log.i("MainActivity", "onAdLoaded($message)")
                // 6. 표시 (시청 완료 후 onUserRewarded 호출)
                ad.showAd { rewardItem ->
                    Log.i("MainActivity", "onUserRewarded($rewardItem)")
                    // 코인/아이템 지급 등 처리
                }
            }

            override fun onAdFailedToLoad(statusCode: Int, message: String) {
                Log.e("MainActivity", "onAdFailedToLoad($statusCode, $message)")
            }
        })
    }

    // dispose에서 destroy
    DisposableEffect(Unit) {
        onDispose {
            rewardAd?.destroy()
            rewardAd = null
        }
    }

    // 간단 UI (수동 reload)
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(20.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text(text = if (isInited) "SDK 초기화 완료" else "SDK 초기화 중...")
        Button(
            onClick = {
                rewardAd?.loadAd(object : AdWhaleMediationRewardedAdLoadCallback {
                    override fun onAdLoaded(ad: AdWhaleMediationRewardAd, message: String) {
                        Log.i("MainActivity", "onAdLoaded($message)")
                        ad.showAd(this@MainActivity) { rewardItem ->
                            Log.i("MainActivity", "onUserRewarded($rewardItem)")
                            // 코인/아이템 지급 등 처리
                        }
                    }

                    override fun onAdFailedToLoad(statusCode: Int, message: String) {
                        Log.e("MainActivity", "onAdFailedToLoad($statusCode, $message)")
                    }
                })
            },
            enabled = isInited && rewardAd != null
        ) {
            Text("다시 로드")
        }
    }
}
```
{% endtab %}
{% endtabs %}

#### **6. 주의사항**

**보상 지급 시점**

* `onUserRewarded` 이벤트는 사용자가 광고를 완전히 시청했을 때만 호출됩니다.
* 광고를 중간에 닫으면 보상이 지급되지 않습니다.

**광고 로드 타이밍**

* 광고는 로드가 완료된 후에만 표시할 수 있습니다.
* `onAdLoaded` 이벤트가 발생한 후에 `showAd(activity, listener)`를 호출해야 합니다.

**보상 중복 지급 방지**

* `onUserRewarded` 이벤트는 한 번만 호출됩니다.
* 서버와 동기화하여 중복 지급을 방지하는 것을 권장합니다.

**리소스 해제**

* `onDestroy()`에서 반드시 `destroy()`를 호출하세요.

**호출 스레드**

* 광고 객체의 메서드는 메인(UI) 스레드에서 호출하는 것을 권장합니다.
* `loadAd()`, `showAd()`, `destroy()`는 다른 스레드에서 호출해도 SDK가 메인 스레드로 넘겨 처리합니다. 호출은 바로 반환됩니다.
* 같은 스레드에서 호출한 순서는 그대로 지켜집니다. 예를 들어 `loadAd()` 직후 `destroy()`를 호출하면 광고를 로드하지 않습니다.
* 로드 결과 콜백(`onAdLoaded`, `onAdFailedToLoad`)은 메인 스레드로 전달됩니다.
* 설정 메서드(`set`으로 시작하는 메서드)는 호출한 스레드에서 바로 실행됩니다. 다른 스레드에서 호출한다면 `loadAd()`·`destroy()`와의 순서를 앱에서 맞춰 주세요.

**에러 처리**

* `onAdFailedToLoad`와 `onFailedToShow` 이벤트에서 적절한 에러 처리를 구현하세요.
* 에러 코드와 메시지를 로깅하여 문제를 추적할 수 있습니다.

**프리로드 사용 시 캐시 수명 관리**

* 응답된 광고는 무기한 유효하지 않습니다. \
  광고 소재에는 만료 시간이 있으며, **로드 후 1시간이 지난 광고는 만료된 것으로 처리해야 합니다.** \
  만료된 광고로 표시를 시도하면 실패합니다.
* 로드 성공 시각을 앱에서 보관하고 표시 직전에 경과 시간을 확인하여, \
  만료 시간 1시간에서 로드 소요 시간만큼 여유를 둔 **50분**을 기준으로 재로드하는 것을 권장합니다.
* 광고 표시에 실패한 경우(`onFailedToShow`) 보관 중이던 **준비 상태를 해제**하세요. \
  해제하지 않으면 만료 시간이 남아 있는 동안 준비된 것으로 잘못 판단하게 됩니다.

**프리로드 실패 시 재시도**

* 프리로드가 실패한 상태로 두면 다음 표시 요청 시점까지 캐시가 빈 상태로 유지됩니다.
* `onAdFailedToLoad`에서 지수 백오프 형태의 재시도 정책을 두는 것을 권장합니다. \
  재시도 간격과 횟수는 서비스 정책에 맞게 설정하세요.

**onFailedToShow  후처리 가이드**

* 광고 표시 실패 시 onFailedToShow가 콜백됩니다. **`showAd()` 를 호출했으나 표시할 광고가 준비되지 않은 경우에도 발생합니다.**
* 광고 네트워크가 광고를 표시하지 못한 경우에도 발생합니다. 노출 실패는 노출 1번에 1번만 전달됩니다. 단, `showAd()`에 넘긴 화면이 종료 중이거나 종료된 뒤에는 전달되지 않습니다.
*   표시할 광고가 준비되지 않은 상태에서 `showAd(activity, listener)` 를 호출하면 `AdWhaleMediationFullScreenContentCallback` 의 **`onFailedToShow` 가 발생합니다.**

    ```
    statusCode : 200
    message    : "No rewarded ad is ready to show."
    ```

    보상형은 사용자가 **"광고 보고 보상 받기"** 를 누른 직후이므로, 아무 반응이 없으면 보상이 지급되지 않은 것으로 오해합니다. 이 콜백에서 반드시 안내를 노출하세요.
* 표시에 실패한 광고는 다시 표시할 수 없습니다. \
  같은 지면에 광고를 다시 노출하려면 `loadAd()`부터 다시 진행해야 하며, 재요청이 필요한 경우 **`onFailedToShow`** 에서 재요청을 진행합니다.

```java
rewardAd.setAdWhaleMediationFullScreenContentCallback(
    new AdWhaleMediationFullScreenContentCallback() {
        @Override
        public void onFailedToShow(int statusCode, String message) {
            hideLoading();
            showToast("잠시 후 다시 시도해 주세요.");
            
            // loadAd();    // 재요청 여부는 서비스 정책에 따라 결정
        }
        // ...
    });
```

`onFailedToShow` 가 발생한 경우 **보상은 지급되지 않습니다.** `onUserRewarded` 만을 보상 지급의 기준으로 사용하세요.

**테스트**

* 개발 환경에서는 테스트용 placement UID를 사용하세요.
* 보상 지급 로직을 충분히 테스트하세요.
