[RailsGirlsのHP](http://railsgirls.jp/)を見て疑問に思ったことをつらつら書いていきます。

## 0. 目次
[1. インストール](https://github.com/AyaEbata/GeekWomenApp/wiki/Questions#1%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)  
[2. アプリの新規作成](https://github.com/AyaEbata/GeekWomenApp/wiki/Questions#2-%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E6%96%B0%E8%A6%8F%E4%BD%9C%E6%88%90)  
[3. scaffold](https://github.com/AyaEbata/GeekWomenApp/wiki/Questions#3-scaffold)  
[4. デザイン](https://github.com/AyaEbata/GeekWomenApp/wiki/Questions#4-%E3%83%87%E3%82%B6%E3%82%A4%E3%83%B3)  
[5. 写真アップロード機能の追加](https://github.com/AyaEbata/GeekWomenApp/wiki/Questions#5%E5%86%99%E7%9C%9F%E3%82%A2%E3%83%83%E3%83%97%E3%83%AD%E3%83%BC%E3%83%89%E6%A9%9F%E8%83%BD%E3%81%AE%E8%BF%BD%E5%8A%A0)  
[6. その他のこと] (https://github.com/AyaEbata/GeekWomenApp/wiki/Questions#6-%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AE%E3%81%93%E3%81%A8)

<br />

## 1.インストール
http://takatoshiono.hatenablog.com/entry/2015/01/09/012040

### ◆ なんのためにCommand line toolsをインストールしなきゃだめなのさ！？
Rubyのインストールにはソースのコンパイルが必要だから。

### ◆ rbenvって？
複数のバージョンのRubyをインストールして切り替えるツール。

### ◆ `$ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile`って？
ターミナルを開くたびにrbenvを自動的に初期化させる。

### ◆ なんでターミナル開くたびにrbenvを自動的に初期化させなきゃいけないの？？？？？？
rbenvの中にはたくさんPATHについて書いてあるから（結構たくさんモリモリと）、それを通してあげるために`.bash_profile`に書いてあげる。  
Javaで言う、`JAVA_HOME`みたいなもの。  
参考: [How rbenv hooks into your shell](https://github.com/rbenv/rbenv#how-rbenv-hooks-into-your-shell)


### ◆ `$ gem install rails --no-document`ってなんですんの？
RailsをGemのパッケージとしてインストールするために。

### ◆ Gemって？
RubyGemsというRubyのパッケージマネージャのこと。  
https://ja.wikipedia.org/wiki/RubyGems

<br />

## 2. アプリの新規作成
### ◆ アプリケーションの新規作成からのサーバを起動
```
$ rails new app  # 新規アプリケーションの作成（appはアプリケーション名）
$ cd app         # 出来たディレクトリの中に入って、
$ rails server   # サーバを起動
```

### ◆ 新規プロジェクトを作る際の命名規則って何かあるの？
アプリケーション名は好きな文字列で大丈夫。

### ◆ 新規アプリ作成時にできたREADMEってバージョンとか記入した方がいいの？
作成したアプリケーションの簡単な説明用で、他の人にアプリケーションについてやセットアップの仕方を伝えたりするのに使用。  
マストではなく、ちゃんと書いていたら親切くらいの温度感。

<br />

## 3. scaffold
### ◆ scaffoldのコマンド
```
$ rails generate scaffold idea name:string description:text picture:string
```
のコマンドを叩くと、モデル、コントローラ、ビュー、マイグレーションスクリプトを自動で作れる。  
これにより`name`、`description`、`picture`のカラムがマイグレーションスクリプトに自動的に追加される。  
その後、`$ rails db:migrate`を叩くとdbにマイグレーションスクリプトを反映できる。

### ◆ マイグレーション`rails db:migrate`って？
http://railsguides.jp/active_record_migrations.html

<br />

## 4. デザイン
### ◆ htmlのcssを指定するとき、`/`いらんの…？？？？？？？？
```html
<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.0.3/css/bootstrap.min.css">
<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.0.3/css/bootstrap-theme.min.css">
```
　↓
```html
<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.0.3/css/bootstrap.min.css" />
<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.0.3/css/bootstrap-theme.min.css" />
```
ゆるふわでおっけい？thymeleafみたいに絶対いるわけではない？？？  
（htmlの閉じタグ忘れても怒られなかったから、html側はゆるふわでおっけいってことなのかな、、、）

### ◆ `<%= yield %>`って？
`application.html.erb`っていうデフォルトレイアウトテンプレートのファイルにある`<%= yield %>`にページごとのコンテンツが埋め込まれる。

### ◆ 何で`<%= yield %>`を`<div class="container"></div>`で囲まなあかんの？
Bootstrapの`.container`のスタイルを効かせたいだけ。任意だな。

<br />

## 5.　写真アップロード機能の追加
### ◆ CarrierWaveって？
超お手軽な画像アップローダーのライブラリ。  
https://github.com/carrierwaveuploader/carrierwave

### ◆ CarrierWaveってなんで`gem 'sqlite3'`の直後に指定するの？
（本家のGithub見た感じだと、`gem 'carrierwave'`を追加しろってことしか感じとれなかったけど、何か他に理由でもあるのかなあ。。。）  
// Answer

### ◆ `$ bundle`って？
Gemパッケージの管理とインストールのためのツール。（Bandler）
`$ bundle`を叩くと必要なパッケージをインストールしてくれる。

### ◆ どっから`$ rails generate uploader Picture`なコマンド出てきたんだよ、おいっ←
[本家のサイト](https://github.com/carrierwaveuploader/carrierwave#getting-started)を参照。

### ◆ `mount_uploader :picture, PictureUploader`もどっから出てきたんだよっ！ΣΣΣ
[本家のサイト](https://github.com/carrierwaveuploader/carrierwave#activerecord)を参照。

### ◆ `$ rails generate uploader Picture`ってなんで`uploader Picture`？？`mount_uploader :picture, PictureUploader`ってなんで`PictureUploader`？？
```
rails generate uploader アップローダー名
mount_uploader :picture, アプローダー名 + Uploder
```
`mount_uploader`にてモデルとアップローダーを紐付ける。  
※ アップローダー名は任意

### ◆ なんで`text_field`から`file_field`に置き換えるのよっ！？
`<input type="text" />`を作成するときは`text_field`メソッドを使用する。  
`<input type="file" />`を作成するときは`file_field`メソッドを使用する。

<br />

## 6. その他のこと
### ◆ scaffoldのタイミングでターミナルの動きが止まる
- Spring（Javaのフレームワークの方じゃないよ！Gemfileにあるやつだよ！）が悪さをしていて、なぜか起動しっぱなしになってしまうので（何か相性悪いのかしら）、うまく動かない。  
  -> だから殺してあげれば動くようになる。  
- **RailsのSpringとは**  
  バックグラウンドでライブラリをロードしてくれて、待ち時間を短くしてくれるアプリケーションプリローダー。