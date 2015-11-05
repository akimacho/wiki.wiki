## インストール

```
# yum install mysql mysql-devel mysql-server mysql-utilities
```

## 起動

```
# service mysqld start
# chkconfig mysqld on
```

## 初期設定

```
# mysql_secure_installation
```

## 再起動

```
# service mysqld restart
```

## 停止

```
# service mysqld stop
```

## ログイン

```bash
$ mysql -u root -p # 管理者でログイン
$ mysql -u hoge -p
```

## ユーザ作成

```sql
CREATE USER 'hoge'@'localhost' IDENTIFIED BY 'xxxxxx';
```

## データベース作成

```sql
CREATE DATEBASE IF NOT EXISTS testdb;
```

## 権限の設定

```sql
GRANT ALL PRIVILEGES ON database_name.* TO hoge@localhost;
```

## 指定したデータベースの利用

```sql
USE my_db;
```

## データベース一覧

```sql
SHOW DATABASES;
```

## テーブル一覧

```sql
SHOW TABLES;
```

## テーブルのスキーマ表示

```sql
DESCRIBE my_table;
```

## 外部ファイルの実行

```
mysql> use testdb
Database changed
mysql> source foo.sql
mysql> ./foo.sql # also ok!
```

## my.cnf

http://tsuttayo.jpn.org/mysql/setting/

http://time-complexity.blogspot.jp/2013/10/mysqlmycnf.html

```
[mysqld]
datadir=/var/lib/mysql
socket=/var/lib/mysql/mysql.sock

symbolic-links=0

sql_mode=NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES

port = 3306
character-set-server = utf8
default-storage-engine=innodb
innodb_file_per_table

[mysql]
default-character-set=utf8

[mysqldump]
default-character-set=utf8

[client]
default-character-set = utf8
port=3306

[mysqld_safe]
log-error=/var/log/mysqld.log
pid-file=/var/run/mysqld/mysqld.pid
```

## チューニング

http://nick.hateblo.jp/entry/2014/01/26/183822

http://www.slideshare.net/yoku0825/mysql-31789267

http://ameblo.jp/principia-ca/entry-11923272810.html

http://gihyo.jp/dev/serial/01/MySQL-tuning-scale

http://www.oracle.com/technetwork/jp/ondemand/database/mysql/mysql-perftun-1484759-ja.pdf

http://blog.layer8.sh/ja/2011/12/23/mysqlを高速化したいときのチューニング/

# 参考

http://dev.mysql.com/doc/refman/5.6/en/

http://dev.mysql.com/doc/refman/5.6/ja/

http://blog.ybbo.net/2014/01/22/【シンプル】centos6にmysql5-6をyumで簡単にインストールする/