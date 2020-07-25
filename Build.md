# Githubでdevelopからmasterへマージを行う。

 - developに蓄積されているmasterへのプルリクをすべて完了させること。
 - masterコードを確認し、developの対応内容がすべて反映されていることを確認すること。

# 本番サーバーの更新方法

sshで、本番サーバ(EC2)へ接続後※、ディレクトリに移動してソースコードを更新する。(**※必須**)<br />
※接続に必要な情報は管理者に問い合わせお願いします。<br />
git pull時に求められるパスワードは、ec2のログインパスワードと同じ。

```
$ cd /var/www/nago
$ git pull origin master
$ bundle install
$ rails db:migrate RAILS_ENV=production
```

cssやjsなどを更新し、プリコンパイルが必要な場合は実施

```
$ rails assets:precompile RAILS_ENV=production
```

unicornを再起動する。
unicornはプロセスをkill してから立ち上げなおす。(**※必須**)

```
$ ps -ef | grep unicorn | grep -v grep
[出力例]
develop   5366     1  0 Jul21 ?        00:00:03 unicorn_rails master -c /var/www/nago/config/unicorn.con
f.rb -D -E production
develop   5373  5366  0 Jul21 ?        00:00:03 unicorn_rails worker[0] -c /var/www/nago/config/unicorn.
conf.rb -D -E production
develop   5374  5366  0 Jul21 ?        00:00:03 unicorn_rails worker[1] -c /var/www/nago/config/unicorn.
conf.rb -D -E production
$ kill <対象のid>(※上記「5366」が該当)
$ bundle exec unicorn_rails -c /var/www/nago/config/unicorn.conf.rb -D -E production
```
サーバー再起動が必要な場合( /etc/nginx/* の設定変更時)はnginxも再起動


```
$ sudo service nginx restart
```

DBをリセットする場合は以下も実施

```
$ rails db:reset RAILS_ENV=production DISABLE_DATABASE_ENVIRONMENT_CHECK=1
$ rails db:seed RAILS_ENV=production
$ rails c
$ ImportCsv.import('db/csv_data/facility_data.csv')
$ ImportCsv.import_two('db/csv_data/menu_data.csv')
```

# QAリスト

Q：EC2ログイン時に「yum update」を求められるけど、実行して良い？<br />
A：ダメ。サーバー全体に影響を与えるのでより注意深くアップデートの作業をする必要あり。<br />

Q：rails c入力時に「yarn install --check-files」を求められるけど、実行して良い？<br />
A：OK。--check-filesオプションが付くと、インストールではなく、ファイルチェックなので大丈夫です。<br />
[https://classic.yarnpkg.com/ja/docs/cli/install/](https://classic.yarnpkg.com/ja/docs/cli/install/)<br />
また、yarn installはlocalのみの影響なのでサーバー全体に影響を与えるものではない。<br />

[補足事項]<br />
現在の名護へGOの環境ではdevelop → production という順番で更新をしているが、<br />
本来の運用であれば develop → staging → production というproduction のコピーのサイトが存在する。<br />
このstagingでアップデートの確認をおこない、動作検証してからproductionをアップデートする（もしくはstagingとproductionを入れ替える）ことで<br />
本番環境がダウンすることを防ぐことが可能。<br />

参照：[yarn install](https://classic.yarnpkg.com/ja/docs/cli/install/)