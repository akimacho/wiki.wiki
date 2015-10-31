# パッケージの確認

```
$ rpm -q postfix
```

# 設定

Postfixの設定ファイル `/etc/postfix`

```
# エラーを4xxに留める
soft_bounce = yes
# ホスト名(FQDN)
myhostname = host.example.com
# メールサーバが属するドメイン名
mydomain = exmaple.com
# メールアドレスの@以下が指定されていない場合に保管する値
myorigin = $mydomain
# SMTPでの接続を待ち受けるネットワーク・インタフェースを指定する
inet_interfaces = all
# IPv4とIPv6双方で通信できる場合の動作
inet_protocols = all
# メールの配送を許可する宛先のドメイン名
mydestination = $myhostname, localhost.$mydomain, localhost
# 内部ネットワーク
mynetworks = 192.168.0.0/24, 127.0.0.0/8, [fe80::]/64, [::1]/128
# VRFYコマンドを禁止する
disable_vrfy_command = yes
# メールのリレー制限
smtpd_recipient_restrictions = permit_mynetworks, check_relay_domains, reject
# 受信拒否の設定
smtpd_sender_restrictions = reject_non_fqdn_sender
# SMTP HELOあるいはEHLOの制限
smtpd_helo_restrictions = reject_invalid_helo_hostname, reject_non_fdqn_helo_hostname, 
reject_unknown_helo_hostname
```

# 起動

```
# service postfix start
```

# 停止

```
# service postfix abort
```

# 通常停止

```
# service postfix stop
```

http://dev.classmethod.jp/cloud/aws/mail_server_with_postfix_and_dovecot/

http://www.sakura-vps.net/postfix-settings-for-sakura-vps/