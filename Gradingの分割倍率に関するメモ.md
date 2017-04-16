
## 導入
blockMeshにおいて、hexでブロックを定義する際には以下の通りに記述する。
```
blocks
(
    hex (0 1 2 3 4 5 6 7) (10 10 10) simpleGrading (1 1 1)
)
```
左から順に括弧は、「ブロックの頂点番号」「各軸の分割数」「分割の倍率」を意味する。  
「分割の倍率」の各数値は、最後の分割幅が最初の分割幅の何倍であるかを指定する。

## 問題

最初と最後の倍率の差は定義できるが、その間の境界はどのような倍率で定義されるか、検証、予想する。  
以下のようにBlockMeshを定義した。
```
vertices
(
    (0 0 0)
    (0 100 0)
    (100 100 0)
    (100 0 0)
    (0 0 1)
    (0 100 1)
    (100 100 1)
    (100 0 1)
);

blocks
(
    hex (0 3 2 1 4 7 6 5) (10 10 1) simpleGrading (10 1 1) 
 );
```

## 結果
以下blockMesh生成ファイルから一部抜粋
```
(0 0 0)
(2.446810851 0 0)
(5.606988587 0 0)
(9.688515082 0 0)
(14.96000926 0 0)
(21.7684058 0 0)
(30.56178807 0 0)
(41.91887799 0 0)
(56.58712368 0 0)
(75.53189149 0 0)
(100 0 0)
```
各格子の大きさと、最初の格子と比較した倍率は以下のようになった。
```
大きさ            倍率
2.446810851	1
3.160177736	1.291549665
4.081526495	1.668100537
5.271494178	2.15443469
6.80839654	2.782559403
8.79338227	3.593813664
11.35708992	4.641588832
14.66824569	5.994842504
18.94476781	7.74263683
24.46810851	10
```
最初の格子幅と最後の格子幅だけ見ると正確に10倍になっているようだ。  
倍率をグラフに表すと右片上がりのグラフで下に凸になっている。

## 考察
この格子幅は、指数関数<img src="http://latex.codecogs.com/gif.latex?y&space;=&space;1.8945e^{0.2558x}" title="y = 1.8945e^{0.2558x}" />にほぼ等しい。  
格子分割のパラメータは、分割方向長さと分割数とGradingの引数によって決定するため、この近似式を導くことができる。

## 式の導出
分割方向長さをL、分割数をd、分割の引数をpとする。3つのパラメータから指数関数y=Ae^BxのAとBを求める。

### Bの導出  
d番目の分割幅は、1つ目の分割長さのp倍であるため、  

<img src="http://latex.codecogs.com/gif.latex?\dpi{150}&space;\large&space;p&space;*&space;Ae^{B}&space;&=&space;Ae^{Bd}&space;\\" title="\large p * Ae^{B} &= Ae^{Bd} \\" />

両辺をAで割ってAを削除  
<img src="http://latex.codecogs.com/gif.latex?\dpi{150}&space;\large&space;p&space;*&space;e^{B}&space;=&space;e^{Bd}" title="\large p * e^{B} = e^{Bd}" />  

e^Bを右辺に移項  
<img src="http://latex.codecogs.com/gif.latex?\dpi{150}&space;\large&space;p&space;=&space;\frac{e^{Bd}}{e^B}" title="\large p = \frac{e^{Bd}}{e^B}" />  

指数法則より、除算を減算に  
<img src="http://latex.codecogs.com/gif.latex?\dpi{150}&space;\large&space;p&space;=&space;e^{Bd-B}" title="\large p = e^{Bd-B}" />  

Bを括弧でまとめて  
<img src="http://latex.codecogs.com/gif.latex?\dpi{150}&space;\large&space;p&space;=&space;e^{B(d-1)}" title="\large p = e^{B(d-1)}" />  

両辺にlogxを適用して  
<img src="http://latex.codecogs.com/gif.latex?\dpi{150}&space;\large&space;\log_ep&space;=&space;B(d-1)" title="\large \log_ep = B(d-1)" />  

Bについて解く  
<img src="http://latex.codecogs.com/gif.latex?\dpi{150}&space;\large&space;B&space;=&space;\frac{\log_ep}{d-1}" title="\large B = \frac{\log_ep}{d-1}" />  

### Aの導出
全ての格子幅の和は、分割方向長さLに等しい。  
<img src="http://latex.codecogs.com/gif.latex?\dpi{150}&space;\large&space;L&space;=&space;\sum_{n=1}^{10}Ae^{Bn}" title="\large L = \sum_{n=1}^{d}Ae^{Bn}" />

Aについて解く  
<img src="http://latex.codecogs.com/gif.latex?\dpi{150}&space;\large&space;A&space;=&space;\frac{L}{\sum_{n=1}^{10}e^{Bn}}" title="\large A = \frac{L}{\sum_{n=1}^{d}e^{Bn}}" />

もうちょっとうまく展開できそう。

## まとめ
分割方向長さをL、分割数をd、分割の引数をpとした時、各格子幅l_nは以下のように与えられる。  
<img src="http://latex.codecogs.com/gif.latex?\dpi{150}&space;\large&space;l_n&space;=&space;Ae^{Bn}" title="\large l_n = Ae^{Bn}" />

ただし  
<img src="http://latex.codecogs.com/gif.latex?\dpi{150}&space;\large&space;A&space;=&space;\frac{L}{\sum_{k=0}^{d}e^{Bk}},B&space;=&space;\frac{\log_ep}{d-1}" title="\large A = \frac{L}{\sum_{k=0}^{10}e^{Bk}},B = \frac{\log_ep}{d-1}" />

最小格子幅はn=1の時  
