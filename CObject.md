
全ての描画オブジェクトはCObjectを継承する。

## 仮想関数
+ Draw 描画する
+ Refresh 更新する
+ Move 移動する
+ Create 生成する
+ Lock/isLock 固定する
+ 他


## 子
+ GetChild
+ GetChildCount
+ SetChild
+ InsertChild
+ GetAllChildren

自身を構成する点群。CPointは自分自身、それ以外は構成するCPointのポインタを返す。  
**indexは0から**


## Create関数
自身を生成する関数。座標と番号を指定して、その順にジョイントを設定する。
CREATE_RESULTを返す。

