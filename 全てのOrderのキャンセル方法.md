# All Orderのキャンセル方法
## # bazaaar/tools/scriptのフォルダーにあるsamples.jsに置いて下記の項目を行う。

161行目： deactivate()の実行をコメントアウトを解除。

29行目： const batch = db.batch()のコメントアウトを解除。

160行目： cleaning()の実行をコメントアウトする。


## # コンソールで下記を実行する
・プロダクションに切り替え
firebase use prd

・実行
node samples.js