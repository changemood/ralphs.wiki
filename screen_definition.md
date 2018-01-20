# 画面定義書

webアプリ版の画面定義書。スマホアプリ版を作る際は、別途レイアウトを考える必要あり。

## ログイン画面

TODO

## メイン画面

最低限必要な要素は以下表の通り。

| モデル名 | 用途 |
|:---:|:---|
|Board |Cardの配置や他のCardとの関係を視覚的に表現する。橋渡しもこの画面で行う。 |
|Stack |最上位Cardの一覧を表示する。あるCardをクリックすると、Board上のそのCardの場所に移動する。 |
|編集画面 |ある1枚のCardのtitleまたはbodyの編集を行う。 |

* 最上位カードの一覧
* 橋渡しや移動を行うためのスペース("Space", "Board"とか)
* カードの編集画面
だと考えている。

### カード作成

<img src="https://github.com/changemood/Ralphs/wiki/images/screen_definition_1_create_card.png" width="1500px">

* 左下のボタンをクリックすると（あるいはBoardにドラッグしてくる）、新たなカードが作成される
* もっといけてるアイコンにしたい
* ちなみに、カードを左方向に展開するか、下方向に展開するかは議論の余地あり

### カードの編集

<img src="https://github.com/changemood/Ralphs/wiki/images/screen_definition_2_edit.png" width="1500px">

### カードとカードの橋渡し

<img src="https://github.com/changemood/Ralphs/wiki/images/screen_definition_3_bridge.png" width="1500px">