
## 0. 環境
macOS Sierra 10.12.3  
[OpenFOAM®  Installation on Mac](http://www.openfoam.com/download/install-binary-mac.php)
を参考に

## 1. Docker起動
大抵はPCのスタートアップで起動してる。

## 2. startMacOpenFOAM+起動
installMacOpenFOAMと一緒に入ってる。  
これでターミナルがOpenFOAMモードになり、環境変数が書き換えられ、
いくつかの変数・コマンドが使用できる。

## 3. $FOAM_TUTORIALSからファイルごとコピー

作業スペースに移動して
```
cd workingDir/
```

incompressible(非圧縮性)の[Lid-driven cavity flow](http://www.openfoam.com/documentation/tutorial-guide/tutorialse1.php#x4-30001.1)
(リッド駆動空胴流?)のチュートリアルをコピー
```
cp -r $FOAM_TUTORIALS/incompressible/icoFoam/cavity/cavity . 
```

### 3.1 Lid-driven cavity flowとは一体…  
CFD Onlineでも[Lid-driven cavity problem](https://www.cfd-online.com/Wiki/Lid-driven_cavity_problem)
のページが存在するのを見る限り、CFD界では有名らしい。  
天井の無い箱に横から風を送って、中の速度、圧力、その他いろいろがどうなるかを計算する。


## 4. メッシュ作成 & 解析実行
コピーしたファイルへ移動
```
cd cavity
```

メッシュを作成する。この時の形状はblockMeshDictに書かれた条件に従う。 
```
blockMesh 
```

OpenFOAMによる解析を実行する。
```
icoFoam 
```
計算終了。  
あとはparaViewで結果を表示できる。  


## 5. ParaViewによる可視化
この段階で0.1等の時間ディレクトリが生成されている。  
paraviewコマンドで見られるらしいが、うまく開けない場合は以下の手順を実行する。  
　  
拡張子がfoamである空のファイルを作成する。
```
touch view.foam
```
直接インストールしたParaViewでこのファイルを読み込むことで、計算結果が表示される。
