# Database

## ER図
[ER図 ](https://cacoo.com/diagrams/TObeI6FEwdMRTfUf/21732)

## Users

|  Column |  Type  | Options | memo |
| ----    | ----   |-------- |----  |
|  id     |        | 
|  nickename     |  string    | null: false | ニックネーム
|birth_year|integer|null:false|誕生年
|sex|integer|enum {male: 0, female: 1, other: 2}, defaults: null|性別（ラジオボタン）
|prefecture|integer|null:false|住んでる都道府県（プルダウン形式）
|image|string||プロフィール画像
|role|integer|enum {general: 0, owner: 1, admin: 2}, default: 0|userの権限|
|profile|text||プロフィール文
|email|string|null: false|メールアドレス
|password|string|null: false|パスワード
|status|integer|enum {temporary: 0, active: 1, resign: 2}, defaults: 0|userのアクティブ状況|
|created_at|||作成日|
|updated_at|||更新日|

メールアドレスとパスワードはgemで自動生成される。
 
# README
* Ruby version
  ruby '2.6.4'
* mysql version

## facilitiesテーブル
|Column|Type|Options|memo|
|------|----|-------|----|
|facilities_id|integer|-----|店舗・施設_id｜
|owner_id|integer|null: false,unique: true|管理者_id|
|name|string|null: false|名前|
|postal_code|integer|null: false|郵便番号|
|address|string|null: false|住所|
|latitude|float|null: false|緯度|
|longitude|float|null: false|経度|
|running_time|string|-------|那覇空港からの所要時間（車）|
|tel|string|------|電話番号|
|email|string|------|メールアドレス|
|budget|integer|-------|予算|
|description|text|null: false|紹介文|
|advice|text|-------|楽しむためのワンポイント・アドバイス|
|first_open|integer|-------|後半の開始時間|
|first_close|integer|-------|前半の終了時間|
|last_open|integer|-------|後半の時間|
|last_close|integer|-------|後半の終了時間|
|holiday|string|-------|定休日|
|parking|string|null: false|駐車場|
|home_page|string|-------|HP情報|
|instagram|string|-------|instagram|
|twitter|string|-------|twitter|
|youtube|string|-------|YouTube|
|created_at|datetime|null: false|作成日時|
|updated_at|datetime|null: false|更新日時|
|updated_user|string|null: false|編集者名|
|author|string|null: false|作成者名|
|status|integer|-------|状態（営業中・閉店・休業中）|
### Association
-belongs_to :facility_genre
-belongs_to :owner_id
-has_many :genres
-has_many :facility_genre
-has_many :reviews
-has_many :menus
-has_many :bookmarks
-has_many :facility_images

## bookmarks
|Column|Type|Options|memo|
|------|----|-------|----|
|user_id|integer|null: false|登録ユーザー_id|
|facilities_id|integer|------|店舗・施設_id｜
### Association
-belongs_to :user
-belongs_to :facility

## menus
|Column|Type|Options|memo|
|------|----|-------|----|
|facilities_id|integer|------|店舗・施設_id｜
|name|string|null: false|メニュー|
|price|integer|null: false|料金|
|images|string|-------|メニューの写真|
|content|text|null: false|メニューの紹介|
|created_at|datetime|null: false|作成日時|
|updated_at|datetime|null: false|更新日時|
|updated_user|string|null: false|編集者名|
### Association
-belongs_to :facility, optional: true

## genres
|Column|Type|Options|memo|
|------|----|-------|----|
|facilities_id|integer|------|店舗・施設_id｜
|name|string|null: false|種類(どのような施設か)|
### Association
-belongs_to :facility
-belongs_to :facility_genre
-has_one :between

## facility_genre
|Column|Type|Options|memo|
|------|----|-------|----|
|facilities_id|integer|------|店舗・施設_id｜
|facility_genre|string|null: false|店・施設の種類|
### Association
-belongs_to :facility
-has_one :genre
-has_one :between

## between
|Column|Type|Options|memo|
|------|----|-------|----|
|facility_genre_id|string|null: false|店・施設の種類|
|genre_id|string|null: false|種類(どのような施設か)|
### Association
-belongs_to :facility_genre
-belongs_to :genre

## facility_images
|Column|Type|Options|memo|
|------|----|-------|----|
|facilities_id|integer|------|店舗・施設_id｜
|images|string|null: false|お店・施設の写真|
|created_at|datetime|null: false|作成日時|
|updated_at|datetime|null: false|更新日時|
|updated_user|string|null: false|編集者名|
### Association
-belongs_to :facility, optional: true

## strength
|Column|Type|Options|memo|
|------|----|-------|----|
|facilities_id|integer|------|店舗・施設_id｜
|owner_id|integer|------|管理者_id|
|strength|text|null: false|強み|
### Association
-belongs_to :facility
  
<!-- 後回しにする機能 -->
<!-- ## reviews
|Column|Type|Options|memo|
|------|----|-------|----|
|user_id|integer|null: false|登録ユーザー_id|
|store_id|integer|--------|店舗_id｜
|gourmet_id|integer|-------|施設_id｜
|content|text|null: false|口コミ|
### Association
-belongs_to :user
-belongs_to :facilities

## coupons
|Column|Type|Options|memo|
|------|----|-------|----|
|coupon_id|integer|null: false|クーポン情報|
|store_id|integer|null: false|店舗_id|
|content|text|-------|クーポン詳細|
|image_url|string|-------|クーポン画像|

 -->



## stores
[お店ER図](https://drive.google.com/file/d/1ybJg92BzwO6jnNozu2r0q-GvC6Zk8WZO/view?usp=sharing)
|Column|Type|Options|memo|
|------|----|-------|----|
|admin_id|integer|null: false,unique: true|管理者_id|
|name|string|null: false,unique: true|店の名前|
|address|string|null: false|住所|
|tel|string|null: false|電話番号|
|email|string|null: false|メールアドレス|
|price|integer|-------|予算|
|information|text|null: false|紹介文|
|advice|text|-------|ワンポイントアドバイス|
|business_hours|string|-------|営業時間|
|closing_day|string|-------|定休日|
|parking|string|null: false|駐車場|
|image_url|text|null: false|お店の写真|
|web-site|string|-------|HP情報|
|twitter|string|-------|twitter|
|instagram|string|-------|Instagram|
|youtube|string|-------|YouTube|
### Association
-belongs_to :admin_id
-has_one :strength
-has_many :reviews
-has_many :menus
-has_many :coupons
-has_many :genres
-has_many :areas

## strength
|Column|Type|Options|memo|
|------|----|-------|----|
|stored_id|integer|null: false|お店_id|
|content|integer|null: false|強みの内容|
### Association
-has_many :user
-belongs_to :stores

## reviews
|Column|Type|Options|memo|
|------|----|-------|----|
|user_id|integer|null: false|登録ユーザー_id|
|store_id|integer|null: false|施設_id|
|content|text|null: false|口コミ|
### Association
-belongs_to :user
-belongs_to :stores

## menus
|Column|Type|Options|memo|
|------|----|-------|----|
|store_id|integer|null: false|お店_id|
|menu|string|null: false|メニュー|
|price|integer|null: false|料金|
|image_url|string|-------|メニューの写真|
|content|text|null: false|メニューの内容|
### Association
-belongs_to :stores

## coupons
|Column|Type|Options|memo|
|------|----|-------|----|
|store_id|integer|null: false|お店_id|
|coupon_id|integer|null: false|クーポン_id|
|content|string|null: false|クーポン詳細|
|image_url|string|-------|クーポンの写真|
### Association
-belongs_to :stores


## genres
|Column|Type|Options|memo|
|------|----|-------|----|
|genre_id|integer|null: false|ジャンル_id|
|name|string|null: false|ジャンル名|
### Association
-belongs_to :stores

## areas
|Column|Type|Options|memo|
|------|----|-------|----|
|area_id|integer|null: false|エリア_id|
|name|string|null: false|エリア名|
### Association
-belongs_to :stores
