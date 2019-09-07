# Discord-UsageBot

## これはなに
Discordにシステム状況を共有できるBot
Embedでの応答型、Now Playingを使用した常時表示型の二つ

## どんなかんじ
こんなかんじ

![UsageBot Embed Image](http://nuiru.com/res/usagebot_image_001.png)

![UsageBot Now Playing Image](http://nuiru.com/res/usagebot_image_002.png)

## 導入方法
1. とりあえずダウンロードします

![UsageBot Now Playing Image](http://nuiru.com/res/usagebot_image_003.png)

2. 解凍して中の"bottoken"と"command"を設定します。
e.g. 

`module.exports = {`

  `"bottoken": "LKQDfkPsJbSytKjzwixMFcbiM.StRSxz.mJebmAXJFzLr5Qy44R6WNtCag4",//ここにトークン`

  `"command": "/systemutilization"//ここに表示するときに実行するコマンド`

`}`

※Token偽物だから適当に差し替えてね

3.解凍したディレクトリで`npm install`を実行

4.`node bot.js`で起動

## 質問など
[Twitter](https://twitter.com/nuilpointer)にどうぞ