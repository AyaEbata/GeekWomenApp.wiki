- 新規アプリ作成時にできたREADMEってバージョンとか記入した方がいいの？
- マイグレーション( `rails db:migrate` )って？
- Gemfileってなに？そこにjquery入ってるけどhtmlの方で入れたのと違う？
- carrierwaveって？  
  → 超お手軽な画像アップローダー（ライブラリ）
- `rails generate uploader Picture` ってなんで `uploader Picture` ？？
- そもそも、新規プロジェクトを作る際の命名規則って何

# 後でまとめる

http://railsguides.jp/active_record_migrations.html
ここにマイグレーションについて長々と書いてるんですが
端的にまとめると db に実行する alter をコードで表現して
変更差分をプログラムで自由自在に行き来する仕組みです
この変更を実行することを「マイグレートする」とか呼んでます

---

`<div class="container"></div>`の件は、.container のスタイルを効かせたいってので合ってます。

---

rails new アプリケーション名
アプリケーション名はお好きな文字列で大丈夫です。

---

README
作成したアプリケーションの簡単な説明用で、他の人にアプリケーションについてやセットアップの仕方を伝えたりするのに使います。
マストではなく、ちゃんと書いていたら親切くらいの温度感だと思います。

---

CarrierWaveはファイルアップロード用のgemです。

・アップローダーの生成
rails generate uploader アップローダー名
Rails ガイドの例では、Picture がアップローダー名です。

・mount_uploaderというメソッドを使って、モデルとアップローダーを紐づけ

mount_uploader :picture, PictureUploader
ideasテーブルの picture と アップローダー PictureUploder とを紐付けています。
※ PictureUploder = アプローダー名 + Uploder

---

となると、アップローダー名は好きにつけて、アプローダー名 + Uploderで暇付けるって感じですか？
紐付けるでした（たいぽ