購入確認など、プレイヤーにYES, NOの選択などを強制するポップアップウィンドウを表示する。

以下の図のような表示が可能。

![popupwindow](image/popup.png)

## 基本的な実装方法

```python
import pygame

"""
ウィンドウの作成などの処理
"""

while True:
    if ポップアップウィンドウを表示する条件:
        request = PopupWindow(スクリーン, text=テキスト, buttons=ボタンのリスト（テキスト）, target=ボタンの添字, title=タイトル).loop()
        if request == 0:
            # ボタン1が押されたときの処理
```

## コンストラクタの引数

|引数名|指定するもの|省略時|
|:-:|:-:|:-:|
|screen|ポップアップウィンドウを描画するスクリーン|*|
|text|ポップアップウィンドウに表示するテキスト|""|
|buttons|ボタンに表示するテキストのリスト|[]|
|target|最初に選択状態にするボタン|0|
|title|ポップアップウィンドウのタイトル|""|

画像におけるそれぞれの値
```python
PopupWindow(screen, text="This is PopupWindow's sample.", buttons=["All right", "Pardon?"], target=1, title="PopupWindow's test")
```

## メソッド一覧

- `loop()`

返り値はボタンの添字。いずれかのボタンが選択されるまでループする。