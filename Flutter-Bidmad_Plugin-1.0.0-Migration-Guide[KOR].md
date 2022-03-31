## Flutter Bidmad_Plugin 1.0.0 Migration Guide

-------

이 문서는 Flutter bidmad_plugin을 버전 0.9.2 이하에서 버전 1.0.0으로 업데이트하는 방법을 안내합니다.

버전 1.0.0 이상에서는 자동 플러그인 등록을 지원하게 되어 1.0.0 미만의 버전에서 사용하던 수동 플러그인 등록 코드를 제거해야 합니다.<br>
이전에 1.0.0 미만 버전의 Bidmad Plugin을 사용한 적이 있다면 아래 마이그레이션 가이드를 따라 진행하세요.<br>

--------

### **_Android_**

1. build.gradle(app)에서 아래 구문 제거합니다.
   ```java
   repositories {
        google()
        jcenter()
        maven { url "http://devrepo.kakao.com:8088/nexus/content/groups/public/" } //Adfit
        maven {
            url "s3://repo.cauly.net/releases"
            credentials(AwsCredentials) {
                accessKey "AKIAWRZUK5MFKYVSUOLB"
                secretKey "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"
            }
        } //Cauly
        maven { url "https://bidmad-sdk.s3.amazonaws.com/" } //bidmad
        maven { url "https://sdk.tapjoy.com/" } //Tapjoy
        maven { url "https://artifact.bytedance.com/repository/pangle" } //Pangle
        maven { url "https://jitpack.io" } //Adpie
    }

    dependencies {
        implementation 'com.adop.sdk:bidmad-androidx:1.14.2'
    }
    
   ```

2. MainActivity에 선언된 FlutterCommon 및 BinaryMessenger를 제거합니다.

   *version 0.9.2 or lower MainActivity Settings
   ```
    class MainActivity: FlutterActivity() {
        private var binaryMessenger: BinaryMessenger? = null //Removed when migrating to version 1.0.0.
        private var common : FlutterCommon? = null //Removed when migrating to version 1.0.0.

        override fun configureFlutterEngine(@NonNull flutterEngine: FlutterEngine) {
            GeneratedPluginRegistrant.registerWith(flutterEngine);

            binaryMessenger = flutterEngine.dartExecutor.binaryMessenger //Removed when migrating to version 1.0.0.

            common = FlutterCommon(this, flutterEngine) //Removed when migrating to version 1.0.0.
            common!!.initChannel(binaryMessenger) //Removed when migrating to version 1.0.0.
        }
    }
   ```
----

### **_iOS_**

1.  Podfile 및 Podfile.lock 파일을 <b>제거</b>합니다.<br>
    ![Bidmad-Migration-Guide-Flutter](https://i.imgur.com/L6h3gua.png)<br>
2.  아래와 같이 AppDelegate 파일에서 등록 코드를 <b>삭제</b>합니다.<br>
    ![Bidmad-Migration-Guide-Flutter](https://i.imgur.com/UtJXmQv.png)<br>
3.  [Import guide](https://github.com/bidmad/Bidmad-Flutter/blob/main/README.md)의 섹션 2.1 ~ 2.3을 <b>따라 진행</b>합니다.<br>

