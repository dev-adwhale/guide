# 네이티브

{% hint style="danger" %}
템플릿 네이티브 광고는 현재 **Android**에서만 지원되며, iOS 지원은 추후 예정입니다.

**(커스텀 네이티브 광고는 Android / iOS 모두 사용 가능합니다.)**
{% endhint %}

{% hint style="info" %}
네이티브 광고는 앱의 콘텐츠와 자연스럽게 어우러지는 광고 형식입니다. 앱의 디자인과 일치하도록 커스터마이징할 수 있어 사용자 경험을 해치지 않으면서 높은 참여도를 얻을 수 있습니다.
{% endhint %}

#### 1. 주요특징 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

* 앱 콘텐츠와 자연스럽게 통합
* 템플릿 기반 또는 커스텀 레이아웃 지원
* 다양한 템플릿 타입 (SMALL, MEDIUM, FULLSCREEN)
* 스타일 커스터마이징 가능

#### 2. 네이티브 광고 타입 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

네이티브 광고는 두 가지 방식으로 구현할 수 있습니다:

{% hint style="info" %}
**템플릿 네이티브 광고** (`AdWhaleNativeTemplateView`)

* SDK에서 제공하는 템플릿 사용
* SMALL, MEDIUM, FULLSCREEN 타입 지원
* 스타일 커스터마이징 가능
* **해당 기능은 Android 만 지원합니다. (iOS는 추후 지원 예정)**
{% endhint %}

{% hint style="info" %}
**커스텀 네이티브 광고** (`AdWhaleNativeCustomView`)

* 자체 레이아웃 사용
* 완전한 디자인 제어
* **Android/iOS BinderFactory 를 통합 커스텀 바인딩 (커스텀 뷰를 직접 구현 후 MainActivity 또는 AppDelegate 연결 수작업 필요)**
{% endhint %}

#### 3. 템플릿 네이티브 광고 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

템플릿 네이티브 광고는 다음 세 가지 타입을 지원합니다:

| 타입         | 값              | 설명             |
| ---------- | -------------- | -------------- |
| SMALL      | `'SMALL'`      | 작은 크기의 네이티브 광고 |
| MEDIUM     | `'MEDIUM'`     | 중간 크기의 네이티브 광고 |
| FULLSCREEN | `'FULLSCREEN'` | 전체 화면 네이티브 광고  |

**기본 구현 샘플코드**

```typescript
import React, { useEffect, useRef, useState } from 'react';
import { AppState, Platform, View, StyleSheet } from 'react-native';
import { AdWhaleNativeTemplateView, AdWhaleNativeTemplateHandle } from 'adwhale-sdk-react-native';

const NativeAdExample: React.FC = () => {
  const adRef = useRef<AdWhaleNativeTemplateHandle>(null);
  const [showNative, setShowNative] = useState(false); // 광고 영역을 보일지
  const adShowing = useRef(false); // 화면에 광고가 보이는지
  const needsReload = useRef(false); // 다시 로드해야 하는지

  useEffect(() => {
    adRef.current?.loadAd();
    // 앱으로 돌아왔을 때 다시 받아야 하면 같은 ref 로 loadAd() 를 다시 호출합니다.
    const subscription = AppState.addEventListener('change', (state) => {
      if (state === 'active' && needsReload.current) {
        needsReload.current = false;
        // 다시 로드하면 이전 광고는 지워지고, 새 광고는 showAd() 뒤에 보입니다.
        adShowing.current = false;
        setShowNative(false);
        adRef.current?.loadAd();
      }
    });
    return () => subscription.remove();
  }, []);

  return (
    <View style={styles.container}>
      <AdWhaleNativeTemplateView
        ref={adRef}
        // 숨길 때는 컴포넌트를 빼지 않고 높이만 0으로 줄입니다(빼면 광고 객체가 정리됩니다)
        style={[styles.adView, !showNative && styles.hidden]}
        placementUid="your-placement-uid"
        template="SMALL"
        onNativeAdLoaded={() => {
          console.log('네이티브 광고 로드 성공');
          // 로드가 끝나면 showAd() 를 호출해야 광고가 보입니다. 다시 로드한 뒤에도 다시 호출합니다.
          adRef.current?.showAd();
          adShowing.current = true;
          setShowNative(true);
        }}
        onNativeAdFailedToLoad={(event) => {
          console.log('네이티브 광고 로드 실패:', event.statusCode, event.message);
          needsReload.current = true;
          // Android 는 자동 갱신이 실패해도 띄워 둔 광고가 그대로 보입니다. 그 밖에는 광고가 없으니 영역을 숨깁니다.
          if (!(Platform.OS === 'android' && adShowing.current)) {
            adShowing.current = false;
            setShowNative(false);
          }
        }}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
  },
  adView: {
    width: '100%',
    height: 120,
  },
  hidden: {
    height: 0,
  },
});

export default NativeAdExample;
```

**템플릿 스타일 커스터마이징 샘플코드**

템플릿 네이티브 광고의 스타일을 커스터마이징할 수 있습니다.

```typescript
import { AdWhaleNativeTemplateStyle } from 'adwhale-sdk-react-native';

const customStyle: AdWhaleNativeTemplateStyle = {
  mainBackgroundColor: '#F5F5F5',
  primaryTextTypefaceColor: '#333333',
  primaryTextSize: 18,
  secondaryTextTypefaceColor: '#666666',
  secondaryTextSize: 14,
  callToActionTypefaceColor: 'white',
  callToActionTextSize: 16,
  callToActionBackgroundColor: '#007AFF',
};

<AdWhaleNativeTemplateView
  ref={adRef}
  placementUid="your-placement-uid"
  template="MEDIUM"
  templateStyle={customStyle}
  onNativeAdLoaded={() => console.log('로드 성공')}
/>
```

**스타일 옵션 샘플코드**

```typescript
interface AdWhaleNativeTemplateStyle {
  mainBackgroundColor?: string;              // 메인 배경색
  primaryTextTypefaceColor?: string;         // 주요 텍스트 색상
  primaryTextSize?: number;                  // 주요 텍스트 크기
  primaryTextBackgroundColor?: string;       // 주요 텍스트 배경색
  secondaryTextTypefaceColor?: string;       // 보조 텍스트 색상
  secondaryTextSize?: number;                // 보조 텍스트 크기
  secondaryTextBackgroundColor?: string;     // 보조 텍스트 배경색
  tertiaryTextTypefaceColor?: string;        // 3차 텍스트 색상
  tertiaryTextSize?: number;                 // 3차 텍스트 크기
  tertiaryTextBackgroundColor?: string;      // 3차 텍스트 배경색
  callToActionTypefaceColor?: string;        // CTA 버튼 텍스트 색상
  callToActionTextSize?: number;             // CTA 버튼 텍스트 크기
  callToActionBackgroundColor?: string;      // CTA 버튼 배경색
  primaryTextTypeface?: 'bold' | 'italic';   // 주요 텍스트 폰트 스타일
  secondaryTextTypeface?: 'bold' | 'italic'; // 보조 텍스트 폰트 스타일
  callToActionTextTypeface?: 'bold' | 'italic'; // CTA 버튼 폰트 스타일
}
```

#### 4. 커스텀 네이티브 광고 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

커스텀 네이티브 광고는 사용자가 직접 정의한 커스텀 레이아웃을 사용하여 광고를 표시합니다.

{% hint style="info" %}
**중요**

**`factoryId`를 사용하여 MainActivity(Android Java or Kotlin) / AppDelegate(iOS Swift)에서 등록한 BinderFactory를 통해 커스텀 레이아웃을 연결합니다.**
{% endhint %}

{% tabs %}
{% tab title="Android Java" %}
**1) Android MainActivity 에서 BinderFactory 등록**

`android/app/src/main/java/.../MainActivity.kt` (또는 `.java`) 파일에서 BinderFactory를 등록합니다:

```java
package adwhalesdkreactnative.example;

import android.os.Bundle;
import com.adwhalesdkreactnative.AdwhaleSdkReactNativePackage;
import com.adwhalesdkreactnative.SimpleBinderFactory;
import com.facebook.react.ReactActivity;

public class MainActivity extends ReactActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // Register BinderFactory for custom binding (factoryId: app_custom)
        AdwhaleSdkReactNativePackage.registerBinderFactory(
            "app_custom",
            new SimpleBinderFactory(
                R.layout.custom_native_ad_main_layout,  // 레이아웃 리소스 ID
                R.id.main_view_icon,                   // 아이콘 View ID
                R.id.main_view_title,                  // 제목 View ID
                R.id.main_view_body,                   // 본문 View ID
                R.id.main_button_cta,                  // CTA 버튼 View ID
                R.id.main_view_media                   // 미디어 View ID
            )
        );
    }

    @Override
    protected String getMainComponentName() {
        return "AdwhaleSdkReactNativeExample";
    }
}
```

**2) 커스텀 레이아웃 파일 생성**

`android/app/src/main/res/layout/custom_native_ad_main_layout.xml` 파일을 생성합니다:

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:padding="16dp"
    android:background="@android:color/white"
    android:elevation="4dp">

    <!-- 앱 아이콘 -->
    <ImageView
        android:id="@+id/main_view_icon"
        android:layout_width="48dp"
        android:layout_height="48dp"
        android:layout_marginEnd="12dp"
        android:scaleType="centerCrop"
        app:layout_constraintBottom_toBottomOf="@id/main_view_title"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="@id/main_view_title" />

    <!-- 제목 -->
    <TextView
        android:id="@+id/main_view_title"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:textSize="16sp"
        android:textStyle="bold"
        android:textColor="@android:color/black"
        android:ellipsize="end"
        android:maxLines="2"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toEndOf="@id/main_view_icon"
        app:layout_constraintTop_toTopOf="parent"
        tools:text="광고 제목입니다" />

    <!-- 설명 -->
    <TextView
        android:id="@+id/main_view_body"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="4dp"
        android:textSize="14sp"
        android:textColor="@android:color/darker_gray"
        android:ellipsize="end"
        android:lines="2"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="@id/main_view_title"
        app:layout_constraintTop_toBottomOf="@id/main_view_title"
        tools:text="광고 설명입니다. 이 앱을 다운로드하세요!" />

    <!-- CTA 버튼 -->
    <Button
        android:id="@+id/main_button_cta"
        android:layout_width="wrap_content"
        android:layout_height="36dp"
        android:layout_marginTop="8dp"
        android:textSize="12sp"
        android:backgroundTint="#009688"
        android:textColor="@android:color/white"
        android:text="설치하기"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toBottomOf="@id/main_view_body" />

    <!-- 미디어 뷰 -->
    <FrameLayout
        android:id="@+id/main_view_media"
        android:layout_width="match_parent"
        android:layout_height="300dp"
        android:layout_marginTop="12dp"
        app:layout_constraintTop_toBottomOf="@id/main_button_cta" />

</androidx.constraintlayout.widget.ConstraintLayout>
```
{% endtab %}

{% tab title="Android Kotlin" %}
**1) Android MainActivity 에서 BinderFactory 등록**

`android/app/src/main/java/.../MainActivity.kt` (또는 `.java`) 파일에서 BinderFactory를 등록합니다:

```kotlin
package adwhalesdkreactnative.example

import android.os.Bundle
import com.adwhalesdkreactnative.AdwhaleSdkReactNativePackage
import com.adwhalesdkreactnative.SimpleBinderFactory
import com.facebook.react.ReactActivity

class MainActivity : ReactActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Register BinderFactory for custom binding (factoryId: app_custom)
        AdwhaleSdkReactNativePackage.registerBinderFactory(
            "app_custom",
            SimpleBinderFactory(
                R.layout.custom_native_ad_main_layout,  // 레이아웃 리소스 ID
                R.id.main_view_icon,                     // 아이콘 View ID
                R.id.main_view_title,                     // 제목 View ID
                R.id.main_view_body,                      // 본문 View ID
                R.id.main_button_cta,                     // CTA 버튼 View ID
                R.id.main_view_media                      // 미디어 View ID
            )
        )
    }

    override fun getMainComponentName(): String = "AdwhaleSdkReactNativeExample"
}
```

**2) 커스텀 레이아웃 파일 생성**

`android/app/src/main/res/layout/custom_native_ad_main_layout.xml` 파일을 생성합니다:

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:padding="16dp"
    android:background="@android:color/white"
    android:elevation="4dp">

    <!-- 앱 아이콘 -->
    <ImageView
        android:id="@+id/main_view_icon"
        android:layout_width="48dp"
        android:layout_height="48dp"
        android:layout_marginEnd="12dp"
        android:scaleType="centerCrop"
        app:layout_constraintBottom_toBottomOf="@id/main_view_title"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="@id/main_view_title" />

    <!-- 제목 -->
    <TextView
        android:id="@+id/main_view_title"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:textSize="16sp"
        android:textStyle="bold"
        android:textColor="@android:color/black"
        android:ellipsize="end"
        android:maxLines="2"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toEndOf="@id/main_view_icon"
        app:layout_constraintTop_toTopOf="parent"
        tools:text="광고 제목입니다" />

    <!-- 설명 -->
    <TextView
        android:id="@+id/main_view_body"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="4dp"
        android:textSize="14sp"
        android:textColor="@android:color/darker_gray"
        android:ellipsize="end"
        android:lines="2"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="@id/main_view_title"
        app:layout_constraintTop_toBottomOf="@id/main_view_title"
        tools:text="광고 설명입니다. 이 앱을 다운로드하세요!" />

    <!-- CTA 버튼 -->
    <Button
        android:id="@+id/main_button_cta"
        android:layout_width="wrap_content"
        android:layout_height="36dp"
        android:layout_marginTop="8dp"
        android:textSize="12sp"
        android:backgroundTint="#009688"
        android:textColor="@android:color/white"
        android:text="설치하기"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toBottomOf="@id/main_view_body" />

    <!-- 미디어 뷰 -->
    <FrameLayout
        android:id="@+id/main_view_media"
        android:layout_width="match_parent"
        android:layout_height="300dp"
        android:layout_marginTop="12dp"
        app:layout_constraintTop_toBottomOf="@id/main_button_cta" />

</androidx.constraintlayout.widget.ConstraintLayout>
```
{% endtab %}

{% tab title="iOS Swift" %}
**1) iOS AppDelegate 에서 BinderFactory 등록**

`ios/Runner/AppDelegate.swift` 파일에서 BinderFactory를 등록합니다:

```swift
import UIKit
import React
import React_RCTAppDelegate
import ReactAppDependencyProvider
import AdwhaleSdkReactNative

@main
class AppDelegate: UIResponder, UIApplicationDelegate {
  func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]? = nil
  ) -> Bool {
    // `AdWhaleNativeCustomView(factoryId: 'app_custom')` 와 동일한 id로 등록
    AdWhaleNativeCustomViewFactoryRegistry.registerNativeAdViewFactory(
      "app_custom",
      factory: AdWhaleBlockNativeAdViewFactory { frame in
        ExampleCustomNativeAdView(frame: frame)
      }
    )
    ...
  }
}

```

**2) 커스텀 레이아웃 파일 생성**

`ios/Runner/ExampleCustomNativeAdView.swift` 파일을 생성합니다:

```swift
import AdWhaleSDK
import UIKit

/// 샘플: AdWhale iOS SDK는 고정 레이아웃이 없으므로, 앱이 `AdWhaleNativeAdView`를 상속해
/// 필수 에셋 뷰를 구현합니다. `AppDelegate`에서 `factoryId` `app_custom`으로 팩토리를 등록합니다.
final class ExampleCustomNativeAdView: AdWhaleNativeAdView {
  private let titleLbl = UILabel()
  private let bodyLbl = UILabel()
  private let ctaBtn = UIButton(type: .system)
  private let profileNameLbl = UILabel()
  private let profileIcon = UIImageView()
  private let whaleMediaView = AdWhaleMediaView()

  override init(frame: CGRect) {
    super.init(frame: frame)
    buildLayout()
  }

  required init?(coder: NSCoder) {
    super.init(coder: coder)
    buildLayout()
  }

  private func buildLayout() {
    backgroundColor = .secondarySystemBackground
    titleLbl.font = .boldSystemFont(ofSize: 16)
    titleLbl.numberOfLines = 2
    bodyLbl.font = .systemFont(ofSize: 14)
    bodyLbl.numberOfLines = 3
    bodyLbl.textColor = .secondaryLabel
    profileNameLbl.font = .systemFont(ofSize: 12)
    profileIcon.contentMode = .scaleAspectFill
    profileIcon.clipsToBounds = true
    profileIcon.layer.cornerRadius = 20
    ctaBtn.titleLabel?.font = .boldSystemFont(ofSize: 14)
    whaleMediaView.translatesAutoresizingMaskIntoConstraints = false
    NSLayoutConstraint.activate([
      whaleMediaView.heightAnchor.constraint(equalToConstant: 180),
    ])

    let profileRow = UIStackView(arrangedSubviews: [profileIcon, profileNameLbl])
    profileRow.axis = .horizontal
    profileRow.spacing = 8
    profileRow.alignment = .center
    profileIcon.translatesAutoresizingMaskIntoConstraints = false
    NSLayoutConstraint.activate([
      profileIcon.widthAnchor.constraint(equalToConstant: 40),
      profileIcon.heightAnchor.constraint(equalToConstant: 40),
    ])

    let stack = UIStackView(arrangedSubviews: [
      titleLbl,
      bodyLbl,
      whaleMediaView,
      profileRow,
      ctaBtn,
    ])
    stack.axis = .vertical
    stack.spacing = 8
    stack.translatesAutoresizingMaskIntoConstraints = false
    addSubview(stack)
    NSLayoutConstraint.activate([
      stack.leadingAnchor.constraint(equalTo: leadingAnchor, constant: 8),
      stack.trailingAnchor.constraint(equalTo: trailingAnchor, constant: -8),
      stack.topAnchor.constraint(equalTo: topAnchor, constant: 8),
      stack.bottomAnchor.constraint(equalTo: bottomAnchor, constant: -8),
    ])
  }

  override func adTitleLabel() -> UILabel { titleLbl }
  override func adBodyLabel() -> UILabel { bodyLbl }
  override func adCallToActionButton() -> UIButton { ctaBtn }
  override func adProfileNameLabel() -> UILabel { profileNameLbl }
  override func adProfileIconView() -> UIImageView { profileIcon }
  override func adMediaView() -> AdWhaleMediaView { whaleMediaView }
}
```

**3) Runner 타깃 Compile Sources 추가**

위 Swift 파일들 `ios/Runner/AppDelegate.Aswift` `ios/Runner/ExampleCustomNativeAdView.swift` 을 Runner 타깃 Compile Sources에 추가합니다:

<figure><img src="../../../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

**ReactNative에서 factoryId 사용**

```typescript
import React, { useEffect, useRef, useState } from 'react';
import { AppState, Platform, View, StyleSheet } from 'react-native';
import { AdWhaleNativeCustomView, AdWhaleNativeCustomHandle } from 'adwhale-sdk-react-native';

const CustomNativeAdExample: React.FC = () => {
  const adRef = useRef<AdWhaleNativeCustomHandle>(null);
  const [showNative, setShowNative] = useState(false); // 광고 영역을 보일지
  const adShowing = useRef(false); // 화면에 광고가 보이는지
  const needsReload = useRef(false); // 다시 로드해야 하는지

  useEffect(() => {
    adRef.current?.loadAd();
    // 앱으로 돌아왔을 때 다시 받아야 하면 같은 ref 로 loadAd() 를 다시 호출합니다.
    const subscription = AppState.addEventListener('change', (state) => {
      if (state === 'active' && needsReload.current) {
        needsReload.current = false;
        // 다시 로드하면 이전 광고는 지워지고, 새 광고는 showAd() 뒤에 보입니다.
        adShowing.current = false;
        setShowNative(false);
        adRef.current?.loadAd();
      }
    });
    return () => subscription.remove();
  }, []);

  return (
    <View style={styles.container}>
      <AdWhaleNativeCustomView
        ref={adRef}
        // 숨길 때는 컴포넌트를 빼지 않고 높이만 0으로 줄입니다(빼면 광고 객체가 정리됩니다)
        style={[styles.adView, !showNative && styles.hidden]}
        placementUid="your-placement-uid"
        factoryId="app_custom"
        onNativeAdLoaded={() => {
          console.log('커스텀 네이티브 광고 로드 성공');
          // 로드가 끝나면 showAd() 를 호출해야 광고가 보입니다. 다시 로드한 뒤에도 다시 호출합니다.
          adRef.current?.showAd();
          adShowing.current = true;
          setShowNative(true);
        }}
        onNativeAdFailedToLoad={(event) => {
          console.log('커스텀 네이티브 광고 로드 실패:', event.statusCode, event.message);
          needsReload.current = true;
          // Android 는 자동 갱신이 실패해도 띄워 둔 광고가 그대로 보입니다. 그 밖에는 광고가 없으니 영역을 숨깁니다.
          if (!(Platform.OS === 'android' && adShowing.current)) {
            adShowing.current = false;
            setShowNative(false);
          }
        }}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
  },
  adView: {
    width: '100%',
    height: 350,
  },
  hidden: {
    height: 0,
  },
});

export default CustomNativeAdExample;
```

#### 5. 이벤트 리스너 설정 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

`AdWhaleNativeTemplateView` 컴포넌트는 다음 이벤트를 지원합니다:

| 이벤트 | 설명 | 파라미터 |
| --- | --- | --- |
| `onNativeAdLoaded` | 광고 로드 성공 시 호출 | 없음 |
| `onNativeAdFailedToLoad` | 광고 로드 실패 시 호출 | `AdWhaleNativeTemplateError` |
| `onNativeAdShowFailed` | 광고 표시 실패 시 호출 | `AdWhaleNativeTemplateError` |
| `onNativeAdClicked` | 광고 클릭 시 호출 | 없음 |
| `onNativeAdClosed` | 광고 닫힘 시 호출 | 없음 |

`AdWhaleNativeCustomView` 컴포넌트는 다음 이벤트를 지원합니다:

| 이벤트 | 설명 | 파라미터 |
| --- | --- | --- |
| `onNativeAdLoaded` | 광고 로드 성공 시 호출 | 없음 |
| `onNativeAdFailedToLoad` | 광고 로드 실패 시 호출 | `AdWhaleNativeCustomError` |
| `onNativeAdShowFailed` | 광고 표시 실패 시 호출 | `AdWhaleNativeCustomError` |
| `onNativeAdClicked` | 광고 클릭 시 호출 | 없음 |
| `onNativeAdClosed` | 광고 닫힘 시 호출 | 없음 |

#### 5. 에러 이벤트 구조

```typescript
interface AdWhaleNativeTemplateError {
  statusCode: number;
  message: string;
}

interface AdWhaleNativeCustomError {
  statusCode: number;
  message: string;
}
```

#### 6. 옵션 설정 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

`AdWhaleNativeTemplateView` 컴포넌트 호출 시 추가 옵션을 설정할 수 있습니다.

```typescript
<AdWhaleNativeTemplateView
  placementUid={string}                    // 필수: Placement UID
  template={AdWhaleNativeTemplateType}      // 필수: 템플릿 타입
  templateStyle?: AdWhaleNativeTemplateStyle // 템플릿 스타일
  placementName?: string;                   // Placement 이름
  region?: string;                          // 지역 코드
  gcoder?: {                                // 위치 정보
    lt: number;
    lng: number;
  }
  style?: StyleProp<ViewStyle>              // 스타일
  onNativeAdLoaded?: () => void                   // 로드 성공 콜백
  onNativeAdFailedToLoad?: (event) => void        // 로드 실패 콜백
  onNativeAdShowFailed?: (event) => void          // 표시 실패 콜백
  onNativeAdClicked?: () => void                  // 클릭 콜백
  onNativeAdClosed?: () => void                   // 닫힘 콜백
/>
```

`AdWhaleNativeCustomView` 컴포넌트 호출 시 추가 옵션을 설정할 수 있습니다.

```typescript
<AdWhaleNativeCustomView
  placementUid={string}                     // 필수: Placement UID
  factoryId={string}                        // 필수: BinderFactory ID
  placementName?: string;                    // Placement 이름
  region?: string;                           // 지역 코드
  gcoder?: {                                // 위치 정보
    lt: number;
    lng: number;
  }
  style?: StyleProp<ViewStyle>              // 스타일
  onNativeAdLoaded?: () => void                   // 로드 성공 콜백
  onNativeAdFailedToLoad?: (event) => void       // 로드 실패 콜백
  onNativeAdShowFailed?: (event) => void         // 표시 실패 콜백
  onNativeAdClicked?: () => void                 // 클릭 콜백
  onNativeAdClosed?: () => void                  // 닫힘 콜백
/>
```

{% hint style="info" %}
**중요**: `factoryId`는 필수이며, MainActivity에서 해당 `factoryId`로 BinderFactory를 등록해야 합니다.
{% endhint %}

#### 7. 템플릿 네이티브 광고 샘플코드 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

다음은 React Native 컴포넌트에서 템플릿 네이티브 광고를 구현하는 완전한 예시입니다.

```typescript
import React, { useRef, useState, useEffect } from 'react';
import { View, Text, Button, StyleSheet } from 'react-native';
import { 
  AdWhaleNativeTemplateView, 
  AdWhaleNativeTemplateHandle,
  AdWhaleNativeTemplateType,
  AdWhaleNativeTemplateStyle,
  AdWhaleMediationAds 
} from 'adwhale-sdk-react-native';

const PLACEMENT_UID = 'your-placement-uid';

const TemplateNativeAdExample: React.FC = () => {
  const adRef = useRef<AdWhaleNativeTemplateHandle>(null);
  const [isLoaded, setIsLoaded] = useState(false);
  const [hideNative, setHideNative] = useState(false); // 광고 영역을 숨길지
  const [templateType, setTemplateType] = useState<AdWhaleNativeTemplateType>('SMALL');

  useEffect(() => {
    AdWhaleMediationAds.initialize()
      .then(result => {
        if (result.statusCode !== 100) {
          console.error('SDK 초기화 실패:', result.message);
        }
      });
  }, []);

  const customStyle: AdWhaleNativeTemplateStyle = {
    mainBackgroundColor: '#F5F5F5',
    primaryTextTypefaceColor: '#333333',
    primaryTextSize: 18,
    callToActionTypefaceColor: 'white',
    callToActionBackgroundColor: '#007AFF',
  };

  // 다시 누르면 같은 ref 로 다시 로드합니다. 이전 광고는 지워지고, 새 광고는 '광고 표시'(showAd) 뒤에 보입니다.
  const handleLoadAd = () => {
    setIsLoaded(false);
    adRef.current?.loadAd();
  };

  const handleShowAd = () => {
    if (isLoaded) {
      adRef.current?.showAd();
    }
  };

  const getHeight = (type: AdWhaleNativeTemplateType): number => {
    switch (type) {
      case 'SMALL': return 120;
      case 'MEDIUM': return 400;
      case 'FULLSCREEN': return 600;
      default: return 120;
    }
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>템플릿 네이티브 광고</Text>
      
      <View style={styles.buttonContainer}>
        <Button title="SMALL" onPress={() => setTemplateType('SMALL')} />
        <Button title="MEDIUM" onPress={() => setTemplateType('MEDIUM')} />
        <Button title="FULLSCREEN" onPress={() => setTemplateType('FULLSCREEN')} />
      </View>

      <AdWhaleNativeTemplateView
        ref={adRef}
        // 숨길 때는 컴포넌트를 빼지 않고 높이만 0으로 줄입니다(빼면 광고 객체가 정리됩니다)
        style={[styles.adView, { height: hideNative ? 0 : getHeight(templateType) }]}
        placementUid={PLACEMENT_UID}
        template={templateType}
        templateStyle={customStyle}
        onNativeAdLoaded={() => {
          console.log('네이티브 광고 로드 성공');
          setIsLoaded(true);
          setHideNative(false);
        }}
        onNativeAdFailedToLoad={(event) => {
          console.log('네이티브 광고 로드 실패:', event.statusCode, event.message);
          // 실패하면 광고가 없으니 영역을 숨깁니다. '광고 로드'를 다시 누르면 같은 ref 로 다시 로드합니다.
          setIsLoaded(false);
          setHideNative(true);
        }}
        onNativeAdShowFailed={(event) => {
          console.log('네이티브 광고 표시 실패:', event.statusCode, event.message);
        }}
      />

      <View style={styles.buttonContainer}>
        <Button title="광고 로드" onPress={handleLoadAd} />
        {isLoaded && (
          <Button title="광고 표시" onPress={handleShowAd} />
        )}
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
  },
  title: {
    fontSize: 20,
    fontWeight: 'bold',
    marginBottom: 20,
  },
  buttonContainer: {
    flexDirection: 'row',
    justifyContent: 'space-around',
    marginBottom: 20,
  },
  adView: {
    width: '100%',
    marginBottom: 20,
    borderWidth: 1,
    borderColor: '#ddd',
  },
});

export default TemplateNativeAdExample;
```

**FullScreen 템플릿 모달 샘플코드**

```typescript
import React, { useRef, useState } from 'react';
import { View, Modal, SafeAreaView, TouchableOpacity, Text } from 'react-native';
import { 
  AdWhaleNativeTemplateView, 
  AdWhaleNativeTemplateHandle 
} from 'adwhale-sdk-react-native';

const FullscreenNativeAdModal: React.FC = () => {
  const adRef = useRef<AdWhaleNativeTemplateHandle>(null);
  const [visible, setVisible] = useState(false);

  const handleOpenModal = () => {
    setVisible(true);
    // 모달이 열린 후 광고 로드
    setTimeout(() => {
      adRef.current?.loadAd();
    }, 300);
  };

  const handleCloseModal = () => {
    setVisible(false);
  };

  return (
    <>
      <TouchableOpacity onPress={handleOpenModal}>
        <Text>FULLSCREEN 광고 보기</Text>
      </TouchableOpacity>

      <Modal
        visible={visible}
        animationType="slide"
        onRequestClose={handleCloseModal}>
        <SafeAreaView style={{ flex: 1 }}>
          <View style={{ flexDirection: 'row', justifyContent: 'space-between', padding: 16 }}>
            <Text style={{ fontSize: 18, fontWeight: 'bold' }}>Fullscreen Native Ad</Text>
            <TouchableOpacity onPress={handleCloseModal}>
              <Text>닫기</Text>
            </TouchableOpacity>
          </View>
          
          <AdWhaleNativeTemplateView
            ref={adRef}
            style={{ flex: 1 }}
            placementUid="your-placement-uid"
            template="FULLSCREEN"
            onNativeAdLoaded={() => {
              // 로드 완료 후 자동 표시
              setTimeout(() => {
                adRef.current?.showAd();
              }, 100);
            }}
          />
        </SafeAreaView>
      </Modal>
    </>
  );
};
```

#### 8. 주의사항 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

#### 광고 로드 타이밍 <a href="#id-2____542" id="id-2____542"></a>

* `loadAd()`를 호출한 후 `onNativeAdLoaded` 이벤트가 발생해야 `showAd()`를 호출할 수 있습니다.
* 광고가 로드되기 전에 `showAd()`를 호출하면 표시되지 않습니다.

#### 컴포넌트 재생성 <a href="#id-3___547" id="id-3___547"></a>

* placement UID나 템플릿 타입을 변경할 때는 컴포넌트를 재생성해야 합니다.
* `key` prop을 사용하여 컴포넌트를 강제로 재생성할 수 있습니다.
* 같은 설정으로 광고를 다시 받을 때는 재생성하지 말고 같은 ref로 `loadAd()`를 다시 호출하세요. 이전 광고는 지워지고, `onNativeAdLoaded`를 받은 뒤 `showAd()`를 다시 호출해야 새 광고가 보입니다.
* 컴포넌트를 빼거나 `key`를 바꾸면 기존 광고 객체는 정리(destroy)됩니다.

#### FULLSCREEN 템플릿 <a href="#id-4_fullscreen__552" id="id-4_fullscreen__552"></a>

* FULLSCREEN 템플릿은 모달이나 별도 화면에서 사용하는 것을 권장합니다.
* 일반 뷰에 표시하면 레이아웃 문제가 발생할 수 있습니다.

#### 스타일 커스터마이징 <a href="#id-5___557" id="id-5___557"></a>

* 템플릿 스타일은 광고 로드 전에 설정해야 합니다.
* 스타일을 변경하려면 컴포넌트를 재생성하세요.

#### 커스텀 네이티브 광고

* `factoryId`는 MainActivity에서 등록한 값과 정확히 일치해야 합니다.
* 레이아웃 파일의 View ID가 올바르게 설정되어 있는지 확인하세요.

#### 에러 처리 <a href="#id-6___562" id="id-6___562"></a>

* 에러 코드와 메시지는 원인 확인용으로 로깅하세요. 메시지 문구는 바뀔 수 있으니 화면 처리 판단에 쓰지 마세요.

#### onNativeAdFailedToLoad 후처리 가이드

* `onNativeAdFailedToLoad`는 **워터폴이 모두 소진됐을 때 1회만** 발생합니다. 개별 광고 네트워크의 실패로는 발생하지 않습니다.
* 실패했다고 컴포넌트를 빼지 마세요. 다시 받으려면 앱이나 화면으로 돌아올 때 같은 ref로 `loadAd()`를 다시 호출하고, `onNativeAdLoaded`에서 `showAd()`를 호출하세요(「3. 템플릿 네이티브 광고」의 기본 구현 샘플코드 참고).
* 콜백 안에서 바로 `loadAd()`를 호출하면 광고가 없는 동안 요청이 반복될 수 있으니 피하세요.
* 실패했을 때 화면은 플랫폼마다 다릅니다. 영역을 숨길지는 아래 기준으로 판단하세요(예제의 `showNative`).

| 상황 | Android | iOS (커스텀) |
| --- | --- | --- |
| 첫 로드 실패 | 광고 없음 → 영역 숨김 | 광고 없음 → 영역 숨김 |
| 띄운 뒤 자동 갱신 실패 | 띄워 둔 광고가 그대로 보임 → 영역 유지 | 광고가 남지 않음 → 영역 숨김 |
| 같은 ref로 다시 로드 | 이전 광고를 지우고 새로 받음 → `showAd()` 뒤에 보임 | 이전 광고를 지우고 새로 받음 → `showAd()` 뒤에 보임 |

#### onNativeAdShowFailed 후처리 가이드

* `onNativeAdShowFailed` 는 로깅 · 지표 수집 용도로만 사용하시길 권장합니다.
* 광고 표시 실패 시 `onNativeAdShowFailed`가 콜백됩니다. **`showAd()` 를 호출했으나 표시할 광고가 준비되지 않은 경우에도 발생합니다.**
* 표시할 광고가 준비되지 않은 상태에서 `showAd()` 를 호출하면 **`onNativeAdShowFailed` 가 발생합니다.**

#### 테스트 <a href="#id-7__567" id="id-7__567"></a>

* 개발 환경에서는 테스트용 placement UID를 사용하세요.
* 다양한 템플릿 타입과 스타일을 테스트하세요.
