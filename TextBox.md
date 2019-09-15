枠を作成し、その枠内に収まるようにテキストを改行し描画するテキストボックスを作成する。

## 基本的な実装方法

```python
import pygame
from pygame.locals import *
import sys
from textbox import TextBox

pygame.init()
screen = pygame.display.set_mode((500, 300))

textbox = TextBox(screen, 100, 50, 300, 200)
# テキストボックスに描画するテキストを指定する
textbox.set_text("This is sample of TextBox")

while True:
    screen.fill((0,0,0))

    # テキストボックスを描画する
    textbox.draw()
    # 画面を更新する
    pygame.display.update()

```

## コンストラクタの引数

|引数名|指定するもの|省略時|
|:-:|:-:|:-:|
|screen|描画するスクリーン|*|
|x|枠の左座標|*|
|y|枠の上座標|*|
|width|枠の幅|*|
|height|枠の高さ|*|
|text|表示するテキスト（改行コードは反映されない）|""|
|bg|枠の背景色|(255, 255, 255)|
|text_color|テキストの色|(0,0,0)|
|font_size|テキストのフォントサイズ|20|
|outline_color|枠線の色|(150,150,150)|
|outline_size|枠線のサイズ（テキストの描画位置は初期値から求められる）|3|
|full_font|全角文字のフォント|""|
|half_font|半角文字のフォント|"freesansbold.ttf"|
|align|テキストの配置情報。1番目がx方向('left', 'center', 'right')、2番目がy方向('top', 'center', 'bottom')の位置。|("left", "top")|

## メソッド一覧

- `set_text(text)'
  - `text`:テキストボックス内に描画したいテキストを*str型*で指定する。

- `draw()`
テキストボックスを画面に描画する。