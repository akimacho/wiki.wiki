#Teng

https://metacpan.org/pod/Teng

## do

```
# DBIのdo()メソッドを呼び出し、
# エラーの際は出力を整形してdieする
$teng->do(q{
  # SQL文
});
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