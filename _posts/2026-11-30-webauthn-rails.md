---
layout: post
title:  "ハードウェアセキュリティキーを使うサービスを書いてみる・実装編"
date:   2026-11-30 16:10:00 -1000
last_modified_at: 2026-12-03 16:15:00 -1000
categories: webauthn fidou2f fido2 rails
---

2026年秋にTwitter/Xの日本語圏でYubiKeyが流行っているのを眺めて、そろそろ自分でサービス側を触ってみたいなあと思い始めました。その第一歩として、[勉強編]({% link _posts/2026-11-29-webauthn-api.md %})ではWeb Authentication APIの概要をまとめRuby on Railsでの実装例を参照しました。本稿では、[webauthn-rails](https://github.com/cedarcode/webauthn-rails) gemを利用してサービスを書いてみます。

いちからRailsのアプリケーションを書くのは久しぶりで、いろいろと作法を忘れています。おかしい点があれば[連絡先](https://zunda.ninja/contacts)にツッコミをいただけるとうれしいです。

この記事で作業を進めているコードを[zunda/try-webauthn-rails](https://github.com/zunda/try-webauthn-rails)で公開しています。Force pushが起きる可能性が高いです。

本稿は作業の進捗に従って更新します。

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
      <%= button_to "Home", root_path unless current_page?(root_path) %>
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
