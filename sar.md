システムリソースの管理

# sysstatの導入

http://www.server-world.info/query?os=CentOS_6&p=sysstat

# システム稼働情報の収集

CPU使用状況を確認する

```
# sar -u -f /var/log/sa/saXX
```

メモリ使用状況を確認する

```
# sar -r -f /var/log/sa/saXX
```

ディスクI/Oの状況を確認する

```
# sar -b -f /var/log/sa/saXX
```

スワップイン・スワップアウトの発生状況を確認する

```
# sar -w -f /var/log/sa/saXX
```

ネットワークパケット送受信の状況を確認する

```
# sar -n DEV -f /var/log/sa/saXX
```

すべてのデータを確認する

```
# sar -A -f /var/log/sa/saXX
```

[サーバが重い時、sar(sysstat)で簡易なボトルネック特定 - Qiita](http://qiita.com/kidach1/items/07637a5baa0da7d52e6a)

[システム稼働データ収集スクリプト - Linux at IBM](http://www-06.ibm.com/jp/linux/tech/doc/attachments/00401e6c_perflog_tool_v2_5a.pdf)

# 参考

* https://gist.github.com/mbbx6spp/1429161
* http://naoberry.com/tech/sar/
* http://linux.just4fun.biz/逆引きUNIXコマンド/システム情報を取得する・sarコマンド.html
* http://qiita.com/kidach1/items/07637a5baa0da7d52e6a
* http://www-01.ibm.com/support/knowledgecenter/?lang=ja#!/ssw_aix_61/com.ibm.aix.cmds5/sar.htm