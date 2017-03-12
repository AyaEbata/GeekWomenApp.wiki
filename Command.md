- Railsのアプリを新規作成
```bash
$ rails new GeekWomenApp(アプリ名)
```

- Railsのサーバを立ち上げる
```bash
$ rails server
```

- Scaffoldする
```bash
$ rails generate scaffold geekWomen(モデル名) name:string message:text picture:string
```

- マイグレーションの実行
```bash
$ rails db:migrate
```

- コントローラとアクション（ビュー）の作成
```bash
$ rails generate controller pages(コントローラ名) info(アクション名)
```

- Gemfileの中身をローカルに落とす
```bash
$ bundle install
```