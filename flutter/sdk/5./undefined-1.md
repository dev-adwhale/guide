# 배너

{% hint style="info" %}
배너 광고는 앱 화면의 특정 영역에 표시되는 직사각형 광고입니다. 사용자가 앱을 사용하는 동안 지속적으로 노출되어 높은 노출 빈도를 제공합니다.
{% endhint %}

#### 1. 주요특징 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

* 다양한 사이즈 지원 (320x50, 320x100, 300x250, 250x250, ADAPTIVE\_ANCHOR)
* 자동 로드 및 새로고침 기능
* 간단한 컴포넌트 기반 구현
* 이벤트 기반 콜백으로 광고 상태 추적

#### 2. 기본 구현 샘플코드 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

배너 광고는 `AdWhaleAdView` 와 `AdWhaleAdWidget` 을 사용하여 구현합니다.

```dart
import 'dart:io' show Platform;

import 'package:flutter/material.dart';
import 'package:adwhale_sdk_flutter/adwhale_sdk_flutter.dart';

class BannerAdExample extends StatefulWidget {
  const BannerAdExample({super.key});

  @override
  State<BannerAdExample> createState() => _BannerAdExampleState();
}

class _BannerAdExampleState extends State<BannerAdExample>
    with WidgetsBindingObserver {
  AdWhaleAdView? _bannerAd;
  bool _hasAd = false; // onLoaded 를 받은 적이 있는지
  bool _hideBanner = false; // 배너 영역을 숨길지
  bool _needsReload = false; // 자동 갱신이 멈춰 loadAd() 를 다시 불러야 하는지

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
    _loadBanner();
  }

  void _loadBanner() {
    _bannerAd = AdWhaleAdView(
      listener: AdWhaleAdViewListener(
        onLoaded: (ad) {
          print('배너 광고 로드 성공');
          setState(() {
            _hasAd = true;
            _hideBanner = false;
            _needsReload = false;
          });
        },
        onLoadFailed: (ad, errorCode, errorMessage) {
          print('배너 광고 로드 실패: $errorCode, $errorMessage');
          // destroy() 하지 않습니다. 실패하면 자동 갱신이 멈추므로, 화면에 돌아올 때 같은 객체로 다시 로드합니다.
          // Android 는 갱신이 실패해도 이전 광고가 그대로 보이고, iOS 는 광고가 사라집니다.
          setState(() {
            _needsReload = true;
            _hideBanner = !(Platform.isAndroid && _hasAd);
          });
        },
        onClicked: (ad) {
          print('배너 광고 클릭됨');
        },
      ),
      adInfo: AdInfo(
        androidPlacementUid: 'ADwhale 안드로이드 배너 placement uid', 
        iosBannerAdUnitId: 'Admob 배너 unit id', 
        bannerHeight: AdWhaleAdSize.BANNER_320x50),
      )..loadAd();
  }

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    // 앱으로 돌아왔을 때 자동 갱신이 멈춰 있으면 같은 객체로 다시 로드합니다(2.7.12+1부터).
    if (state == AppLifecycleState.resumed && _needsReload) {
      _needsReload = false;
      _bannerAd?.loadAd();
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Column(
        children: [
          Expanded(
            child: Center(
              child: Text('앱 콘텐츠'),
            ),
          ),
          // 배너 광고 영역 (숨길 때는 위젯을 빼지 않고 높이만 0으로 줄입니다)
          if (_bannerAd != null)
            SizedBox(
              height: _hideBanner ? 0 : 50,
              child: AdWhaleAdWidget(ad: _bannerAd!),
            ),
        ],
      ),
    );
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    _bannerAd?.destroy();
    super.dispose();
  }
}
```

#### 3. 배너 사이즈 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

배너 광고는 다음 사이즈를 지원합니다:

<table><thead><tr><th width="180.42578125">사이즈</th><th width="297.95703125">값</th><th>설명</th></tr></thead><tbody><tr><td>320x50</td><td><code>AdWhaleAdSize.BANNER_320x50</code></td><td>표준 배너 (Banner)</td></tr><tr><td>320x100</td><td><code>AdWhaleAdSize.BANNER_320x100</code></td><td>큰 배너 (Large Banner)</td></tr><tr><td>300x250</td><td><code>AdWhaleAdSize.BANNER_300x250</code></td><td>중간 직사각형 (Medium Rectangle)</td></tr><tr><td>250x250</td><td><code>AdWhaleAdSize.BANNER_250x250</code></td><td>정사각형 (Square)</td></tr><tr><td>ADAPTIVE_ANCHOR</td><td><code>AdWhaleAdSize.ADAPTIVE_ANCHOR</code></td><td>적응형 앵커 배너</td></tr></tbody></table>

**AdInfo (배너 타게팅)**

*   **Android**만 사용하는 경우

    ```dart
    AdInfo(
        androidPlacementUid: 'ADwhale 안드로이드 배너 placement uid', 
        bannerHeight: AdWhaleAdSize.BANNER_320x50)
    ```
*   **iOS**만 사용하는 경우

    ```dart
    AdInfo(
        iosBannerAdUnitId: 'Admob 배너 unit id', 
        bannerHeight: AdWhaleAdSize.BANNER_320x50)
    ```
*   **Android + iOS**

    ```dart
    AdInfo(
        androidPlacementUid: 'ADwhale 안드로이드 배너 placement uid', 
        iosBannerAdUnitId: 'Admob 배너 unit id', 
        bannerHeight: AdWhaleAdSize.BANNER_320x50)
    ```

**사용예시**

```dart
import 'package:adwhale_sdk_flutter/adwhale_sdk_flutter.dart';

// 표준 배너
AdWhaleAdView(
  listener: listener,
  adInfo: AdInfo(
    androidPlacementUid: 'ADwhale 안드로이드 배너 placement uid', 
    iosBannerAdUnitId: 'Admob 배너 unit id', 
    bannerHeight: AdWhaleAdSize.BANNER_320x50),
)..loadAd();

// 큰 배너
AdWhaleAdView(
  listener: listener,
  adInfo: AdInfo(
    androidPlacementUid: 'ADwhale 안드로이드 배너 placement uid', 
    iosBannerAdUnitId: 'Admob 배너 unit id', 
    bannerHeight: AdWhaleAdSize.BANNER_320x100),
)..loadAd();

// 적응형 배너 (너비 지정)
AdWhaleAdView(
  listener: listener,
  adInfo: AdInfo(
    androidPlacementUid: 'ADwhale 안드로이드 배너 placement uid', 
    iosBannerAdUnitId: 'Admob 배너 unit id', 
    bannerHeight: AdWhaleAdSize.ADAPTIVE_ANCHOR),
)
  ..setAdaptiveAnchorWidth(360)
  ..loadAd();

// 적응형 배너 (디바이스 전체 너비)
AdWhaleAdView(
  listener: listener,
  adInfo: AdInfo(
    androidPlacementUid: 'ADwhale 안드로이드 배너 placement uid', 
    iosBannerAdUnitId: 'Admob 배너 unit id', 
    bannerHeight: AdWhaleAdSize.ADAPTIVE_ANCHOR),
)
  ..setAdaptiveAnchorWidth(0) // 0이면 디바이스 전체 너비
  ..loadAd();
```

#### 4. 이벤트 리스너 설정 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

`AdWhaleAdView` 컴포넌트는 다음 이벤트를 지원합니다:

| 이벤트            | 설명            | 파라미터                                                                                               |
| -------------- | ------------- | -------------------------------------------------------------------------------------------------- |
| `onLoaded`     | 광고 로드 성공 시 호출 | `Ad ad`                                                                                            |
| `onLoadFailed` | 광고 로드 실패 시 호출 | <p><code>Ad ad</code>, <br><code>String errorCode,</code> <br><code>String errorMessage</code></p> |
| `onClicked`    | 광고 클릭 시 호출    | `Ad ad`                                                                                            |

#### 5. 옵션 설정 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

`AdWhaleAdView` 컴포넌트 호출 시 추가 옵션을 설정할 수 있습니다.

```dart
import 'package:adwhale_sdk_flutter/adwhale_sdk_flutter.dart';

AdWhaleAdView(
  listener: AdWhaleAdViewListener(...),
  adInfo: AdInfo(
    androidPlacementUid: 'ADwhale 안드로이드 배너 placement uid',
    iosBannerAdUnitId: 'Admob 배너 unit id',
    AdWhaleAdSize.BANNER_320x50 // 필수: 배너 사이즈
  ),
)
  ..setRegion('서울시 강남구')      // 지역 정보
  ..setGcoder(37.5665, 126.9780)  // 위치 정보 (위도, 경도)
  ..setPlacementName('main-banner') // Placement 이름
  ..setAdaptiveAnchorWidth(360)    // ADAPTIVE_ANCHOR 사용 시 배너 너비 (0이면 디바이스 전체)
  ..loadAd();
```

#### 6. 배너 광고 샘플코드 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

다음은 Flutter 위젯에서 배너 광고를 구현하는 완전한 예시입니다.

```dart
import 'dart:io' show Platform;

import 'package:flutter/material.dart';
import 'package:adwhale_sdk_flutter/adwhale_sdk_flutter.dart';

class BannerAdScreen extends StatefulWidget {
  const BannerAdScreen({super.key});

  @override
  State<BannerAdScreen> createState() => _BannerAdScreenState();
}

class _BannerAdScreenState extends State<BannerAdScreen>
    with WidgetsBindingObserver {
  AdWhaleAdView? _bannerAd;
  AdWhaleAdSize _selectedSize = AdWhaleAdSize.BANNER_320x50;
  bool _hasAd = false; // onLoaded 를 받은 적이 있는지
  bool _hideBanner = false; // 배너 영역을 숨길지
  bool _needsReload = false; // 자동 갱신이 멈춰 loadAd() 를 다시 불러야 하는지

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
    _initializeAndLoadBanner();
  }

  Future<void> _initializeAndLoadBanner() async {
    // SDK 초기화
    final result = await AdWhaleMediationAds.instance.initialize();
    if (result.isSuccess) {
      print('SDK 초기화 성공: ${result.message}');
      _createBanner();
    } else {
      print('SDK 초기화 실패: ${result.statusCode}, ${result.message}');
    }
  }

  // 사이즈를 바꿀 때만 새로 만듭니다. 같은 설정으로 다시 받을 때는 _reloadBanner() 를 씁니다.
  void _createBanner() {
    _bannerAd?.destroy();
    _hasAd = false;
    _hideBanner = false;
    _needsReload = false;
    _bannerAd = AdWhaleAdView(
      listener: AdWhaleAdViewListener(
        onLoaded: (ad) {
          print('배너 광고 로드 성공');
          setState(() {
            _hasAd = true;
            _hideBanner = false;
            _needsReload = false;
          });
        },
        onLoadFailed: (ad, errorCode, errorMessage) {
          print('배너 광고 로드 실패: $errorCode, $errorMessage');
          // destroy() 하지 않습니다. 실패하면 자동 갱신이 멈추므로, 화면에 돌아올 때 같은 객체로 다시 로드합니다.
          // Android 는 갱신이 실패해도 이전 광고가 그대로 보이고, iOS 는 광고가 사라집니다.
          setState(() {
            _needsReload = true;
            _hideBanner = !(Platform.isAndroid && _hasAd);
          });
        },
        onClicked: (ad) {
          print('배너 광고 클릭됨');
        },
      ),
      adInfo: AdInfo(
        androidPlacementUid: 'ADwhale 안드로이드 배너 placement uid', 
        iosBannerAdUnitId: 'Admob 배너 unit id', 
        bannerHeight: _selectedSize),
      )
      ..setRegion('서울시 강남구')
      ..setGcoder(37.5665, 126.9780)
      ..setPlacementName('main-banner')
      ..loadAd();
  }

  // 같은 객체로 다시 로드합니다(2.7.12+1부터). 새 광고를 받을 때까지 Android 는 지금 광고를 유지합니다.
  void _reloadBanner() {
    _needsReload = false;
    _bannerAd?.loadAd();
  }

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    // 앱으로 돌아왔을 때 자동 갱신이 멈춰 있으면 다시 로드합니다.
    if (state == AppLifecycleState.resumed && _needsReload) {
      _reloadBanner();
    }
  }

  double _getBannerHeight() {
    if (_bannerAd == null || _hideBanner) return 0;
    switch (_bannerAd!.adInfo.bannerHeight) {
      case AdWhaleAdSize.BANNER_320x50:
        return 50.0;
      case AdWhaleAdSize.BANNER_320x100:
        return 100.0;
      case AdWhaleAdSize.BANNER_300x250:
      case AdWhaleAdSize.BANNER_250x250:
        return 250.0;
      case AdWhaleAdSize.ADAPTIVE_ANCHOR:
        return 50.0;
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('배너 광고 예제')),
      body: Column(
        children: [
          Expanded(
            child: SingleChildScrollView(
              padding: const EdgeInsets.all(16),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  const Text(
                    '배너 사이즈 선택',
                    style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
                  ),
                  const SizedBox(height: 8),
                  Wrap(
                    spacing: 8,
                    children: [
                      _buildSizeButton('320x50', AdWhaleAdSize.BANNER_320x50),
                      _buildSizeButton('320x100', AdWhaleAdSize.BANNER_320x100),
                      _buildSizeButton('300x250', AdWhaleAdSize.BANNER_300x250),
                      _buildSizeButton('250x250', AdWhaleAdSize.BANNER_250x250),
                      _buildSizeButton('Adaptive', AdWhaleAdSize.ADAPTIVE_ANCHOR),
                    ],
                  ),
                  const SizedBox(height: 16),
                  ElevatedButton(
                    onPressed: _reloadBanner,
                    child: const Text('광고 다시 로드'),
                  ),
                ],
              ),
            ),
          ),
          // 배너 광고 영역
          if (_bannerAd != null)
            Container(
              width: double.infinity,
              height: _getBannerHeight(),
              color: Colors.grey[200],
              child: AdWhaleAdWidget(ad: _bannerAd!),
            ),
        ],
      ),
    );
  }

  Widget _buildSizeButton(String label, AdWhaleAdSize size) {
    final isSelected = _selectedSize == size;
    return ElevatedButton(
      onPressed: () {
        setState(() {
          _selectedSize = size;
        });
        _createBanner();
      },
      style: ElevatedButton.styleFrom(
        backgroundColor: isSelected ? Colors.blue : Colors.grey,
      ),
      child: Text(label),
    );
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    _bannerAd?.destroy();
    super.dispose();
  }
}
```

#### 7. 주의사항 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

#### 광고 로드 타이밍

* `loadAd()` 메서드를 호출해야 광고가 로드됩니다.
* SDK 초기화가 완료된 후에 광고를 로드하는 것을 권장합니다.

#### 위젯 재생성 <a href="#id-2___489" id="id-2___489"></a>

* 배너 사이즈나 placement UID를 변경할 때는 `AdWhaleAdView` 를 `destroy`하고 새로 생성해야 합니다.
* 같은 설정으로 광고를 다시 받을 때는 새로 만들지 말고 같은 객체로 `loadAd()`를 다시 호출하세요(2.7.12+1부터). 이전 버전에서는 같은 객체의 `loadAd()` 재호출이 무시됩니다.
* `setState()` 를 호출하여 UI를 갱신하세요.
* 너비는 보통 `double.infinity`로 설정하여 화면 전체를 사용합니다.

#### 에러 처리 <a href="#id-4___499" id="id-4___499"></a>

* 에러 코드와 메시지는 원인 확인용으로 로깅하세요. 메시지 문구는 바뀔 수 있으니 화면 처리 판단에 쓰지 마세요.
* 화면을 닫을 때는 `dispose()`에서 광고 객체의 `destroy()`를 호출하여 정리하세요.

#### **onLoadFailed 후처리 가이드**

* `onLoadFailed`는 **워터폴이 모두 소진됐을 때 1회만** 발생합니다. 개별 광고 네트워크의 실패로는 발생하지 않습니다.
* `onLoadFailed`는 첫 로드뿐 아니라 갱신이 실패했을 때도 옵니다. 이 콜백에서 무조건 `destroy()`하거나 배너 영역을 없애지 마세요.
* 실패하면 자동 갱신이 멈춥니다. 다시 받으려면 앱이나 화면으로 돌아올 때 **같은 객체로 `loadAd()`를 다시 호출**하세요(2.7.12+1부터). 다른 화면에서 돌아오는 시점은 `RouteAware` 등으로 잡아 같은 처리를 하면 됩니다.
* 콜백 안에서 바로 `loadAd()`를 호출하면 광고가 없는 동안 요청이 반복될 수 있으니 피하세요.
* 실패했을 때 화면은 플랫폼마다 다릅니다. 영역을 숨길지는 아래 기준으로 판단하세요(예제의 `_hideBanner`).

| 상황 | Android | iOS |
| --- | --- | --- |
| 첫 로드 실패 | 광고 없음 → 영역 숨김 | 광고 없음 → 영역 숨김 |
| 갱신 실패(광고를 받은 적 있음) | 이전 광고가 그대로 보임 → 영역 유지 | 광고가 사라짐 → 영역 숨김 |
| 같은 객체로 다시 로드 | 새 광고를 받을 때까지 이전 광고 유지 | 이전 광고를 지우고 새로 받음 |


#### 성능 최적화 <a href="#id-5___504" id="id-5___504"></a>

* 배너 광고는 자동으로 새로고침되므로, 불필요한 리렌더링을 방지하세요.

#### 테스트 <a href="#id-6__509" id="id-6__509"></a>

* 개발 환경에서는 테스트용 placement UID를 사용하세요.

