---
layout: post
title:  "ハードウェアセキュリティキーを使うサービスを書いてみる・勉強編"
date:   2026-11-29 16:40:00 -1000
categories: webauthn fidou2f fido2 rails
---

2026年秋にTwitter/Xの日本語圏でYubiKeyが流行っているのを眺めて、そろそろ自分でサービス側を触ってみたいなあと思い始めました。その第一歩として、本稿では、ウェブブラウザとハードウェアセキュリティキーのやりとりを担うWeb Authentication API (WebAuthn)を中心に、サービスとFIDO2 (Passkey)やFIDO U2F (認証の第二要素)準拠のハードウェアセキュリティキーとがどのようにやりとりするのか、MDNによるドキュメント[Web Authentication API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API)を要約します。

このRailsアプリケーションの実装を始めました。[実装編]({% link _posts/2026-11-30-webauthn-rails.md %})を更新していきます。

## Web Authentication API
WebAuthnとも呼ばれるこのAPIは、ウェブブラウザなどのユーザーエージェントのJavaScript環境で動作して、サービス(relying party)とハードウェアセキュリティキーなど認証器とのやりとりを仲介するもので、

- 公開鍵暗号鍵対の生成とユーザーの登録、そして、
- 生成した公開鍵暗号鍵対によるユーザーの認証

を担う。

WebAuthnの扱う認証情報や認証器には下記の様な種類がある。ここで扱うFIDO U2FやFIDO2準拠のハードウェアセキュリティキーは、roaming authenticatorが保持しているdiscoverbleなresident keyということになる。

### WebAuthnが扱う認証情報
WebAuthnの扱う認証情報(クレデンシャル)には、

- Discoverbleなresident key (認証器が私有鍵を知っている)と、
- Non-discoverableなnon-resident key (認証器はサービスから暗号化された私有鍵を教えてもらって手元のマスターキーで復号する)

がある。

定義上、Passkeyはすべてdiscoverableとのこと。FIDO U2Fの第二要素としてのハードウェアセキュリティキーが持っている公開鍵暗号鍵対も、discoverableだろう。

いっぽう、パスワードマネージャには、ユーザーから入力されたマスターキーによってサービスから提供された暗号化されたnon-resident keyを復号して公開鍵暗号鍵対を取り出し、認証に利用するものもありそうだ。

### WebAuthnが扱う認証器
Wikipediaのページ[WebAuthn](https://en.wikipedia.org/wiki/WebAuthn)によると、認証情報を生成したり保持したりして、サービスから送られられたチャレンジ(暗号学的に安全な乱数)に対して署名したアサーションを返却する認証器には、

- Platform authenticator (Android --- のデフォルトのパスワードマネージャだろうか、Apple Keychain、あるいは、Windows Helloなど)と、
- Roaming authenticator (電話機 --- 認証器として利用する場合だろう、あるいは、ハードウェアセキュリティキー）

がある。

## WebAuthnによる認証情報の登録
非同期関数[`navigator.credentials.create()`](https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/create)を呼ぶ。引数に指定したオブジェクトに依ってFIDO U2F準拠のハードウェアセキュリティキーやFIDO2準拠のハードウェアセキュリティキーとやりとりし、戻り値のうち必要な情報をサービスに返却することで、サービスが公開鍵などの認証情報を保管することができそうだ。

## WebAuthnによるユーザーの認証
非同期関数[`navigator.credentials.get()`](https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/get)を呼ぶ。認証情報の登録時と同様、サービスから送付したチャレンジに認証器が保管している私有鍵で署名したアサーションを返却する。この署名付きアサーションをサービスが検証することで、保管してある公開鍵に対応した私有鍵が認証器に保管されていることを確認してユーザーを認証できそうだ。

## 実装例
上記の2つの関数の引数に渡すオプションは多岐にわたっていてすべてを試すことは現実的ではなさそうだ。ここでは、Ruby on Railsでwebauthn-rails gemを利用してFIDO U2FやFIDO2で認証するサービスを書いてみたい。

これまでの実装例として、2023年12月の「[Passkeys を完全に理解するために Rails で実装してみた with Remix - STORES Product Blog](https://product.st.inc/entry/2023/12/12/222708)」がある。この記事では[webauthn-ruby](https://github.com/cedarcode/webauthn-ruby#usage) gemを利用している。このgemは、実装例として、

- FIDO U2F準拠の認証器のために[webauthn-2fa-rails-demo](https://github.com/cedarcode/webauthn-2fa-rails-demo)を、
- FIDO2準拠の認証器のために[webauthn-rails-demo-app](https://github.com/cedarcode/webauthn-rails-demo-app)を

公開してくれている。

webauthn-rubyレポジトリのオーナー[Cedarcode](https://github.com/cedarcode)は、[webauthn-rails](https://github.com/cedarcode/webauthn-rails) gemも公開してくれている。このgemではRailsのジェネレータやPasskeyや第二要素を追加するパスなども提供しているようだ。

[実装編]({% link _posts/2026-11-30-webauthn-rails.md %})に続きます。
