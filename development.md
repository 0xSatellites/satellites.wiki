# productionへのdeploy手順（Aseet追加時）
- masterへPush (Cloud Build)
- メンテナンスモードへ変更する
- productionのtwitterAPIキーをdevのtwitterAPIキーへ環境変数を切り替える
- 試験
- ProductionのtwitterAPIキーへ環境変数を切り替える
- メンテナンスモードを終了させる
- ローンチ

# productionへのdeploy手順（機能追加時）
- masterへPush (Cloud Build)
- メンテナンスモードへ変更する
- 試験
- メンテナンスモードを終了させる
- ローンチ

# sand環境の動作確認
2~3名で開発時に使っている違うアカウントを使用して行うようにすると良い  
approveの検証

# sandからstagingへの注意
自動ビルドになっていないものの対応が必要  
ex)
- cloud Functionsの環境変数
- firestore.indexes.jsonの更新

# Branch作成ルール
 - maki_#111 (name_issue)
 - issue番号がない場合はわかるように明記

# 異常時のオペレーション　　
- 異常を発見したらスラックbazaaarチャンネルで @channel つけて投稿する　　
- 対応方針を決める(真木、田中、山本　連絡が取れない場合は各人が判断し、スラックに決定事項を報告する)　　
コード異常の場合　
- ブランチ masterからブランチをきり、dev_〇〇 を作成し修正する
- dev_〇〇からstagingへプルリクをだす
- 真木or田中がレビューしてマージする
- stagingからmasterへプルリクだす
- (影響範囲によってはメンテナンス画面に切り替える)
- 本番環境で動作確認する