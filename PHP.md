# バージョン

```
$ php -v
PHP 5.6.12 (cli) (built: Aug 23 2015 18:49:45)
Copyright (c) 1997-2015 The PHP Group
Zend Engine v2.6.0, Copyright (c) 1998-2015 Zend Technologies
```

# DB操作系関数

## mysql_query($sql)

SQL文を投げる

```php
$sql = "..."// SQL文
$result = mysql_query($sql);
```

## mysql_num_rows()

テーブルの行数を返す

## mysql_fetch_assoc()

ハッシュ（連想配列，レコード）として結果の行を取得する

```php
$result = mysql_query($sql);
$tmp=mysql_fetch_assoc($result);
```

http://php.net/manual/ja/function.mysql-fetch-assoc.php

# セッション

## session_start()

セッションを開始する

## session_destory()

セッションを終了（破壊）する

```php
<?php
	session_start();// セッションを開始する
	session_destroy();// セッションを終了する
	header("Location: index.html");// index.htmlにリダイレクトする
?>
```

## セッションの取得・設定

```php
$_session['name'] = 'akimacho';
```

# ページ遷移

## header()

```php
// index.htmlにリダイレクトする
header("Loacation: index.html");
exit;
```

# クエリパラメタの取得

```
$query_paramator = $_POST['qeury'];
```

# define 

http://php.net/manual/ja/function.define.php



