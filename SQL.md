# 標準SQL

## 検索

### 句の記述順序

1. select
1. from 
1. where
1. group by
1. having
1. order by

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