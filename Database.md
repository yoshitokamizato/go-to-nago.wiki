# Database

## ER図
[ER図 ](https://cacoo.com/diagrams/TObeI6FEwdMRTfUf/21732)

![image](https://user-images.githubusercontent.com/9865774/81496781-209ca100-92f5-11ea-8fb4-855928a4eb51.png)

## Users

|  Column |  Type  | Options | memo |
| ----    | ----   |-------- |----  |
|  id     |integer||主キー| 
|  nickename     |  string    | null: false | ニックネーム
|birth_year|int|null:false|誕生年(プルダウン形式)
|sex|integer|enum {male: 0, female: 1, other: 2}, defaults: null|性別（プルダウン形式）
|prefecture|integer|null:false|住んでる都道府県（プルダウン形式）
|image|string|defaults: null|プロフィール画像
|profile|text|defaults: null|プロフィール文
|email|string|null: false|メールアドレス
|password|string|null: false|パスワード
|role|integer|enum {general: 0, owner: 1, admin: 2}, default: 0|userの権限|
|status|integer|enum {temporary: 0, active: 1, resign: 2}, defaults: 0|userのアクティブ状況|
|mailmagazine|boolean|メール配信を希望する: true, メール配信を希望しない: false, default: false|メール配信(チェックボックス)|
|created_at|datetime|null: false|作成日時|
|updated_at|datetime|null: false|更新日時|
|encrypted_password|string|null: false|暗号化されたパスワード|
|reset_password_token|string|null: false|パスワードリセット時のトークン|
|reset_password_sent_at|datetime|-----|パスワードリセットメール送信日時|
|confirmation_token|string|-----|メールアドレス認証時のトークン|
|confirmed_at|datetime|-----|認証日時|
|confirmation_sent_at|datetime|-----|confirm_tokenが生成されたときのタイムスタンプ|
|remember_created_at|datetime|-----|sign_inページでログイン状態を維持する(Remember me)にチェックを入れてログインした日時|
|unconfirmed_email|string|-----|変更後メールアドレスを認証完了まで一時的に保持|
|provider|string|-----|SNS認証時のプロバイダ(twitterやfacebookなど)|
|uid|string|-----|SNS認証時の一意のID|


### Association
* #### bookmarks関連のアソシエーション
* has_many :bookmarks, dependent: :destroy
* has_many :facilities, through:  :bookmarks
* #### 以下のコマンドでfacilitiesとusersのどちらかを編集したときにもう片方も反映させる
* accepts_nested_attributes_for :bookmarks, allow_destroy: true


メールアドレスとパスワードはgemで自動生成される。

## facilitiesテーブル
|Column|Type|Options|memo|
|------|----|-------|----|
|id|integer|-----|店舗・施設_id|
|type|integer|enum {施設: 0, お店: 1}, defaults: 0 ,null: false|店・施設の種類|
|name|string|null: false|名前|
|postal_code|integer|null: false|郵便番号|
|address|string|null: false|住所|
|latitude|float|null: false|緯度|
|longitude|float|null: false|経度|
|running_time|string|defaults: null|那覇空港からの所要時間（車）|
|tel|string|defaults: null|電話番号|
|email|string|defaults: null|メールアドレス|
|budget|integer|defaults: null|予算|
|description|text|null: false|紹介文|
|advice|text|defaults: null|楽しむためのワンポイント・アドバイス|
|holiday|string|defaults: null|定休日|
|parking|string|null: false|駐車場|
|home_page|string|defaults: null|HP情報|
|owner_id|integer|null: false|オーナーid|
|instagram|string|defaults: null|instagram|
|twitter|string|defaults: null|twitter|
|youtube|string|defaults: null|YouTube|
|status|integer|enum {営業中: 0, 閉店: 1,休業中:2,オープン予定:3}, defaults: 0|状態（営業中・閉店・休業中）|
|created_at|datetime|null: false|作成日時|
|updated_at|datetime|null: false|更新日時|
|created_user|string|null: false|作成者id|
|updated_user|string|null: false|更新者id|
|user_id|integer|-----|現在ログイン中のユーザーID|
|opening_hours|string|defaults: null|営業時間|


### Association
* -belongs_to : user
* -has_many :menu
* -has_many :facility_images
* #### bookmarks 中間テーブルの設定
* has_many :bookmarks
* has_many :users, through: :bookmarks
* #### genresの中間テーブルの設定
* has_many :facility_genres, dependent: :destroy
* has_many :genres, through: :facility_genres

##### 以下のコマンドでfacilitiesとgenresのどちらかを編集したときにもう片方も反映させる
* accepts_nested_attributes_for :facility_genres, allow_destroy: true

#### typeカラムは本来使えないが、使える様にするコマンド
* self.inheritance_column = :_type_disabled

#### typeをenumで定義
enum type:{facility: 0,gourmet:1}

## facility_genres
|Column|Type|Options|memo|
|------|----|-------|----|
|facility_id|references|-----|店舗・施設_id|
|genre_id| references|null: false|種類(どのような施設か)|
|created_at|datetime|null: false|作成日時|
|updated_at|datetime|null: false|更新日時|
### Association
* -belongs_to :facility
* -belongs_to :genre

facilityのジャンルを複数持たせるためのテーブル

## facility_images
|Column|Type|Options|memo|
|------|----|-------|----|
|facility_id|integer|------|店舗・施設_id|
|image|string|null: false|お店・施設の写真|
|order|integer|null: false|並び順|
|created_at|datetime|null: false|作成日時|
|created_user|string|null: false|作成者id|
|updated_at|datetime|null: false|更新日時|
### Association
* -belongs_to :facility, optional: true


## menus
|Column|Type|Options|memo|
|------|----|-------|----|
|facility_id|integer|------|店舗・施設_id|
|name|string|null: false|メニュー|
|price|integer|null: false|料金|
|image|string|defaults: null|メニューの写真|
|content|text|null: false|メニューの紹介|
|created_at|datetime|null: false|作成日時|
|updated_at|datetime|null: false|更新日時|
|created_user|string|null: false|作成者id|
|updated_user|string|null: false|更新者id|
### Association
* -belongs_to :facility, optional: true

## genres
|Column|Type|Options|memo|
|------|----|-------|----|
|name|string|null: false|種類(どんなジャンルのお店・施設か）|
|created_at|datetime|null: false|作成日時|
|updated_at|datetime|null: false|更新日時|

### Association
* has_many :facility_genres
* has_many :facilities, through: :facility_genres

## bookmarks
|Column|Type|Options|memo|
|------|----|-------|----|
|user_id|references|null: false|登録ユーザー_id|
|facility_id|references|------|店舗・施設_id|
|created_at|datetime|null: false|作成日時|
|updated_at|datetime|null: false|更新日時|

### Association
* -belongs_to :user
* -belongs_to :facility

model名：Inquiry
## inquiries

|Column|Type|Options|memo|
|------|----|-------|----|
|id|bigint|主キー|（問い合わせ番号)|
|status|integer| enum{ not_started: 0(未着手), in_progress: 1(対応中), done: 9（完了） } <br /> default:0  | 問い合わせステータス|
|name|string||ログイン状態：User.nicknameを自動補充 <br /> 非ログイン：自由入力|
|email|string||ログイン状態：User.emailを自動補充 <br /> 非ログイン：自由入力|
|subject|string||問い合わせ件名|
|message|string||問い合わせ本文|
|created_at|datetime||作成タイムスタンプ|
|updated_at|datetime||更新タイムスタンプ|
|user_id|bigint|外部キー|ログイン状態：User.idを自動補充 <br /> 非ログイン：null|
|kind|integer|enum kind: {inquiry: 0（問合せ）, new_facility:1（情報掲載依頼）, edit_facility:2（情報修正依頼）}|種類|
|admin_comment|string||管理者コメント|
|facility_id|bigint|外部キー|情報修正依頼(kind:2（情報修正依頼）の場合)：Facility.idを自動補充 <br /> それ以外：null|


### Association
* -belongs_to :user     ,optional: true
* -belongs_to :facility ,optional: true

## admin_users
|Column|Type|Options|memo|
|------|----|-------|----|
|email|string|null: false|メールアドレス
|encrypted_password|string|null: false|暗号化されたパスワード|
|reset_password_token|string|-----|パスワードリセット時のトークン|
|reset_password_sent_at|datetime|-----|パスワードリセットメール送信日時|
|remember_created_at|datetime|-----|sign_inページでログイン状態を維持する(Remember me)にチェックを入れてログインした日時|
|created_at|datetime|null: false|作成日時|
|updated_at|datetime|null: false|更新日時|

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

