## Users

|  Column |  Type  | Options | memo |
| ----    | ----   |-------- |----  |
|  id     |        | 
|  last_name     |  string    | null: false | 姓
|  first_name|string|null:false|名
|age|integer|null:false|年齢
|sex|string|null:false|性別（ラジオボタン）
|prefecture|integer|null:false|住んでる都道府県（プルダウン形式）
|thumbnail|string|
|role|integer|enum {general: 0, owner: 1, admin: 2}, default: 0|userの権限|
|profile|text||プロフィール文
|email|string|null: false|メールアドレス
|password|string|null: false|パスワード