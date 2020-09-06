## はじめに
名護へGoのテストのフレームワークとして、**RSpec**を使用しています。
ここでは、基本的なテスト(spec)ファイルの作成方法、実行方法を記載します。

## テスト(スペック)の種類
### モデルスペック

  モデル（ロジック）単体の確認。データのバリデーション含む

### リクエスト（コントローラ）スペック
コントローラの動作の確認。リクエストに対するレスポンスの確認
* Webリクエストが成功したか
* 正しいページにリダイレクトされたか
* ユーザー認証が成功したか
* ビューに表示されたメッセージは適切か

### システムスペック
  

## テスト(spec)ファイルの作成方法
以下のコマンドを実行して、対象のモデル・コントローラのテストコードを作成します。
※なお、rspecをインストールしたタイミングで、今後model, controller作成時には自動的にspecファイルが生成されます。

```
$ rails g rspec:model inquiry  #modelの場合
$ rails g rspec:controller inquiry  #controllerの場合（※）

```
※controllerのspecは、controllerではなく、requestsのspecが生成されます(controller specは非推奨になっており、廃止される予定）

## テストコードの実行方法

```
$ bin/rspec   #すべてのspec
$ bin/rspec spec/models  #modelだけ
$ bin/rspec spec/models/inquiry_spec.rb  #特定のspecだけ
```

## リモートリポジトリpush前にやること
push前にすべてのspecを実行させ、エラーが出ないことを確認しましょう。
※将来的に、commit時に自動的にrspecを実行するしくみを導入したい