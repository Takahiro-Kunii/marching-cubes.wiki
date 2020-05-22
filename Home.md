マーチングキューブス法は、任意形状が存在する空間を、一定間隔の格子で区切り、各格子接続点での形状が占める濃度等から境界を作る方法。

![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/volumes.png?raw=true)

上記の状態から境界を作る工程は、以下のようになる。

## STEP 1
閾値を決め、各格子接続点での濃度を0か1にする。

![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/threshold.png?raw=true)

## STEP 2
格子で区切られる四角形の4隅（4つの格子接続点）の値が全て0、または全て1の領域に、形状との境界は存在しないので境界候補から除外する。

![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/boundary.png?raw=true)

ちなみに、3次元空間だと、格子で区切られる立方体で考えることになり、2次元で四角形を構成した4辺は、3次元の立方体だと12辺に増加する。理屈は同じなので、ここでは把握しやすい2次元で話を進める。

![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/cube.png?raw=true)

## STEP 3
領域にどのような境界が存在するかは4つの格子接続点値（0・1）の組み合わせで決定できる。

![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/pattern.png?raw=true)

2次元の場合は4個の格子接続点値がそれぞれ0か1という組み合わせなので、2の4乗で16種類となる。</br>
3次元の場合は8個の格子接続点値の組み合わせなので256種類。</br>
注意）細かく言えば、全てが0、全てが1の組み合わせは除外できるので、それぞれ2パターン少なくなる。

## STEP 4
境界は、2次元の場合は2頂点で決定される線分、3次元の場合は3頂点で決定される三角形平面となる。</br>
線分や三角形平面を構成する各頂点は、格子の線上に配置することになるが、この時に単に線の中点を使うのではなく、線の両端の格子接続点の0・1になる前の濃度を使うと、より細かな位置決定が可能となる。

![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/vertex.png?raw=true)

具体的には以下のような勾配を使い、線形補完する。

![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/gradation.png?raw=true)

以上がマーチングキューブス法の簡単な説明。</br>
詳細はjs/learn-marching-cubes.jsを読むべし。</br>

### 参考文献
* [Unity Graphics Programming Series](https://github.com/IndieVisualLab/UnityGraphicsProgrammingSeries) このPDF Vol.1でマーチングキューブス法をGPU用に実装している例があります
* [上記PDFで紹介されているマーチングキューブス法のサイト](http://paulbourke.net/geometry/polygonise/)