---
layout: post
title:  "新しいSSDにXubuntu 26.04 LTSをインストールする"
date:   2026-12-07 13:00:00 -1000
last_modified_at: 2026-12-17 11:20:00 -1000
categories: xubuntu
---

新しいSSDが届いたので新しいXubuntuをインストールします。[前回のメモ](https://zenn.dev/zunda/scraps/ef907395fb14f8)も参照しつつ進めました。SSDが到着してから半日の作業を3回ほどこなして、実用し始めることができました。

こまでは何か問題があって(もう忘れてる)電源を切っていたのだけど、Xubuntu 26.04にしてから初の昼ごはんのあとにはサスペンドから期待どおり復帰してくれました。ありがたいことです。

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

常用しているKeyboard.io AtreusではBIOSの操作がままならないので、HHKBをつなぎ、電源を入れます。マザーボードはASUSなので、電源を入れてDelキー(F2でもよい)を押してBIOSの操作画面を呼び出しました。上記で作成したUSBドライブもUSBーCポートに挿入してあります。下記のようなハードウェアが認識されていました。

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

変更が終わったら、EzMode - Save & Exitしました。You have not made any changes to BISO settingsという警告が気になりますが、次の再起動では期待通りXubuntu 26.04のログイン画面になりました。

## システムの設定
管理用アカウントでGUIからログインし、Applications Menu(ねずみのマーク)からSettings-Users and Groups、常用アカウント(`zunda`)を作成しました。ノーティフィケーションから促されて、パッケージの更新もしました。

デフォルトのバックグラウンドは水平線の位置が自然ではない感じがしてしまうので先代のSSDを下記でマウントしてコピーしてきたものを、デスクトップで右クリック - Desktop Settings...でBackgroundタブから選択しました。ログアウト後のログイン画面でも同じバックグラウンドが表示されるようです。

別のディレクトリに含まれる背景を選ぶときには、Folder:ドロップダウンから(ファイルではなく)ディレクトリを選択し、その後に、Wallpaper for my deskyopに表示された画像から気に入ったものを選びます。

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

### 追加のパッケージのインストールと設定
```shell
$ sudo apt install openssh-server postfix mailutils curl vim-nox logwatch
```

#### デフォルトのエディタの設定
```shell
$ sudo update-alternatives --set editor /usr/bin/vim.nox
```

#### Postfixの設定
上記のインストール時にInternet Siteを選択しました。先代のSSDの`/etc/postfix/sasl`以下から認証情報をコピーしてきて、下記を実行しました。`ファイル名.db`ができました。

```shell
$ sudo portmap /etc/posrfix/sasl/ファイル名
```

`main.cf`の編集をしました。

```shell
$ sudo mv /etc/postfix/main.cf{,.orig}
$ sudo cp /etc/postfix/main.cf{.orig,}
$ sudo vi /etc/postfix/main.cf
```

編集内容は下記のようになりました。

```diff
--- /etc/postfix/main.cf.orig	2026-12-06 20:21:06.498072612 -1000
+++ /etc/postfix/main.cf	2026-12-06 20:52:12.103938542 -1000
@@ -10,6 +10,9 @@
 #myorigin = $mydomain
 myorigin = /etc/mailname

+# appending .domain is the MUA's job.
+append_dot_mydomain = no
+
 # Text that follows the 220 code in the SMTP server's greeting banner.
 # You MUST specify $myhostname at the start due to an RFC requirement.
 smtpd_banner = $myhostname ESMTP $mail_name (Ubuntu)
@@ -63,7 +66,11 @@
 #relayhost = [gateway.example.com] #relayhost = [ip.add.re.ss]:port
 #relayhost = uucphost
-relayhost =
+relayhost = [smtp.gmail.com]:587
+smtp_sasl_auth_enable = yes
+smtp_sasl_password_maps = hash:/etc/postfix/sasl/上でコピーしたファイル
+smtp_sasl_security_options = noanonymous
+smtp_use_tls = yes

 # Where to look for Cyrus SASL configuration files.  Upstream default is unset
 # (use compiled-in SASL library default), Debian Policy says it should be
@@ -85,4 +92,4 @@
 smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache
 smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated defer_unauth_destination
 myhostname = 先に設定したFQDN
-inet_interfaces = all
+inet_interfaces = localhost
```

テストのメールを送ってみます。

```shell
$ echo This is a test | mail -s Test 自分のメールアドレス
```

`/etc/postfix/main.cf`に`append_dot_mydomain = no`を追加してfromヘッダのホスト部をFQDNではなくしないと、`/var/log/mail.log`で`status=sent`になっても、Gmailはメールを配達してくれないようです(後日、スパムフォルダに配信されていたのに気づきました)。Fromヘッダのホスト部がFQDNではない場合は、代わりにSMTPサーバへの接続の認証に使ったトークンの持ち主のGmailアドレスが使われるようにみえました。

rootへのメールを転送する。

```shell
$ sudo mv /etc/aliases{,.orig}
$ sudo cp /etc/aliases{.orig,}
$ sudo vi /etc/aliases
```

して、`/etc/aliases`に下記の行を追加しました。

```
root: 管理用アカウント
```

設定を反映して、管理用アカウントへのメールを更に自分のメールアドレスに転送します。

```shell
$ sudo newaliases
$ vi ~/.forward
```


#### sudoの記録
これまでは`sudo`が利用された時にメールを送るようにしていたのですが、[Ubuntu 25.10から採用された](https://discourse.ubuntu.com/t/adopting-sudo-rs-by-default-in-ubuntu-25-10/60583)sudo-rsでは[メールの送信はサポートしていない](https://github.com/trifectatechfoundation/sudo-rs/blob/main/FAQ.md#is-there-a-reason-to-not-switch-to-sudo-rs)ようです。まあいいか。

## 常用環境の設定
上記で作成した常用アカウントとしてGUIからログインします。

### 鍵
先代のSSDから`~/.gnupg`をコピーしてきました。 偶然ユーザーIDが同じになっているようでありがたい。

```shell
$ rsync -av /mnt/old/home/zunda/.gnupg .gnupg
```

SSH鍵はこのご時世なので新しく生成します。rsa3072の鍵ができました。

```shell
$ ssh-keygen -t rsa
```

SSH先には先代の鍵でログインして`~/.ssh/authorized_keys`を書き換えていきます。

```shell
$ ssh -i /mnt/old/home/zunda/.ssh/id_rsa ログイン先
$ vi ~/.ssh/authorized_keys
```

`-i`オプション無しでログインできたらおっけー。

```shell
$ ssh ログイン先
```

ssh-agentが動いていない。[Ask Ubuntuへの回答](https://askubuntu.com/a/1566646)に従って有効化してみます。

```shell
$ systemctl --user enable --now gcr-ssh-agent.socket
Created symlink '/home/zunda/.config/systemd/user/sockets.target.wants/gcr-ssh-agent.socket' → '/usr/lib/systemd/user/gcr-ssh-agent.socket'.
$ echo 'export SSH_AUTH_SOCK="${XDG_RUNTIME_DIR}/gcr/ssh"' >> ~/.xprofile
```

ログアウトしてログインしなおしました。

### 日本語入力
ibus-skkを試してみます。管理用アカウントで下記を実行して、

```shell
$ sudo apt install ibus-skk
$ sudo vi /usr/share/ibus/component/skk.xml
```

[ibus-skkを英語キーボードで使えるようにする - メモ程度な日記](https://akaneko85r.hatenablog.com/entry/2015/02/15/174847)に従って、

```xml
<layout>ja</layout>
```

を

```xml
<layout>us</layout>
```

にしました。

GUIからログインし、メニューパネルのキーボードのアイコンを右クリック - Preferences - IBus Preferencesから、

- Input Methodタブ - Add - Japanese - SKK
- Generalタブ - Next input method - … - Control-space

と設定すると、端末エミューレタとFirefoxで日本語を入力できるようになりました。

### デスクトップの設定
ねずみマーク-Settings-DesktopからBackgroundタブで背景を好みのものに。File/Launcher IconsタブからHomeとTrashをアンチェック。

ねずみマーク-Settings-Window ManagerからFocusタブ、Focus follows mouseを選択、DelayをShort、Raise window when clicking inside application windowをアンチェック、Advancedタブ、Window snappingのTo other windowsをチェック。Styleタブ、Numix。

ねずみマーク-Settings-Panerl、Panel 1のロックをはずし下に移動しロック。

ねずみマーク-Settings-Window Manager TweakesからAccessibilityタブ、Automatically tile windows when moving toward the screen edgeをアンチェック。

ねずみマーク-Settings-Window Manager TweakesからPlacementタブ、Minimum size of windows to trigger smart placementを最小に。

ねずみマーク-Settings-Xfce Screen SaverからScreensaverタブでRegard the computer as idle after 30 minutesに、Lock ScreenタブでLock the screen after the screensaver is active for 5 minutesに。

### ホームディレクトリのコピー
奮発してこれまでよりも大容量のSSDを買ったので、先代のSSDからまるまるコピーします。とはいえ、まるまるといっても手で書いたものは`~/c/`以下にあるな。

```shell
$ rsync -a /mnt/old/home/zunda/c/ ~/c
```

OSが代わったのでレポジトリに依っては`bundle install`が必要なのかもしれません。必要に応じて実行していきます。

### クリップボードをviで編集する
管理用アカウントで必要なコマンドをインストールします。

```shell
$ sudo apt install xsel
```

https://gist.github.com/zunda/0bd332688300339c3edd をcloneして、ねずみアイコン-Settings-KeyboardからApplication Shortcutsタブで下記を登録します。スクリプトへのパスは絶対パスで指定します。

```
exo-open --launch TerminalEmulator …/bin/scratch.sh
```

### 開発環境の構築
管理用アカウントでインストールします。

```shell
$ sudo apt install build-essential rbenv git
```

常用アカウントの`~/.bashrc`の最後に下記を追記しました。

```shell
# personal preferences
alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'

case "$TERM" in
xterm*|rxvt*)
    if type __git_ps1 >/dev/null 2>&1; then
        GIT_PS1_SHOWDIRTYSTATE=true
        GIT_PS1_SHOWUPSTREAM="auto"
        PS1="${PS1/\\$ /}\$(__git_ps1)\$ "
    fi
    PS1=${PS1/\$ /\\n$ }
    ;;
*)
    ;;
esac

eval "$(rbenv init -)"
export PATH=$HOME/c/bin:${PATH}
```

[ruby-build](https://github.com/rbenv/ruby-build)をインストールします。

```shell
$ git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build
```

`~/.vimrc`に下記を書いて、viがマウスに反応してしまうのを抑止しました。その他コードなどを書く時に手に馴染むようにしておきます。下記でインストールしたBizin Gothic
ではあいまい幅の文字は全角になっているようです。

```vim
set mouse=
set ts=2
set sw=2
set ai
set et
set ambiwidth=double
autocmd FileType make set noet sw=8 ts=8
autocmd FileType rust set sw=4 ts=4
autocmd FileType go set noet
```

Gitを設定しておきます。

```shell
$ git config --global user.name zunda
$ git config --global user.email zundan@gmail.com
$ git config --global commit.gpgsign true
```

#### Heroku CLI
[The Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)に従ってインストールスクリプトを利用してインストールします。

```shell
$ curl -o heroku-install-ubuntu.sh https://cli-assets.heroku.com/install-ubuntu.sh
```

スクリプトの内容を確認して、

```shell
$ sudo sh heroku-install-ubuntu.sh
```

#### Mastodonに触る
Mastodonに触るため、[Mastodonによるドキュメント](https://docs.joinmastodon.org/admin/install/#system-packages)に従って、追加のパッケージをインストールします。手元で確実に不要なものは割愛しました。

```shell
$ sudo apt install -y \
  imagemagick ffmpeg libvips-tools libpq-dev libxslt1-dev git \
  protobuf-compiler pkg-config autoconf bison build-essential \
  libssl-dev libyaml-dev libreadline-dev zlib1g-dev libffi-dev \
  libgdbm-dev nodejs redis-server postgresql \
  libidn-dev libicu-dev
$ sudo corepack enable
```

PostgreSQLにロールを用意します。

```
$ sudo -u postgres psql
> create role zunda with createdb login;
```

### Keybase
[The App - Install Linux | Keybase Docs](https://keybase.io/docs/the_app/install_linux)に従ってインストールします。管理用アカウントで、

```
$ curl --remote-name https://prerelease.keybase.io/keybase_amd64.deb
$ sudo apt install ./keybase_amd64.deb
```

常用アカウントで、

```
$ run_keybase
```

し、Log inから画面の指示に従って、電話のKeybaseアプリでQRコードを読みました。

自動起動してもらう必要はないので、ねずみマーク-Settings-Sessions and Startup-Application AutostartタブでKeybaseのチェックを外しておきました。これだけではログイン時にKeybaseの起動が失敗したとダイアログが表示されてしまうので、さらに、 [Keybaseによるドキュメント](https://book.keybase.io/docs/linux#autostart)に従って、

```shell
$ keybase ctl autostart --disable
```

しました。`.config/autostart/keybase_autostart.desktop`の内容:

```
[Desktop Entry]
Name=Keybase
Comment=Keybase Filesystem Service and GUI
Type=Application
Exec=env KEYBASE_AUTOSTART=1 run_keybase
Hidden=true
```

に、下記の行が追加されました。

```
X-GNOME-Autostart-enabled=false
```

### フォント
[Bizin Gothic](https://github.com/yuru7/bizin-gothic)を試してみます。[v0.0.4](https://github.com/yuru7/bizin-gothic/releases/tag/v0.0.4)からBizinGothic_v0.0.4.zipをダウンロードして、[How do I install fonts? - Ask Ubuntuへの回答](https://askubuntu.com/a/3706)に従って、常用アカウントで、

```
$ mkdir .local/share/fonts
$ cd .local/share/fonts
$ unzip ~/Downloads/BizinGothic_v0.0.4.zip 
Archive:  /home/zunda/Downloads/BizinGothic_v0.0.4.zip
   creating: BizinGothic_v0.0.4/
  inflating: BizinGothic_v0.0.4/BizinGothic-Bold.ttf  
  inflating: BizinGothic_v0.0.4/BizinGothic-Regular.ttf  
$ fc-cache -f -v
```

して一旦ログアウトし、端末のEdit-Preferences...のApperanceタブからBizin Gothic Regular 10を選びました。目が涼しくなった。

### 電話のバックアップ
先代で使っていた`jmtpfs`パッケージはXubuntu 26.04には提供されていないようです。代わりに`go-mtpfs`が使えるのかな？

```shell
$ sudo apt install go-mtpfs
```

バックアップスクリプトは下記のようにしました。マウントに失敗した場合には`rsync`コマンドがコピー元のディレクトリを見つけられないことで同期を止めてもらいます。

```shell
go-mtpfs ~/pixel &
rsync -avz --delete \
  ~/pixel/Internal\ shared\ storage/ \
  バックアップ先ホスト:/backup1/Backup/pixel9a/sdcard/
fusermount -u ~/pixel
```

マウントポイントは別途作っておきます。

```shell
$ mkdir ~/pixel
```

で、rsyncを走らせてみたら全部のファイルを再同期しているようです。えええ。`jmtpfs`と`go-mtpfs`とでファイルの見せかたがどこか違っているのだろうか…。
