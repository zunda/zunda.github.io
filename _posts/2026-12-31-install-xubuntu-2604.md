---
layout: post
title:  "新しいSSDにXubuntu 26.04 LTSをインストールする"
date:   2026-12-31 00:00:00 -1000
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

| 順位 | 内容 | 備考 |
|--:|---|---|
| 1 | Ubuntu (Samsung SSD 970 EVO Plus 250GB) | これまで利用していたM.2 |
| 2 | Samsung SSD 970 EVO Plus 250GB | UEFIパーティションかな？ |
| 3 | SATA6G_3: ASUS DRW-24B!ST | DVD-Rドライブ |
| 4 | UEFI: USB, Partition 2 | 上記で作成したUSBドライブ |
| 5 | USB | |

インストーラの起動とネットワークへの接続の確認をします。

BIOS画面からリブートして、DelキーでBIOSにアクセスし、F8キーでUEFI: USB, Partition 2を選択し、Try or Install Xubuntuを選択して、何分間か起動を待ちました。

デスクトップが表示されたら、右上のネットワークのアイコンから、Available networks - 家のネットワークのSSIDを選択し、WiFiのパスワードを入力したところ、インターネットに接続できました。WiFiアダプタはPCIバスに接続してあるもので、インストーラの`lspci`コマンドで`Network controller: Qualcomm Atheros AR93xx Wireless Network Adapter (rev 01)`と認識されていました。

## インストール
インストーラのデスクトップのInstall Xubuntu 26.04.1 LTSアイコンをダブルクリックして下記のように進めました。デスクトップもGUIもディスプレイ本来のピクセル数で表示され、USB接続のマウス(トラックボール)も使えるの、すごいよねえ。

ハードディスクの時代には`/home`を別のパーティションにして使い回していたのですが、SSDは寿命もありそうなのでコピーしていくことにします。

- Choose your language: English
- Keyboard layout: English (US)
- Connect to the internet: さきほど接続したSSID
- Update available: An update is available for the install: Update now (初めて見た)
- Update ready: Please close the install and relaunch the to continue (ほうほう、インストーラを再起動して進めます)
- How would ou like to install Xubuntu?
  - Interactive installation: これ
  - Automated with autoinstall file
  - Automated with Landscape
- What apps would you like to install to start with?
  - Xubuntu Minimal
  - Xubuntu Desktop: これ
- Install recommended proprietary software? (ノンフリーのものね、堕落しているので両方有効にしてしまいます)
  - Install third-party software for graphcis and Wi-Fi hardware
  - Downalod and install support for additional media formats
- How do you want to install Xubuntu? (インストール先の選択)
  - Manual
- Manual partitioning
  - 選択しとして表示された下記のうち、
    - sda (123.06 GB): たぶんインストーラのUSBドライブ
    - sdb (500.11 GB): 今回のインストール先
    - mvme0n1 (250.06 GB): 先代のM.2 SSD
  - Device fo rboot loader installation: sdbを選択すると、sdb1としてFAT32 1.13GBの/boot/efiが追加され、
    - Free spaceを選択し、+ボタンを押し、残り全部をExt4にしてMount pointを/にして、
    - Nextボタンを押し、
- Create your account: sudo用のアカウントをつくり、計算機名としてFQDNを指定して、
- Select your timezone: Pacific/Honolulu
= Install

インストールが始まり、20分弱で再起動を促されました。USBドライブを取り外してEnterキーを押し、再起動してもらいました。BIOSのブート順は変化していないので、Xubuntu 24.04が起動しました。

### 起動順の設定
もう一度再起動し、DelキーでBIOSのメニューを得て、Advanced Menu - Bootから下記のようにしました。

| 順位 | 内容 |
|--:|---|
| 1 | Ubuntu (SATA6G_5: Samsung SSD 870 EVO 500GB) |
| 2 | Ubuntu (Samsung SSD 970 EVO Plus 250GB) |
| 3 | Samsung SSD 970 EVO Plus 250GB |
| 3 | SATA6G_3: ASUS DRW-24B!ST |

変更が終わったら、EzMode - Save & Exitしました。You have not made any changes to BISO settingsという警告が気になりますが、次の再起動では期待通りUbuntu 26.04のログイン画面になりました。

## システムの設定
管理用アカウントでGUIからログインし、Applications Menu(ねずみのマーク)からSettings-Users and Groups、常用ユーザーを作成しました。ノーティフィケーションから促されて、パッケージの更新もしました。

デフォルトのバックグラウンドは水平線の位置が自然ではない感じがしてしまうので先代のSSDを下記でマウントしてコピーしてきたものを、デスクトップで右クリック - Desktop Settings...でBackgroundタブから選択しました。ログアウト後のログイン画面でも同じバックグラウンドが表示されるようです。

### 先代のSSDのマウント
端末で

```shell
$ sudo mkdir /mnt/old
$ sudo vi /etc/fstab
```

して、

```
/dev/nvme0n1p2 /mnt/old ext4 ro,noauto
```

を追記して、

```shell
$ sudo mount /mnt/old
```

しました。
