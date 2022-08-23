# About anko.js
SPA用のAPIモックテスト対応フレームワーク。
## anko.js
- fetchを使ったjson post callbackと asyncの両方を提供する。テスト的にはasyncのがwaitできてよいかな。
- jsonをpostしてjsonを取得するのが基本形
- getの場合はjsonオブジェクトをurlパラメータに変換する
- その他機能

itとutはかなり機能が似ているので一つのjsファイルにしてしまっても良いかもしれない。

## anko-it.js
- APIとの結合テスト
### test case
- name (テスト名)
- action (実行したい処理) 
- wait (結果反映まで停止)
- assert (画面の状態をチェック)

## anko-ut.js
- 単体テスト
- APIをmockします。
- テスト結果は一覧表に
### test case
- name (テスト名：結果一覧に表示される）
- action (実行したい処理)
- assert (画面やポストデータのチェックを複数）
## anko-mock.js
anko-ut.jsでテスト対象に注入します。
