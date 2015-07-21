# DBMS

## mysql_query($sql)

SQL文を投げる

```php
$sql = "..."// SQL文
$result = mysql_query($sql);
```

## mysql_num_rows()

テーブルの行数を返す

## mysql_fetch_assoc()

？？？

# セッション

## session_start()

セッションを開始する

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


