## トレースログの出力

## ユーザーコードのみの詳細トレースログの出力（DLLライブラリのコードは出力したくない場合）
* 詳細トレースの「Log Condition」欄に「mod.user(cip)」を入力する。(mod.user(cip)はユーザコードの場合に1を返すコマンド)
![image](https://user-images.githubusercontent.com/110430286/213902382-8e87bdef-6cda-4f25-8136-69846bedaabc.png)

## トレースのカバレッジ分析
* トレースしたいコードまで移動して、以下のメニューからカバレッジを有効にする（とりあえずバイトを選んでおく）
![image](https://user-images.githubusercontent.com/110430286/213900773-85c0c910-efe6-458d-a6b9-ab3c5b7ab68d.png)
* 「Log File...」ボタンで出力先ログファイルを指定する。
* Log Textにログの出力フォーマットを指定する
* Record traceにチェックを入れて「確定」ボタンを押す
* 実行されたコードが緑色で表示される 

![image](https://user-images.githubusercontent.com/110430286/213900904-73c6b4fb-d42a-46d5-9786-59c1962c30a6.png)