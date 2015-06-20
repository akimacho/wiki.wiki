# Amon2

http://amon.64p.org/

https://metacpan.org/pod/Amon2

## 設定ファイル

```
# 各モードに応じた設定を行う
config/
├── development.pl
├── production.pl
└── test.pl
```

## lib以下のファイル構成

```
lib/
├── MyApp
│   ├── DB
│   │   ├── Row.pm
│   │   └── Schema.pm
│   ├── DB.pm
│   ├── Web
│   │   ├── Dispatcher.pm
│   │   ├── Plugin
│   │   │   └── Session.pm
│   │   ├── View.pm
│   │   └── ViewFunctions.pm
│   └── Web.pm
└── MyApp.pm
```

## コンテキスト - MyApp and MyApp::Web

デフォルトで用意されるコンテキストクラス

```
MyApp.pm   # CLIなどのためのコンテキストオブジェクト
MyApp::Web # Webアプリに特化したコンテキストオブジェクト
```

コンテキストオブジェクトは、Amon2->context()で呼び出すことができる。

リクエストのたびに、MyApp::Webのインスタンスを生成し、$Amon2::CONTEXTに渡す。

http://amon.64p.org/components.html#myapp-load-config

## コンテキストクラスの継承関係

MyAppはAmon2のサブクラス、MyApp::WebはMyAppとAmon2::Webのサブクラスである。

https://metacpan.org/pod/Amon2

https://metacpan.org/pod/Amon2::Web

MyAppとMyApp周辺のクラス図は以下のようになっている。

![MyApp-UML-Class](https://github.com/akimacho/wiki/blob/master/img/Amon2_UML.png)

## コントローラ - MyApp::Web::Dispatcher

lib/MyApp/Web/Dispatcher.pm。

URLとアクションのマッピングには、Amon2::Web::Dispatcher::RouterBoomを用いる。

Amon2::Web::Dispatcher::RouterBoomは、[Router::Boom](https://github.com/akimacho/wiki/wiki/Router::Boom)のバインディングである。

```perl
package MyApp::Web::Dispatcher;
use strict;
use warnings;
use utf8;
use Amon2::Web::Dispatcher::RouterBoom;
get '/' => sub {
    # $cはMyApp::Webのインスタンス(コンテキストオブジェクト)である
    $c = shift;

    # データベースハンドル
    # $c->dbh
    # Amon2::Web::Request(Plack::Request)
    # のインスタンスを取り出す
    # $c->req
    # 例
    # # 自動的に文字コードのデコードがされている
    # $c->req->param('q')

    # レスポンスオブジェクトを返す
    return $c->render('index.tt');
}
1;
```

## ビュー - MyApp::Web::View

lib/MyApp/Web/View.pm

テンプレートエンジンには、[Text::Xslate](https://github.com/akimacho/wiki/wiki/Text::Xslate)を用いる。

## MyApp::DB

Tengを使って実現されている。

## トリガ機構

https://metacpan.org/pod/Amon2::Trigger

## Amon2::Web::Response

MyApp::Webのdispatcher()で返すオブジェクトはAmon2::Web::Response

スーパークラスはPlack::Response

```perl
use MyApp::Web::Dispatcher;
sub dispatch {
    return (MyApp::Web::Dispatcher->dispatch($_[0])
        or die "response is not generated");
}
```

$_[0]は、MyApp::Webである

https://metacpan.org/pod/Amon2::Web::Response

https://metacpan.org/pod/Plack::Response

## MyApp::Web::Request

MyApp::Web::Requestのスーパークラスは、Amon2::Web::RequestとPlack::Request。

https://metacpan.org/pod/Amon2::Web::Request

https://metacpan.org/pod/Plack::Request

## MyApp::Web::Response

MyApp::Web::Responseのスーパークラスは、Amon2::Web::ResponseとPlack::Response。

https://metacpan.org/pod/Amon2::Web::Response

https://metacpan.org/pod/Plack::Response

## メモ

違うテンプレートエンジンを使いたかったら、create_viewのところを変更すればよい。

# 参考

tokuhirom、”Amon2によるWebアプリケーションの高速開発”(『Perl徹底攻略』、pp.44-49)