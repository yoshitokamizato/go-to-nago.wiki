# deviseで新しくアクションを追加したとき、resourceがうまく渡せない件について

## 結論
アクションを追加したいコントローラーで以下のコマンドを使って、before_actionをオーバーライドする

`prepend_before_action :authenticate_scope!`

## 解説
この**authenticate_scope!**が現在のresourceを渡すアクション
これでbefore_actionをオーバーライドすることで、resourceで値を渡せるように

### 例 
**パスワード変更のアクションを追加したいとき**

devise/registrations_controller.rbに以下を追加

`prepend_before_action :authenticate_scope!, only: [使用するアクション]`

こんな感じ
```
class RegistrationsController < Devise::RegistrationsController
　prepend_before_action :authenticate_scope!, only: [:edit, :edit_password, :update, :update_password, :destroy]
  .
  .
  .
```

## 参考サイト

[Railsでdeviseを使用してプロフィール編集ページとは別でパスワード編集ページを自作する方法](https://qiita.com/oharu0329/items/829e88569642a10f9058)
