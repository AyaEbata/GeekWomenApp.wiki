[RailsGirlsのHP](http://railsgirls.jp/)を見て疑問に思ったことをつらつら書いていきます。

## 1. 新規プロジェクトを作る際の命名規則って何かあるの？
アプリケーション名は好きな文字列で大丈夫。

## 2. 新規アプリ作成時にできたREADMEってバージョンとか記入した方がいいの？
作成したアプリケーションの簡単な説明用で、他の人にアプリケーションについてやセットアップの仕方を伝えたりするのに使用。  
マストではなく、ちゃんと書いていたら親切くらいの温度感。

## 3. マイグレーション`rails db:migrate`って？
http://railsguides.jp/active_record_migrations.html  
コードで書いたDB内容の変更差分(`alter table`とか)を反映するためにマイグレート`rails db:migrate`を行う。

## 4. 何で`<%= yield %>`を`<div class="container"></div>`で囲まなあかんの？
Bootstrapの`.container`のスタイルを効かせたいだけ。任意だな。

## 5. Gemって？
Rubyのパッケージマネージャ

## 6. Gemfileにjquery入ってるけどhtmlの方でcdnで指定したのと違う？

## 7. CarrierWaveって？
超お手軽な画像アップローダーのライブラリ

## 8. `rails generate uploader Picture`ってなんで`uploader Picture`？？`mount_uploader :picture, PictureUploader`ってなんで`PictureUploader`？？
```
rails generate uploader アップローダー名
mount_uploader :picture, アプローダー名 + Uploder
```
`mount_uploader`にてモデルとアップローダーを紐付ける。  
※ アップローダー名は任意