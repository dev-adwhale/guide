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

배너 광고는 `AdWhaleAdView` 컴포넌트를 사용하여 구현합니다.

```typescript
import React, { useEffect, useRef, useState } from 'react';
import { AppState, Platform, View, StyleSheet } from 'react-native';
import { AdWhaleAdView, AdWhaleAdSize } from 'adwhale-sdk-react-native';

const BannerAdExample: React.FC = () => {
  const [loadAd, setLoadAd] = useState(true);
  const [hideBanner, setHideBanner] = useState(false); // 광고 영역을 숨길지
  const hasAd = useRef(false); // 광고를 받은 적이 있는지
  const needsReload = useRef(false); // 자동 갱신이 멈춰 다시 로드해야 하는지

  useEffect(() => {
    // 앱으로 돌아왔을 때 다시 받아야 하면 loadAd 를 다시 true 로 바꿔 같은 배너로 다시 로드합니다.
    const subscription = AppState.addEventListener('change', (state) => {
      if (state === 'active' && needsReload.current) {
        needsReload.current = false;
        setLoadAd(true);
      }
    });
    return () => subscription.remove();
  }, []);

  return (
    <View style={styles.container}>
      <AdWhaleAdView
        // 숨길 때는 컴포넌트를 빼지 않고 높이만 0으로 줄입니다(빼면 광고 객체가 정리됩니다)
        style={[styles.banner, hideBanner && styles.hidden]}
        placementUid="your-placement-uid"
        adSize={AdWhaleAdSize.BANNER_320x50}
        loadAd={loadAd}
        onAdLoaded={() => {
          console.log('배너 광고 로드 성공');
          hasAd.current = true;
          setHideBanner(false);
        }}
        onAdLoadFailed={(event) => {
          console.log('배너 광고 로드 실패:', event.statusCode, event.message);
          // 실패하면 자동 갱신이 멈춥니다. loadAd 를 false 로 두었다가 앱으로 돌아올 때 true 로 바꿔 다시 로드합니다.
          needsReload.current = true;
          setLoadAd(false);
          // Android 는 받은 광고가 그대로 보이고, iOS 는 광고가 남지 않습니다.
          setHideBanner(!(Platform.OS === 'android' && hasAd.current));
        }}
        onAdClicked={() => {
          console.log('배너 광고 클릭됨');
        }}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    width: '100%',
    alignItems: 'center',
    justifyContent: 'center',
  },
  banner: {
    width: '100%',
    height: 50,
  },
  hidden: {
    height: 0,
  },
});

export default BannerAdExample;
```

#### 3. 배너 사이즈 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

배너 광고는 다음 사이즈를 지원합니다:

<table><thead><tr><th width="181.7578125">사이즈</th><th width="283.515625">값</th><th width="146.29296875">사이즈 별 높이</th><th>설명</th></tr></thead><tbody><tr><td>320x50</td><td><code>AdWhaleAdSize.BANNER_320x50</code></td><td>50</td><td>표준 배너 (Banner)</td></tr><tr><td>320x100</td><td><code>AdWhaleAdSize.BANNER_320x100</code></td><td>100</td><td>큰 배너 (Large Banner)</td></tr><tr><td>300x250</td><td><code>AdWhaleAdSize.BANNER_300x250</code></td><td>250</td><td>중간 직사각형 (Medium Rectangle)</td></tr><tr><td>250x250</td><td><code>AdWhaleAdSize.BANNER_250x250</code></td><td>250</td><td>정사각형 (Square)</td></tr><tr><td>ADAPTIVE_ANCHOR</td><td><code>AdWhaleAdSize.ADAPTIVE_ANCHOR</code></td><td>60(대략적인 높이)</td><td>적응형 앵커 배너</td></tr></tbody></table>

**사용예시**

```typescript
import { AdWhaleAdView, AdWhaleAdSize } from 'adwhale-sdk-react-native';

// 표준 배너
<AdWhaleAdView
  placementUid={PLACEMENT_UID}
  adSize={AdWhaleAdSize.BANNER_320x50}
  loadAd={true}
/>

// 큰 배너
<AdWhaleAdView
  placementUid={PLACEMENT_UID}
  adSize={AdWhaleAdSize.BANNER_320x100}
  loadAd={true}
/>

// 적응형 배너 (너비 지정)
<AdWhaleAdView
  placementUid={PLACEMENT_UID}
  adSize={AdWhaleAdSize.ADAPTIVE_ANCHOR}
  adaptiveAnchorWidth={360} // 디바이스 너비 값 예시
  loadAd={true}
/>

// 적응형 배너 (디바이스 전체 너비)
<AdWhaleAdView
  placementUid={PLACEMENT_UID}
  adSize={AdWhaleAdSize.ADAPTIVE_ANCHOR}
  adaptiveAnchorWidth={0} // 0을 주거나, 아예 호출하지 않으면 디바이스 전체 너비를 자동으로 감지
  loadAd={true}
/>
```

#### 4. 이벤트 리스너 설정 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

`AdWhaleAdView` 컴포넌트는 다음 이벤트를 지원합니다:

| 이벤트              | 설명            | 파라미터                 |
| ---------------- | ------------- | -------------------- |
| `onAdLoaded`     | 광고 로드 성공 시 호출 | 없음                   |
| `onAdLoadFailed` | 광고 로드 실패 시 호출 | `AdWhaleBannerError` |
| `onAdClicked`    | 광고 클릭 시 호출    | 없음                   |

#### 5. 에러 이벤트 구조

```typescript
interface AdWhaleBannerError {
  statusCode: number;
  message: string;
}
```

#### 6. 옵션 설정 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

`AdWhaleAdView` 컴포넌트 호출 시 추가 옵션을 설정할 수 있습니다.

```typescript
import { AdWhaleAdView, AdWhaleAdSize } from 'adwhale-sdk-react-native';

// 기본 옵션
<AdWhaleAdView
  placementUid="your-placement-uid"
  adSize={AdWhaleAdSize.BANNER_320x50}
  loadAd={true}
/>

// 모든 옵션 포함
<AdWhaleAdView
  placementUid="your-placement-uid"
  adSize={AdWhaleAdSize.BANNER_320x50}
  loadAd={true}
  placementName="main-banner"
  region="KR"
  gcoder={{
    lt: 37.5665,
    lng: 126.9780
  }}
  style={{ width: '100%', height: 50 }}
  onAdLoaded={() => console.log('로드 성공')}
  onAdLoadFailed={(e) => console.log('로드 실패', e)}
  onAdClicked={() => console.log('클릭됨')}
/>

// 적응형 배너 (너비 지정)
<AdWhaleAdView
  placementUid="your-placement-uid"
  adSize={AdWhaleAdSize.ADAPTIVE_ANCHOR}
  adaptiveAnchorWidth={360}
  loadAd={true}
/>
```

#### 7. 배너 광고 샘플코드 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

다음은 React Native 컴포넌트에서 배너 광고를 구현하는 완전한 예시입니다.

```typescript
import React, { useState, useEffect, useRef } from 'react';
import { AppState, Platform, View, Text, StyleSheet, ScrollView } from 'react-native';
import { 
  AdWhaleAdView, 
  AdWhaleAdSize,
  AdWhaleMediationAds 
} from 'adwhale-sdk-react-native';

const PLACEMENT_UID = 'your-placement-uid';

const BannerAdScreen: React.FC = () => {
  const [loadAd, setLoadAd] = useState(false);
  const [hideBanner, setHideBanner] = useState(false); // 광고 영역을 숨길지
  const hasAd = useRef(false); // 광고를 받은 적이 있는지
  const needsReload = useRef(false); // 자동 갱신이 멈춰 다시 로드해야 하는지

  useEffect(() => {
    // SDK 초기화
    AdWhaleMediationAds.initialize()
      .then(result => {
        if (result.statusCode === 100) {
          console.log('SDK 초기화 성공:', result.message);
          // SDK 초기화 후 광고 로드 시작
          setLoadAd(true);
        } else {
          console.log('SDK 초기화 실패:', result.statusCode, result.message);
        }
      })
      .catch(err => {
        console.error('SDK 초기화 에러:', err);
      });
  }, []);

  useEffect(() => {
    // 앱으로 돌아왔을 때 다시 받아야 하면 loadAd 를 다시 true 로 바꿔 같은 배너로 다시 로드합니다.
    const subscription = AppState.addEventListener('change', (state) => {
      if (state === 'active' && needsReload.current) {
        needsReload.current = false;
        setLoadAd(true);
      }
    });
    return () => subscription.remove();
  }, []);

  return (
    <ScrollView style={styles.container}>
      <View style={styles.content}>
        <Text style={styles.title}>배너 광고 예제</Text>
        <Text style={styles.description}>
          화면 하단에 배너 광고가 표시됩니다.
        </Text>
      </View>

      {/* 배너 광고 영역 */}
      <View style={styles.bannerContainer}>
        <AdWhaleAdView
          // 숨길 때는 컴포넌트를 빼지 않고 높이만 0으로 줄입니다(빼면 광고 객체가 정리됩니다)
          style={[styles.banner, hideBanner && styles.hidden]}
          placementUid={PLACEMENT_UID}
          adSize={AdWhaleAdSize.BANNER_320x50}
          loadAd={loadAd}
          onAdLoaded={() => {
            console.log('배너 광고 로드 성공');
            hasAd.current = true;
            setHideBanner(false);
          }}
          onAdLoadFailed={(event) => {
            console.log('배너 광고 로드 실패:', event.statusCode, event.message);
            // 실패하면 자동 갱신이 멈춥니다. loadAd 를 false 로 두었다가 앱으로 돌아올 때 true 로 바꿔 다시 로드합니다.
            needsReload.current = true;
            setLoadAd(false);
            // Android 는 받은 광고가 그대로 보이고, iOS 는 광고가 남지 않습니다.
            setHideBanner(!(Platform.OS === 'android' && hasAd.current));
          }}
          onAdClicked={() => {
            console.log('배너 광고 클릭됨');
          }}
        />
      </View>
    </ScrollView>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: 'white',
  },
  content: {
    padding: 20,
    minHeight: 400,
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 10,
  },
  description: {
    fontSize: 16,
    color: '#666',
  },
  bannerContainer: {
    width: '100%',
    alignItems: 'center',
    justifyContent: 'center',
    paddingVertical: 10,
    backgroundColor: '#f5f5f5',
  },
  banner: {
    width: '100%',
    height: 50,
  },
  hidden: {
    height: 0,
  },
});

export default BannerAdScreen;
```

#### 8. 주의사항 <a href="#id-2.-initialize" id="id-2.-initialize"></a>

#### 광고 로드 타이밍

* `loadAd` prop을 `true`로 설정해야 광고가 로드됩니다.
* SDK 초기화가 완료된 후에 광고를 로드하는 것을 권장합니다.

#### 컴포넌트 재생성 <a href="#id-2___489" id="id-2___489"></a>

* 배너 사이즈나 placement UID를 변경할 때는 컴포넌트를 재생성해야 합니다.
* `key` prop을 사용하여 컴포넌트를 강제로 재생성할 수 있습니다.
* 같은 설정으로 광고를 다시 받을 때는 재생성하지 말고 `loadAd` prop을 `false`로 바꿨다가 다시 `true`로 바꾸세요. 같은 배너로 다시 로드합니다. 한 번의 렌더에서 `false`와 `true`를 연달아 바꾸면 값이 바뀌지 않은 것으로 보여 다시 로드하지 않습니다.
* 컴포넌트를 빼거나 `key`를 바꾸면 기존 광고 객체는 정리(destroy)됩니다.

#### 에러 처리 <a href="#id-4___499" id="id-4___499"></a>

* 에러 코드와 메시지는 원인 확인용으로 로깅하세요. 메시지 문구는 바뀔 수 있으니 화면 처리 판단에 쓰지 마세요.

#### onAdLoadFailed 후처리 가이드

* `onAdLoadFailed`는 **워터폴이 모두 소진됐을 때 1회만** 발생합니다. 개별 광고 네트워크의 실패로는 발생하지 않습니다.
* `onAdLoadFailed`는 첫 로드뿐 아니라 자동 갱신이 실패할 때도 옵니다. 실패하면 자동 갱신이 멈춥니다.
* 실패했다고 컴포넌트를 빼거나 영역을 없애지 마세요. 다시 받으려면 앱으로 돌아올 때 `loadAd` prop을 `false`에서 `true`로 바꿔 같은 배너로 다시 로드합니다(「2. 기본 구현 샘플코드」 참고).
* 콜백 안에서 바로 다시 로드하면 광고가 없는 동안 요청이 반복될 수 있으니 피하세요.
* 실패했을 때 화면은 플랫폼마다 다릅니다. 영역을 숨길지는 아래 기준으로 판단하세요(예제의 `hideBanner`).

| 상황 | Android | iOS |
| --- | --- | --- |
| 첫 로드 실패 | 광고 없음 → 영역 숨김 | 광고 없음 → 영역 숨김 |
| 갱신 실패(광고를 받은 적 있음) | 띄워 둔 광고가 그대로 보임 → 영역 유지 | 광고가 남지 않음 → 영역 숨김 |
| 같은 배너로 다시 로드 | 새 광고를 받을 때까지 이전 광고 유지 | 이전 광고를 지우고 새로 받음 |

#### 성능 최적화 <a href="#id-5___504" id="id-5___504"></a>

* 배너 광고는 자동으로 새로고침되므로, 불필요한 리렌더링을 방지하세요.

#### 테스트 <a href="#id-6__509" id="id-6__509"></a>

* 개발 환경에서는 테스트용 placement UID를 사용하세요.

