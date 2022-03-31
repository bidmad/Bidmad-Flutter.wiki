## Flutter Bidmad_Plugin 1.0.0 Migration Guide

-------

This document guides you how to update the Flutter bidmad_plugin from version 0.9.2 or lower to version 1.0.0.

Version 1.0.0 or above now supports the automated plugin registration.<br>
Because of the automated plugin registration support, the manual plugin registration codes must be removed for proper plugin support.
If you previously used Bidmad Plugin with version lower than 1.0.0, please follow the migration guide below.<br>

--------

### **_Android_**

1. Remove below syntax in build.gradle : app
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

2. Remove FlutterCommon and BinaryMessenger declared in MainActivity.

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

1.  <b>Delete</b> Podfile and Podfile.lock.<br>
    ![Bidmad-Migration-Guide-Flutter](https://i.imgur.com/L6h3gua.png)<br>
2.  <b>Delete</b> the registration codes in AppDelegate file, as below.<br>
    ![Bidmad-Migration-Guide-Flutter](https://i.imgur.com/UtJXmQv.png)<br>
3.  <b>Follow</b> the [import guide](https://github.com/bidmad/Bidmad-Flutter/blob/main/README_EN.md) in the section 2.1 ~ 2.3 below.<br>

