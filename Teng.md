#Teng

https://metacpan.org/pod/Teng

## DBクラス

エントリポイント

## DBスキーマクラス

テーブル定義を記述するクラス

`Teng::Schema::Declare`のDSLを使ってTengのスキーマを定義する。

## 行クラス

なくてもいいのか？

===

# Example

テーブル

```sql
CREATE TABLE IF NOT EXISTS member (
    id           INTEGER NOT NULL PRIMARY KEY,
    name         VARCHAR(255)
);
```

DBクラス

```perl
# lib/MyApp/DB.pm
package MyApp::DB;
use strict;
use warnings;
use utf8;
use parent qw(Teng);

# プラグイン
__PACKAGE__->load_plugin('Count');
__PACKAGE__->load_plugin('Replace');
__PACKAGE__->load_plugin('Pager');

1;
```

DBスキーマクラス

```perl
package MyApp::DB::Schema;
use strict;
use warnings;
use utf8;

use Teng::Schema::Declare;

base_row_class 'Teng::DB::Row';

table {
    name 'member';
    pk 'id';
    columns qw(id name);
};

# other tables ...

1;
```

行クラス

Rowが行、Columnが列。両者が交わる部分がフィールド

```perl
package MyApp::DB::Row;
use strict;
use warnings;
use utf8;
use parent qw(Teng::Row);

1;
```

===

# Teng

## do

https://metacpan.org/pod/Teng#teng-do-sql-option-bind_values

```perl
# DBIのdo()メソッドを呼び出し、
# エラーの際は出力を整形してdieする
$teng->do(q{
  # SQL文
});
```

## Teng#insert

https://metacpan.org/pod/Teng#row-teng-insert-table_name-row_data

```perl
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

## Teng#search

https://metacpan.org/pod/Teng#itr-teng-search-table_name-search_condition-search_attr

コンテキストに応じて返る値が変わる。スカラーコンテキストならばTeng::Iteratorオブジェクトが、リストコンテキストならば行が返る。

```perl
my $itr = $teng->search(
    'user',# テーブル名
    {# 検索条件(WHERE句)
        id => [1, 2], 
    },
    {# オプション
        order_by => 'id'
    }
);
```

## Teng#single

Teng::Rowオブジェクトを1つ取得する

```perl
my $row = $teng->single(
    'user',# テーブル名
    {# 検索条件
        id =>1, 
    }, 
);
```

## Teng#search_named

https://metacpan.org/pod/Teng#itr-teng-search_named-sql-bind_values-table_name

```perl
# SQL文を実行しTeng::Iteratorオブジェクトを返す
my $iter = $teng->search_named(
    # SQL文
    q{
        SELECT * FROM user WHERE (id IN :ids);
    },
    # :idsの値を以下の値で置き換える
    {
        ids => [1, 2, 3], 
    }, 
    # テーブル名
    'user', 
);
```

## Teng#delete

```perl
# 特定のデータを削除する
# 削除した行の行番号が返る
my $delete_row_count = $teng->delete(
    'user', # テーブル名
    {# 削除条件
        id => [1, 2], 
    }, 
);
```

## Teng::Row#delete

```perl
# Teng::IteraterのnextメソッドはTeng::Rowオブジェクトを返す
while (my $row = $iter->next) {
    # 現在の行オブジェクトの属性値を削除する
    $row->delete;
}
```

## Teng::Row#get

https://metacpan.org/pod/Teng::Row#row-get_columns

```perl
# すべての行の属性値を返す
p $row->get_columns;
```

## Teng#update

```perl
# データを更新する
# 更新した行の行番号を返す
my $update_row_count = $teng->update(
    'user',# テーブル名
    {# 更新する行の属性値
        name => 'hoge',
    },
    {# 更新する行の指定条件
        id => 3
    }
);
```

## Teng::Iterator#next

https://metacpan.org/pod/Teng::Iterator#my-row-itr-next

```perl
# $ter->nextでTeng::Rowオブジェクトが返る
while (my $row = $iter->next) {
    p $row->get_columns;
}
```

## Teng::Schema::Loader

```perl
# $dbhから現在のテーブル情報を動的に取得して
# Teng用のSchemaを構築する
# Tengを継承し、かつ名前空間を持ったインスタンスを生成する
my $teng = Teng::Schema::Loader->load(
  dbh => $dbh,# DBハンドラ
  namespace => 'MyApp::DB',# プロジェクトの名前空間
);
```

# Example

```sql
CREATE TABLE bookmark (
    id      INTEGER PRIMARY KEY AUTOINCREMENT, 
    url     TEXT NOT NULL
);
```

```perl
package MyApp::DB::Schema;
use strict;
use warnings;
use utf8;
use Teng::Schema::Declare;

table {
    name 'bookmark';
    pk 'id';
    columns qw/id url/;
};

1;
```

```perl
package MyApp::DB;
use strict;
use warnings;
use utf8;

use parent qw/Teng/;

__PACKAGE__->load_plugin(qw/Count/);
__PACKAGE__->load_plugin(qw/Pager/);

1;
```

```perl
#!/usr/bin/env perl
use strict;
use warnings;
use MyApp::DB;
my $db = MyApp::DB->new(
  connect_info => ['dbi:SQLite:test.db', '', '',],
  schema => MyApp::DB::Schema->instance,
);
$db->insert('bookmark' => {url => 'http://exmaple.com/'});
my $iter = $db->search('bookmark' => {});
while (my $row = $iter->next) {
  # ...
}
```

===

# Teng::Schema



参考

http://gihyo.jp/dev/serial/01/perl-hackers-hub/003001

https://github.com/tokuhirom/teng-handbook/tree/master/ja

http://walf443.github.io/teng-doc/index.html