## はじめに
名護へGoのテストのフレームワークとして、**RSpec**を使用しています。
ここでは、基本的なテストファイルの作成方法、実行方法を記載します。

## テストファイルの作成方法
以下のコマンドを実行して、対象のモデル・コントローラのテストコードを作成します。
※なお、rspecをインストールしたタイミングで、今後model, controller作成時には自動的にspecファイルが生成されます。

- modelの場合
```
$ rails g rspec:model inquiry
```

- controllerの場合
```
$ rails g rspec:controller inquiry
```

## テストコードの実行方法

- すべてのspec
```
$ bin/rspec
```

- modelだけ
```
$ bin/rspec spec/models
```

- 特定のspecだけ
```
$ bin/rspec spec/models/inquiry_spec.rb
```