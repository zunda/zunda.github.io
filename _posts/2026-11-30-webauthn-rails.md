---
layout: post
title:  "ハードウェアセキュリティキーを使うサービスを書いてみる・実装編"
date:   2026-11-30 16:10:00 -1000
last_modified_at: 2026-12-20 22:30:00 -1000
categories: webauthn fidou2f fido2 rails
---

2026年秋にTwitter/Xの日本語圏でYubiKeyが流行っているのを眺めて、そろそろ自分でサービス側を触ってみたいなあと思い始めました。その第一歩として、[勉強編]({% link _posts/2026-11-29-webauthn-api.md %})ではWeb Authentication APIの概要をまとめRuby on Railsでの実装例を参照しました。本稿では、[webauthn-rails](https://github.com/cedarcode/webauthn-rails) gemを利用してRailsアプリケーションを書いてみます。

いちからRailsのアプリケーションを書くのは久しぶりで、いろいろと作法を忘れています。おかしい点があれば[連絡先](https://zunda.ninja/contacts)にツッコミをいただけるとうれしいです。

この記事で書いたコードを[zunda/try-webauthn-rails](https://github.com/zunda/try-webauthn-rails)で公開しています。

## Rails Authentication system
[webauthn-railsのREADME](https://github.com/cedarcode/webauthn-rails#readme)によると、このgemは[Rails Authentication system](https://guides.rubyonrails.org/security.html)を基礎として構築されているとのこと。まずはRails 8デフォルトのauthentidation generatorを利用してパスワードでログインできるサービスを書く。

### Rails new
新しいディレクトリで`rails`コマンドが動くようにして対象のサービスの雛形を生成してもらう。執筆時の最新のRubyは4.0.10でした。`rails new`をするのも久しぶりなので、`--help`で表示されたオプションから不要そうなものをskipしておく。

```shell
$ mkdir x
$ cd x
$ rbenv local 4.0.10
$ bundle init
$ bundle add rails
$ bundle exec rails new try-webauthn-rails --skip-docker --skip-ci --skip-kamal --minimal
$ cd try-webauthn-rails
$ git add .
$ git commit -m 'Run rails new'
```

起動するかな？デュアルスタックで起動してくるんだ。ブラウザからRailsのロゴをあしらった簡素なページを閲覧することができた。

```shell
$ bundle exec rails db:migrate
$ bundle exec rails server
  # 中略
* Listening on http://127.0.0.1:3000
* Listening on http://[::1]:3000
  # 後略
```

### Rails generate authentidation
Rails Authentication systemのガイド[Securing Rails Applications](https://guides.rubyonrails.org/security.html#authentication)に従ってユーザー、パスワード、セッションを管理する機能を生成する。[Railsガイド](https://railsguides.jp/getting_started.html#%E8%AA%8D%E8%A8%BC%E6%A9%9F%E8%83%BD%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B)も参考にする。

```shell
$ bundle exec rails generate authentication
$ bundle exec rails db:migrate
$ git add .
$ git commit -m 'Run rails generate authentication'
```

テスト用のアカウントを作る。

```
$ bundle exec rails console
> User.create! email_address: "test@localhost", password: "password", password_confirmation: "password"
```

ログインしてみる。

```
$ bundle exec rails server
```

ブラウザで`http://localhost:3000/session/new`を閲覧するとログインするフォームを閲覧できる。上記のメールアドレスとパスワードを入力しログインすると下記のエラーが
表示され、ログインできたことがわかる。

> #### undefined local variable or method 'root_url' for an instance of SessionsController
>
> ```ruby
> def after_authentication_url
>   session.delete(:return_to_after_authenticating) || root_url
> end
> ```
>
> `app/controllers/concerns/authentication.rb:38:in 'Authentication#after_authentication_url'`

### ホームページの追加
```
$ bundle exec rails generate controller Home index
```

`config/routes.rb`で`/`からこのコントローラを参照する:

```ruby
Rails.application.routes.draw do
  #get "home/index"
  # 中略
  root "home#index"
end
```

ログイン後に`app/views/home/index.html.erb`が表示されるようになった。

`app/controllers/application_controller.rb`で`include Authentication`されているとデフォルトでページの閲覧にログイン済みのセッションを求めるようだ。生成された`app/controllers/home_controller.rb`に`allow_unauthenticated_access`を追加してログイン前でも閲覧できるようにする:

```ruby
class HomeController < ApplicationController
  allow_unauthenticated_access only: %i[ index ]
  # 中略
end
```

`app/views/layouts/application.html.erb`を編集して各ページにナビゲーションセクションを追加する。

```erb
# 前略
  <body>
    <nav>
      <%= button_to "Home", root_path, method: :get unless current_page?(root_path) %>
      <%= button_to "Log in", new_session_path, method: :get unless authenticated? or current_page?(new_session_path) %>
      <%= button_to "Log out", session_path, method: :delete if authenticated? %>
    </nav>
    <%= yield %>
  </body>
# 後略
```

追加されたテストが落ちるので`test/controllers/home_controller_test.rb`を下記のように変更する。

```ruby
require "test_helper"

class HomeControllerTest < ActionDispatch::IntegrationTest
  test "should get index" do
    get root_url
    assert_response :success
  end
end
```

ログアウト後にホームページに遷移する。`app/controllers/sessions_controller.rb`の`destroy`メソッドを下記の様に変更する。

```ruby
def destroy
  terminate_session
  redirect_to root_path, status: :see_other
end
```

`test/controllers/sessions_controller_test.rb`の`"destroy"`テストを下記のように変更する。

```ruby
test "destroy" do
  sign_in_as(User.take)

  delete session_path

  assert_redirected_to root_path
  assert_empty cookies[:session_id]
end
```

### パスワード操作の無効化
この実装ではパスワードの変更やリセットの機能は不要なので無効化しておく。

`config/routes.rb`で下記の行をコメントアウトし、

```ruby
resources :passwords, param: :token
```

`app/views/sessions/new.html.erb`で下記の行を削除し、

```erb
<%= link_to "Forgot password?", new_password_path %>
```

`test/controllers/passwords_controller_test.rb`を下記のように編集してすべてのテストをskipする。

```ruby
require "test_helper"

class PasswordsControllerTest < ActionDispatch::IntegrationTest
  setup { skip "Not impelmented"; @user = User.take }
# 後略
```

## Stimulus for Rails
[WebAuthn Railsが要求する](https://github.com/cedarcode/webauthn-rails#requirements)、[Stimulus for Rails](https://github.com/hotwired/stimulus-rails)をインストールする。このgemが動作するには、アプリケーションでJavaScriptが動作する環境(nodeか[Importmap for Rails](https://github.com/rails/importmap-rails))が必要なようだ。ここではImportmap for Railsを試す。

```shell
$ bundle add importmap-rails
$ bundle exec rails importmap:install
       apply  …/vendor/bundle/ruby/4.0.0/gems/importmap-rails-2.2.3/lib/install/install.rb
  Add Importmap include tags in application layout
      insert    app/views/layouts/application.html.erb
  Create application.js module as entrypoint
      create    app/javascript/application.js
  Use vendor/javascript for downloaded pins
      create    vendor/javascript
      create    vendor/javascript/.keep
  Configure importmap paths in config/importmap.rb
      create    config/importmap.rb
  Copying binstub
      create    bin/importmap
         run  bundle install --quiet
$ bundle add stimulus-rails
$ bundle exec rails stimulus:install
       apply  …/vendor/bundle/ruby/4.0.0/gems/stimulus-rails-1.3.4/lib/install/stimulus_with_importmap.rb
  Create controllers directory
      create    app/javascript/controllers
      create    app/javascript/controllers/index.js
      create    app/javascript/controllers/application.js
      create    app/javascript/controllers/hello_controller.js
  Import Stimulus controllers
      append    app/javascript/application.js
  Pin Stimulus
  Appending: pin "@hotwired/stimulus", to: "stimulus.min.js"
      append    config/importmap.rb
  Appending: pin "@hotwired/stimulus-loading", to: "stimulus-loading.js"
      append    config/importmap.rb
  Pin all controllers
  Appending: pin_all_from "app/javascript/controllers", under: "controllers"
      append    config/importmap.rb
         run  bundle install --quiet
```

## WebAuthn Rails
[WebAuthn RailsのREADME](https://github.com/cedarcode/webauthn-rails#usage)に従って進める。

```shell
$ bundle add webauthn-rails --group development
# 中略
Fetching webauthn-rails 0.1.2
Installing webauthn-rails 0.1.2
$ bin/rails generate webauthn_authentication
        gsub  app/controllers/sessions_controller.rb
      insert  app/controllers/concerns/authentication.rb
      create  app/controllers/passkeys_controller.rb
      create  app/controllers/webauthn_sessions_controller.rb
      create  app/controllers/second_factor_authentications_controller.rb
      create  app/controllers/second_factor_webauthn_credentials_controller.rb
      invoke  erb
      create    app/views/passkeys/new.html.erb
      create    app/views/second_factor_authentications/new.html.erb
      create    app/views/second_factor_webauthn_credentials/new.html.erb
      append    app/views/sessions/new.html.erb
      create  app/javascript/controllers/webauthn_credentials_controller.js
Appending: pin "@github/webauthn-json/browser-ponyfill", to: "https://ga.jspm.io/npm:@github/webauthn-json@2.1.1/dist/esm/webauthn-json.browser-ponyfill.js"
      append  config/importmap.rb
         run  bundle add webauthn
      create  config/initializers/webauthn.rb
    generate  migration
       rails  generate migration AddWebauthnToUsers webauthn_id:string
      invoke  active_record
      create    db/migrate/20261204022455_add_webauthn_to_users.rb
      insert  app/models/user.rb
      insert  config/routes.rb
      create  app/models/webauthn_credential.rb
    generate  migration
       rails  generate migration CreateWebauthnCredentials user:references! external_id:string:uniq public_key:string nickname:string sign_count:integer{8} authentication_factor:integer{1}!
      invoke  active_record
      create    db/migrate/20261204022456_create_webauthn_credentials.rb
      invoke  test_unit
      create    test/controllers/passkeys_controller_test.rb
      create    test/controllers/webauthn_sessions_controller_test.rb
      create    test/controllers/second_factor_authentications_controller_test.rb
      create    test/controllers/second_factor_webauthn_credentials_controller_test.rb
      create    test/system/manage_webauthn_credentials_test.rb
      create    test/test_helpers/virtual_authenticator_test_helper.rb

Almost done! Now edit `config/initializers/webauthn.rb` and set the `allowed_origins` and `rp_name` for your app.
```

`config/initializers/webauthn.rb`を下記のように編集する。

```ruby
WebAuthn.configure do |config|
  # This value needs to match `window.location.origin` evaluated by
  # the User Agent during registration and authentication ceremonies.
  config.allowed_origins = [ "http://localhost:3000" ]

  # Relying Party name for display purposes
  config.rp_name = "Try WebAuthn Rails"
end
```

データベースマイグレーションを走らせる。

```shell
$ bin/rails db:migrate
== 20261204022455 AddWebauthnToUsers: migrating ===============================
-- add_column(:users, :webauthn_id, :string)
   -> 0.0027s
== 20261204022455 AddWebauthnToUsers: migrated (0.0028s) ======================

== 20261204022456 CreateWebauthnCredentials: migrating ========================
-- create_table(:webauthn_credentials)
   -> 0.0053s
-- add_index(:webauthn_credentials, :external_id, {unique: true})
   -> 0.0011s
== 20261204022456 CreateWebauthnCredentials: migrated (0.0065s) ===============
```

### ホームページからのリンク
Passkeyや第二要素を追加するページへのリンクを追加する。`app/views/home/index.html.erb`を下記のように変更する。

```etb
<h1>Try WebAuthn Rails</h1>
<% if authenticated? %>
<ul>
<li><%= link_to "Add a second factor credential", new_second_factor_webauthn_credential_path %>
<li><%= link_to "Add a passkey", new_passkey_path %>
</ul>
<% else %>
<p>Add a user to this application through rails console:</p>
<pre>
$ bundle exec rails console
> User.create! \
    email_address: "test@localhost", \
    password: "password", \
    password_confirmation: "password"
</pre>
<% end %>
```

ここまでの作業で、このアプリケーションでログイン・ログアウト・第二認証要素の登録などができるようになった。

[観察編]({% link _posts/2026-12-21-webauthn-rails-register.md %})に続きます。
