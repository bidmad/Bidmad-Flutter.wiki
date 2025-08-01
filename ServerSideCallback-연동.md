## Server-Side-Callback
Reward에 대한 결과 처리를 서버에서 하고자 하는 경우 아래 가이드에 따라 SSC를 활성화 하세요.<br>

> [!NOTE] 
> **서버 연동**
> 1) Reward Callbac을 받을 서버를 아래 문서를 참고하여 구현합니다.<br>
> *[Server 통신 규격 문서](https://docs.google.com/document/d/1sJVrtC-Py6nwECzLLqvp7GdLVYVI1VARkhf6_gaaOrA/edit?tab=t.0#heading=h.c0rc0vvwgf21)
> 2) 구현된 API 엔드포인트를 Techlabs 운영팀에 전달합니다.

> [!NOTE]
> **클라이언트 연동**
> 1) 앱에서 **Bidmad Plugin 1.11.7 이상 버전**을 연동하여 보상형 광고를 구현합니다.
> 2) 보상형 광고 요청(Load) 전 BidamdCommon의 setUseServerSideCallback(true)를 호출합니다.
> 3) 보상형 광고 요청(Load) 전 BidamdCommon의 setCUID("암호화된 유저 아이디")를 호출합니다.

> [!WARNING] 
> **검증**
> 1) 클라이언트에 구현된 보상형 광고를 송출합니다.
> 2) 리워드 획득 후 엔드포인트를 통해 데이터가 수신되는지 확인합니다.
> 3) 수신된 데이터 내 user_id를 통해 유저에게 리워드가 지급되는지 확인합니다.
-------

### 클라이언트 예제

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
        common.setCUID("Encrypted UserID"); //CUID 전달
      } else {
        reward.setAdInfo("YOUR ANDROID ZONEID");
        common.setCUID("Encrypted UserID"); //CUID 전달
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