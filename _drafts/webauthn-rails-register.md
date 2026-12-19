---
layout: post
title:  "ハードウェアセキュリティキーを使うサービスを書いてみる・観察編"
categories: webauthn fidou2f fido2 rails
---

2026年秋にTwitter/Xの日本語圏でYubiKeyが流行っているのを眺めて、そろそろ自分でサービス側を触ってみたいなあと思い始めました。その第一歩として、[勉強編]({% link _posts/2026-11-29-webauthn-api.md %})でWeb Authentication APIの概要をまとめ、[実装編]({% link _posts/2026-11-30-webauthn-rails.md %})でRailsアプリケーションを実装してみました。本編では、このアプリケーションの動作を観察していきます。

この記事で作業を進めているコードを[zunda/try-webauthn-rails](https://github.com/zunda/try-webauthn-rails)で公開しています。Force pushが起きる可能性が高いです。

本稿は作業の進捗に従って更新します。

## データベースの内容を観察する
ログインすると[現在のユーザーとセッションを表示するように変更](https://github.com/zunda/try-webauthn-rails/commit/b24239581499bfe3071f2e49a4a38f599ad8ad36)し、さらに、[登録されているWebAuthn認証をホーム画面に表示するように変更](https://github.com/zunda/try-webauthn-rails/commit/b24239581499bfe3071f2e49a4a38f599ad8ad36)してみました。

例えば、第二要素として登録したGoogle Titan Security Keyについて、データベースに下記のような情報が記録されていることがわかります。

| カラム | 値 |
|---|---|
| public_key | TODO: エンコード名 |
| nickname | Titan (登録時に入力したもの) |
| sign_count | 手元ではログインするたびに9ずつ増える |
| authentication_factor | second_factor |
| created_at | 登録時刻 |
| updated_at | 最終ログイン時刻 |

Rails 8のコードでは`Current.user`や`Current.session`で現在のユーザーやセッションを参照できるようになったようですが、これらのオブジェクトを利用できるようにするためには、まず、`authenticated?`を呼ぶ必要があるようです。`app/controllers/home_controller.rb`で下記のようにしてインスタンス変数に代入した情報をViewに渡すようにしてみました。

```ruby
class HomeController < ApplicationController
  # 中略
  def index
    if authenticated?
      user = Current.user
      @current = {
        "User": user,
        "Session": Current.session,
      }
      @webauthn_credentials = user.webauthn_credentials
    end
  end
end
```

### 公開鍵

公開鍵をデコードしてみます。webauthn-railsの依存先で認証情報を取り扱う[webauthn-ruby](https://github.com/cedarcode/webauthn-ruby)のコードを、テストを編集しながら彷徨うことで、データベースへ格納しているのはブラウザを通してハードウェアセキュリティキーから得られたJSONをデコードした内容のうち、公開鍵を`WebAuthn::Encoders::Base64UrlEncoder.encode()`したものであることがわかりました。`bundle exec rails console`で`irb`を起動して、このクラスに定義されている`decoded()`メソッドを呼んでみます。

```ruby
encoded = WebauthnCredential.find(1).public_key
decoded = WebAuthn::Encoders::Base64UrlEncoder.decode(encoded)
key = COSE::Key.deserialize(decoded) #=>
<COSE::Key::EC2:
 @alg=-7,
 @base_iv=nil,
 @crv=1,
 @d=nil,
 @key_ops=nil,
 @kid=nil,
 @x="32バイトのバイナリ列",
 @y="32バイトの別のバイナリ列">
```

この鍵は、[RFC 9053: CBOR Object Signing and Encryption (COSE): Initial Algorithms](https://www.rfc-editor.org/info/rfc9053/#name-ecdsa)より、EC2 (2座標楕円) 鍵で、`x`と`y`の値がそれぞれ256ビットなので、P-256の楕円暗号の公開鍵と言えそうです。`alg:-7`はECDSA w/ SHA-256なのでハッシュ関数はSHA-256のようです。
