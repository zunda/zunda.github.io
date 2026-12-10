---
layout: post
title:  "ハードウェアセキュリティキーを使うサービスを書いてみる・観察編"
date:   2026-12-31 00:00:00 -1000
categories: webauthn fidou2f fido2 rails
---

2026年秋にTwitter/Xの日本語圏でYubiKeyが流行っているのを眺めて、そろそろ自分でサービス側を触ってみたいなあと思い始めました。その第一歩として、[勉強編]({% link _posts/2026-11-29-webauthn-api.md %})でWeb Authentication APIの概要をまとめ、[実装編]({% link _posts/2026-11-30-webauthn-rails.md %})でRailsアプリケーションを実装してみました。本編では、このアプリケーションの動作を観察していきます。

この記事で作業を進めているコードを[zunda/try-webauthn-rails](https://github.com/zunda/try-webauthn-rails)で公開しています。Force pushが起きる可能性が高いです。

本稿は作業の進捗に従って更新します。

ログインすると現在のユーザーとセッションを確認できるようにしました:
- https://github.com/zunda/try-webauthn-rails/commit/454865dbd0e6f8cef51b2ce454c77a33393d87af
- https://github.com/zunda/try-webauthn-rails/commit/b24239581499bfe3071f2e49a4a38f599ad8ad36
