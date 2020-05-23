# マーチングキューブス法とは
空間内に存在する任意形状をポリゴン化するために利用する手法。<br/>
空間を一定間隔の格子で区切り、各格子接続点にその空間での形状の濃度（例えば形状の内部なら1以上、外部なら1未満とするなど）を持たせることで、その形状の空間との境界を導き出す。<br/>
境界発見法の考え方自体は2次元でも3次元でも同じなので、ここでは把握しやすい2次元で話を進める。

![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/volumes.png?raw=true)

上記の状態から境界を作る工程は、以下のようになる。

## STEP 1
閾値を決め、各格子接続点での濃度を0か1にする。
```
濃度 >= 閾値 → 1
濃度 > 閾値 → 0
```
![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/threshold.png?raw=true)

## STEP 2
格子で区切られる四角形の4隅（4つの格子接続点）の値が全て0、または全て1の領域に、形状との境界は存在しないので境界候補から除外する。

![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/boundary.png?raw=true)

こうして、残った四角形の中に、どのような境界が存在するかを考えることになる。

## STEP 3
領域にどのような境界が存在するかは4つの格子接続点値（0・1）の組み合わせで決定できる。

![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/pattern.png?raw=true)

2次元の場合は4個の格子接続点値がそれぞれ0か1という組み合わせなので、2の4乗で16種類となる。<br/>
ちなみに、2次元の境界は線分を意味するが、3次元での境界は平面を意味する。<br/>
そのため、3次元空間での境界は、2次元のように四角形から割り出さず、格子で区切られる立方体から割り出すことになる。

![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/cube.png?raw=true)

2次元では、四角形を構成する4辺のどこと境界を示す線分が交わるかを考えるが、3次元の立方体だと、立方体を構成する12辺のどこと境界を示す平面が交わるかを考えることになる。<br/>
立方体で考える3次元の場合、境界の存在パターンは8個の格子接続点値の組み合わせなので256種類となる。<br/>
注意）細かく言えば、全てが0、全てが1の組み合わせは除外できるので、それぞれ2パターン少なくなる。

いずれの次元でも、境界は1つとは限らない。

![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/boundary-3d.png?raw=true)

また、3次元では、平面はいつでも一番単純な三角形平面（2頂点では直線しか定義できず、最低３頂点が必要）で考えるようにする。
たとえ四角形平面でも2つの三角形平面で構成されていると考える。これで四角形や五角形といったいろいろな形状を考えずに済む。

![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/use-triangle.png?raw=true)

## STEP 4
境界である線分や三角形平面を構成する各頂点は、格子上に配置することになるが、この時に単に格子接続点間の中間点を使うのではなく、線の両端の格子接続点の濃度（閾値で0・1にする前の値）を使うと、より細かな位置決定が可能となる。

![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/vertex.png?raw=true)

具体的には以下のような勾配を使い、線形補完する。

![](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/doc/gradation.png?raw=true)

以上がマーチングキューブス法の簡単な説明。<br/>
具体的な実装はサンプルソース[js/learn-marching-cubes.js](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/js/learn-marching-cubes.js)、[js/main-marching-cubes.js](https://github.com/Takahiro-Kunii/marching-cubes/blob/master/js/main-marching-cubes.js)を読むべし。<br/>
このサンプルソースではmain-marching-cubes.jsで、各格子接続点の濃度を球体の方程式を変形して使い設定している。

> R<sup>2</sup> = (x - x<sub>center</sub>)<sup>2</sup> + (y - y<sub>center</sub>)<sup>2</sup> + (z - z<sub>center</sub>)<sup>2</sup>

↓

> 濃度 = R - sqrt((x - x<sub>center</sub>)<sup>2</sup> + (y - y<sub>center</sub>)<sup>2</sup> + (z - z<sub>center</sub>)<sup>2</sup>)

この場合、球体の表面で0、球体外部で0より小さく、内部で0より大きくなる。そのため閾値を0としている。<br/>
これとは別にコメントで

> y = x<sup>2</sup>

を変形した

> 濃度 = x<sup>2</sup> - y

も用意しているので、こちらを使って違いを見てみるのも良い。

### 参考文献
* [Unity Graphics Programming Series](https://github.com/IndieVisualLab/UnityGraphicsProgrammingSeries) このPDF Vol.1でマーチングキューブス法をGPU用に実装している例があります
* [上記PDFで紹介されているマーチングキューブス法のサイト](http://paulbourke.net/geometry/polygonise/)
* [three.js/examples/jsm/objects/MarchingCubes.js](https://github.com/mrdoob/three.js/blob/master/examples/jsm/objects/MarchingCubes.js) サンプルlearn-marching-cubes.jsを書く時に参考にした。