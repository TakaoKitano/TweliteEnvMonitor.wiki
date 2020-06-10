raspberry pi zero が手元に余っていたので、keyboard, display 無しでセットアップ

## sd image

2020-05-27-raspios-buster-lite-armhf.img を SD へコピー

## /boot/cmdline.txt, /boot/config.txt を変更 (sd image を準備したホストマシンにて）

* /boot/cmdline.txt に console=serial0,115200 があることを確認
* /boot/config.txt に次の行を追加 (bluetooth を無効にして、シリアルターミナルを有効にする

```
enable_uart=1
dtoverlay=miniuart-bt
```
## USB - uart ケーブルを接続

pi-zero GPIO の 6(GND), 8(TxD), 10(RxD) に、それぞれ、USB-UART 変換ケーブルの GROUND, RxD, TxD を接続する。要はクロス接続を行う。まともな USB-UART 変換ケーブルには接続ピンのどれが Txなのか Rx なのか明記してあるはずだが、いい加減なものには書いてないかも。その場合はなんとか調べる。手元の安い中国製の PL2303変換ケーブルだと、black：ground, red: vcc, white:RxD, green: Txd だった。  

## microSD, 電源、USBシリアル変換ケーブル(115200, 8bit none parity)を接続して起動

起動したら、pi/raspberry でログインして、無線LAN クライアントの設定を行う
```
pi@raspberrypi:~$ wpa_passphrase myssid mypassphrase
network={
        ssid="myssid"
        #psk="mypassphrase"
        psk=15d00a7bda49b4db6f7b94b8baerasf448c8825777d7f9b8b00024246981ca97b4e0
}
```
で表示された内容を /etc/wpa_supplicant/wpa_supplicant.conf に追加する myssid, mypassphrase は case-sensible な本物に置き換える
```
pi@raspberrypi:~$ sudo vi /etc/wpa_supplicant/wpa_supplicant.conf 
```

* sudo raspi-config -> Interfacing Options -> ssh で ssh を enable
* /home/pi/.ssh/authorized_keys 作成。パーミッションを変更
* sudo raspi-config -> Network で hostname 設定、リブート







