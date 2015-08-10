```
$ iptables -L
Chain INPUT (policy ACCEPT)
target     prot opt source               destination

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination
```

## iptablesの設定

```
*filter
:INPUT    DROP    [0:0]
:FORWARD  DROP    [0:0]
:OUTPUT   ACCEPT  [0:0]
:SERVICES -       [0:0]
-A  INPUT -i  lo  -j  ACCEPT
-A  INPUT -p  icmp  --icmp-type echo-request  -m  limit --limit 1/s --limit-burst 4 -j  ACCEPT
-A  INPUT -p  tcp --tcp-flags ALL NONE -j DROP
-A  INPUT -p  tcp ! --syn -m state --state NEW -j DROP
-A  INPUT -p  tcp -m  state --state ESTABLISHED,RELATED -j  ACCEPT
-A  INPUT -p  tcp -m  state --state NEW -j  SERVICES
-A  INPUT -p  udp --sport 53  -j  ACCEPT
-A  INPUT -p  udp --sport 123 --dport 123 -j  ACCEPT
-A  SERVICES  -p  tcp --dport xxx -j  ACCEPT
-A  SERVICES  -p  tcp --dport 80    -j  ACCEPT
-A  SEAVICES  -p  tcp --dport 443   -j  ACCEPT
COMMIT
```

# ファイアフォール

> クライアントからネットワーク経由で接続できるサービスの種類を制限することで、Linuxサーバが想定外の目的で使用されることを防止します。

p.331

例えば、Webサーバとして構築したLinuxサーバならば、Webサービスだけに接続を許可する

|IPアドレス|ポート番号|
|:-:|:-:|
|接続先サーバを指定する|デーモンプロセスを指定する|

## iptablesの設定ファイル

`/etc/sysconfig/iptables`

`-j`オプションで**ACCEPT**あるいは**REJECT**を指定する。

`--state NEW`は、クライアントから新しく送信されたパケットを指定する。

`--dport`は、`--destination-port`の略で接続先のTCPポート番号を指定する。

`-i lo`は、ループバックアドレスに対応するもので、同じLinuxサーバ上のプロセスからのパケットをすべて受け入れる。

`-p icmp`は、ICMPプロトコルのパケットにマッチする。ICMPプロトコルは主にpingで使われる。

### /etc/sysconfig/iptablesの例

```
/* 一度接続に成功した後のパケットは以下の条件に照合する */
/* "-j ACCEPT"と指定されているので、httpデーモンに届く */
-A INPUT -m state ESTABLISHED,RELATED -j ACCEPT
-A INPUT -p icmp -j ACCEPT
/*  */
-A INPUT -i lo -j ACCEPT
/* 以下の条件は、SSH接続にパケットの条件 */
-A INPUT -m state --state NEW -m tcp --dport 22 -j ACCEPT
/* "Webブラウザによる接続前"の状態で、Webブラウザから最初に届くパケットは以下の条件に照合する */
-A INPUT -m state --state NEW -m tcp --dport 80 -j ACCEPT
/* 以下の条件は、Sambaで使うパケットの条件 */
-A INPUT -m state --state NEW -m tcp --dport 445 -j ACCEPT
/* 上で指定された以外のポート番号がしてされたパケットは、以下の条件に照合する */
/* "-j REJECT"が指定されているので、破棄される */
-A INPUT -j REJECT --reject-with icmp-host-prohibited
```

## ネットワークソケットの確認

TCP接続用のネットワークソケットを表示する

`netstat -nat`

### StateがESTABLISHEDの場合

クライアントのネットワークソケットと相互接続された状況

* Local Address ... サーバ側のアドレスとポート番号
* Foreign Address ... クライアント側のアドレスとポート番号

### StateがTIME_WAITの場合

クライアントとの接続が切れたネットワークソケットで、数分後に自動で消滅する

### StateがLISTENの場合

* Local Address ... 接続を受け付けるIPアドレスとポート番号

"0.0.0.0"の場合は、どのIPアドレスを指定しても受付可能

"127.0.0.1"の場合は、ループバックアドレスで、同じLinuxサーバ上のプロセスからの接続を受け付ける


# 参考

* [iptablesの設定方法](https://help.sakura.ad.jp/app/answers/detail/a_id/2423)
