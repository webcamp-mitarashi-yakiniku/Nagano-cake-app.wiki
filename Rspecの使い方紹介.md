### ①Rspecを導入する
GemfileにRspecが記載してある前提です<br>
コンソールで以下を入力

```
$ budle exec rails g rspec:install
```
![スクリーンショット 2020-12-19 12 16 09](https://user-images.githubusercontent.com/49280097/102680518-37e12c80-41fc-11eb-856e-b3b0b1e6d50d.png)
<br><br>
### ②既存のtestディレクトリは不要なので削除する
コンソールで以下を入力

```
$ rm -r test
```

※railsには標準でminitestというテストツールがついています。<br>
　本来はtestディレクトリにminitestのテストコードを書きます。<br>
　今回はRspecを使用するため、testディレクトリは不要です。<br>
※rm コマンドに-rオプションをつけるとディレクトリの削除が可能になります。<br>
　つけないとファイルの削除しかできなかったはず・・・<br>
<br>
### ③Rspec実行時の出力フォーマットを変更する
.rspecファイルに以下を追記します

```
--format documentation 
```

これでrspec実行時の出力内容がデフォルトの形式からドキュメント形式へ変更されます。<br>
出力結果が読みやすくなるらしいです。<br>
<br>
### ④binstubを使ってテストの起動時間を速くする
割愛します<br>
<br>
### ⑤rails g コマンド実行時にRspecのファイルも一緒に生成されるように設定する

config/application.rbに以下を追記
```
config.generators do |g|
  g.test_framework :rspec,
  view_specs: false,
  helper_specs: false,
  routing_specs: false
end
```
![スクリーンショット 2020-12-19 12 53 07](https://user-images.githubusercontent.com/49280097/102680643-74f9ee80-41fd-11eb-862a-6b278863a8ee.png)
<br>
意味・・・<br>
rails g した時にテスト用ファイル（＝スペックファイル）を一緒に作成する様に設定<br>
ただし<br>
viewスペック<br>
helperファイル用のスペック<br>
config/routes.rb 用のスペック<br>
は作成しない<br>
<br>
### ⑥Rspecを走らせてみる

```
$bundle exec rspec
```
![スクリーンショット 2020-12-19 12 42 13](https://user-images.githubusercontent.com/49280097/102680710-14b77c80-41fe-11eb-9727-2a8a64885b31.png)
<br>
まだテストコードを書いていないので、<br>
テスト件数と失敗、ともに０になっています<br>
<br>

### ⑦スペックファイルを作成する

systemスペックを追加する時は以下のコマンドを使用<br>

```
$ bundle exec rails g rspec:system <追加したいファイル名>
```
![スクリーンショット 2020-12-19 13 41 22](https://user-images.githubusercontent.com/49280097/102680877-eb97eb80-41ff-11eb-9fb2-5c911bbffcd2.png)
<br>
こんな感じでsystemディレクトリ内にスペックファイルが生成されます<br>
<br>
以下、補足説明<br>
rspecではテストコードの書いてあるファイルをスペックファイルと呼びます。<br>
スペックファイルはテストしたい部分ごとにフォルダを区切って管理します。<br>
たとえば、<br>
modelに関するテスト		spec/modelに格納<br>
controllerに関するテスト	spec/controllerに格納<br>
統合テスト		spec/systemに格納<br>
といった具合です<br>

統合テストはRspecではsystemスペックに記述します。<br>
Rspecバージョン3.7より前はfeatureスペックというものに記述していたため、<br>
古いネット記事ではfeatureスペックのほうでヒットするかもしれません。<br>
テスト仕様書の内容は統合テストなので、今回はsystemスペックを書くことになります。<br>

### ⑧スペックファイルを編集する
作成したスペックファイルを開き、テストコードを記述していきます。<br>
応用課題でスクールからもらったRspecファイルが書き方の参考になりそう。<br>
おすすめ書籍：RspecによるRailsテスト入門<br>