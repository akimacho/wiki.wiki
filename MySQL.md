# MySQL

http://dev.mysql.com/doc/refman/5.6/en/

http://dev.mysql.com/doc/refman/5.6/ja/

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