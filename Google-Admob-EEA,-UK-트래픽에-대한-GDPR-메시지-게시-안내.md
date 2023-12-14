# Google Admob EEA, UK 트래픽에 대한 GDPR 메시지 게시 안내

애드몹에서 24/1/16부로 EEA, UK에서 광고 트래픽이 발생하는 경우 Google에서 인증한 동의관리플랫폼(CMP)을 사용해야합니다.<br>
이를 준수하지 않는 경우 EEA, UK를 대상으로하는 광고 트래픽은 제한되어 수익이 감소할 수 있습니다.<br>

EEA, UK 광고 트래픽의 제한을 원하지 않는 경우 아래 절차를 진행 바랍니다.<br>

**Step0. Google GDPR 메시지 작성 안내 팝업 선택**<br>
**Step1. Google GDPR 메시지 생성 및 게시**<br>
**Step2. Google GDPR 동의 절차 구현 및 테스트**<br>
**Step3. Google GDPR 메시지 게시 취소**<br>
**Step4. Google GDPR 동의 절차가 구현된 새 버전을 스토어에 출시**<br>
**Step5. Google GDPR 메시지 다시 게시**<br>
**Step6. 마무리**<br>

------

### Step0. Google GDPR 메시지 작성 안내 팝업 선택

Admob에 로그인 시 GDPR 동의 메시지를 작성하라는 안내 팝업이 발생하는 경우 아래 스크린샷과 같이 선택 하세요.<br>

![팝업](https://imgur.com/UpXGBEA.png)

팝업이 발생하지 않았거나, 다른 선택지를 선택하셨다면 [개인 정보 보호 및 동의] > [동의 관리 솔루션 : 유럽 규졍] > [설정]으로 이동합니다.<br>
[설정]에서 [GDPR 메시지를 만들고 싶지 않습니다.]에 체크되어있다면 스크린샷과 같이 변경합니다.

![메시지 사용 설정](https://imgur.com/cfZOvUK.png) 

------

### Step1. Google GDPR 메시지 생성

1. Admob 대시보드에서 GDPR 메시지 만들기<br>
Admob에 로그이 후 좌측메뉴에서 [개인 정보 보호 및 동의] > [동의 관리 솔루션 : 유럽 규졍] > [만들기] > [메시지 만들기]로 이동하여 메시지 만들기를 시작합니다.

![메시지 메인](https://imgur.com/2eyQCwL.png)


2. 사용자 선택사항 옵션 설정<br>
메시지를 만드는데는 두 가지 필수 선택사항이 있습니다.<br>
사용자 선택사항의 [동의하지 않음] 항목은 그 중 하나이며, 스크린샷과 같이 [사용]으로 기본 설정해주시면 됩니다.

![메시지 생성 중](https://imgur.com/77tOoQk.png)

3. 메시지 게시 앱 선택<br>
두 가지 필수 선택사항 중 나머지 하나는 앱 선택입니다.<br>
[앱 선택] 버튼을 클릭하여 앱을 선택하고, 개인정보처리에 대한 URL을 기재합니다.<br>

![앱선택 및 개인정보 처리](https://imgur.com/aQbJYEv.png)

------

### Step2. GDPR 동의 절차 구현

1. Admob App ID 설정 여부 확인<br>
프로젝트 내 Admob App ID가 셋팅되어있는지 확인<br>
*Android는 프로젝트 내 AnroidManifest.xml의 com.google.android.gms.ads.APPLICATION_ID 값 셋팅 여부<br>
*iOS는 프로젝트 내 info.plist의 GADApplicationIdentifier값 셋팅 여부<br>
*Admob App ID 확인 방법 : https://github.com/bidmad/SDK/wiki/Find-your-app-key%5BKR%5D#app-id-from-admob-dashboard<br><br>

2. Google 동의 절차 구현<br>
Bidmad에는 현재 Google UMP가 포함되어 있습니다.<br>
현재 사용중이신 개발 플랫폼에 따라 가이드의 Google GDPR을 참고하여 동의 절차를 구현 바랍니다. <br><br>
Android 가이드 [이동](https://github.com/bidmad/Bidmad-Android/wiki/Android-GDPR-Guide-%5BKOR%5D)<br>
iOS 가이드 [이동](https://github.com/bidmad/Bidmad-iOS/wiki/iOS-GDPR-Guide-%5BKOR%5D)<br>
Flutter 가이드 [이동](https://github.com/bidmad/Bidmad-Flutter/wiki/%08Flutter-GDPR-Guide-%5BKOR%5D)<br>
Unity 가이드 [이동](https://github.com/bidmad/Bidmad-Unity/wiki/Unity-GDPR-Guide-%5BKOR%5D)<br>
Cocos2dx 가이드 [이동](https://github.com/bidmad/Bidmad-Cocos2dx/wiki/Cocos2dx-GDPR-Guide-%5BKOR%5D)<br>
Unreal 가이드 [이동](https://github.com/bidmad/Bidmad-Unreal/wiki/Unreal-GDPR-Guide-%5BKOR%5D)<br>

------

### Step3. Google GDPR 메시지 게시 취소
Step2에서 앱에 정상적으로 팝업이 발생하는 것을 확인하셨다면, 생성한 메시지를 일시적으로 게시 취소합니다.

![게시 취소](https://imgur.com/Uc0oLqA.png)

------

### Step4. Google GDPR 동의 절차가 구현된 새 버전을 스토어에 출시
GDPR 동의 절차 기능이 적용된 새 버전을 스토어에 출시합니다.

------

### Step5. Google GDPR 메시지 다시 게시
앱이 출시되고 난 이후 24/1/16일에 GDPR 메시지를 다시 게시합니다.

------

### Step5. Google GDPR 메시지 다시 게시
메시지 게시 후 동의 메시지 관리 메뉴에서 정상적으로 요청이 발생하는지 확인합니다.

![메시지 동작 결과](https://imgur.com/NVHcKPs.png)