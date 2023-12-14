# 유럽사용자 동의 요청(GDPR)

Bidmad에서는 Google UMP에서 제공하는 GDPR(EU 온라인 개인정보보호지침 및 개인정보 보호법)에 대한 Interface를 제공하고 있습니다.<br>

------

### Google GDPR Interface

Google에서는 동의 관리 솔루션으로 User Messaging Platform을 제공하고 있으며, 이 솔루션을 통해 사용자 동의 팝업을 설정하고 사용자에게 동의를 받아 관리할 수 있습니다.<br>
Bidmad에서 제공하는 Google GDPR Interface는 UMP SDK에 대한 Wrapper Interface 입니다.<br>
Bidmad 이전에 UMP SDK를 통해 Google GDPR을 적용하였다면, Bidmad에서 제공하는 Interface로 변경하여 작업을 하지 않아도 괜찮습니다.<br>

Admob 대시보드 [개인정보보호 및 메시지] > [동의 관리 솔루션 - 유렵 규졍]에서 GDPR 동의 팝업 양식 생성 후 아래 사용법에 따라 사용자 동의 요청을 수행하세요.

#### 초기 세팅
```cpp
import 'package:bidmad_plugin/FlutterBidmadGDPRforGoogle.dart';

...

FlutterBidmadGDPRforGoogle gdprforGoogle = FlutterBidmadGDPRforGoogle(channelName: "com.bidmad.sdk.GoogleGDPR/Flutter");
gdpRforGoogle.setListener(
  onConsentInfoUpdateSuccess : () {},
  onConsentInfoUpdateFailure : (errorDescription) {},
  onConsentFormLoadSuccess : () {},
  onConsentFormLoadFailure : (errorDescription) {},
  onConsentFormDismissed : (errorDescription) {}
);
```

#### Google GDPR은 다음과 같은 스텝을 거칩니다.
    1. Google GDPR SDK에게 동의 팝업을 요청합니다.
    2. 동의 팝업 폼 로드를 요청합니다.
    3. GDPR 동의가 필요한지에 대해 확인하고 동의 팝업 폼을 사용자에게 보여줍니다.
    4. 동의 팝업 폼의 결과를 받습니다.

#### 1. 동의 팝업 요청
```cpp
gdprforGoogle.requestConsentInfoUpdate();
```

#### 2. 동의 팝업 폼 로드 요청
```cpp
// 1. 동의 요청이 완료된 이후 들어오는 콜백.
onConsentInfoUpdateSuccess : () {
  // 2. 동의 팝업 로드 가능 여부를 확인합니다.
  gdprforGoogle.isConsentFormAvailable().then((value) {
    // 3. 동의 팝업을 로드합니다.
    if (value) {
      gdprforGoogle.loadForm();
    }
  });
}
```

#### 3. GDPR 동의 필요 여부 확인 및 동의 팝업 폼 디스플레이
```cpp
// 1. 동의 팝업 로드가 완료된 이후 들어오는 콜백.
onConsentFormLoadSuccess: () {
  gdprforGoogle.getConsentStatus().then((consentStatus) {
    // 2. 동의가 필요한지에 대한 여부를 확인합니다 (동의가 필요한 상태)
    if (consentStatus == 1) {
      // 3. 동의가 필요하기 때문에 동의 팝업을 디스플레이 합니다.
      gdprforGoogle.showForm();
      print("ConsentStatusRequired");
    } else if (consentStatus == 0) { // 동의 요청이 들어오지 않은 상태입니다.
      print("ConsentStatusUnknown");
    } else if (consentStatus == 2) { // GDPR 동의가 필요 없는 상태입니다.
      print("ConsentStatusNotRequired");
    } else if (consentStatus == 3) { // GDPR 동의를 이미 받은 상태입니다.
      print("ConsentStatusObtained");
    }
  });
}

```

#### 4. 동의 팝업 폼 닫힘 확인
```cpp
// 사용자와의 상호작용이 끝난 후 Form이 닫혔음을 알리는 콜백.
onConsentFormDismissed: (errorDescription) {
  print("onConsentFormDismissed : " + errorDescription);
}
```

#### 요청 및 폼 로드 실패 콜백

```cpp
// 동의 팝업 요청 실패
onConsentInfoUpdateFailure: (errorDescription) {
    print("onConsentInfoUpdateFailure : " + errorDescription);
}
// 동의 팝업 폼 로드 실패
onConsentFormLoadFailure: (errorDescription) {
    print("onConsentFormLoadFailure : " + errorDescription);
}
```

#### 초기 디버깅 및 테스트 세팅
1. 위 세팅이 모두 완료된 이후,  GDPR for Google 팝업 요청을 실행하십시오
2. 다음과 같은 로그가 콘솔에 기록될 것입니다.
```cpp
iOS: <UMP SDK> To enable debug mode for this device, set: UMPDebugSettings.testDeviceIdentifiers = @[ @"테스트 디바이스 고유 ID" ];
AOS: UserMessagingPlatform: Use new ConsentDebugSettings.Builder().addTestDeviceHashedId("테스트 디바이스 해시 ID") to set this as a debug device.
```
3. 주어진 테스트 디바이스 고유 ID 혹은 테스트 디바이스 해시 ID를 삽입한 다음 코드를 초기 세팅에 포함시키십시오 <br>
· Future\<void> setDebug(String testDeviceId, bool isTestEurope)
```cpp
gdprforGoogle.setDebug("테스트 디바이스 고유 ID", true);
gdprforGoogle.reset(); //이전 결과값 초기화
```
