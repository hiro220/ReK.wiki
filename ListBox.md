## import 
ListBoxを使うためにはインポートが必要
```python
from listbox import ListBox
```

## コンストラクタの引数
*は省略不可を表す。省略不可な引数は以下の表の順で指定する。キーワード付き引数は、変数名を指定しない場合は同様に以下の順で指定する。

|引数名|指定するもの|省略時の初期値|
|:-:|:-:|:-:|
|screen|描画先のスクリーン|*|
|x|ボックスの左上x座標|*|
|y|ボックスの左上y座標|*|
|width|ボックスの幅|*|
|height|ボックスの高さ|*|
|data_list|ボックスに表示するテキストのリスト|[]|
|bg|ボックスの背景色|(255, 255, 255)|
|outline|ボックスの枠線の太さ|3|
|outline_color|ボックスの枠線の色|(155, 155, 155)|
|target|このリストボックスがキー入力を受け付けるか|False|
|font_size|表示するテキストのフォントサイズ|20|

## メソッド一覧
- `draw(scroll=True)`

- `process(event)`

- `get_list()`
リストボックスに保持されているテキスト要素をリストとして返却する。

- `set_selectable(selectable_list)`

- `set_color(id_list, color)`
  - `id_list` : 要素のidのリスト
  - `color` : 色情報
`id_list`で指定した要素の色を`color`に設定する。

- `color_reset()`
設定した色を、選択可能な要素は黒、選択不可な要素は灰色に初期化する。

## 要素を追加する
コード実行中に、インスタンス作成時に指定していない要素をリストボックスに追加したいとき、以下のように実行することで要素が増える。
```python
# インスタンスの作成
listbox = ListBox(screen, 50, 50, 200, 400, ["test", "sample"])
# ["test", "sample"]

# 要素の追加
listbox += ["addition"]
# ["test", "sample", "addition"]

# 要素の追加
listbox += ["add", "last"]
# ["test", "sample", "addition", "add", "last"]
```

## このリストボックスにキー入力を受け付ける
```python
listbox()
```