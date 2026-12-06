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

## ハードウェアの準備
インストール対象のデスクトップ計算機の筐体を開けて、到着したSSDを2.5インチベイに取り付け、電源とSATAケーブルをつなぎました。

常用しているKeyboard.io AtreusではBIOSの操作がままならないので、HHKBをつなぎ、電源を入れます。マザーボードはASUSなので、電源を入れてDelキー(F2でもよい)を押してBIOSの操作画面を呼び出しました。下記のようなハードウェアが認識されていました。

| ポート | 内容 |
|---|---|
| SATA6G_3 | ASUS DRW-24B1ST j ATAPI |
| SATA6G_6 | Samsung SSD 870 EVO 500GB (500.1GB) |

ブートメニューは下記のようになっていました。

| 準備 | 内容 | 備考 |
|--:|---|---|
| 1 | Ubuntu (Samsung SSD 970 EVO Plus 250GB) | これまで利用していたM.2 |
| 2 | Samsung SSD 970 EVO Plus 250GB | UEFIパーティションかな？ |
| 3 | SATA6G_3: ASUS DRW-24B!ST | DVD-Rドライブ |
| 4 | UEFI: USB, Partition 2 | 上記で作成したUSBドライブ |
| 5 | USB | |

インストーラの起動とネットワークへの接続の確認をします。

BIOS画面からリブートして、DelキーでBIOSにアクセスし、F8キーでUEFI: USB, Partition 2を選択し、Try or Install Xubuntuを選択して、何分間か起動を待ちました。

デスクトップが表示されたら、右上のネットワークのアイコンから、Available networks - 家のネットワークのSSIDを選択し、WiFiのパスワードを入力したところ、インターネットに接続できました。WiFiアダプタはPCIバスに接続してあるもので、インストーラの`lspci`コマンドで`Network controller: Qualcomm Atheros AR93xx Wireless Network Adapter (rev 01)`と認識されていました。
