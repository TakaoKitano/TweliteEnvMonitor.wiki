# Ambient 設定

データの保存、可視化に用いる Ambient (https://ambidata.io/) の設定についてのページです

## チャンネルとそのチャンネルのデータスロット（データー１～データー８）

Ambient のデータの基本はチャンネルです。Ambient の無料ユーザーは、最大8個までのチャンネルを作成して使うことができます。
ひとつのチャンネルには、最大8種類のデータを登録することができます。Ambient では、それらをデーター１からデーター８と呼んでいます。
また、チャンネルのデータに対して、最大８個のチャートを作成することができます。TweliteEnvMonitor システムでは8個のチャンネルを登録、それぞれ次のように使っています。下記の表では、どのチャンネルに、どのようなデータをアップロードしているかを示しています。

|  channel ID  |  22377  |
| ---- | ---- |
|  data 1  |  51AB temperature  |
|  data 2  |  226F temperature  |
|  data 3  |  512B temperature  |
|  data 4  |  4CE2 temperature  |
|  data 5  |  4BFC temperature  |
|  data 6  |  4B67 temperature  |

|  channel ID  |  22395  |
| ---- | ---- |
|  data 1  |  51AB humidity  |
|  data 2  |  226F humidity  |
|  data 3  |  512B humidity  |
|  data 4  |  4CE2 humidity  |
|  data 5  |  4BFC humidity  |
|  data 6  |  4B67 humidity  |

|  channel ID  |  22396  |
| ---- | ---- |
|  data 1  |  51AB temperature  |
|  data 2  |  51AB humidity  |
|  data 3  |  51AB battery  |
|  data 4  |  51AB signal  |

|  channel ID  |  22397  |
| ---- | ---- |
|  data 1  |  226F temperature  |
|  data 2  |  226F humidity  |
|  data 3  |  226F battery  |
|  data 4  |  226F signal  |

|  channel ID  |  22398  |
| ---- | ---- |
|  data 1  |  512B temperature  |
|  data 2  |  512B humidity  |
|  data 3  |  512B battery  |
|  data 4  |  512B  signal  |

|  channel ID  |  22399 |
| ---- | ---- |
|  data 1  |  4CE2 temperature  |
|  data 2  |  4CE2 humidity  |
|  data 3  |  4CE2 battery  |
|  data 4  |  4CE2  signal  |

|  channel ID  |  22400|
| ---- | ---- |
|  data 1  |  4BFC temperature  |
|  data 2  |  4BFC humidity  |
|  data 3  |  4BFC battery  |
|  data 4  |  4BFC  signal  |

|  channel ID  |  22401|
| ---- | ---- |
|  data 1  |  4B67 temperature  |
|  data 2  |  4B67 humidity  |
|  data 3  |  4B67 battery  |
|  data 4  |  4B67  signal  |

Ambient へデータのアップロードを行う TweliteEnvMonitor のスクリプト内の内部的なデータ構造は次のようになっています。
```
[
  {
    "title":"temperature",
    "channelid":"22377",
    "data":{
          "d1": {"node":"51AB", "type":"temperature"},
          "d2": {"node":"226F", "type":"temperature"},
          "d3": {"node":"512B", "type":"temperature"},
          "d4": {"node":"4CE2", "type":"temperature"},
          "d5": {"node":"4BFC", "type":"temperature"},
          "d6": {"node":"4B67", "type":"temperature"}
    }
  },
  {
    "title":"humidity",
    "channelid":"22395",
    "data":{
          "d1": {"node":"51AB", "type":"humidity"},
          "d2": {"node":"226F", "type":"humidity"},
          "d3": {"node":"512B", "type":"humidity"},
          "d4": {"node":"4CE2", "type":"humidity"},
          "d5": {"node":"4BFC", "type":"humidity"},
          "d6": {"node":"4B67", "type":"humidity"}
    }
  },
  {
    "title":"51AB",
    "channelid":"22396",
    "data":{
          "d1": {"node":"51AB", "type":"temperature"},
          "d2": {"node":"51AB", "type":"humidity"},
          "d3": {"node":"51AB", "type":"battery"},
          "d4": {"node":"51AB", "type":"signal"}
    }
  },
  {
    "title":"226F",
    "channelid":"22397",
    "data":{
          "d1": {"node":"226F", "type":"temperature"},
          "d2": {"node":"226F", "type":"humidity"},
          "d3": {"node":"226F", "type":"battery"},
          "d4": {"node":"226F", "type":"signal"}
    }
  },
  {
    "title":"512B",
    "channelid":"22398",
    "data":{
          "d1": {"node":"512B", "type":"temperature"},
          "d2": {"node":"512B", "type":"humidity"},
          "d3": {"node":"512B", "type":"battery"},
          "d4": {"node":"512B", "type":"signal"}
    }
  },
  {
    "title":"4CE2",
    "channelid":"22399",
    "data":{
          "d1": {"node":"4CE2", "type":"temperature"},
          "d2": {"node":"4CE2", "type":"humidity"},
          "d3": {"node":"4CE2", "type":"battery"},
          "d4": {"node":"4CE2", "type":"signal"}
    }
  },
  {
    "title":"4BFC",
    "channelid":"22400",
    "data":{
          "d1": {"node":"4BFC", "type":"temperature"},
          "d2": {"node":"4BFC", "type":"humidity"},
          "d3": {"node":"4BFC", "type":"battery"},
          "d4": {"node":"4BFC", "type":"signal"}
    }
  },
  {
    "title":"4B67",
    "channelid":"22401",
    "data":{
          "d1": {"node":"4CE2", "type":"temperature"},
          "d2": {"node":"4CE2", "type":"humidity"},
          "d3": {"node":"4CE2", "type":"battery"},
          "d4": {"node":"4CE2", "type":"signal"}
    }
  }
]
```

## チャンネル名の変更

Ambient にログインします。
Myチャンネルをクリックして表示されるページでは、チャンネルの一覧が表示されます。一番上に表示されている チャンネルID 22401 には仮の名前「4B67」がついています。これはセンサー子機の ID 4B67 からのセンサー出力のチャンネルであることを示していますが、設置個所に応じて分かりやすい名前をつけることを推奨します。チャンネル名をクリックして表示されるチャンネル表示のページの右上の歯車アイコンをクリックして、チャンネル設定画面を開いてください。「現在地の取得に失敗しました」というダイアログが表示されますが、気にする必要はありません。
チャンネル名 4B67 のところを自由に変えてください。また説明の欄にもなんでも入力して構いません。このチャンネルでは個別のデバイスノードからの出力のみを取り扱うようにしているので、データー１からデーター４の温度・湿度・バッテリー電圧・電波強度のデータをアップロードしています。データ５からデーター8はつかっていません（データのアップロードを行っていません）

データー５からデーター８は使っていないので、「他のセンサーデバイスノードのデータをデータ５からデータ８にアサインして使えば、チャンネルを節約」することはできます。将来的にセンサーを増やす場合はそうするのがいいのかもしれませんが、当面は一つのチャンネルに一つのセンサーデバイスノードのデータということで、シンプルに使うのが良いと考えます。

https://ambidata.io/ch/channels.html　（ログインしていない場合はチャンネル一覧は表示されません）

チャンネル設定画面、およびチャート設定画面で表示されるページで設定することが可能な欄は、基本的に全てどのように変更しても構いません。適当に試してみて、気に入らなければいつでも戻すことが可能です。

## データのダウンロード

チャンネル画面の右上のアイコンから、データをダウンロードすることができます。ダウンロードしたデータは  CSVフォーマットなので、Microsoft Excel で開くことができます。Excel 内でチャートに変換して表示することも可能です。



