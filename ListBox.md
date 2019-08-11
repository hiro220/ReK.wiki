ボックスのサイズを指定し、内部に表示させたいテキストのリストを入力するだけで、以下の図のようなリストボックスが作成できる。

![listbox](image/listbox.png)

## 基本的な実装方法 
```python
import pygame
from pygame.locals import *
import sys
from listbox import ListBox

pygame.init()
screen = pygame.display.set_mode((500, 300))

listbox = ListBox(screen, 100, 50, 300, 200, ["data1", "data2", "data3"])

while True:
    screen.fill((0,0,0))

    # リストボックスにキー入力を許可する
    listbox()
    for event in pygame.event.get():
        # リストボックスの処理
        listbox.process(event)
        if event.type == QUIT:
            pygame.quit()
            sys.exit()
    # リストボックスの描画
    listbox.draw()
    pygame.display.update()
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
|title|リストボックスの左上に表示するタイトル。引数でしていするyより上に表示される|""|
|title_size|タイトルのフォントサイズ|40|

## メソッド一覧
- `draw(scroll=True)`
  - `scroll` : この引数にFalseを入力すると、スクロールバーが表示されなくなる。

  画面にリストボックスを描画する。

- `process(event)`
  - `event` : pygame.event.get()で取得したevent情報を引数に渡して実行する。

  上下キーで要素の移動。Enterキーで選択中の要素のidを返却する。

  なお、Enterキーを含む、上下キー以外のキーを入力するとターゲットがオフになり、キー入力を受け付けないようになる。

- `get_list()`

  リストボックスに保持されているテキスト要素をリストとして返却する。

- `set_selectable(selectable_list)`
  - `selectable_list` : 選択可能な要素に対応する要素をTrueとしてbool型のリスト

  このメソッドで、選択可能な要素を指定する。インスタンス生成時すべてFalseになっている。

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

## 要素の数を求める
```python
size = len(listbox)
```