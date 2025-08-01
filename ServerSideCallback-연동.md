## Server-Side-Callback
Reward에 대한 결과 처리를 서버에서 하고자 하는 경우 아래 가이드에 따라 SSC를 활성화 하세요.<br>
*Server-Side-Callback은 1.11.7 이상 버전에서 동작합니다.

-------
1) Reward Callbac을 받을 서버를 아래 문서를 참고하여 구현합니다.<br>
*[Server 통신 규격 문서](https://docs.google.com/document/d/1sJVrtC-Py6nwECzLLqvp7GdLVYVI1VARkhf6_gaaOrA/edit?tab=t.0#heading=h.c0rc0vvwgf21)
2) 앱에서 Bidmad Plugin 1.11.7 이상 버전을 연동하여 보상형 광고를 구현합니다.
3) 보상형 광고 요청(Load) 전 BidamdCommon의 setUseServerSideCallback(true)를 호출합니다.
4) 보상형 광고 요청(Load) 전 BidamdCommon의 setCUID("암호화된 유저 아이디")를 호출합니다.
-------

### 예제

```dart
class BidmadRewardSample {
  late FlutterBaseReward reward;
  FlutterBidmadCommon common = FlutterBidmadCommon();
  TextEditingController textView = TextEditingController();

  BidmadRewardSample() {
    common.setUseServerSideCallback(true); //Server-Side-Callback 활성화
    common.initRewardChannel().then((value) {
      String _channelNm = value;
      reward = FlutterBaseReward(channelName: _channelNm);

      if (foundation.defaultTargetPlatform == foundation.TargetPlatform.iOS) {
        reward.setAdInfo("YOUR IOS ZONEID");
        common.setCUID(""); //CUID 전달
      } else {
        reward.setAdInfo("YOUR ANDROID ZONEID");
        common.setCUID("Kenneth Flutter AOS"); //CUID 전달
      }

      reward.setCallbackListener(
        onLoadAd: (BidmadInfo? info) {
          print("reward onLoadAd : ");
          textView.text = "onLoadAd";
        }, onShowAd: (BidmadInfo? info) {
          print("reward onShowAd : ");
          textView.text = "onShowAd";
        }, onCompleteAd: (BidmadInfo? info) {
          print("reward onCompleteAd : ");
          textView.text = "onCompleteAd";
        }, onSkipAd: (BidmadInfo? info) {
          print("reward onSkipAd : ");
          textView.text = "onSkipAd";
        }, onCloseAd: (BidmadInfo? info) {
          print("reward onCloseAd : ");
          textView.text = "onCloseAd";
        }, onClickAd: (BidmadInfo? info) {
          print("reward onClickAd : ");
          textView.text = "onClickAd";
        }, onFailAd: (String error) {
          print("reward onFailAd : " + error);
          textView.text = "onFailAd";
        }
      );
    });
  }
```