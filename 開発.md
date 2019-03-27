# productionへのdeploy手順
- masterへPush (Cloud Build)
- メンテナンスモードへ変更する
- productionのtwitterAPIキーをdevのtwitterAPIキーへ環境変数を切り替える
- 試験
- ProductionのtwitterAPIキーへ環境変数を切り替える
- メンテナンスモードを終了させる
- ローンチ