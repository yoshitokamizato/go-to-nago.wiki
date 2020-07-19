# 本番サーバーの更新方法

sshで、本番サーバ(EC2)へ接続後※、ディレクトリに移動してソースコードを更新する。<br />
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
unicornはプロセスをkill してから立ち上げなおす。

```
$ ps -ef | grep unicorn | grep -v grep
$ kill <対象のid>
$ bundle exec unicorn_rails -c /var/www/nago/config/unicorn.conf.rb -D -E production
```
サーバー再起動が必要な場合はnginxも再起動

```
$ sudo service nginx restart
```

DBをリセットする場合は以下も実施

```
$ rails db:reset RAILS_ENV=production DISABLE_DATABASE_ENVIRONMENT_CHECK=1
$ rails db:seed RAILS_ENV=production
$ rails c
$ ImportCsv.import('db/csv_data/facility_data.csv') ENV=production
$ ImportCsv.import_two('db/csv_data/menu_data.csv') ENV=production
```
