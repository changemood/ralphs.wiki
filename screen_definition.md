# 画面定義書

webアプリ版の画面定義書。スマホアプリ版を作る際は、別途レイアウトを考える必要あり。

## 画面遷移



## ログイン画面

TODO

## メイン画面

最低限必要な要素は以下表の通り。

| モデル | 用途 |
|:---:|:---|
|Board |Cardの配置や他のCardとの関係を視覚的に表現する。橋渡しもこの画面で行う。 |
|Stack |最上位Cardの一覧を表示する。あるCardをクリックすると、Board上のそのCardの場所に移動する。 1枚のBoard上でCardが乱立すると、画面上に収まりきらず、編集したいCardにたどり着くのが面倒になるため。ナビゲーター。|
|編集画面 |ある1枚のCardのtitleまたはbodyの編集を行う。 |

### ボード一覧

<img src="https://github.com/changemood/Ralphs/wiki/images/screen_definition_0_list_boards.png" width="1500px">

### カード作成

<img src="https://github.com/changemood/Ralphs/wiki/images/screen_definition_1_create_card.png" width="1500px">

* 左下のボタンをクリックすると（あるいはBoardにドラッグしてくる）、新たなカードが作成される
* もっといけてるアイコンにしたい
* ちなみに、カードを左方向に展開するか、下方向に展開するかは議論の余地あり

### カードの編集

<img src="https://github.com/changemood/Ralphs/wiki/images/screen_definition_2_edit.png" width="1500px">

* あるCardをクリックすると出現する画面で、titleおよびbodyを編集する
* 最上部にあるのは作成日時・更新日時などのヘッダ情報
* Board上では編集中のCardを明示でしたい（図中では太枠になっている）

### カードとカードの橋渡し

<img src="https://github.com/changemood/Ralphs/wiki/images/screen_definition_3_bridge.png" width="1500px">

* Board上で、Cardの下辺中央（ないし右辺中央）付近にカーソルを持ってくると、「親ノード」を表す円が出現する
* ここからドラッグすることによりBridgeが伸びて、付近のCardの上辺中央（ないし左辺中央）に「子ノード」を表す円が出現
* 橋渡しが完了すると、Stackから独立していた子Cardが消える
* ノードをいけてるアイコンにしたい


## 拡張機能

### テキスト出力

* 最もportableな記録形式は、やはりテキスト形式
* 最上位の（親）Cardを1つ選択し、本アプリの階層関係にしたがってテキスト形式で出力する機能
* 図例の場合、以下のテキストファイルを出力する（番号の振り方等は設定できたり）

<img src="https://github.com/changemood/Ralphs/wiki/images/screen_definition_4_to_text.png" width="1500px">

```
1. Programming languages
A programming language is a formal language that specifies a set of instructions that can be used to produce various kinds of output.

  1.1. Python
  Python is an interpreted high-level programming language for general-purpose programming. 
  
    1.1.1. NumPy
    NumPy is a library for the Python programming language, adding support for large, multi-dimensional arrays and matrices, along with a large collection of high-level mathematical functions to operate on these arrays. 
  
  1.2. Ruby
  Ruby is a dynamic, reflective, object-oriented, general-purpose programming language. 
```

### フラッシュカード

* Board内のCardでフラッシュカード学習ができる
* 学習を意図しないBoardでもこの機能が使えてしまうことに若干の違和感がある
* 理想的には、学習を意図したBoardでのみこの機能を使えるようにしたい。


