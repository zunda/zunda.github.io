---
layout: post
title:  "ハードウェアセキュリティキーを使うサービスを書いてみる・観察編"
categories: webauthn fidou2f fido2 rails
---

2026年秋にTwitter/Xの日本語圏でYubiKeyが流行っているのを眺めて、そろそろ自分でサービス側を触ってみたいなあと思い始めました。その第一歩として、[勉強編]({% link _posts/2026-11-29-webauthn-api.md %})でWeb Authentication APIの概要をまとめ、[実装編]({% link _posts/2026-11-30-webauthn-rails.md %})でRailsアプリケーションを実装してみました。本編では、このアプリケーションの動作を観察していきます。

この記事で作業を進めているコードを[zunda/try-webauthn-rails](https://github.com/zunda/try-webauthn-rails)で公開しています。Force pushが起きる可能性が高いです。

本稿は作業の進捗に従って更新します。

## ブラウザで実行されているJavaScriptコード
[勉強編]({% link _posts/2026-11-29-webauthn-api.md %})で見たように、ブラウザとハードウェアセキュリティキーとがやりとりするには、非同期関数`navigator.credentials.create()`や`navigator.credentials.get()`が呼ばれている。これらの非同期関数を含むコードがどこで生成されているか確認した。

これらの関数は、ポリフィルを通して呼ばれているようだ。

[実装編]({% link _posts/2026-11-30-webauthn-rails.md %})で実装したアプリケーションのサーバを動かしておいて、ブラウザで開発者ツールを開いておいて、ログインした状態で第2要素を追加するパス`/second_factor_webauthn_credentials/new`を閲覧すると、`https://ga.jspm.io/npm:@github/webauthn-json@2.1.1/dist/esm/webauthn-json.browser-ponyfill.js`をメモリキャッシュからロードしている (実際にはimportmap経由で手元のアプリケーションからロードしているのだろう) ことがわかった。

このレポジトリ[github/webauthn-json](https://github.com/github/webauthn-json/)はすでにパブリックアーカイブになっていて、

> As of March 2025, stable versions of all major browsers now support the following methods:
> - `PublicKeyCredential.parseCreationOptionsFromJSON(…)`
> - `PublicKeyCredential.parseRequestOptionsFromJSON(…)`
> - `PublicKeyCredential` → `.toJSON()`

と書いてある。

2026年12月現在は、このポリフィルは、webauthn-rails-0.1.2が生成した`app/javascript/controllers/webauthn_credentials_controller.js`から関数名を`createWebAuthnJSON()`や`getWebAuthnJSON()`に変えた上で呼ばれている。これらの関数に渡すオプションは、アプリケーションの`./create_options`への`POST`リクエストで取得していて、これらの関数が返す結果はフォームの送信としてアプリケーションに返しているようだ。

```javascript
import { Controller } from "@hotwired/stimulus";
import { create as createWebAuthnJSON, get as getWebAuthnJSON } from "@github/webauthn-json/browser-ponyfill";

export default class extends Controller {
  static targets = ["credentialHiddenInput", "submitButton"];
  static values = { optionsUrl: String }

  connect() {
    this.submitButtonTarget.disabled = false;
  }

  async create() {
    try {
      const optionsResponse = await fetch(this.optionsUrlValue, {
        method: "POST",
        body: new FormData(this.element),
        headers: {
          "X-CSRF-Token": document.querySelector('meta[name="csrf-token"]')?.getAttribute("content")
        },
      });

      const optionsJson = await optionsResponse.json();
      if (optionsResponse.ok) {
        const credentialOptions = PublicKeyCredential.parseCreationOptionsFromJSON(optionsJson);
        const credential = await createWebAuthnJSON({ publicKey: credentialOptions });

        this.credentialHiddenInputTarget.value = JSON.stringify(credential);

        this.element.submit();
      } else {
        alert(optionsJson.errors?.[0] || "Unknown error");
      }
    } catch (error) {
      alert(error.message || error);
    }
  }

  async get() {
    try {
      const optionsResponse = await fetch(this.optionsUrlValue, {
        method: "POST",
        body: new FormData(this.element),
        headers: {
          "X-CSRF-Token": document.querySelector('meta[name="csrf-token"]')?.getAttribute("content")
        },
      });

      const optionsJson = await optionsResponse.json();

      if (optionsResponse.ok) {
        const credentialOptions = PublicKeyCredential.parseRequestOptionsFromJSON(optionsJson);
        const credential = await getWebAuthnJSON({ publicKey: credentialOptions });

        this.credentialHiddenInputTarget.value = JSON.stringify(credential);

        this.element.submit();
      } else {
        alert(optionsJson.errors?.[0] || "Unknown error");
      }
    } catch (error) {
      alert(error.message || error);
    }
  }
}
```

ポリフィルのコードは[`webauthn-json/browser-ponyfill.ts`](https://github.com/github/webauthn-json/blob/ac82604/src/webauthn-json/browser-ponyfill.ts)より、下記のように`navigator.credentials.create()`や`navigator.credentials.get()`をラップしている:

```typescript
export async function create(
  options: CredentialCreationOptions,
): Promise<RegistrationPublicKeyCredential> {
  const response = (await navigator.credentials.create(
    options,
  )) as RegistrationPublicKeyCredential;
  response.toJSON = () => createResponseToJSON(response);
  return response;
}

// 中略

export async function get(
  options: CredentialRequestOptions,
): Promise<AuthenticationPublicKeyCredential> {
  const response = (await navigator.credentials.get(
    options,
  )) as AuthenticationPublicKeyCredential;
  response.toJSON = () => getResponseToJSON(response);
  return response;
}
```

これをふまえて、[アプリケーションがWebAuthn関数に渡すオプションとWebAuthn関数から得られた結果をログに残すように変更](https://github.com/zunda/try-webauthn-rails/commit/1fe6e81715b8dc4f399b5ba180a5fd81781b708a)した。ログには認証器に送られたチャレンジの値なども記録されるので注意が必要だろう。

## データベースの内容を観察する
ログインすると[現在のユーザーとセッションを表示するように変更](https://github.com/zunda/try-webauthn-rails/commit/b24239581499bfe3071f2e49a4a38f599ad8ad36)し、さらに、[登録されているWebAuthn認証をホーム画面に表示するように変更](https://github.com/zunda/try-webauthn-rails/commit/b24239581499bfe3071f2e49a4a38f599ad8ad36)してみる。

例えば、第二要素として登録したGoogle Titan Security Keyについて、データベースに下記のような情報が記録されていることがわかる。

| カラム | 値 |
|---|---|
| `public_key` | COSE形式の公開鍵をBase64URLエンコードしたもの (下記) |
| `nickname` | Titan (登録時に入力したもの) |
| `sign_count` | 手元ではログインするたびに9ずつ増える |
| `authentication_factor` | `second_factor` |
| `created_at` | 登録時刻 |
| `updated_at` | 最終ログイン時刻 |

Rails 8のコードでは`Current.user`や`Current.session`で現在のユーザーやセッションを参照できるようになったようだが、これらのオブジェクトを利用できるようにするためには、まず、`authenticated?`を呼ぶ必要があるようだ。`app/controllers/home_controller.rb`で下記のようにしてインスタンス変数に代入した情報をViewに渡すようにしてみた。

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

公開鍵をデコードしてみる。webauthn-railsの依存先で認証情報を取り扱う[webauthn-ruby](https://github.com/cedarcode/webauthn-ruby)のコードを、テストを編集しながら彷徨うことで、データベースへ格納しているのはブラウザを通してハードウェアセキュリティキーから得られたJSONをデコードした内容のうち、公開鍵を`WebAuthn::Encoders::Base64UrlEncoder.encode()`したものであることがわかった。`bundle exec rails console`で`irb`を起動して、このクラスに定義されている`decoded()`メソッドを呼んでみる。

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

この鍵は、[RFC 9053: CBOR Object Signing and Encryption (COSE): Initial Algorithms](https://www.rfc-editor.org/info/rfc9053/#name-ecdsa)より、EC2 (two coordinate elliptic curve) 鍵タイプで、`x`と`y`の値がそれぞれ256ビットなので、P-256の楕円暗号の公開鍵と言えそうだ。`alg:-7`はelliptic curve digital signature algorithm (ECDSA) w/ SHA-256なのでハッシュ関数はSHA-256のようだ。
