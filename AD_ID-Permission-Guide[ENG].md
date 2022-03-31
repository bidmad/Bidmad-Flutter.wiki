## AD_ID Permission Guide

Beginning in early 2022, apps targeting API 31 must declare the Google Play Services general permission below to obtain an ADID.<br>
For details of Goolge's policy, please refer to [here](https://support.google.com/googleplay/android-developer/answer/6048248?hl=en).

For smooth service provision, app owners are requested to update Bidmad Plugin to version 1.0.0 or higher.<br>
If you do not update the SDK, please declare the following permissions in AndroidManifest.xml.

```java
    <uses-permission android:name="com.google.android.gms.permission.AD_ID"/>
```

For some apps that should not be included in the above permission, it can be uninstalled through the code below.<br>
However, if ADID collection is not possible due to the code declaration, the service may not be provided smoothly, so please share the contents with ADOP in advance.

```java
    <uses-permission android:name="com.google.android.gms.permission.AD_ID" tools:node="remove"/>
```
