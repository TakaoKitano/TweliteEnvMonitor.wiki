# システム構成


## 子機センサー　環境センサーパル　AMBIENT SENSE PAL

通信モジュール、センサー素子、電池ソケット、ケースなどがあらかじめ用意されているので、購入してすぐに使うことが出来る。

https://mono-wireless.com/jp/products/twelite-pal/sense/amb-pal.html

数年前はこういう製品は用意されていなかったので、Twelite DIP, センサー素子、電池ソケット、ケースなどを自分で用意して組み立てないといけなかった。どのサイズのケースが良いかタカチの製品を秋葉原で各種買い込んで試したりした。温度センサーとして ADT7410 を秋月で買って I2C 接続したら、twelite のファームウェアが one shot mode の動作に対応してなくて、泣きながらソースコード変更してビルドした。電池ケース買ってきて 単三電池だと動くのに、CR2032 接続したら動かなくて悩んだ。こういう場合はキャパシタかまさないといけないことを学んだ。

### 子機用ソフトウェア

購入時に書き込まれているので古いバージョンのものを購入しない限り、書き換える必要はない。

https://mono-wireless.com/jp/products/TWE-APPS/App_pal/download.html
https://mono-wireless.com/jp/products/TWE-APPS/App_pal/firmware/App_PAL_bin_1_0_2.zip

書き換えを行う場合は、USB接続のライターが必要。
https://mono-wireless.com/jp/products/TWE-LITE-R/twelite-r1/index.html

## 親機、中継機　MONO Stick RED

USB接続で使う Twelite. 親機(Parent)、中継機(Router) 用のソフトウェアを書き込んで使用する。

https://mono-wireless.com/jp/products/MoNoStick/index.html

### MONOSTICK への書き込み用ツール

https://mono-wireless.com/jp/products/TWE-APPS/LiteProg/index.html
TWE-Programmer_0_3_7_5.zip をダウンロード  

![](https://raw.githubusercontent.com/wiki/TakaoKitano/TweliteEnvMonitor.wiki/images/twelite_programer.png)

### 親機、中継機のソフトウェア

https://mono-wireless.com/jp/products/TWE-APPS/App_pal/download.html 

こちらのページから v1.0.2 （2019-10-4）をダウンロード

https://mono-wireless.com/jp/products/TWE-APPS/App_pal/firmware/App_PAL_bin_1_0_2.zip

### 親機、中継機の設定

親機として使う MONOSTICK を PC に接続して、ターミナルソフトでアクセス。+++ をゆっくり入力してインタラクティブモードへ入る。
 
```
--- CONFIG/App_PAL V1-00-2/SID=0x82015514/LID=0x00 ---
 a: set Application ID (0x67726305)
 c: set Channels (15)
 x: set Tx Power (3)
 b: set UART baud (38400)
 B: set UART option (8N1)
 k: set Enc Key (0xA5A5A5A5)
 o: set Option Bits (0x00000001)
```

## ホストマシン

親機の MONOSTICK と USB接続するホストマシン。RaspberryPi3 Linux

[setup-raspberrypi3-model-B](setup-raspberrypi3-model-B)

## クラウド データ可視化、保存

https://ambidata.io/

