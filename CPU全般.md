1. BOSS1
1. 
1.  
4. 
5. 
6. 
* 誠意作成中


## CPUの作成
1. CpuMachineクラスを継承したクラスを作成
1. 画像、体力などを設定する
1. 移動、銃を撃つタイミングなどupdateの処理を記述する
1. define.pyに作成したクラスを指定するための定義を記述する
1. 実際にステージ上に呼び出すために、stage.py内の辞書にクラスを追加
```python
# cpumachine.py

class SampleCPU(CpuMachine):
    def __init__(self, x, y, player, score):
        image = pygame.image.load("img/samplecpu.png").convert_alpha()  # 画像のロード
        super().__init__(1, x, y, image, players, score)  # 第1引数は体力
        self.dx, self.dy = -2, 0   # 移動量はself.dx, self.dyを用いる
        self.gun = Sample_Gun(self.machines, self, 10)  # 銃の設定

    def update(self):
        self.rect.move_ip(self.dx, self.dy)     # 移動
        x, y = self.rect.midleft                # 画像の左真ん中の座標を取得
        if R_time.get_ticks() - self.gun_start >= 1200:
            # 前回弾を撃ってから1200ミリ秒経過していれば以下が実行
            super().shoot(x, y)     # 弾を発射
            self.gun_start = R_time.get_ticks()
```
```python
# define.py

SAMPLECPU = "SAMPLECPU"     # 作成したCPUを指定するための定義
```
```python
# stage.py

class Stage:
    ...
    def createOneCpu(self, name, x, y):
        ...
        # 辞書に作成したクラスを追加する
        cpu_dic = {CPU1:cpu, CPU2:cpu2, ..., SAMPLECPU:SampleCPU}
```

### 利用できるGUN一覧
|Name|Shoot|
|:-:|:-:|
|`Gun`|右方向に通常弾を撃つ|
|`Opposite_Gun`|左方向に通常弾を撃つ|
|`Reflection_Gun`|左方向に画面内で反射する弾を撃つ|
|`Circle_Gun`|周囲へ同時に通常弾を撃つ|
|`Twist_Gun`|左方向へ周期的に弾を撃つ|
|`Beam_Gun`|左方向へビームを撃つ|
|`Missile_Gun`|相手を追尾するミサイルを撃つ|

