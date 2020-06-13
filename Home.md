# システム構成

## PAL APP version 1.0.2
https://mono-wireless.com/jp/products/TWE-APPS/App_pal/download.html

## センサー　環境センサーパル　AMBIENT SENSE PAL
https://mono-wireless.com/jp/products/twelite-pal/sense/amb-pal.html

## 親機、中継機　MONO Stick RED

USB接続で使う Twelite. 親機(Parent)、中継機(Router) 用のソフトウェアを書き込んで使用する。

https://mono-wireless.com/jp/products/MoNoStick/index.html

### MONOSTICK への書き込み用ツール

https://mono-wireless.com/jp/products/TWE-APPS/LiteProg/index.html
TWE-Programmer_0_3_7_5.zip をダウンロード  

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

