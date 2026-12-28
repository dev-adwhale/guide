# 4.8 오퍼월

{% hint style="info" %}
오퍼월은 앱 사용자가 앱 설치·실행, 회원가입 같은 여러 광고에 참여하고 포인트를 적립하는 광고 형식입니다. 이 문서는 iOS 프로젝트에서 AdWhale Mediation SDK 를 사용하여 PointClick 오퍼월을 여는 방법을 설명합니다. SDK 2.7.13 부터 지원하며, PointClick 어댑터(`AdWhalePointClickAdapter`)가 필요합니다.
{% endhint %}

### 1. 주요 특징

* 로드 단계 없이 `show(from:delegate:)` 한 번으로 오퍼월을 엽니다.
* 광고 목록, 참여, 적립 내역 화면은 PointClick 오퍼월이 제공합니다.
* 보상 적립은 PointClick 서버가 매체 서버로 보내는 포스트백으로 받습니다.
* 델리게이트 콜백은 오퍼월을 열지 못했을 때만 전달됩니다.

| 항목      | 내용                          |
| ------- | --------------------------- |
| 클래스     | `AdWhaleMediationOfferwall` |
| 지원 네트워크 | PointClick                  |
| 표시      | `show(from:delegate:)`      |

### 2. 연동 준비

1. [2.1 SDK 설치](../project-setup/install/) 에서 `AdWhalePointClickAdapter` 를 추가합니다. PointClick SDK 는 Swift Package Manager 로만 제공되므로 CocoaPods 로는 쓸 수 없습니다.
2. [3. SDK 초기화](../initialize/) 에서 초기화 전에 `AdWhalePointClickAdapterRegistrar.register()` 를 호출합니다.
3. [2.4 App Tracking Transparency](../project-setup/att.md) 의 `NSUserTrackingUsageDescription` 을 `Info.plist` 에 추가합니다. 추적 허용을 아직 정하지 않은 사용자에게는 PointClick 오퍼월이 처음 열릴 때 추적 허용을 요청합니다.
4. 오퍼월 지면(placementUid)과 적립 포스트백 주소 등록은 AdWhale 담당자에게 문의해 주세요.

{% hint style="info" %}
PointClick SDK 초기화와 사용자 설정은 AdWhale SDK 가 처리합니다. **앱에서 PointClick SDK 를 직접 초기화하지 마세요.** 이유는 아래 「7. 주의사항」을 참고하세요.
{% endhint %}

### 3. 기본 구현 샘플 코드

`AdWhaleMediationOfferwall` 클래스를 사용하여 오퍼월을 여는 기본적인 구현 방법입니다.

{% tabs %}
{% tab title="Swift" %}
```swift
import UIKit
import AdWhaleSDK

final class OfferwallViewController: UIViewController, AdWhaleMediationOfferwallDelegate {

    // ★ 오퍼월 인스턴스는 앱이 강하게 보유해야 합니다. (SDK 는 delegate 를 weak 로 참조)
    private var offerwall: AdWhaleMediationOfferwall?

    override func viewDidLoad() {
        super.viewDidLoad()

        // 1. 인스턴스 생성 (placementUid)
        offerwall = AdWhaleMediationOfferwall(placementUid: "발급받은 오퍼월 PLACEMENT_UID 값")
    }

    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        // 오퍼월에서 돌아오면 호출됩니다. 포인트 잔액 등은 여기서 매체 서버에서 다시 받아 오세요.
    }

    /// 오퍼월 열기 버튼
    @IBAction func onOfferwallButtonTapped(_ sender: Any) {
        guard let offerwall = offerwall else { return }

        // 2. 사용자 ID 설정 (필수)
        offerwall.userId = "로그인한 사용자 ID"

        // 3. 오퍼월 열기 (SDK 초기화 뒤에 호출)
        offerwall.show(from: self, delegate: self)
    }

    deinit {
        // 4. 폐기
        offerwall?.destroy()
        offerwall = nil
    }

    // MARK: - AdWhaleMediationOfferwallDelegate

    func offerwall(_ offerwall: AdWhaleMediationOfferwall,
                   didFailToShowWithError statusCode: Int, message: String) {
        // 오퍼월을 열지 못함 (statusCode: 1001 ~ 1011)
    }
}
```
{% endtab %}

{% tab title="Objective-C" %}
```objectivec
#import "OfferwallViewController.h"
@import AdWhaleSDK;

@interface OfferwallViewController () <AdWhaleMediationOfferwallDelegate>
// ★ 오퍼월 인스턴스는 앱이 강하게 보유해야 합니다. (SDK 는 delegate 를 weak 로 참조)
@property (nonatomic, strong) AdWhaleMediationOfferwall *offerwall;
@end

@implementation OfferwallViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    // 1. 인스턴스 생성 (placementUid)
    self.offerwall = [[AdWhaleMediationOfferwall alloc] initWithPlacementUid:@"발급받은 오퍼월 PLACEMENT_UID 값"];
}

- (void)viewWillAppear:(BOOL)animated {
    [super viewWillAppear:animated];
    // 오퍼월에서 돌아오면 호출됩니다. 포인트 잔액 등은 여기서 매체 서버에서 다시 받아 오세요.
}

/// 오퍼월 열기 버튼
- (IBAction)onOfferwallButtonTapped:(id)sender {
    // 2. 사용자 ID 설정 (필수)
    self.offerwall.userId = @"로그인한 사용자 ID";

    // 3. 오퍼월 열기 (SDK 초기화 뒤에 호출)
    [self.offerwall showFrom:self delegate:self];
}

- (void)dealloc {
    // 4. 폐기
    [self.offerwall destroy];
    self.offerwall = nil;
}

#pragma mark - AdWhaleMediationOfferwallDelegate

- (void)offerwall:(AdWhaleMediationOfferwall *)offerwall
    didFailToShowWithError:(NSInteger)statusCode
                   message:(NSString *)message {
    // 오퍼월을 열지 못함 (statusCode: 1001 ~ 1011)
}

@end
```
{% endtab %}
{% endtabs %}

### 4. API 설명

**AdWhaleMediationOfferwall 클래스 API 설명**

{% tabs %}
{% tab title="Swift" %}
```swift
init(placementUid: String)
```

| 파라미터 타입  | 파라미터 값                   |
| -------- | ------------------------ |
| `String` | 오퍼월 placementUid 값(발급 필요) |

```swift
var userId: String?   // 필수. 오퍼월을 열 때 전달할 사용자 ID
```

| 파라미터 타입   | 파라미터 값                                                                                                                                                     |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `String?` | 로그인한 사용자를 구분하는 ID. 조건은 아래 「5. 사용자 ID」를 참고하세요. 전달한 사용자 ID 는 PointClick 서버로 전송되어 적립 포스트백에 실립니다. nil 이거나 비어 있으면 오퍼월을 열지 않고 <mark style="color:red;">`1006`</mark> 을 전달합니다. |

```swift
func show(from viewController: UIViewController,
          delegate: AdWhaleMediationOfferwallDelegate?)   // 오퍼월 열기
```

| 파라미터 타입                             | 파라미터 값                                                      |
| ----------------------------------- | ----------------------------------------------------------- |
| `UIViewController`                  | 오퍼월을 띄울 ViewController (`view.window != nil` 상태여야 함)         |
| `AdWhaleMediationOfferwallDelegate?` | 오퍼월을 열지 못했을 때 결과를 받는 델리게이트(weak 참조). nil 이면 결과를 받지 않습니다. |

```swift
let placementUid: String   // 생성할 때 넣은 placementUid
```

```swift
func destroy()   // deinit 시 호출 혹은 더 이상 오퍼월을 열지 않을 때 호출
```
{% endtab %}

{% tab title="Objective-C" %}
```objectivec
- (instancetype)initWithPlacementUid:(NSString *)placementUid;
```

| 파라미터 타입      | 파라미터 값                   |
| ------------ | ------------------------ |
| `NSString *` | 오퍼월 placementUid 값(발급 필요) |

```objectivec
@property (nonatomic, copy, nullable) NSString *userId;   // 필수. 오퍼월을 열 때 전달할 사용자 ID
```

| 파라미터 타입      | 파라미터 값                                                                                                                                                     |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `NSString *` | 로그인한 사용자를 구분하는 ID. 조건은 아래 「5. 사용자 ID」를 참고하세요. 전달한 사용자 ID 는 PointClick 서버로 전송되어 적립 포스트백에 실립니다. nil 이거나 비어 있으면 오퍼월을 열지 않고 <mark style="color:red;">`1006`</mark> 을 전달합니다. |

```objectivec
- (void)showFrom:(UIViewController *)viewController
        delegate:(nullable id<AdWhaleMediationOfferwallDelegate>)delegate;   // 오퍼월 열기
```

| 파라미터 타입                                  | 파라미터 값                                                      |
| ---------------------------------------- | ----------------------------------------------------------- |
| `UIViewController *`                     | 오퍼월을 띄울 ViewController (`view.window != nil` 상태여야 함)         |
| `id<AdWhaleMediationOfferwallDelegate>` | 오퍼월을 열지 못했을 때 결과를 받는 델리게이트(weak 참조). nil 이면 결과를 받지 않습니다. |

```objectivec
@property (nonatomic, readonly, copy) NSString *placementUid;   // 생성할 때 넣은 placementUid
```

```objectivec
- (void)destroy;   // dealloc 시 호출 혹은 더 이상 오퍼월을 열지 않을 때 호출
```
{% endtab %}
{% endtabs %}

**AdWhaleMediationOfferwallDelegate 프로토콜 API 설명**

| 델리게이트 메서드                                      | 호출 시점     | 필수 |
| ---------------------------------------------- | --------- | :-: |
| `offerwall(_:didFailToShowWithError:message:)` | 오퍼월을 열지 못함 |     |

{% tabs %}
{% tab title="Swift" %}
```swift
@objc optional func offerwall(_ offerwall: AdWhaleMediationOfferwall,
                              didFailToShowWithError statusCode: Int, message: String)   // 오퍼월을 열지 못했을 때
```

| 파라미터 타입  | 파라미터 값                                                                                   |
| -------- | ---------------------------------------------------------------------------------------- |
| `Int`    | <mark style="color:red;">`1001`</mark> ~ <mark style="color:red;">`1011`</mark> = 실패 코드(아래 「6. 실패 코드」) |
| `String` | 실패 메시지                                                                                   |
{% endtab %}

{% tab title="Objective-C" %}
```objectivec
@optional
- (void)offerwall:(AdWhaleMediationOfferwall *)offerwall
    didFailToShowWithError:(NSInteger)statusCode
                   message:(NSString *)message;   // 오퍼월을 열지 못했을 때
```

| 파라미터 타입      | 파라미터 값                                                                                   |
| ------------ | ---------------------------------------------------------------------------------------- |
| `NSInteger`  | <mark style="color:red;">`1001`</mark> ~ <mark style="color:red;">`1011`</mark> = 실패 코드(아래 「6. 실패 코드」) |
| `NSString *` | 실패 메시지                                                                                   |
{% endtab %}
{% endtabs %}

### 5. 사용자 ID

* **필수입니다.** `show(from:delegate:)` 를 호출하기 전에 `userId` 에 로그인한 사용자의 ID 를 설정해 주세요. 없으면 `1006` 으로 실패합니다.
* SDK 는 사용자 ID 를 바꾸지 않고(해싱 등) 그대로 PointClick 에 전달합니다. 전달한 사용자 ID 는 PointClick 서버로 전송되어 적립 포스트백에 실립니다.
* 사용자 ID 조건
  * 최대 64자
  * 사용자마다 고유한 값
  * 바뀌지 않는 값
  * 이메일 주소, 전화번호 같은 민감한 개인정보를 쓰지 마세요.
* 로그아웃한 상태에서는 `userId` 를 nil 로 비우세요. 오퍼월을 열지 않고 `1006` 을 전달하므로 로그인 화면으로 안내할 수 있습니다.

### 6. 실패 코드

`offerwall(_:didFailToShowWithError:message:)` 로 전달되는 코드입니다. 값은 `AdWhaleOfferwallResultCode` 에 있습니다.

| 코드     | String 값                                                  | 원인                                                       | 조치                                                   |
| ------ | --------------------------------------------------------- | -------------------------------------------------------- | ---------------------------------------------------- |
| `1001` | `Offerwall show is already in progress.`                  | 이전 `show(from:delegate:)` 가 아직 오퍼월을 여는 중. 다른 오퍼월 객체가 오퍼월을 준비하는 중일 때도 전달 | 이전 호출이 끝난 뒤 다시 호출                                    |
| `1002` | `placementUid is required.`                               | placementUid 가 없음                                        | 생성자에 발급받은 placementUid 전달                            |
| `1003` | `ViewController is not in window hierarchy.`              | ViewController 가 화면(window)에 없음                          | 화면에 표시된 ViewController 로 호출                          |
| `1004` | `AdWhale SDK is not initialized.`                         | SDK 초기화 전                                                | `AdWhaleMediationAds.initialize` 를 먼저 호출              |
| `1005` | `Offerwall is not available for child-directed apps.`     | 아동 대상 설정(`setCoppa(true)`)이 켜져 있음                        | 아동 대상 앱에서는 오퍼월을 쓸 수 없음                               |
| `1006` | `userId is required.`                                     | 사용자 ID 가 없음                                              | `userId` 에 로그인한 사용자 ID 설정                            |
| `1007` | `Failed to get offerwall config.`                         | 오퍼월 설정을 받지 못함(네트워크 오류 등)                                 | 잠시 뒤 다시 시도                                           |
| `1008` | `No offerwall network in config.`                         | 지면에 오퍼월 설정이 없음                                           | placementUid 와 지면 설정을 AdWhale 담당자에게 확인               |
| `1009` | `Offerwall adapter not found.`                            | PointClick 어댑터가 없거나 등록하지 않음                              | `AdWhalePointClickAdapter` 추가와 `register()` 호출 확인     |
| `1010` | `Offerwall placement cannot be changed after first show.` | 앱 실행 중 처음 연 오퍼월과 다른 지면을 엶                                | 오퍼월 지면은 하나만 사용. 지면 설정을 바꿨다면 앱을 다시 실행하면 반영됨           |
| `1011` | `Failed to show offerwall.`                               | 오퍼월을 여는 중 오류                                             | 로그를 확인하고 AdWhale 담당자에게 문의                             |

{% hint style="info" %}
다른 광고 형식은 광고 설정을 받지 못하면 `300` 을 전달하지만, 오퍼월은 `1007` 을 전달합니다. 메시지는 원인 분석용이며 내용이 바뀔 수 있습니다. 결과 판단은 메시지 문자열이 아니라 코드로 해 주세요.
{% endhint %}

### 7. 주의사항

**결과 콜백**

* 실패 콜백은 SDK 가 오퍼월을 열기 전에 알 수 있는 실패만 전달합니다. 오퍼월이 열렸거나 닫혔다는 콜백은 없습니다.
* 사용자가 추적을 허용하지 않은 기기에서는 PointClick 이 설정에서 추적을 허용하라는 안내만 표시하고 오퍼월을 열지 않습니다. 이때 실패 콜백은 오지 않습니다.

**화면 표시**

* `viewController` 가 `UINavigationController` 안에 있으면 오퍼월을 push 로, 아니면 전체 화면으로 띄웁니다. 사용자는 오퍼월 화면 좌측 상단의 뒤로 가기로 닫습니다.
* 다른 화면을 띄우고(present) 있는 ViewController 에서 호출하지 마세요. 오퍼월이 뜨지 않고 실패 콜백도 오지 않습니다.
* 오퍼월에서 돌아온 뒤 할 일(포인트 잔액 갱신 등)은 오퍼월을 연 화면의 `viewWillAppear` 에서 처리해 주세요.

**SDK 초기화와 어댑터 등록**

* `AdWhalePointClickAdapterRegistrar.register()` 를 초기화 전에 호출해 주세요. 호출하지 않으면 `1009` 로 실패합니다.
* 오퍼월을 열기 전에 `AdWhaleMediationAds.initialize` 를 호출해 주세요. 호출하지 않으면 `1004` 로 실패합니다.
* 오퍼월 안의 동영상 광고도 앱에서 SDK 초기화를 먼저 호출해야 정상 동작합니다.

**PointClick SDK 직접 사용**

* 앱에서 PointClick SDK 를 직접 초기화하지 마세요. PointClick SDK 는 앱이 실행되는 동안 처음 초기화한 설정을 유지합니다. 앱이 먼저 초기화했다면 AdWhale 이 정한 지면·서버가 아니라 앱이 초기화할 때 넣은 설정으로 오퍼월이 열립니다.
* PointClick SDK 를 직접 연동하던 앱은 PointClick 초기화·표시 코드를 지우고 이 페이지의 방법으로 바꿔 주세요.

**아동 대상 앱**

* 아동 대상 설정(`setCoppa(true)`)이 켜져 있으면 오퍼월을 열지 않고 `1005` 를 전달합니다. 설정 방법은 [3.3 타겟팅 설정](../initialize/targeting.md) 을 참고하세요.

**호출 스레드**

* `show(from:delegate:)`, `destroy()` 는 다른 스레드에서 호출해도 SDK 가 메인 스레드로 넘겨 처리합니다.
* 실패 콜백은 메인 스레드로, `show(from:delegate:)` 호출이 반환된 뒤에 전달됩니다. `show(from:delegate:)` 한 번에 최대 한 번 전달됩니다.

**다시 열기**

* 같은 객체로 오퍼월을 여러 번 열 수 있습니다.
* `show(from:delegate:)` 를 호출하면 오퍼월 설정을 받은 뒤 오퍼월이 열립니다. 그 사이에 다시 호출하면 `1001` 을 전달합니다.
* 앱이 실행되는 동안에는 처음 연 오퍼월 지면만 쓸 수 있습니다. 다른 지면으로 열면 `1010` 을 전달합니다.

**인스턴스 보유**

* 오퍼월 객체는 프로퍼티로 강하게 보유해 주세요. 지역 변수로만 만들고 놓으면 실패 콜백을 받지 못할 수 있습니다.
* 델리게이트는 weak 로 참조하므로, 델리게이트 객체도 앱이 보유하고 있어야 합니다.

**리소스 해제**

* `deinit`(Objective-C 는 `dealloc`)에서 `destroy()` 를 호출하세요.
* `destroy()` 를 호출하면 열기 준비 중이던 요청은 취소되고 결과도 전달되지 않습니다. 이후 `show(from:delegate:)` 호출은 무시됩니다. 이미 열린 오퍼월은 닫지 않습니다.

**테스트**

* 테스트용 오퍼월 지면은 AdWhale 담당자에게 문의해 주세요.
