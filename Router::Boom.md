# Router::Boom

https://metacpan.org/pod/Router::Boom

```perl
use strict;
use warnings;
use utf8;
use Plack::Request;
use Router::Boom;

# Router::Boomインスタンスを生成する
my $router = Router::Boom->new();
# ルールを追加する
$router->add(
    # ルートを指定する
    '/',
    # 返す値を登録する
    {
        controller => 'Root',
        action => 'index'
    }, 
);

my $app = sub {
    my $env = shift;
    my $req = Plack::Request->new($env);
    
    # match()により、ルートにマッチしているか調べる
    # match()の戻り値は、2つある
    # 1. add()で登録した戻り値
    # 2. pathから捕捉した情報
    my ($destination, $captured) = $router->match($req->path_info);
    
    # 得られたhashrefより、
    # コントローラを変える
    my $res = $req->new_response(200);
    $res->finalize;
}; 
```