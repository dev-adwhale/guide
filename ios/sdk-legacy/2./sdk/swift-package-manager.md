# Swift Package Manager

프로젝트에 [패키지 종속 항목을 추가](https://developer.apple.com/documentation/xcode/adding-package-dependencies-to-your-app#Add-a-package-dependency)하려면 다음 단계를 진행합니다.

{% hint style="info" %}
1. Xcode에서 **File(파일) > Add Package Dependencies(패키지 종속 항목 추가)...**&#xB85C; 이동합니다.
2. 표시되는 메시지에서 다음 AdWhale Swift 패키지 GitHub 저장소를 검색합니다.
   *   AdWhale SDK Swift 패키지 저장소

       ```
       https://github.com/dev-adwhale/AdWhaleSPM.git
       ```
   *   AdWhale Mediation Adapter Swift 패키지 저장소

       ```
       https://github.com/dev-adwhale/AdWhaleMediationAdapterSPM.git
       ```
3. 사용할 AdWhale Swift 패키지의 버전을 선택합니다. (최신 버전: AdWhale SDK 1.0.9 / AdWhale Mediation Adapter 1.0.10)
{% endhint %}

{% hint style="warning" %}
**AdWhale Mediation Adapter 1.0.9 이하에서 Moloco SDK 체크섬 오류로 패키지를 받지 못하면 1.0.10으로 업데이트해 주세요.**

Moloco가 Moloco SDK 4.4.1 파일을 다시 서명해 올리면서(2026년 12월 8일), 1.0.9 이하에서는 `checksum of downloaded artifact of binary target 'MolocoSDK'` 오류가 납니다. 1.0.10은 같은 Moloco SDK 4.4.1을 Moloco 공식 Swift 패키지에서 받습니다.

* Xcode **Package Dependencies**에서 `AdWhaleMediationAdapterSPM`을 오른쪽 클릭한 뒤 **Update Package**를 선택합니다.
* 버전 규칙을 `Exact Version 1.0.9`로 지정했다면 `1.0.10`으로 바꿔 주세요.
* 매체 코드 변경은 필요 없습니다.
{% endhint %}

#### `-ObjC` 플래그 추가 안내

Xcode > Build Settings > Linking 에서 **Other Linker Flags**에 `-ObjC` 플래그가 설정되지 않은 경우,\
Objective-C 기반 어댑터가 정상적으로 로드되지 않아 **일부 미디에이션 네트워크가 인식되지 않을 수 있습니다.**\
이 경우 `-ObjC` 플래그를 추가합니다.

<figure><img src="../../../../.gitbook/assets/image (1) (1).png" alt=""><figcaption></figcaption></figure>

