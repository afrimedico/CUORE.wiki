
# Subsystems

## CUORE app
Mobile app.

## Google Sheets
Master data.

## Twillio
SMS

## Firebase Functions
from SMS.

## SalesForce
Master data.

# Send SMS
## Memo

4/22 hirano

アプリからTwilioを使ってSMSを送れると思っていたが、勘違いだったようだ。
TwilioAPIを使うとHTTPになってしまうようだ。
受信はTwilioで問題なさそう。
なので、Androidが直接持っているSMS機能を使ってSMSを送信し、Twilioで受信してFunctionsで受ける、という形を実現する。
SMS機能を使うプラグインがまだ見当たらないので、まずは素のAndroidアプリで試した。
問題なく動いた。
これを自分でプラグイン化しないといけないかもしれない。

# CUORE Module

## Module structure

Start from main.dart.

- screen: Screen manager.
- repository: DB manager.
- profile: Account manager.
- sl: common library.

## home.dart

- HomeScreen: Main screen.


