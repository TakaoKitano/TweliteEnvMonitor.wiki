# setup raspberrypi

MONOSTICK を挿して、子機センサーからの温度・湿度情報を集約、クラウドへアップロードするためのホストマシン。
Linux であればほぼなんでも構わないが、24時間常時起動が必要なので、イニシャルコスト・ランニングコスト、情報の得やすさを考えると raspberry pi が最適の選択となる。

## SD card 作成

デフォルトで GUI を含まない、Raspberry Pi OS (32-bit) Lite　Minimal image based on Debian Buster を SD カードにコピーする。最小で 4GBのカードでいいが、長期的にログが蓄積されていくことを考えて 32GB のカードを選択。Win32DiskImager は起動時に最初に見つけた外付けドライブがデフォルトの書き込み先になっているので、注意が必要。

[https://www.raspberrypi.org/downloads/raspberry-pi-os/](https://www.raspberrypi.org/downloads/raspberry-pi-os/)

![Win32DiskImager](https://github.com/TakaoKitano/TweliteEnvMonitor/wiki/images/Win32DiskImager.png)

## step by step setup

負荷的に最新モデルは不要なので、Raspberry Pi 3 Model B+ 1GB memory を採用。ただし今回の実装では Wifi, Bluetooth は使わない。（無線だとトラブルの際の切り分けが面倒）

* SD card
* USB keyboard
* LAN cable (DHCPサーバー環境のルーターに接続）
* HDMI display
* 電源

を接続して、起動。

USB-UART 変換ケーブルがある場合は、https://github.com/TakaoKitano/TweliteEnvMonitor/wiki/setup-raspberrypi を参照してシリアルコンソールを接続

## ssh

HDMI display, keyboard 無しでゆくために、真っ先に SSH を設定する。username pi, 初期パスワード raspberry でログインしたら、sudo raspi-config で、Interfacing Options -> SSH で SSH を enable に設定 ifconfig でアドレスを確認しておく

## パスワード変更

LAN経由でログイン可能になったので、セキュリティ確保のため、パスワードを変更しておく。
ssh client でログイン。passwd コマンドでパスワードを変更。 (k...2..0) 

## ssh public key 設定, private git アクセス用の id_rsa をコピー

.ssh/authorized_keys に public key を設定。パーミッションの設定をたまにうっかりする。

```
pi@raspberrypi:~ $ ls -la .ssh
total 12
drwx------ 2 pi pi 4096 Jun 10 08:37 .
drwxr-xr-x 4 pi pi 4096 Jun 10 08:37 ..
-rw------- 1 pi pi  393 Jun 10 08:36 authorized_keys
-rw------- 1 pi pi 3243 Jun 13 12:14 id_rsa
```

手元の id_rsa を使ってログインできるかどうか確認する。これでログインできれば、これ以降はUSBキーボード、ディスプレイが不要になる。

## ホスト名の変更

デフォルトのホスト名 raspberrypi はちょっと長い、名前がぶつかるとヤダということで、変更。
```
$ sudo raspi-config
```
Network Options -> Hostname で rp に変更。/etc/host, /etc/hostname が変わっていることを確認。いったんリブート。これ以降 rp.local でアクセスできるようになる。

## locale, timezone 変更

sudo raspi-config -> Localisation Options で表示されるメニューを全て変更. locale の変更のあとリブートして変更を確認。
```
locale: en_US.UFT-8 （この変更は少し時間がかかる）
timezone: Asia/Tokyo
keyboard layout: English (US)
```
## tmpfs 設定

SD カードへの書き込みを減らすために、/tmp, /var/tmp を tmpfs にする。/var/log はどうするか悩むが、トラブルシューティングの際にログが消えるのは面倒なので tmpfs 化はやめておく。

/etc/fstab に以下を追加してリブート。リブート後に df コマンドで確認。
```
tmpfs  /tmp           tmpfs defaults,size=32m,noatime,mode=1777 0 0
tmpfs  /var/tmp       tmpfs defaults,size=32m,noatime,mode=1777 0 0
```
## git 設定

MONOSTICK からデータを読んで、クラウドへアップロードするスクリプトを github から取得するため、git が必要。
python3-serial もこのタイミングで取得しておく。

```
sudo apt-get update
sudo apt-get install -y git
sudo apt-get install -y vim
```

## 制御スクリプトで使うライブラリをインストール

* python3-serial : シリアルポートアクセス (MONOSTICK 接続）
* python3-rpi.gpio : シャットダウンボタン制御の GPIO アクセスのため

```
sudo apt-get install -y python3-serial
sudo apt-get install -y python3-rpi.gpio
```

## スクリプト設定

### github からスクリプトを取得、private git から channels.json を取得
```
$ cd /home/pi
$ git clone https://github.com/TakaoKitano/TweliteEnvMonitor.git
$ cd TweliteEnvMonitor 
$ git clone git@github.com:TakaoKitano/TweliteEnvMonitorConfiguration.git config
```

### systemd 設定ファイル

システム起動時にスクリプトが自動的に起動するように systemd 設定を行っておく
register_services.sh というスクリプトを実行する。

```
$ cd TweliteEnvMonitor/service
$ cat register_services.sh
#!/bin/bash
set -x
cd /etc/systemd/system
sudo ln -sf /home/pi/TweliteEnvMonitor/service/env_monitor.service
sudo ln -sf /home/pi/TweliteEnvMonitor/service/http_server.service
sudo ln -sf /home/pi/TweliteEnvMonitor/service/shutdown_button.service
sudo systemctl enable env_monitor.service
sudo systemctl enable http_server.service
sudo systemctl enable shutdown_button.service
$ ./register_services.sh
```
register_services.sh の実行結果は次のようになる。

```
+ cd /etc/systemd/system
+ sudo ln -sf /home/pi/TweliteEnvMonitor/service/env_monitor.service
+ sudo ln -sf /home/pi/TweliteEnvMonitor/service/http_server.service
+ sudo ln -sf /home/pi/TweliteEnvMonitor/service/shutdown_button.service
+ sudo systemctl enable env_monitor.service
Removed /etc/systemd/system/multi-user.target.wants/env_monitor.service.
Created symlink /etc/systemd/system/multi-user.target.wants/env_monitor.service → /home/pi/TweliteEnvMonitor/service/env_monitor.service.
+ sudo systemctl enable http_server.service
Removed /etc/systemd/system/multi-user.target.wants/http_server.service.
Created symlink /etc/systemd/system/multi-user.target.wants/http_server.service → /home/pi/TweliteEnvMonitor/service/http_server.service.
+ sudo systemctl enable shutdown_button.service
Created symlink /etc/systemd/system/multi-user.target.wants/shutdown_button.service → /home/pi/TweliteEnvMonitor/service/shutdown_button.service.
```

### ambient.io へのデータアップロードスクリプト
12分に一度起動するように設定。
アップロードしたデータは https://ambidata.io/ch/channel.html?id=チャンネルID でみることが出来る

```
$ crontab -e 
0,12,24,36,48 * * * * /home/pi/TweliteEnvMonitor/pubambient.py >/dev/null 2>&1
```

## syslog への書き込みを減らす

しばらく動かしてみて、うまくいっているようならば、RULES 以降の kern 以外のログは全部消す！

```
$ sudo vi /etc/rsyslog.conf
$ cat /etc/rsyslog.conf

###############
#### RULES ####
###############

#
# First some standard log files.  Log by facility.
#
#auth,authpriv.*                 /var/log/auth.log　　＜＝コメントアウト
#*.*;auth,authpriv.none          -/var/log/syslog　　　＜＝コメントアウト
#cron.*                         /var/log/cron.log　　＜＝コメントアウト
#daemon.*                       -/var/log/daemon.log　＜＝コメントアウト
kern.*                          -/var/log/kern.log
#lpr.*                          -/var/log/lpr.log　　＜＝コメントアウト
#mail.*                         -/var/log/mail.log　＜＝コメントアウト
#user.*                         -/var/log/user.log　＜＝コメントアウト

#
# Logging for the mail system.  Split it up so that
# it is easy to write scripts to parse these files.
#
#mail.info                      -/var/log/mail.info　＜＝コメントアウト
#mail.warn                      -/var/log/mail.warn　＜＝コメントアウト
#mail.err                       /var/log/mail.err　　＜＝コメントアウト
```



