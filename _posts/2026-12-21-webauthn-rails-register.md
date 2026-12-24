---
layout: post
title:  "ハードウェアセキュリティキーを使うサービスを書いてみる・観察編"
date:   2026-12-21 16:40:00 -1000
last_modified_at: 2026-12-23 21:20:00 -1000
categories: webauthn fidou2f fido2 rails
---

2026年秋にTwitter/Xの日本語圏でYubiKeyが流行っているのを眺めて、そろそろ自分でサービス側を触ってみたいなあと思い始めました。その第一歩として、[勉強編]({% link _posts/2026-11-29-webauthn-api.md %})でWeb Authentication APIの概要をまとめ、[実装編]({% link _posts/2026-11-30-webauthn-rails.md %})でRailsアプリケーションを実装してみました。本編では、このアプリケーションの動作を観察していきます。

これらの記事の執筆を通して、筆者はWebAuthnなどについて生半可なことを実感しています。おかしい点について[連絡先](https://zunda.ninja/contacts)にツッコミをいただけるとうれしいです。

これらの記事で書いたコードを[zunda/try-webauthn-rails](https://github.com/zunda/try-webauthn-rails)で公開しています。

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

なお、第2要素の登録の際には、上記で記録するようにしたログにはデジタル署名等の情報は含まれていなかった。

## WebAuthn関数呼び出し
上記の変更によってWebAuthn関数に渡しているオプションと返却されている値を確認できる。

### WebAuthn関数へ渡すオプション
#### 認証器の追加
第2要素やPasskeyを追加するために`/second_factor_webauthn_credentials/new`や`/passkeys/new`でフォームを表示して、認証器のニックネームを記入してボタンを押した際には、アプリケーションへの`POST`リクエストに対して、`navigator.credentials.create()`に渡すオプションが返される。このオプションには第2要素を追加する場合もPasskeyを追加する場合もほとんど違いがない。

下記は第2要素を追加する場合とPasskeyを追加する場合の共通部分。

```yaml
--- !ruby/object:WebAuthn::PublicKeyCredential::CreationOptions
relying_party: !ruby/object:WebAuthn::RelyingParty
  algorithms:
  - ES256
  - PS256
  - RS256
  encoding: :base64url
  allowed_origins:
  - http://localhost:3000
  allowed_top_origins:
  id:
  name: Try WebAuthn Rails
  verify_attestation_statement: true
  verify_cross_origin: false
  credential_options_timeout: 300000
  silent_authentication: false
  acceptable_attestation_types:
  - None
  - Self
  - Basic
  - AttCA
  - Basic_or_AttCA
  - AnonCA
  legacy_u2f_appid:
  attestation_root_certificates_finders: []
  encoder: !ruby/object:WebAuthn::Encoder
    encoder_klass: !ruby/class 'WebAuthn::Encoders::Base64UrlEncoder'
timeout: 300000
extensions: {}
hints:
attestation:
attestation_formats:
exclude_credentials:
exclude:
- 省略
pub_key_cred_params:
algs:
rp: !ruby/object:WebAuthn::PublicKeyCredential::RPEntity
  name: Try WebAuthn Rails
  id:
user: !ruby/object:WebAuthn::PublicKeyCredential::UserEntity
  name: test@localhost
  id: 省略
  display_name: test@localhost
raw_challenge: !binary |-
  省略
```

`exclude`キーにはこれまでに登録した認証器が列挙されるのだろう。例えば、第2要素として登録してあるGoogle Titan Security Keyを、同じユーザーとして、Passkeyとしても登録しようとすると、フォームのページが、

> An attempt was made to use an object that is not, or is no longer, usable.

と警告を表示し、続いて、ブラウザが、

> This device is alredy registered. Try a different device.localhost.

というメッセージを表示する。

`authenticator_selection`には違いが見られ、第2要素を追加する場合は

```yaml
authenticator_selection:
  :resident_key: discouraged
  :user_verification: discouraged
```

Passkeyを追加する場合は

```yaml
authenticator_selection:
  :resident_key: required
  :user_verification: required
```

となった。[WebAuthn Railsが提供しているジェネレータのテンプレート](https://github.com/cedarcode/webauthn-rails/tree/main/lib/generators/webauthn_authentication/templates/app/controllers)に定義されている値が、アプリケーションのコントローラにコピーされて、使われているのだろう。

#### 認証器の検証
第2要素を登録したユーザーとしてログインする際にはアプリケーションから第2要素を求める。

```yaml
--- !ruby/object:WebAuthn::PublicKeyCredential::RequestOptions
relying_party: !ruby/object:WebAuthn::RelyingParty
  algorithms:
  - ES256
  - PS256
  - RS256
  encoding: :base64url
  allowed_origins:
  - http://localhost:3000
  allowed_top_origins:
  id:
  name: Try WebAuthn Rails
  verify_attestation_statement: true
  verify_cross_origin: false
  credential_options_timeout: 300000
  silent_authentication: false
  acceptable_attestation_types:
  - None
  - Self
  - Basic
  - AttCA
  - Basic_or_AttCA
  - AnonCA
  legacy_u2f_appid:
  attestation_root_certificates_finders: []
  encoder: !ruby/object:WebAuthn::Encoder
    encoder_klass: !ruby/class 'WebAuthn::Encoders::Base64UrlEncoder'
timeout: 300000
extensions: {}
hints:
rp_id:
allow_credentials:
allow:
- 省略
- 省略
user_verification: discouraged
raw_challenge: !binary |-
  省略
```
第2要素としての認証器の検証の際のオプション`user_verification: discouraged`が、Passkeyでのログインの際には`user_verification: required`に変化していた。

## データベースの内容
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

Passkeyとして登録したGoogle Titan Security Keyについては、`authentication_factor`が`first_factor`となっていた。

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

同じハードウェアセキュリティキーを別のユーザーの第2要素として登録した場合には、`x`や`y`は最初に登録したものと別の値になった。ハードウェアセキュリティキーが、第2要素の登録の都度、公開鍵暗号鍵対を生成しているように見える。下記のようにFIDO2をサポートしないGitHubのロゴの付いた古いYubiKeyでも同様だった。

```shell
$ ykman info
Device type: FIDO U2F Security Key
Firmware version: 4.1.8
Enabled USB interfaces: FIDO

Applications
Yubico OTP  	Disabled
FIDO U2F    	Enabled
FIDO2       	Not available
OATH        	Not available
PIV         	Not available
OpenPGP     	Not available
YubiHSM Auth	Not available
```

## ハードウェアセキュリティキーのPIN
PIN (Personal Identification Number、数字だけではなくアルファベットなども設定できるようだ) を設定していないハードウェアセキュリティキーはPasskeyとして登録できない。

手元のGoogle Titan Security Key USB-Aと、Mozilla Firefox 162.0 (64-bit) Snap for Ubuntu canonical-002 - 1.0あるいLadybird Alpha 2026.52.0 (839165a3e2) Linux, x86_64ではログイン済みのアカウントにPasskeyを登録できないようだ。登録の過程でハードウェアセキュリティキーに触れると、アプリケーションが

> Verification failed: WebAuthn::UserVerifiedVerificationError

というエラーを表示する。

### Google ChromeでのPINの設定
macOS Sequoia 15.8.3のGoogle 158.9.0.8154.108では、PINを設定するダイアログに促されてPINを設定してPasskeyとして登録できた。この手順でPINを設定した後には、FirefoxでPasskeyを設定できた。

Google Chromeは、Titan Security KeyのPINのリセットにも利用できるようだ。macOSでChromeを開き、`chrome://settings/securityKeys`より「Reset your security key」をクリックし指示に従ったところ、このメニューの下の行の「This will delete all data on the security keym including its PIN」という注記のほかには特に警告を表示せずリセットが完了した。この状態になったGoogle Titan Security Keyではこれまでに登録した第2要素やPasskeyでの認証をできなくなっていた。

Google Chromeで、Passkeyの登録と独立にPINを設定できる。macOSでChromeを開き、`chrome://settings/securityKeys`より「Create a PIN」をクリックし、指示に従って上記でリセットしたGoogle Titan Security KeyをUSBポートに挿入して操作したら、FirefoxでもPasskeyとして登録できる状態に戻った。このメニューには、「Protect your security key with a PIN (Personal Identification NUmber)」と注記がある。

これらの操作はFIDO2に従ったものだろうから、Google Chromeから、YubiKeyのPINと認証情報のリセットやPINの設定も可能かもしれない。

### ykmanコマンドでのYubiKeyの設定
YubiKeyをPasskeyとして利用する場合、[Yubicoから提供されているツール](https://www.yubico.com/support/download/)でもPINの設定ができそうだ。[Yubicoによるサポートは終わっている](https://www.yubico.com/support/download/yubikey-manager/)が、Ubuntuでは`yubikey-manager`パッケージ(手元では5.8.0-4)で利用可能な`ykman`コマンドは下記のようなヘルプを表示する。

```shell
$ ykman fido -h
Usage: ykman fido [OPTIONS] COMMAND [ARGS]...

  Manage the FIDO applications.

  Examples:

    Reset the FIDO (FIDO2 and U2F) applications:
    $ ykman fido reset

    Change the FIDO2 PIN from 123456 to 654321:
    $ ykman fido access change-pin --pin 123456 --new-pin 654321

Options:
  -h, --help  show this message and exit

Commands:
  info          display general status of the FIDO2 application
  reset         reset all FIDO applications
  access        manage the PIN for FIDO
  config        manage FIDO configuration
  credentials   manage discoverable (resident) credentials
  fingerprints  manage fingerprints
```
