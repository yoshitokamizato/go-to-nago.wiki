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
 
## facilities
|Column|Type|Options|memo|
|------|----|-------|----|
|admin_id|integer|null: false,unique: true|管理者_id|
|name|string|null: false,unique: true|施設の名前|
|address|string|null: false|住所|
|tel|string|null: false|電話番号|
|email|string|null: false|メールアドレス|
|price|integer|-------|予算|
|facility_info|text|null: false|紹介文|
|comment|text|-------|強み|
|one_point|text|-------|楽しむためのワンポイント|
|business_hours|string|-------|営業時間|
|holiday|string|-------|定休日|
|parking|string|null: false|駐車場|
|area|string|-------|経度|
|image_url|text|null: false|お店の写真|
|home_page|string|-------|HP情報|
|instagram|string|-------|instagram|
|twitter|string|-------|twitter|
|youtube|string|-------|YouTube|
|coupon|string|-------|クーポン情報|
### Association
-belongs_to :admin_id
-has_many :reviews
-has_many :menu
-has_many :bookmarks

## bookmarks
|Column|Type|Options|memo|
|------|----|-------|----|
|user_id|integer|null: false|登録ユーザー_id|
|facility_id|integer|null: false|施設_id|
### Association
-has_many :user
-has_many :facility

## reviews
|Column|Type|Options|memo|
|------|----|-------|----|
|user_id|integer|null: false|登録ユーザー_id|
|facility_id|integer|null: false|施設_id|
|text|text|null: false|口コミ|
### Association
-belongs_to :user
-belongs_to :facility

## menus
|Column|Type|Options|memo|
|------|----|-------|----|
|facility_id|integer|null: false|施設_id|
|menu|string|null: false|メニュー|
|menu_price|integer|null: false|料金|
|image|string|-------|メニューの写真|
|text|text|null: false|メニューの紹介|
### Association
-belongs_to :facility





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
