[RailsGirlsのHP](http://railsgirls.jp/)を見て疑問に思ったことをつらつら書いていきます。

## 1. `gem install rails --no-document`ってなんですんの？
RailsはGemのパッケージとしてインストールするから。

## 2. Gemって？
RubyGemsというRubyのパッケージマネージャのこと。  
https://ja.wikipedia.org/wiki/RubyGems

## 3. 新規プロジェクトを作る際の命名規則って何かあるの？
アプリケーション名は好きな文字列で大丈夫。

## 4. 新規アプリ作成時にできたREADMEってバージョンとか記入した方がいいの？
作成したアプリケーションの簡単な説明用で、他の人にアプリケーションについてやセットアップの仕方を伝えたりするのに使用。  
マストではなく、ちゃんと書いていたら親切くらいの温度感。

## 5. マイグレーション`rails db:migrate`って？
コードで書いたDB内容の変更差分(`alter table`とか)を反映するためにマイグレート`rails db:migrate`を行う。  
http://railsguides.jp/active_record_migrations.html

## 6. `<%= yield %>`って？

## 7. 何で`<%= yield %>`を`<div class="container"></div>`で囲まなあかんの？
Bootstrapの`.container`のスタイルを効かせたいだけ。任意だな。

## 8. Gemfileにjquery入ってるけどhtmlの方でcdnで指定したのと違う？

## 9. CarrierWaveって？
超お手軽な画像アップローダーのライブラリ

## 10. `rails generate uploader Picture`ってなんで`uploader Picture`？？`mount_uploader :picture, PictureUploader`ってなんで`PictureUploader`？？
```
rails generate uploader アップローダー名
mount_uploader :picture, アプローダー名 + Uploder
```
`mount_uploader`にてモデルとアップローダーを紐付ける。  
※ アップローダー名は任意