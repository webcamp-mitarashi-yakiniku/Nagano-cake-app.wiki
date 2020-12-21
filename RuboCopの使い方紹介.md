### ⓪RuboCopとは？
Rubyのソースコードがコーディング規約に違反していないかをチェックするgemです。<br>
<br>
コーディング規約は自分たちでカスタマイズできます。<br>
たとえば、１行の文字数は何文字までとか、1つのアクション内の行数は何行までとか。<br>
<br>
デフォルトで設定されているコーディング規約はめちゃめちゃ厳しいので、<br>
ほとんどの人がカスタマイズして使っているようです。<br>
<br>
おすすめの設定がQiitaにたくさん上がっているので、それらを参考にするのが良いと思います。<br>
例）[.rubocop.yml設定例](https://qiita.com/hi-nakamura/items/fb841be12566e7f579f0)


### ①RuboCopを導入する
GemfileのdevelopmentグループにRuboCop関連のgemを追記

```
group :development do
  # RuboCop関連
  gem 'rubocop', require: false
  gem 'rubocop-performance', require: false
  gem 'rubocop-rails', require: false
  gem 'rubocop-rspec'
end
```
<br>
こんな感じ<br>

![スクリーンショット 2020-12-21 15 23 06](https://user-images.githubusercontent.com/49280097/102745924-816a7c80-43a0-11eb-8e1d-56980e3ac1ce.png)

補足<br>
昔はrubocopのgem単体だけでOKだったらしい。<br>
現在は関連するgemも入れないとコーディングチェックしてくれない項目があるらしい。<br>
（コーディング規約のチェック項目が増えすぎたのでgemを分割して管理している？？）<br>

<br>
bundle installでインストールする

```
$ bundle install
```
<br>

### ②RuboCopの初めての実行
インストール後、以下のコマンドで静的解析を実行

```
$ bundle exec rubocop --auto-gen-config
```
<br>
実行を終えるとこんな感じ<br>

![スクリーンショット 2020-12-21 15 32 30](https://user-images.githubusercontent.com/49280097/102746580-e4104800-43a1-11eb-93a4-af1dac37fbb5.png)

<br>
アプリケーションのルートディレクトリ直下に2つのファイルが生成されます<br>

- .rubocop_todo.yml
- .rubocop.yml

![スクリーンショット 2020-12-21 15 34 37](https://user-images.githubusercontent.com/49280097/102746657-0f933280-43a2-11eb-9968-6fb63939dd77.png)

<br>

#### .rubocop.ymlとは何？
コーディング規約をカスタマイズするためのファイルです。<br>
デフォルトのコーディング規約では厳しすぎるので、このファイルに設定を追記してカスタマイズします。<br>

#### .rubocop_todo.ymlとは何？
rubocopを実行する時に--auto-gen-configオプションをつけて実行すると<br>
出てきた警告がこのファイルに記載されます。さっきこのオプションをつけて実行しました。<br>
そして、このファイル内に書いてある警告は今後rubocopを実行しても無視されます。<br>
警告が多すぎる時にいったん全部保留して、少しずつ解消していくために用いられるようです。<br>
<br>
具体的な仕組みとしては .rubocop.ymlの冒頭に

```
inherit_from: .rubocop_todo.yml
```

と言う記載があり、これによって.rubocop_todo.ymlに書いてある警告が無視されるようです。

↓これ

![スクリーンショット 2020-12-21 16 37 38](https://user-images.githubusercontent.com/49280097/102751342-e4f9a780-43aa-11eb-8a3f-d708cb7d9a53.png)

実際、 この行をコメントアウトしてrubocopを実行すると警告の件数が増えるのが確認できます。<br>
.rubocop_todo.ymlに記載してある警告が無視されなくなるためです。<br>

コメントアウトせずにbundle exec rubocopした場合
![スクリーンショット 2020-12-21 16 32 18](https://user-images.githubusercontent.com/49280097/102751630-7e28be00-43ab-11eb-813e-becb0edd0842.png)

コメントアウトしてbundle exec rubocopした場合
![スクリーンショット 2020-12-21 16 32 56](https://user-images.githubusercontent.com/49280097/102751635-7ff28180-43ab-11eb-90eb-7deb3a0d37b4.png)

今は一旦、.rubocop_todo.ymlに警告を待避してありますが、<br>
最終的にはこのファイルに警告が1つも書かれていない状態になるのが理想です。<br>

補足<br>
上のスクショでも分かる通り、inherit_from: .rubocop_todo.ymlをコメントインしてある状態でも警告がでます。<br>
.rubocop_todo.ymlに記載されなかった警告があるためだと思うのですが、なんでなのかよくわかりません。。。<br>

### ③RuboCopの運用

以下2つが達成できれば、コーディング規約を満たしているということになります。<br>
- bundle exec rubocopを実行した時の警告を０件にする
- .rubocop_todo.ymlの記載も少しずつ消していき、最終的には何も記載していない状態にする

そのための方法はこんな感じ。<br>
①rubocopの自動補正コマンドで補正できるところは補正してもらう<br>

```
$ rubocop --auto-correct
```

↓<br>
②残った警告を手動で修正する<br>
↓<br>
③デフォルトのコーディング規約が厳しすぎるので、.rubocop.ymlを編集して基準を緩める<br>
<br>
以降、②③を継続的に実施し、コーディング規約のカスタマイズを都度、見直す。<br>
また、git commitする前にはrubocopとrspecを実行し、デクレを防ぐ。<br>
<br>
とはいえ、実際は警告０件にするのはなかなか厳しいみたいです。<br>
そんな感じです。<br>


