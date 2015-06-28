# 標準SQL

## 検索

### 句の記述順序
 
1. SELECT <列名>, ...
1. FROM <テーブル名>, ... 
1. WHERE <行に対する条件>, ...
1. GROUP BY <列名>, ...
1. HAVING <グループに対する条件>, ...
1. ORDER BY <並べ替えの基準となる列>, ...

### 句の実行順序

1. from
1. where
1. group by
1. having
1. select
1. order by

### 演算子

|演算子|意味|
|:-:|:-:|
|+|加算|
|-|減算|
|*|乗算|
|/|除算|
|=|等しい|
|<>|等しくない|
|>=|以上|
|>|より大きい|
|<=|以下|
|<|より小さい|
|IS NULL|NULLかどうか|
|IS NOT NULL|NULLでないかどうか|
|NOT|否定|
|AND|論理積|
|OR|論理和|

### 集約関数

集約関数が書けるのは

* SELECT句
* HAVING句
* ORDER BY句

だけ

### 使い分け

* 選択結果から重複を除外したい -> DISTINCT
* 集約した結果を求めた -> GROUP BY句

* 行に対する指定条件 -> WHERE句
* グループに対する指定条件 -> HAVING句

### 外部キー

親テーブル

```sql
CREATE TABLE Parent(
  hoge TEXT PRIMARY KEY
) ENGINE=InnoDB;
```

```sql
CREATE TABLE child (
  foo TEXT, 
  FOREIGN KEY (foo) REFERENCES Parent(hoge)
);
```

参考: http://www.dbonline.jp/mysql/table/index11.html