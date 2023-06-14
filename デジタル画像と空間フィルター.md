# デジタル画像の仕組み

## ピクセル
デジタル画像はピクセル(Pixel)の集合でできています。
花の画像を拡大していくと、正方形のピクセルが見えてきます。
* この花の画像は、幅800ピクセル・高さ600ピクセル
* したがって、800×600 = 480,000 pixels = 0.48 megapixels
* ピクセルはx/yのグリッド上に並べられています
* 左上隅の x=0, y=0 は画像の「原点」です。
* 1つのピクセルは1つの色の情報を持ちます。

## 色はどのように表現されるか？
* RGB - red/green/blueの3色
* 赤と青と緑の光を混ぜて色を作る
* 色の表現は他にもある **hsl** - hue/saturation/lightness など
* カラーピッカーを試してみよう [https://color.adobe.com/ja/create/color-wheel](https://color.adobe.com/ja/create/color-wheel)

# 空間フィルター

画像中のノイズを除去したり輪郭線などの特徴を抽出したりする処理を**フィルター**と呼びます。フィルターには空間領域(spatial domain)で行うものと周波数領域(frequency domain)で行うものがありますが、ここでは前者を説明します。

## フィルターの表現

* 空間フィルタリングは隣接するピクセルの情報を元にしてピクセルの値を変化させる
* 一般的に、フィルターは 3x3、5x5、7x7 などの行列で表現される。例えば、下の図はすべての値が1/9であるようなフィルター
   ```math
   {1 \over 9} {\left\lbrack \matrix{1 & 1 & 1 \cr 1 & 1 & 1 \cr 1 & 1 & 1} \right\rbrack}
   ```
* このとき、行列に含まれる値を重みや係数と呼ぶ
* 行列で表されるフィルターのことをウィンドウ、カーネル、マスク、テンプレート（それぞれ、window, kernel, mask, template）などとも呼ぶ

## フィルタリング処理

1. 画像中のあるピクセルにフィルターの中心を重ねたとき、隣接するピクセルと同じ位置にあるフィルターの重みを掛けて足し合わせた値を計算する
1. この値でフィルターの中心のピクセルの値を更新する
1. フィルターを移動して同じ処理を繰り返す

この操作を画像処理における**畳み込み**(convolution)と呼びます。数学的な畳み込み操作とは少し意味が違うので注意してください。
* 画像の端ではフィルターに対応するピクセルが存在しないため、0で埋めることが多い。これを**パディング**(padding)と呼ぶ
* フィルターの移動幅を**ストライド**(stride)と呼ぶ
* 画像処理としてのフィルタリングでは、通常、フィルターを1ピクセルずつ移動させる

## フィルターを試してみよう

OpenCVには空間フィルタリングを実行する関数```cv2.filter2D()```があります。下のソースコードを実行して、行列の値がフィルターによってどのように変化するか確認してみましょう。

```python
import numpy as np
import cv2

# 入力画像: 3x3の行列
src = np.array([[1., 2., 3.],
                [4., 5., 6.],
                [7., 8., 9.]])
# 3x3のフィルター
kernel = np.ones((3,3)) * 1/9

dst = cv2.filter2D(src, -1, kernel, borderType=cv2.BORDER_CONSTANT)
print(dst)
```

次のconvolution2d関数は、（filter2D関数を使わずに）上と同じ処理を行う関数です。特に、フィルターを移動させる部分の処理を確認してみましょう。

```python
def convolution2d(image, kernel):
  m, n = kernel.shape
  print(m, n)
  pad_y = (m-1)//2 # 奇数サイズのフィルターのみ
  pad_x = (n-1)//2
  image_pad = cv2.copyMakeBorder(image, pad_y, pad_y, pad_x, pad_x, cv2.BORDER_CONSTANT, value=0)  # paddingをつける関数
  y, x = image.shape
  conv = np.zeros((y, x)) # 0で埋めた画像（行列）を作成
  for i in range(y):
    for j in range(x):
      conv[i][j] = np.sum(image_pad[i:i+m, j:j+n]*kernel)
  return conv
```
