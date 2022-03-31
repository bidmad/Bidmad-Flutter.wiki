## AD_ID Permission Guide

2022년 초부터 API 31을 타겟하는 앱은 아래 Google Play 서비스 일반 권한을 선언해야 ADID를 얻을 수 있습니다.<br>
Goolge의 정책의 상세 내용은 [이곳](https://support.google.com/googleplay/android-developer/answer/6048248?hl=ko)을 참고 바랍니다.

원활한 서비스 제공을 위해 앱 보유사에서는 Bidmad Plugin를 1.0.0 이상의 버전으로 업데이트 바랍니다.<br>
SDK 업데이트를 하지 않는 경우에는 AndroidManifest.xml에 아래 권한을 선언 바랍니다.

```java
    <uses-permission android:name="com.google.android.gms.permission.AD_ID"/>
```

위 권한이 포함되면 안되는 일부 앱의 경우 아래 코드를 통해 제거가 가능합니다.<br>
다만, 해당 코드 선언으로 인해 ADID 수집이 불가할 경우 서비스 제공이 원활하지 않을 수 있어 사전에 ADOP로 내용 공유를 부탁 드립니다.

```java
    <uses-permission android:name="com.google.android.gms.permission.AD_ID" tools:node="remove"/>
```
