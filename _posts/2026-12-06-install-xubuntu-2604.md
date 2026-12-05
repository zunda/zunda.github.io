---
layout: post
title:  "新しいSSDにXubuntu 26.04 LTSをインストールする"
date:   2026-12-06 00:00:00 -1000
categories: xubuntu
---

新しいSSDが届いたので新しいXubuntuをインストールします。

## 現状
手元のデスクトップでXubuntu 24.04.5 LTSが走っています。ルートファイルシステムがM.2のSSDに格納されています。

```shell
$ df -HT | grep -v tmpfs
Filesystem     Type      Size  Used Avail Use% Mounted on
/dev/nvme0n1p2 ext4      245G  192G   41G  83% /
efivarfs       efivarfs  132k   51k   76k  41% /sys/firmware/efi/efivars
/dev/nvme0n1p1 vfat      510M  6.5M  504M   2% /boot/efi
```

コードを書いたりしているホームディレクトリの合計は150 GB弱のようです。

```shell
$ sudo du -sh /home
145G	/home
```

## インストーラの準備
[Xubuntuのダウンロードページ](https://xubuntu.org/download/)からリンクを辿り、`xubuntu-26.04.1-desktop-amd64.iso`をダウンロードしました。同じページからハッシュをダウンロードして確認しました。

```
$ grep xubuntu-26.04.1-desktop-amd64.iso SHA256SUMS | sha256sum -c
xubuntu-26.04.1-desktop-amd64.iso: OK
```

[Xubuntuのドキュメント](https://docs.xubuntu.org/user/C/installation.html#preparation)に従って、USBドライブをUSBポートに挿入し、`gnome-disks`コマンドでUSBドライブを選択し、右上のハンバーガーメニューからRestore Disk Image...でイメージを書き込みました。このアプリケーションによると、イメージは5.2GBとのこと。
