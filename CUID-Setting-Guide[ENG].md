## CUID Setting

CUID is a unique user identifier set by the app owner.<br>
Pass your CUID to Bidmad for better data accuracy and targeting.

-------

### Precautions when sending CUID

To protect the privacy of app users, configure CUIDs to exclude information that can directly identify users.<br>
You must not include email address, name, phone number, or Social Security number.

Also, it is recommended to use hashing of SHA256 or higher when configuring the CUID to be sent to Bidmad.

-------

### Development

Configure the CUID before calling the load function and set it through the setCUID function.<br>
setCUID is provided in each ad type class. For details, check [Reference](https://github.com/bidmad/Bidmad-Unity/blob/master/README-EN.md#4-Plugin-Function).

- Example

```cpp
   ...
   reward = FlutterBaseReward(
       channelName: _channelNm
   );
   ...

   var bytes = utf8.encode("CUIDTEXT");
   var digest = sha256.convert(bytes);

   reward.setCUID(digest.toString());
```