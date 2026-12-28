# 4.6 네이티브

{% hint style="info" %}
네이티브 광고는 앱의 콘텐츠와 자연스럽게 어우러지는 형태로 표시되는 광고입니다.\
광고 구성 요소(아이콘, 제목, 본문, 미디어, 버튼)를 앱 디자인에 맞춰 배치할 수 있어 자연스러운 사용자 경험을 제공합니다.\
이 문서는 iOS 프로젝트에서 AdWhale Mediation SDK 를 사용하여 네이티브 광고를 연동하는 방법을 설명합니다.
{% endhint %}

### 1. 주요 특징

* 앱 UI 와 어울리는 형태로 노출
* **커스텀 바인딩**과 **고정 템플릿** 두 가지 방식 지원
* 템플릿 타입: SMALL, MEDIUM, FULLSCREEN
* 스타일(색상·폰트·크기 등) 커스터마이징 가능

| 항목      | 내용                             |
| ------- | ------------------------------ |
| 클래스     | `AdWhaleMediationNativeAdView` |
| 지원 네트워크 | AdMob, AdManager, LevelPlay    |
| 노출      | `show()`                       |

### 2. 네이티브 광고 타입

네이티브 광고는 두 가지 방식으로 구현할 수 있습니다.

{% hint style="info" %}
**템플릿 네이티브 광고**

```swift
// SMALL 네이티브 템플릿 적용 예시 코드
let nativeAdView = AdWhaleMediationNativeAdView()
nativeAdView.placementUid = "발급받은 PLACEMENT_UID 값"
nativeAdView.loadAd(template: .small)
```

* SDK 에서 제공하는 템플릿 사용
* `.small`, `.medium`, `.fullscreen` 타입 지원
* 스타일 커스터마이징 가능
{% endhint %}

{% hint style="info" %}
**커스텀 바인딩 네이티브 광고**

```swift
// 커스텀 바인딩 네이티브 적용 예시 코드
let nativeAdView = AdWhaleMediationNativeAdView()
nativeAdView.placementUid = "발급받은 PLACEMENT_UID 값"

let binder = AdWhaleMediationNativeAdBindingHelper.Builder()
    .setIconView(iconImageView)
    .setTitleView(titleLabel)
    .setBodyView(bodyLabel)
    .setCallToActionView(ctaButton)
    .setMediaView(mediaContainerView)
    .build()

nativeAdView.loadAd(binder: binder)
```

* 앱이 만든 레이아웃 사용
* 완전한 디자인 제어
* `AdWhaleMediationNativeAdBindingHelper` 로 광고 요소 뷰를 바인딩
{% endhint %}

### 3. 템플릿 네이티브 광고

AdWhaleMediationNativeAdView 와 `loadAd(template:)` 을 사용하여 SDK 가 제공하는 레이아웃으로 네이티브 광고를 노출합니다.\
템플릿 네이티브 광고는 다음 세 가지 타입을 지원합니다.

<table><thead><tr><th width="172.89453125">타입</th><th width="300.60546875">값</th><th>설명</th></tr></thead><tbody><tr><td>SMALL</td><td><code>AdWhaleNativeTemplate.small</code></td><td>작은 크기의 네이티브 광고</td></tr><tr><td>MEDIUM</td><td><code>AdWhaleNativeTemplate.medium</code></td><td>중간 크기의 네이티브 광고</td></tr><tr><td>FULLSCREEN</td><td><code>AdWhaleNativeTemplate.fullscreen</code></td><td>전체 화면 네이티브 광고</td></tr></tbody></table>

{% tabs %}
{% tab title="Swift" %}
```swift
import UIKit
import AdWhaleSDK

final class NativeViewController: UIViewController, AdWhaleMediationNativeAdDelegate {

    // 1. 인스턴스 생성
    private let nativeAdView = AdWhaleMediationNativeAdView()

    override func viewDidLoad() {
        super.viewDidLoad()

        nativeAdView.translatesAutoresizingMaskIntoConstraints = false

        // 2. 화면 계층에 추가 (★ loadAd() 보다 먼저)
        view.addSubview(nativeAdView)
        NSLayoutConstraint.activate([
            nativeAdView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor, constant: 16),
            nativeAdView.leadingAnchor.constraint(equalTo: view.leadingAnchor, constant: 16),
            nativeAdView.trailingAnchor.constraint(equalTo: view.trailingAnchor, constant: -16),
            nativeAdView.heightAnchor.constraint(equalToConstant: 340),
        ])

        // 3. 지면 등록 (placementUid)
        nativeAdView.placementUid = "발급받은 PLACEMENT_UID 값"

        // 4. 델리게이트 등록
        nativeAdView.delegate = self

        // 5. (선택) 템플릿 스타일 설정
        nativeAdView.templateStyle = AdWhaleMediationNativeTemplateStyle.Builder()
            .setMainBackgroundColor(.white)
            .setPrimaryTextColor(.label)
            .setPrimaryTextFont(.boldSystemFont(ofSize: 15))
            .setCallToActionBackgroundColor(.systemBlue)
            .setCallToActionTextColor(.white)
            .build()

        // 6. 로드 (템플릿 지정)
        nativeAdView.loadAd(template: .medium)
    }

    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        nativeAdView.resume()   // 자동 갱신 재개
    }

    override func viewWillDisappear(_ animated: Bool) {
        super.viewWillDisappear(animated)
        nativeAdView.pause()    // 자동 갱신 일시정지
    }

    deinit {
        // 8. 폐기
        nativeAdView.destroy()
    }

    // MARK: - AdWhaleMediationNativeAdDelegate

    func nativeAdDidLoad(_ adView: AdWhaleMediationNativeAdView) {
        // 7. 노출 (로드 완료 후)
        adView.show()
    }

    func nativeAd(_ adView: AdWhaleMediationNativeAdView,
                  didFailToLoadWithError statusCode: Int, message: String) {
        if statusCode == 300, message.contains("Previous ad is still showing.") {
            return         // 갱신만 실패, 광고는 노출 중
        }
        print("네이티브 로드 실패 (\(statusCode)): \(message)")
    }

    func nativeAd(_ adView: AdWhaleMediationNativeAdView,
                  didFailToShowWithError statusCode: Int, message: String) {
        print("네이티브 노출 실패 (\(statusCode)): \(message)")
    }

    func nativeAdDidClick(_ adView: AdWhaleMediationNativeAdView) {
        print("네이티브 클릭")
    }

    func nativeAdDidClose(_ adView: AdWhaleMediationNativeAdView) {
        print("네이티브 닫힘")
    }
}
```
{% endtab %}

{% tab title="SwiftUI" %}
```swift
import SwiftUI
import UIKit
import AdWhaleSDK

// 네이티브 광고는 UIView 이므로 UIViewRepresentable 로 감싸 사용합니다.
struct TemplateNativeRepresentable: UIViewRepresentable {

    let placementUid: String
    let template: AdWhaleNativeTemplate

    func makeCoordinator() -> Coordinator { Coordinator() }

    func makeUIView(context: Context) -> UIView {
        let container = UIView()

        // 1. 인스턴스 생성
        let native = AdWhaleMediationNativeAdView()

        // 2. 지면 등록 / 3. 델리게이트 등록
        native.placementUid = placementUid
        native.delegate = context.coordinator

        // 4. (선택) 템플릿 스타일 설정
        native.templateStyle = AdWhaleMediationNativeTemplateStyle.Builder()
            .setMainBackgroundColor(.white)
            .setPrimaryTextColor(.label)
            .setCallToActionBackgroundColor(.systemBlue)
            .setCallToActionTextColor(.white)
            .build()

        native.translatesAutoresizingMaskIntoConstraints = false
        container.addSubview(native)   // ★ loadAd() 보다 먼저
        NSLayoutConstraint.activate([
            native.topAnchor.constraint(equalTo: container.topAnchor),
            native.bottomAnchor.constraint(equalTo: container.bottomAnchor),
            native.leadingAnchor.constraint(equalTo: container.leadingAnchor),
            native.trailingAnchor.constraint(equalTo: container.trailingAnchor),
        ])
        context.coordinator.native = native

        // 5. 로드 — 뷰가 window 계층에 붙은 다음 프레임에 호출
        DispatchQueue.main.async { native.loadAd(template: template) }
        return container
    }

    func updateUIView(_ uiView: UIView, context: Context) { }

    // 7. 폐기
    static func dismantleUIView(_ uiView: UIView, coordinator: Coordinator) {
        coordinator.native?.destroy()
    }

    final class Coordinator: NSObject, AdWhaleMediationNativeAdDelegate {
        var native: AdWhaleMediationNativeAdView?

        func nativeAdDidLoad(_ adView: AdWhaleMediationNativeAdView) {
            adView.show()   // 6. 노출 (로드 완료 후)
        }

        func nativeAd(_ adView: AdWhaleMediationNativeAdView,
                      didFailToLoadWithError statusCode: Int, message: String) {
            if statusCode == 300, message.contains("Previous ad is still showing.") { return }
            print("네이티브 로드 실패 (\(statusCode)): \(message)")
        }

        func nativeAd(_ adView: AdWhaleMediationNativeAdView,
                      didFailToShowWithError statusCode: Int, message: String) {
            print("네이티브 노출 실패 (\(statusCode)): \(message)")
        }

        func nativeAdDidClick(_ adView: AdWhaleMediationNativeAdView) { }
        func nativeAdDidClose(_ adView: AdWhaleMediationNativeAdView) { }
    }
}

struct NativeScreen: View {
    var body: some View {
        VStack {
            TemplateNativeRepresentable(placementUid: "발급받은 PLACEMENT_UID 값",
                                        template: .medium)
                .frame(height: 340)
                .padding(.horizontal, 16)
            Spacer()
        }
    }
}
```
{% endtab %}

{% tab title="Objective-C" %}
```objectivec
#import "NativeViewController.h"
@import AdWhaleSDK;

@interface NativeViewController () <AdWhaleMediationNativeAdDelegate>
@property (nonatomic, strong) AdWhaleMediationNativeAdView *nativeAdView;
@end

@implementation NativeViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    // 1. 인스턴스 생성
    self.nativeAdView = [[AdWhaleMediationNativeAdView alloc] init];
    self.nativeAdView.translatesAutoresizingMaskIntoConstraints = NO;

    // 2. 화면 계층에 추가 (★ loadAd 보다 먼저)
    [self.view addSubview:self.nativeAdView];
    [NSLayoutConstraint activateConstraints:@[
        [self.nativeAdView.topAnchor constraintEqualToAnchor:self.view.safeAreaLayoutGuide.topAnchor constant:16],
        [self.nativeAdView.leadingAnchor constraintEqualToAnchor:self.view.leadingAnchor constant:16],
        [self.nativeAdView.trailingAnchor constraintEqualToAnchor:self.view.trailingAnchor constant:-16],
        [self.nativeAdView.heightAnchor constraintEqualToConstant:340],
    ]];

    // 3. 지면 등록 (placementUid)
    self.nativeAdView.placementUid = @"발급받은 PLACEMENT_UID 값";

    // 4. 델리게이트 등록
    [self.nativeAdView setAdWhaleMediationNativeAdDelegate:self];

    // 5. (선택) 템플릿 스타일 설정
    AdWhaleMediationNativeTemplateStyleBuilder *builder =
        [[AdWhaleMediationNativeTemplateStyleBuilder alloc] init];
    [builder setMainBackgroundColor:UIColor.whiteColor];
    [builder setCallToActionBackgroundColor:UIColor.systemBlueColor];
    [builder setCallToActionTextColor:UIColor.whiteColor];
    self.nativeAdView.templateStyle = [builder build];

    // 6. 로드 (템플릿 지정)
    [self.nativeAdView loadAdWithTemplate:AdWhaleNativeTemplateMedium];
}

- (void)viewWillAppear:(BOOL)animated {
    [super viewWillAppear:animated];
    [self.nativeAdView resume];
}

- (void)viewWillDisappear:(BOOL)animated {
    [super viewWillDisappear:animated];
    [self.nativeAdView pause];
}

- (void)dealloc {
    // 8. 폐기
    [self.nativeAdView destroy];
}

// 로드 성공
- (void)nativeAdDidLoad:(AdWhaleMediationNativeAdView *)adView {
    // 7. 노출 (로드 완료 후)
    [adView show];
}

// 로드 실패
- (void)nativeAd:(AdWhaleMediationNativeAdView *)adView
didFailToLoadWithError:(NSInteger)statusCode message:(NSString *)message {
    if (statusCode == 300 && [message containsString:@"Previous ad is still showing."]) {
        return;
    }
    NSLog(@"네이티브 로드 실패 (%ld): %@", (long)statusCode, message);
}

// 노출 실패
- (void)nativeAd:(AdWhaleMediationNativeAdView *)adView
didFailToShowWithError:(NSInteger)statusCode message:(NSString *)message {
    NSLog(@"네이티브 노출 실패 (%ld): %@", (long)statusCode, message);
}

// 클릭 / 닫힘
- (void)nativeAdDidClick:(AdWhaleMediationNativeAdView *)adView { }
- (void)nativeAdDidClose:(AdWhaleMediationNativeAdView *)adView { }

@end
```
{% endtab %}
{% endtabs %}

**템플릿 스타일 옵션 샘플 코드(Builder 전체)**

{% tabs %}
{% tab title="Swift" %}
```swift
let style = AdWhaleMediationNativeTemplateStyle.Builder()
    .setMainBackgroundColor(UIColor(white: 0.96, alpha: 1))

    .setPrimaryTextColor(UIColor(white: 0.10, alpha: 1))
    .setPrimaryTextFont(.boldSystemFont(ofSize: 20))
    .setPrimaryTextBackgroundColor(UIColor(red: 0.91, green: 0.96, blue: 0.91, alpha: 1))

    .setSecondaryTextColor(UIColor(red: 0.18, green: 0.49, blue: 0.20, alpha: 1))
    .setSecondaryTextFont(.systemFont(ofSize: 16))
    .setSecondaryTextBackgroundColor(UIColor(red: 0.95, green: 0.97, blue: 0.91, alpha: 1))

    .setTertiaryTextColor(UIColor(white: 0.26, alpha: 1))
    .setTertiaryTextFont(.systemFont(ofSize: 14))
    .setTertiaryTextBackgroundColor(UIColor(white: 0.98, alpha: 1))

    .setCallToActionTextColor(.white)
    .setCallToActionTextFont(.boldSystemFont(ofSize: 18))
    .setCallToActionBackgroundColor(UIColor(red: 1.00, green: 0.42, blue: 0.21, alpha: 1))
    .build()

nativeAdView.templateStyle = style
```
{% endtab %}

{% tab title="SwiftUI" %}
```swift
// UIViewRepresentable 의 makeUIView 안에서 동일하게 설정합니다.
let style = AdWhaleMediationNativeTemplateStyle.Builder()
    .setMainBackgroundColor(UIColor(white: 0.96, alpha: 1))

    .setPrimaryTextColor(UIColor(white: 0.10, alpha: 1))
    .setPrimaryTextFont(.boldSystemFont(ofSize: 20))
    .setPrimaryTextBackgroundColor(UIColor(red: 0.91, green: 0.96, blue: 0.91, alpha: 1))

    .setSecondaryTextColor(UIColor(red: 0.18, green: 0.49, blue: 0.20, alpha: 1))
    .setSecondaryTextFont(.systemFont(ofSize: 16))
    .setSecondaryTextBackgroundColor(UIColor(red: 0.95, green: 0.97, blue: 0.91, alpha: 1))

    .setTertiaryTextColor(UIColor(white: 0.26, alpha: 1))
    .setTertiaryTextFont(.systemFont(ofSize: 14))
    .setTertiaryTextBackgroundColor(UIColor(white: 0.98, alpha: 1))

    .setCallToActionTextColor(.white)
    .setCallToActionTextFont(.boldSystemFont(ofSize: 18))
    .setCallToActionBackgroundColor(UIColor(red: 1.00, green: 0.42, blue: 0.21, alpha: 1))
    .build()

native.templateStyle = style
```
{% endtab %}

{% tab title="Objective-C" %}
```objectivec
AdWhaleMediationNativeTemplateStyleBuilder *builder =
    [[AdWhaleMediationNativeTemplateStyleBuilder alloc] init];

[builder setMainBackgroundColor:[UIColor colorWithWhite:0.96 alpha:1]];

[builder setPrimaryTextColor:[UIColor colorWithWhite:0.10 alpha:1]];
[builder setPrimaryTextFont:[UIFont boldSystemFontOfSize:20]];
[builder setPrimaryTextBackgroundColor:[UIColor colorWithRed:0.91 green:0.96 blue:0.91 alpha:1]];

[builder setSecondaryTextColor:[UIColor colorWithRed:0.18 green:0.49 blue:0.20 alpha:1]];
[builder setSecondaryTextFont:[UIFont systemFontOfSize:16]];
[builder setSecondaryTextBackgroundColor:[UIColor colorWithRed:0.95 green:0.97 blue:0.91 alpha:1]];

[builder setTertiaryTextColor:[UIColor colorWithWhite:0.26 alpha:1]];
[builder setTertiaryTextFont:[UIFont systemFontOfSize:14]];
[builder setTertiaryTextBackgroundColor:[UIColor colorWithWhite:0.98 alpha:1]];

[builder setCallToActionTextColor:UIColor.whiteColor];
[builder setCallToActionTextFont:[UIFont boldSystemFontOfSize:18]];
[builder setCallToActionBackgroundColor:[UIColor colorWithRed:1.00 green:0.42 blue:0.21 alpha:1]];

self.nativeAdView.templateStyle = [builder build];
```
{% endtab %}
{% endtabs %}

### 4. 커스텀 네이티브 광고

앱이 만든 뷰를 `AdWhaleMediationNativeAdBindingHelper` 로 전달해 광고 요소를 직접 배치합니다.

{% tabs %}
{% tab title="Swift" %}
```swift
final class CustomNativeViewController: UIViewController, AdWhaleMediationNativeAdDelegate {

    private let nativeAdView = AdWhaleMediationNativeAdView()

    // 앱이 만든 광고 요소 뷰
    private let iconImageView = UIImageView()
    private let titleLabel = UILabel()
    private let bodyLabel = UILabel()
    private let ctaButton = UIButton(type: .system)
    private let mediaContainerView = UIView()

    override func viewDidLoad() {
        super.viewDidLoad()

        // 1. 광고 뷰를 화면 계층에 추가 (★ loadAd() 보다 먼저)
        view.addSubview(nativeAdView)

        // 2. 광고 요소 뷰를 앱 레이아웃에 배치 (★ 크기가 0 이면 광고가 보이지 않음)
        layoutAdElements()

        // 3. 지면 등록 / 델리게이트 등록
        nativeAdView.placementUid = "발급받은 PLACEMENT_UID 값"
        nativeAdView.delegate = self

        // 4. 바인더 생성
        let binder = AdWhaleMediationNativeAdBindingHelper.Builder()
            .setIconView(iconImageView)
            .setTitleView(titleLabel)
            .setBodyView(bodyLabel)
            .setCallToActionView(ctaButton)
            .setMediaView(mediaContainerView)
            .build()

        // 5. 로드 (바인더 지정)
        nativeAdView.loadAd(binder: binder)
    }

    private func layoutAdElements() { /* 앱 레이아웃 구성 */ }

    deinit {
        // 7. 폐기
        nativeAdView.destroy()
    }

    // MARK: - AdWhaleMediationNativeAdDelegate

    func nativeAdDidLoad(_ adView: AdWhaleMediationNativeAdView) {
        adView.show()   // 6. 노출
    }

    func nativeAd(_ adView: AdWhaleMediationNativeAdView,
                  didFailToLoadWithError statusCode: Int, message: String) {
        print("네이티브 로드 실패 (\(statusCode)): \(message)")
    }
}
```
{% endtab %}

{% tab title="SwiftUI" %}
```swift
struct CustomBindingNativeRepresentable: UIViewRepresentable {

    let placementUid: String

    func makeCoordinator() -> Coordinator { Coordinator() }

    func makeUIView(context: Context) -> UIView {
        let container = UIView()

        // 1. 광고 요소 뷰를 앱 레이아웃에 배치 (★ 크기가 0 이면 광고가 보이지 않음)
        let icon = UIImageView()
        let title = UILabel()
        let body = UILabel()
        let cta = UIButton(type: .system)
        let media = UIView()

        let stack = UIStackView(arrangedSubviews: [icon, title, body, media, cta])
        stack.axis = .vertical
        stack.spacing = 8
        stack.translatesAutoresizingMaskIntoConstraints = false

        // 2. 광고 뷰 생성 및 화면 계층에 추가
        let native = AdWhaleMediationNativeAdView()
        native.placementUid = placementUid
        native.delegate = context.coordinator
        native.translatesAutoresizingMaskIntoConstraints = false

        container.addSubview(native)
        native.addSubview(stack)
        NSLayoutConstraint.activate([
            native.topAnchor.constraint(equalTo: container.topAnchor),
            native.bottomAnchor.constraint(equalTo: container.bottomAnchor),
            native.leadingAnchor.constraint(equalTo: container.leadingAnchor),
            native.trailingAnchor.constraint(equalTo: container.trailingAnchor),
            stack.topAnchor.constraint(equalTo: native.topAnchor),
            stack.bottomAnchor.constraint(equalTo: native.bottomAnchor),
            stack.leadingAnchor.constraint(equalTo: native.leadingAnchor),
            stack.trailingAnchor.constraint(equalTo: native.trailingAnchor),
            icon.heightAnchor.constraint(equalToConstant: 48),
            media.heightAnchor.constraint(equalToConstant: 180),
        ])
        context.coordinator.native = native

        // 3. 바인더 생성
        let binder = AdWhaleMediationNativeAdBindingHelper.Builder()
            .setIconView(icon)
            .setTitleView(title)
            .setBodyView(body)
            .setCallToActionView(cta)
            .setMediaView(media)
            .build()

        // 4. 로드 — 뷰가 window 계층에 붙은 다음 프레임에 호출
        DispatchQueue.main.async { native.loadAd(binder: binder) }
        return container
    }

    func updateUIView(_ uiView: UIView, context: Context) { }

    static func dismantleUIView(_ uiView: UIView, coordinator: Coordinator) {
        coordinator.native?.destroy()
    }

    final class Coordinator: NSObject, AdWhaleMediationNativeAdDelegate {
        var native: AdWhaleMediationNativeAdView?

        func nativeAdDidLoad(_ adView: AdWhaleMediationNativeAdView) {
            adView.show()
        }

        func nativeAd(_ adView: AdWhaleMediationNativeAdView,
                      didFailToLoadWithError statusCode: Int, message: String) {
            print("네이티브 로드 실패 (\(statusCode)): \(message)")
        }
    }
}
```
{% endtab %}

{% tab title="Objective-C" %}
```objectivec
#import "CustomNativeViewController.h"
@import AdWhaleSDK;

@interface CustomNativeViewController () <AdWhaleMediationNativeAdDelegate>
@property (nonatomic, strong) AdWhaleMediationNativeAdView *nativeAdView;

// 앱이 만든 광고 요소 뷰
@property (nonatomic, strong) UIImageView *iconImageView;
@property (nonatomic, strong) UILabel *titleLabel;
@property (nonatomic, strong) UILabel *bodyLabel;
@property (nonatomic, strong) UIButton *ctaButton;
@property (nonatomic, strong) UIView *mediaContainerView;
@end

@implementation CustomNativeViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    // 1. 광고 뷰를 화면 계층에 추가 (★ loadAd 보다 먼저)
    self.nativeAdView = [[AdWhaleMediationNativeAdView alloc] init];
    [self.view addSubview:self.nativeAdView];

    // 2. 광고 요소 뷰를 앱 레이아웃에 배치
    [self layoutAdElements];

    // 3. 지면 등록 / 델리게이트 등록
    self.nativeAdView.placementUid = @"발급받은 PLACEMENT_UID 값";
    [self.nativeAdView setAdWhaleMediationNativeAdDelegate:self];

    // 4. 바인더 생성
    AdWhaleMediationNativeAdBindingHelperBuilder *builder =
        [[AdWhaleMediationNativeAdBindingHelperBuilder alloc] init];
    [builder setIconView:self.iconImageView];
    [builder setTitleView:self.titleLabel];
    [builder setBodyView:self.bodyLabel];
    [builder setCallToActionView:self.ctaButton];
    [builder setMediaView:self.mediaContainerView];

    // 5. 로드 (바인더 지정)
    [self.nativeAdView loadAdWithBinder:[builder build]];
}

- (void)layoutAdElements { /* 앱 레이아웃 구성 */ }

// 로드 성공 → 6. 노출
- (void)nativeAdDidLoad:(AdWhaleMediationNativeAdView *)adView {
    [adView show];
}

// 로드 실패
- (void)nativeAd:(AdWhaleMediationNativeAdView *)adView
didFailToLoadWithError:(NSInteger)statusCode message:(NSString *)message {
    NSLog(@"네이티브 로드 실패 (%ld): %@", (long)statusCode, message);
}

- (void)dealloc {
    // 7. 폐기
    [self.nativeAdView destroy];
}

@end
```
{% endtab %}
{% endtabs %}

**바인딩 요소**

| Builder 메서드               | 뷰 타입          | 광고 요소                                      |
| ------------------------- | ------------- | ------------------------------------------ |
| `setIconView(_:)`         | `UIImageView` | 아이콘                                        |
| `setTitleView(_:)`        | `UILabel`     | 제목                                         |
| `setBodyView(_:)`         | `UILabel`     | 본문                                         |
| `setCallToActionView(_:)` | `UIButton`    | CTA 버튼                                     |
| `setMediaView(_:)`        | `UIView`      | 이미지 · 동영상 미디어                              |
| `build()`                 | —             | `AdWhaleMediationNativeAdBindingHelper` 생성 |

{% hint style="warning" %}
바인딩할 뷰는 **미리 앱 레이아웃에 배치**해 두어야 합니다.\
크기가 0 인 뷰를 넘기면 광고가 보이지 않습니다.
{% endhint %}

### 5. API 설명

**AdWhaleMediationNativeAdView 클래스 API 설명**

{% tabs %}
{% tab title="Swift" %}
```swift
init()   // UIView 기본 이니셜라이저
```

```swift
var placementUid: String   // 지면 등록
```

| 파라미터 타입  | 파라미터 값                |
| -------- | --------------------- |
| `String` | placementUid 값(발급 필요) |

```swift
weak var delegate: AdWhaleMediationNativeAdDelegate?
func setAdWhaleMediationNativeAdDelegate(_ delegate: AdWhaleMediationNativeAdDelegate?)
```

| 파라미터 타입                            | 파라미터 값                    |
| ---------------------------------- | ------------------------- |
| `AdWhaleMediationNativeAdDelegate` | 네이티브 미디에이션 광고 호출 콜백 델리게이트 |

```swift
var templateStyle: AdWhaleMediationNativeTemplateStyle?   // 고정 템플릿의 색 · 폰트 커스터마이즈
```

| 파라미터 타입                               | 파라미터 값                       |
| ------------------------------------- | ---------------------------- |
| `AdWhaleMediationNativeTemplateStyle` | `Builder` 로 생성한 템플릿 스타일 (옵션) |

```swift
func loadAd(template: AdWhaleNativeTemplate)   // 템플릿 방식으로 네이티브 광고 로드
```

| 파라미터 타입                 | 파라미터 값                                      |
| ----------------------- | ------------------------------------------- |
| `AdWhaleNativeTemplate` | 템플릿 종류 (`.small`, `.medium`, `.fullscreen`) |

```swift
func loadAd(binder: AdWhaleMediationNativeAdBindingHelper)   // 커스텀 바인딩 방식으로 네이티브 광고 로드
```

| 파라미터 타입                                 | 파라미터 값                     |
| --------------------------------------- | -------------------------- |
| `AdWhaleMediationNativeAdBindingHelper` | `Builder` 로 생성한 앱 뷰 바인딩 정보 |

```swift
func show()      // 광고 로드 후 노출할 때 호출
```

```swift
func resume()    // 화면 복귀(viewWillAppear 등) 시 호출 필요 — 자동 갱신 재개
```

```swift
func pause()     // 화면 이탈(viewWillDisappear 등) 시 호출 필요 — 자동 갱신 일시정지
```

```swift
func stop()      // 갱신을 완전히 멈출 때 호출 (재개는 loadAd(template:) 또는 loadAd(binder:))
```

```swift
func destroy()   // deinit 시 호출 필요 — 리소스 해제
```
{% endtab %}

{% tab title="Objective-C" %}
```objectivec
- (instancetype)initWithFrame:(CGRect)frame;   // UIView 기본 이니셜라이저
```

```objectivec
@property (nonatomic, copy) NSString *placementUid;   // 지면 등록
```

| 파라미터 타입      | 파라미터 값                |
| ------------ | --------------------- |
| `NSString *` | placementUid 값(발급 필요) |

```objectivec
@property (nonatomic, weak) id<AdWhaleMediationNativeAdDelegate> delegate;
- (void)setAdWhaleMediationNativeAdDelegate:(id<AdWhaleMediationNativeAdDelegate>)delegate;
```

| 파라미터 타입                                | 파라미터 값                    |
| -------------------------------------- | ------------------------- |
| `id<AdWhaleMediationNativeAdDelegate>` | 네이티브 미디에이션 광고 호출 콜백 델리게이트 |

```objectivec
@property (nonatomic, strong) AdWhaleMediationNativeTemplateStyle *templateStyle;   // 고정 템플릿의 색 · 폰트 커스터마이즈
```

| 파라미터 타입                                 | 파라미터 값                       |
| --------------------------------------- | ---------------------------- |
| `AdWhaleMediationNativeTemplateStyle *` | `Builder` 로 생성한 템플릿 스타일 (옵션) |

```objectivec
- (void)loadAdWithTemplate:(enum AdWhaleNativeTemplate)template;   // 템플릿 방식으로 네이티브 광고 로드
```

| 파라미터 타입                 | 파라미터 값                                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------------------------- |
| `AdWhaleNativeTemplate` | 템플릿 종류 (`AdWhaleNativeTemplateSmall`, `AdWhaleNativeTemplateMedium`, `AdWhaleNativeTemplateFullscreen`) |

```objectivec
- (void)loadAdWithBinder:(AdWhaleMediationNativeAdBindingHelper *)binder;   // 커스텀 바인딩 방식으로 네이티브 광고 로드
```

| 파라미터 타입                                   | 파라미터 값                     |
| ----------------------------------------- | -------------------------- |
| `AdWhaleMediationNativeAdBindingHelper *` | `Builder` 로 생성한 앱 뷰 바인딩 정보 |

```objectivec
- (void)show;      // 광고 로드 후 노출할 때 호출
```

```objectivec
- (void)resume;    // 화면 복귀(viewWillAppear 등) 시 호출 필요 — 자동 갱신 재개
```

```objectivec
- (void)pause;     // 화면 이탈(viewWillDisappear 등) 시 호출 필요 — 자동 갱신 일시정지
```

```objectivec
- (void)stop;      // 갱신을 완전히 멈출 때 호출 (재개는 loadAdWithTemplate: 또는 loadAdWithBinder:)
```

```objectivec
- (void)destroy;   // dealloc 시 호출 필요 — 리소스 해제
```
{% endtab %}
{% endtabs %}

**AdWhaleMediationNativeAdDelegate 프로토콜 API 설명**

| 델리게이트 메서드                                     | 호출 시점    |  필수 |
| --------------------------------------------- | -------- | :-: |
| `nativeAdDidLoad(_:)`                         | 광고 로드 성공 |  ●  |
| `nativeAd(_:didFailToLoadWithError:message:)` | 광고 로드 실패 |  ●  |
| `nativeAd(_:didFailToShowWithError:message:)` | 광고 노출 실패 |     |
| `nativeAdDidClick(_:)`                        | 광고 클릭    |     |
| `nativeAdDidClose(_:)`                        | 광고 닫힘    |     |

{% tabs %}
{% tab title="Swift" %}
```swift
func nativeAdDidLoad(_ adView: AdWhaleMediationNativeAdView)   // 광고 요청 성공 시
```

```swift
func nativeAd(_ adView: AdWhaleMediationNativeAdView,
              didFailToLoadWithError statusCode: Int, message: String)   // 광고 요청 실패 시
```

| 파라미터 타입  | 파라미터 값                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Int`    | <p><code>200</code> = 연동 오류(placementUid 오설정 등)<br>또는<br><code>300</code> = 광고를 채우지 못함(워터폴 모두 소진)</p>                                                                                                                                                                                                                                                                                                                                                                               |
| `String` | <p><strong><code>200</code></strong> — <code>SDK not initialized.</code> /<br><code>placementUid is empty.</code> /<br><code>Failed to create config request.</code> /<br><code>Native load mode is not set. Call loadAd(template:) or loadAd(binder:) first.</code><br><strong><code>300</code></strong> — <code>All native mediations failed</code> 뒤에 실패한 네트워크별 원인 (워터폴 모두 소진, 예: <code>[ADMOB: timeout 10s]</code>)<br>또는 <code>Failed to load Mediation Ad Config Info.</code> · <code>Failed to parse Mediation Ad Config Info.</code> 로 시작 (광고 설정 조회 실패)<br>갱신 실패이고 이전 광고가 계속 노출 중이면 <code>All native mediations failed. Previous ad is still showing.</code> 처럼 원인 앞에 <code>Previous ad is still showing.</code> 이 들어갑니다.</p> |

```swift
@objc optional func nativeAd(_ adView: AdWhaleMediationNativeAdView,
                             didFailToShowWithError statusCode: Int, message: String)   // 광고 노출 실패 시
```

| 파라미터 타입  | 파라미터 값                                                                                                                                                                                                                                                                                                                                      |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Int`    | `200` = 연동 오류 (로드 전 `show()` 호출 등) 또는 광고 네트워크 노출 단계 실패                                                                                                                                                                                                                                                                                      |
| `String` | <p><code>Ad is not loaded yet. Please call loadAd(template:) first.</code> 또는 <code>Ad is not loaded yet. Please call loadAd(binder:) first.</code> = 아직 로드되지 않은 상태에서 <code>show()</code> 호출 (로드 방식에 따라 문구가 다름)<br>또는<br><code>Ad is not rendered by the mediation adapter.</code> = 광고 네트워크가 광고 뷰를 만들지 못함<br>또는<br>광고 네트워크가 전달한 실패 메시지</p> |

```swift
@objc optional func nativeAdDidClick(_ adView: AdWhaleMediationNativeAdView)   // 광고 클릭 시
@objc optional func nativeAdDidClose(_ adView: AdWhaleMediationNativeAdView)   // 광고 닫기 시
```
{% endtab %}

{% tab title="Objective-C" %}
```objectivec
// 필수
- (void)nativeAdDidLoad:(AdWhaleMediationNativeAdView *)adView;   // 광고 요청 성공 시
```

```objectivec
// 필수
- (void)nativeAd:(AdWhaleMediationNativeAdView *)adView
    didFailToLoadWithError:(NSInteger)statusCode
                   message:(NSString *)message;   // 광고 요청 실패 시
```

| 파라미터 타입      | 파라미터 값                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `NSInteger`  | <p><code>200</code> = 연동 오류(placementUid 오설정 등)<br>또는<br><code>300</code> = 광고를 채우지 못함(워터폴 모두 소진)</p>                                                                                                                                                                                                                                                                                                                                                                               |
| `NSString *` | <p><strong><code>200</code></strong> — <code>SDK not initialized.</code> /<br><code>placementUid is empty.</code> /<br><code>Failed to create config request.</code> /<br><code>Native load mode is not set. Call loadAd(template:) or loadAd(binder:) first.</code><br><strong><code>300</code></strong> — <code>All native mediations failed</code> 뒤에 실패한 네트워크별 원인 (워터폴 모두 소진, 예: <code>[ADMOB: timeout 10s]</code>)<br>또는 <code>Failed to load Mediation Ad Config Info.</code> · <code>Failed to parse Mediation Ad Config Info.</code> 로 시작 (광고 설정 조회 실패)<br>갱신 실패이고 이전 광고가 계속 노출 중이면 <code>All native mediations failed. Previous ad is still showing.</code> 처럼 원인 앞에 <code>Previous ad is still showing.</code> 이 들어갑니다.</p> |

```objectivec
@optional
- (void)nativeAd:(AdWhaleMediationNativeAdView *)adView
    didFailToShowWithError:(NSInteger)statusCode
                   message:(NSString *)message;   // 광고 노출 실패 시
```

| 파라미터 타입      | 파라미터 값                                                                                                                                                                                                                                                                                                                                    |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `NSInteger`  | `200` = 연동 오류 (로드 전 `show` 호출 등) 또는 광고 네트워크 노출 단계 실패                                                                                                                                                                                                                                                                                      |
| `NSString *` | <p><code>Ad is not loaded yet. Please call loadAd(template:) first.</code> 또는 <code>Ad is not loaded yet. Please call loadAd(binder:) first.</code> = 아직 로드되지 않은 상태에서 <code>show</code> 호출 (로드 방식에 따라 문구가 다름)<br>또는<br><code>Ad is not rendered by the mediation adapter.</code> = 광고 네트워크가 광고 뷰를 만들지 못함<br>또는<br>광고 네트워크가 전달한 실패 메시지</p> |

```objectivec
@optional
- (void)nativeAdDidClick:(AdWhaleMediationNativeAdView *)adView;   // 광고 클릭 시
- (void)nativeAdDidClose:(AdWhaleMediationNativeAdView *)adView;   // 광고 닫기 시
```
{% endtab %}
{% endtabs %}

### 6. 옵션 설정

{% tabs %}
{% tab title="Swift" %}
```swift
nativeAdView.region = "서울시 강남구"                                // 지역 타겟팅 전용 API(옵션)
nativeAdView.setGeocoder(latitude: 37.5665, longitude: 126.9780)   // 지역 타겟팅 전용 API(옵션)
```

{% hint style="info" %}
AdWhale SDK 는 Cauly 네트워크를 지원하며, 광고 지역 타겟팅을 위해 지역정보(`region`, `setGeocoder`)를 선택적으로 입력받고 있습니다.
{% endhint %}

```swift
// 레벨플레이 placement name 연동 전용 API (옵션).
// placementName 값은 LevelPlay 콘솔에서 설정한 이름
nativeAdView.placementName = "native_main"
```

{% hint style="warning" %}
AdWhale SDK 는 LevelPlay 네트워크를 지원하며, 각 Placement 별로 광고 노출을 구분하고자 할 때 `placementName` 으로 설정할 수 있습니다. 설정하지 않으면 기본 Placement(Default Placement)가 사용됩니다.

***

네이티브 광고에는 **보상 조건, 제한 조건 등의 설정이 적용되지 않으며**, Placement 는 **광고 위치 구분 및 분석 용도**로만 사용됩니다.
{% endhint %}
{% endtab %}

{% tab title="SwiftUI" %}
```swift
// UIViewRepresentable 의 makeUIView 안에서 동일하게 설정합니다.
native.region = "서울시 강남구"                                // 지역 타겟팅 전용 API(옵션)
native.setGeocoder(latitude: 37.5665, longitude: 126.9780)   // 지역 타겟팅 전용 API(옵션)
```

{% hint style="info" %}
AdWhale SDK 는 Cauly 네트워크를 지원하며, 광고 지역 타겟팅을 위해 지역정보(`region`, `setGeocoder`)를 선택적으로 입력받고 있습니다.
{% endhint %}

```swift
// 레벨플레이 placement name 연동 전용 API (옵션).
// placementName 값은 LevelPlay 콘솔에서 설정한 이름
native.placementName = "native_main"
```

{% hint style="warning" %}
AdWhale SDK 는 LevelPlay 네트워크를 지원하며, 각 Placement 별로 광고 노출을 구분하고자 할 때 `placementName` 으로 설정할 수 있습니다. 설정하지 않으면 기본 Placement(Default Placement)가 사용됩니다.

***

네이티브 광고에는 **보상 조건, 제한 조건 등의 설정이 적용되지 않으며**, Placement 는 **광고 위치 구분 및 분석 용도**로만 사용됩니다.
{% endhint %}
{% endtab %}

{% tab title="Objective-C" %}
```objectivec
nativeAdView.region = @"서울시 강남구";                                // 지역 타겟팅 전용 API(옵션)
[nativeAdView setGeocoderWithLatitude:37.5665 longitude:126.9780];   // 지역 타겟팅 전용 API(옵션)
```

{% hint style="info" %}
AdWhale SDK 는 Cauly 네트워크를 지원하며, 광고 지역 타겟팅을 위해 지역정보(`region`, `setGeocoderWithLatitude:longitude:`)를 선택적으로 입력받고 있습니다.
{% endhint %}

```objectivec
// 레벨플레이 placement name 연동 전용 API (옵션).
// placementName 값은 LevelPlay 콘솔에서 설정한 이름
nativeAdView.placementName = @"native_main";
```

{% hint style="warning" %}
AdWhale SDK 는 LevelPlay 네트워크를 지원하며, 각 Placement 별로 광고 노출을 구분하고자 할 때 `placementName` 으로 설정할 수 있습니다. 설정하지 않으면 기본 Placement(Default Placement)가 사용됩니다.

***

네이티브 광고에는 **보상 조건, 제한 조건 등의 설정이 적용되지 않으며**, Placement 는 **광고 위치 구분 및 분석 용도**로만 사용됩니다.
{% endhint %}
{% endtab %}
{% endtabs %}

| 프로퍼티 / 메서드                         | 설명           | 적용 네트워크   |
| ---------------------------------- | ------------ | --------- |
| `region`                           | 지역 타겟팅       | Cauly     |
| `setGeocoder(latitude:longitude:)` | 좌표 타겟팅       | Cauly     |
| `placementName`                    | Placement 이름 | LevelPlay |

{% hint style="info" %}
옵션은 해당 네트워크가 낙찰됐을 때만 사용됩니다. 설정해 두어도 다른 네트워크의 광고에는 영향을 주지 않습니다.
{% endhint %}

### 7. 주의사항

**광고 로드 타이밍**

* `loadAd(template:)` / `loadAd(binder:)` 는 SDK 초기화 완료(`initialize` 완료 콜백) 이후에 호출하세요.\
  초기화 전에 호출하면 `200`(`SDK not initialized.`)이 통지됩니다.
* **`addSubview` → `loadAd(...)` 순서를 지키세요.**\
  일부 네트워크는 responder chain 으로 부모 `UIViewController` 를 찾습니다.
* 광고 네트워크가 성공·실패 어느 콜백도 돌려주지 않으면, SDK 가 네트워크당 지면별 설정 시간(**10\~30초**, 기본 10초)을 기다린 뒤 다음 순위 네트워크로 진행합니다.\
  이 만료는 별도 콜백으로 통지되지 않으며, 워터폴이 모두 소진된 시점에 실패 콜백이 1회 옵니다.

**광고 노출 조건**

* 네이티브 광고는 로드 완료 후 `show()` 를 호출해야 노출됩니다. `nativeAdDidLoad(_:)` 에서 호출하세요.
* 로드되기 전에 `show()` 를 호출하면 노출되지 않고 `200`(`Ad is not loaded yet. Please call loadAd(template:) first.` 등)이 통지됩니다.

**FULLSCREEN 템플릿**

* FULLSCREEN 템플릿은 모달이나 별도 화면에서 사용하는 것을 권장합니다.
* 일반 뷰에 배치하면 레이아웃 문제가 발생할 수 있습니다.

**스타일 커스터마이징**

* `templateStyle` 은 **광고 로드 전에** 설정해야 합니다.
* 스타일을 바꾸려면 `templateStyle` 을 다시 설정하고 `loadAd(template:)` 를 다시 호출하세요.

**델리게이트 등록**

* 델리게이트를 설정하지 않으면 로드·노출 실패가 어디에도 전달되지 않아 **"광고도 안 나오고 콜백도 없는"** 상태가 됩니다.
* SDK 는 이 경우 `통지할 리스너가 없습니다` 경고 로그를 남깁니다.

**바인딩 뷰**

* 커스텀 바인딩에서 넘기는 뷰는 **미리 앱 레이아웃에 배치**해 두어야 합니다. 크기가 0 인 뷰를 넘기면 광고가 보이지 않습니다.

**라이프사이클**

* `viewWillAppear` / `viewWillDisappear` / `deinit` 에서 각각 `resume()` / `pause()` / `destroy()` 호출이 필요합니다.
* `pause()` 후 `resume()` 을 호출하지 않으면 자동 갱신이 재개되지 않습니다.
* `stop()` 은 모든 주기 동작을 중단합니다. 재개는 `loadAd(template:)` 또는 `loadAd(binder:)` 로만 가능합니다.

**방식 변경**

* 템플릿과 커스텀 바인딩 중 **한 번 선택한 방식이 자동 갱신에도 그대로 적용**됩니다. 방식을 바꾸려면 `loadAd(template:)` 또는 `loadAd(binder:)` 를 다시 호출하세요.

**에러 처리**

* 로드 실패 콜백에서 적절한 에러 처리를 구현하세요.
* 에러 코드와 메시지를 로깅하여 문제를 추적할 수 있습니다.

**로드 실패 후처리**

* 로드 실패 콜백은 **워터폴이 모두 소진됐을 때 1회만** 발생합니다. 개별 광고 네트워크의 실패로는 발생하지 않습니다.
* 기존에 노출 중인 광고가 있다면 그 광고 노출은 유지되지만, 자동 갱신은 멈춥니다.\
  갱신을 재개하려면 커스텀 바인딩은 `loadAd(binder:)`, 템플릿은 `loadAd(template:)` 를 다시 호출하세요. **`show()` 만 다시 호출해도 재개되지 않습니다.**
* **로드 실패 콜백에서 무조건 광고 영역을 숨기지 마세요.**\
  이 콜백은 갱신 실패에서도 발생하며, 그때는 이전 광고가 그대로 노출 중입니다. 메시지에 `Previous ad is still showing.` 이 들어 있으면 광고 영역을 숨겨 **노출 중인 광고를 스스로 가리는** 셈이 됩니다.

**노출 실패 후처리**

* `nativeAd(_:didFailToShowWithError:message:)` 는 로깅 · 지표 수집 용도로만 사용하시길 권장합니다.
* `show()` 를 호출했으나 노출할 광고가 준비되지 않은 경우에도 통지됩니다.

**테스트**

* 개발 환경에서는 테스트용 placement UID 를 사용하세요.
* 다양한 템플릿 타입과 스타일을 테스트하세요.
