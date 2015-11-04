# deamontools

デーモンプロセスの管理を行うツール群

## デーモンの開始

```
# ln path/to/app /service
```

## デーモンの停止

```
# svc -d /service/xxxd
```

## デーモンの再開

```
# svc -u /service/xxxd
```

## デーモンの再起動

```
# svc -t /service/xxxd
```

## デーモンの削除

```
# cd /service/xxxd
# rm /service/xxxd
# svc -dx . log
```

http://wata.blog.jp/archives/1674163.html

http://www.emaillab.org/djb/daemontools/daemontools-howto.html

https://unoh.github.io/2008/07/24/daemontools.html

http://blog.teksol.info/pages/daemontools/best-practices

## multilog

http://keisyu.hateblo.jp/entry/2014/02/12/234834

http://www.marronkun.net/linux/other/daemontools_000040.html

## インストール

* [centos6.5にdaemon toolsをインストールする](http://joppot.info/2014/07/22/1777)
* [[linux] CentOS(6.4) に daemontools をインストールした](http://d.hatena.ne.jp/amari3/20130826/1377491518)
* [Daemontools](http://www.productionmonkeys.net/guides/qmail-server/daemontools)
* [CentOS6にdaemontoolsをインストールするとそのままでは自動起動しない。](http://wp.kaz.bz/tech/2011/07/13/898.html)
* [HOW TO INSTALL DAEMONTOOLS ON CENTOS 6.4](http://www.lowfatgeek.com/linux/how-to-install-daemontools-on-centos-6-4/335/)
* [1分で出来る daemontools インストール (CentOS, Ubuntu)](http://upsnap.jp/archives/show/94)
* [CentOS6.4にmemcachedを入れた。](http://itochin2.hatenablog.com/entry/2014/01/26/151224)
* 

## デプロイ

http://wata.blog.jp/archives/1674163.html

## RPM

* [kteru/daemontools-rpm](https://github.com/kteru/daemontools-rpm)

## 使い方

* [daemontools経由でNginx、memcachedを動かす](http://bulkserver.jp/blog/2014/01/29/daemontools-nginx-memcached/)
* [daemontools でプロセス監視 (svscan, supervise, multilog)](http://keisyu.hateblo.jp/entry/2014/02/12/234834)
* [daemontoolsによるmemcachedの起動監視設定](http://blog.tsunokawa.net/entry/20121201/p1)
* [http://n8.hatenablog.com/entry/20110729/p1](http://n8.hatenablog.com/entry/20110729/p1)
* 

# 参考

* [wikipedia](https://ja.wikipedia.org/wiki/Daemontools)
* [daemontools](http://cr.yp.to/daemontools.html)
* [daemontools - 日本語版](http://www.emaillab.org/djb/tools/daemontools/top.html)
* [daemontools HOW-TO (α版)](http://www.emaillab.org/djb/daemontools/daemontools-howto.html)
* [daemontools のページ](http://www.unixuser.org/~euske/doc/daemontools/)