# Text::Xslate

高速なテンプレートエンジン

https://metacpan.org/pod/Text::Xslate

## TTerseシンタックス

https://metacpan.org/pod/Text::Xslate::Syntax::TTerse

```perl
use strict;
use warnings;
use utf8;
use Amon2::Lite;# use Text::Xslate;

get '/' => sub {
    my $c = shift;
    return $c->render('index.tt', {
        hello => 'Hello, TTerse!', 
        taro => {name => 'taro', age => '17', weight => 55.8, height => 176.8, }, 
        olympic_year => [1896, 1900, 1904, 1908, ], 
        greeting => sub {
            my $name = shift;
            return "こんにちは、" . $name;
        }, 
    });
};

__PACKAGE__->to_app();

__DATA__
@@ index.tt
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>TTerse Syntax</title>
</head>
<body>
[% # コメント %]
<h1>[% hello #変数参照%]</h1>
[% # ハッシュの参照 %]
<p>[% taro.name %]</p>
<p>[% taro.age %]歳</p>
<p>[% taro.weight %]kg</p>
<p>[% taro.height %]cm</p>
[% # 配列の参照 %]
<p>[% olympic_year.0 %]</p>
<p>[% olympic_year[1] %]</p>
<p> 1 + 1 = [% 1 + 1 # 演算可能%]</p>
<p> "fizz" . "buzz" = [% "fizz" _ "buzz" # '_', '~'で文字列連結 %]</p>
<p>
[% # if文 %]
[% IF taro.age < 20 %]
未成年
[% ELSIF taro.age >= 20 %]
成人
[% ELSE %]
UNKOWON
[% END #IF %]
</p>
[% # foreach文 %]
[% FOREACH i IN olympic_year %]
<p>[% i %]</p>
[% END # FOREACH %]
[% # サブルーチン呼び出し %]
<p>[% greeting("John") %]</p>
</body>
</html>

```

### INCLUDE

### WRAPPER

### フィルタ
