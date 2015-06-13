# Router::Simple

https://metacpan.org/pod/Router::Simple

```perl
use strict;
use warnings;
use utf8;
use Plack::Request;
use Router::Simple;
# Router::Simpleインスタンスの生成する
my $router = Router::Simple->new;

# $routerにルールを追加する
$router->connect(
    # URLパターン
    '/', 
    # URLパターンにマッチした場合、以下のhash_refが返える
    {
        controller => 'Root',
        action => 'index', 
    }, 
    # オプション HTTPメソッドなどを指定可能
    {
        method => 'POST', 
    }
);
my $app = sub {
    my $env = shift;
    my $req = Plack::Request->new($env);
    
    # URLパターンにマッチしたら、connectで指定したhash_refが返る
    my $p = $router->match($req->env);
    
    # 得られたhashrefより、
    # コントローラを変える
};
```