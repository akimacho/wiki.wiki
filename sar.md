システムリソースの管理

# sysstatの導入

http://www.server-world.info/query?os=CentOS_6&p=sysstat

# システム稼働情報の収集

CPU使用状況を確認する

```
# sar -u -f /var
```

メモリ使用状況を確認する

```
```

ディスクI/Oの状況を確認する

```
```

スワップイン・スワップアウトの発生状況を確認する

```
```

ネットワークパケット送受信の状況を確認する

```
```

すべてのデータを確認する

```
```

[サーバが重い時、sar(sysstat)で簡易なボトルネック特定 - Qiita](http://qiita.com/kidach1/items/07637a5baa0da7d52e6a)

# 参考

* https://gist.github.com/mbbx6spp/1429161
* http://naoberry.com/tech/sar/
* http://linux.just4fun.biz/逆引きUNIXコマンド/システム情報を取得する・sarコマンド.html
* http://qiita.com/kidach1/items/07637a5baa0da7d52e6a
* http://www-01.ibm.com/support/knowledgecenter/?lang=ja#!/ssw_aix_61/com.ibm.aix.cmds5/sar.htm