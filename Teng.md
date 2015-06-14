#Teng

https://metacpan.org/pod/Teng

## do

https://metacpan.org/pod/Teng#teng-do-sql-option-bind_values

```
# DBIのdo()メソッドを呼び出し、
# エラーの際は出力を整形してdieする
$teng->do(q{
  # SQL文
});
```

## Teng#insert()

https://metacpan.org/pod/Teng#row-teng-insert-table_name-row_data

```
# データを登録する
# 挿入した行のオブジェクト(Teng:Row)を返す
my $row = $teng->insert(
    'user',# テーブル名
    {
        id => 1, 
        name => 'walf443', 
        age => 26, 
    }
); 
```

## Teng#fast_insert

https://metacpan.org/pod/Teng#last_insert_id-teng-fast_insert-table_name-row_data

Teng::Rowオブジェクトがいらない場合は、faste_insert()を用いる

```perl
$last_insert_id = $teng->fast_insert($table_name, \%row_data);
```

## Teng::Row#get

https://metacpan.org/pod/Teng::Row#row-get_columns

```perl
# すべての行の属性値を返す
p $row->get_columns;
```

## Teng::Schema::Loader

```
# $dbhから現在のテーブル情報を動的に取得して
# Teng用のSchemaを構築する
# Tengを継承し、かつ名前空間を持ったインスタンスを生成する
my $teng = Teng::Schema::Loader->load(
  dbh => $dbh,# DBハンドラ
  namespace => 'MyApp::DB',# プロジェクトの名前空間
);
```

参考

http://gihyo.jp/dev/serial/01/perl-hackers-hub/003001

https://github.com/tokuhirom/teng-handbook/tree/master/ja

http://walf443.github.io/teng-doc/index.html