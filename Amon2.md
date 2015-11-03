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

---

# チートシート

# Amon2最速マスター

想定しているAmon2のバージョンは、**6.12**です。

## イントロ

### インストールする

```
$ cpanm Task::Amon2
```

### 雛形をつくる

Amon2に同封されている`amon2-setup.pl`コマンドを使ってアプリの雛形をつくることができます。

```
$ amon2-setup.pl MyApp
```

Flavorと呼ばれるアプリの雛形を指定することで、アプリの雛形を生成します。Flavorの指定はコマンドラインオプション`--flavor`を利用します。`--flavor`を省略した場合のFlavorはBasicになります。

```
$ amon2-setup.pl --flavor=Basic MyApp
$ amon2-setup.pl --flavor=Lite MyApp
$ amon2-setup.pl --flavor=Minimu MyApp
$ amon2-setup.pl --flavor=Large MyApp
```

### 立ち上げてみる

`Basic Flavor`でしたら、scriptディレクトリ内にある`myapp-server`スクリプトを実行することでWebサーバを立ち上げることができます。

```
$ perl -Ilib script/myapp-server
```

---

## ルーティング

### GET/POSTメソッドで振り分ける

ルーティングは、`lib/MyApp/Web/Dispatcher.pm`に記述します。ルーティングつまりURLとアクションのマッピングには`Amon2::Web::Dispatcher::RouterBoom`を用います。なお`Amon2::Web::Dispatcher::RouterBoom`は、`Router::Boom`のバインディングです。他にも、ルーティングモジュールには、`Router::Simple`のバインディングである`Amon2::Web::Dispatcher::RouterSimple`や`Amon2::Web::Dispatcher::Lite`を使うことができます。

```perl
package MyApp::Web::Dispatcher;
use strict;
use warnings;
use utf8;
use Amon2::Web::Dispatcher::RouterBoom;

any '/' => sub {
  my $c = shift;
  # $cは、コンテキストオブジェクトで、
  # MyAppやMyApp::Webのメソッドを呼び出すことができます
  ...;
};
get '/entry' => sub {
  my $c = shift;
  ...;
};
post '/entry' => sub {
  my $c = shift;
  ...;
};
1;
```

### URLの一部をキャプチャする

`/entry/1`や`/entry/2`、`/entry/3`のようにURLの一部をキャプチャする場合は、以下のようにします。

```perl
get '/entry/:id' => sub {
  my ($c, $args) = @_;
  my $id = $args->{id};
  ...;
};
```

以下のように、正規表現によるパターンマッチでルーティングを行うこともできます。

```
get '/entry/{year:[0-9]+}' => sub {
  my ($c, $args) = @_;
  my $year = $args->{year};
  ...;
}
```

参考

* [Amon2::Web::Dispatcher::RouterBoom](https://metacpan.org/pod/Amon2::Web::Dispatcher::RouterBoom)
* [Router::Boom](https://metacpan.org/pod/Router::Boom)
* [Amon2::Web::Dispatcher::RouterSimple](https://metacpan.org/pod/Amon2::Web::Dispatcher::RouterSimple)
* [Router::Simple](https://metacpan.org/pod/Router::Simple)
* [Amon2::Web::Dispatcher::Lite](https://metacpan.org/pod/Amon2::Web::Dispatcher::Lite)

## コントローラ

### リクエストパラメータを取得する

`$c->req`でPlack::RequestのバインディングであるAmon2::Web::Requestオブジェクトを取り出すことができます。

```perl
post '/entry' => sub {
  my $c = shift;
  my $body = $c->req->param('body');
  ...;
};
```

### デバグ用のログを出力する

Amon2 6.11 documentationではログの出力に`Log::Minimal`が推奨されています。

参考

* [Logging - Amon2 6.11 documentation](http://amon.64p.org/logging.html)
* [Log::Minimal](https://metacpan.org/pod/Log::Minimal)

### テンプレートをレンダリングする

`render`メソッドを使うことで、テンプレートファイルに値を渡してレンダリングを行います。実際には、`Text::Xslate`の`render`メソッドが呼び出されます。

```perl
get '/' => sub {
  my $c = shift;
  return $c->render('index.tx', {
    message => 'Hello Amon2', 
  });
};
```

参考

* [Test::Xslate](https://metacpan.org/pod/Text::Xslate#tx-render-file-vars-:Str)

### JSONを出力する

`render_json`メソッドを用います。`Amon2::Plugin::Web::JSON`を読み込む必要がありますが、Basic Flavorでは、すでに読み込まれるようになっています。

```perl
get '/json' => sub {
  my $c = shift;
  my $result = {
    status  => 'OK', 
    message => 'I am Fine!', 
  };
  return $c->render_json($result);
};
```

参考

* [Amon2::Plugin::Web::JSON](https://metacpan.org/pod/Amon2::Plugin::Web::JSON)
* [Outputting data other than HTML - Amon2 6.11 documentation](http://amon.64p.org/output.html)

### リダイレクトさせる

指定したURLへのリダイレクトには、`redirect`メソッドを使います。

```perl
get '/dummy' => sub {
  $c = shift;
  return $c->redirect('/');
};
```

参考

* [Amon2::Web](https://metacpan.org/pod/Amon2::Web#c-redirect-location-:-Str-parameters-:-Plack::Response)

--- 

## テンプレート

Amon2のデフォルトのテンプレートエンジンは`Text::Xslate`です。また`Text::Xslate`のシンタックスはデフォルトで`Kolon`となっています。

### 変数の展開

コントローラから渡された変数は以下のように書きます。

```
<p>Message : <: $message %></p>
<!-- あるいは -->
<p>
: $message
</p>
```

ハッシュの場合は以下のように出力できます。

```
<: $var.field :>
<: $var["field"] :>
```

配列の場合は以下のように出力できます。

```
<: $var.0 :>
<: $var[0] :>
```

オブジェクトの場合は以下のように出力できます。

```
<: $obj.accessor  :>
<: $obj["accessor"] :>
```

### 条件分岐

```
: if $var == nil {
    $var is nil.
: }
: else if $var != "foo" {# elsifも使うことができます
    $var is not nil nor "foo".
: } else {
    $var is "foo"
: }
```

### ループ

`$array_ref`には配列リファレンスが入っているとすると、以下のように書けます。

```
: for $array_ref -> $item {
    <: $item :>
: }
```

`$hash_ref`にはハッシュリファレンスが入っているとすると、以下のように書けます。

```
: for $hash_ref.keys() -> $key {
    <: $hash_ref[$key] :>
: }
```

### レイアウトの適応

テンプレート内で`block`メソッドや``メソッドを利用することでヘッダーやフッターを含んだ「外枠」と「コンテンツ」を分けて記述することができます。

`MyApp/tmpl/index.tx`

```
<html>
<body>
<div id="content">
  <: block content -> {} :>
</div>
</body>
</html>
```

`MyApp/tmpl/include/layout.tx`

```
: cascade "include/layout.tx"
: override content -> {
  <p>This is content section!</p>
: }
```

参考

* [Text::Xslate](https://metacpan.org/pod/Text::Xslate)
* [Text::Xslate::Syntax::Kolon](https://metacpan.org/pod/Text::Xslate::Syntax::Kolon)

---

## その他

### セッションを使う

`session`メソッドで、`Plack::Session`オブジェクトにアクセスすることができます。

```perl
package MyApp::Web::Dispatcher;
use strict;
use warnings;
use utf8;
use Amon2::Web::Dispatcher::RouterBoom;

get '/' => sub {
  my $c = shift;
  my $count = $c->session->get('count');
  $count++;
  $c->session->set('count' => $count);
  return $c->render('index.tx');
};

1;
```

`index.tx`

```
Count: <: c().session().get('count') :>
```

参考

* [Amon2::Plugin::Web::PlackSession](https://metacpan.org/pod/Plack::Session)
* [Plack::Session](https://metacpan.org/pod/Plack::Session)

### User-Agent名を取得する

`req`メソッドで`Plack::Request`オブジェクトが取れるので、そこからUser-Agent名を取得することができます。

```
get 'ua' => sub {
  my $c = shift;
  my $ua = $c->req->headers->user_agent;
  return $c->render('index.tx', {
    ua => $ua,
  });
};
```

参考

* [Amon2::Web::Request](https://metacpan.org/pod/Amon2::Web::Request)
* [Plack::Request](https://metacpan.org/pod/Plack::Request)

===

# Amon2::Util

[metacpan](https://metacpan.org/pod/distribution/Amon2/lib/Amon2/Util.pm#DESCRIPTION)

[Source](https://metacpan.org/source/TOKUHIROM/Amon2-6.12/lib/Amon2/Util.pm)

===

## 参考

* [Amon2 - metacpan](https://metacpan.org/pod/Amon2)
* [Amon2 6.11 documentation](http://amon.64p.org/docs.html)
* [Amon2によるWebアプリケーションの高速開発 - Perl Hackers Hub](https://gihyo.jp/dev/serial/01/perl-hackers-hub/001801)
* [軽量フレームワークAmon２入門 (1)](http://blog.64p.org/entry/20110712/1310422559)
* [軽量フレームワークAmon２入門 (2)](http://blog.64p.org/entry/20110713/1310510015)
* [軽量フレームワークAmon２入門 (3)](http://blog.64p.org/entry/20110714/1310600765)
* [軽量フレームワークAmon２入門 (4)](http://blog.64p.org/entry/20110715/1310600765)
* [軽量フレームワークAmon２入門 (5)](http://blog.64p.org/entry/20110719/1311064040)
* [軽量フレームワークAmon２入門 (6)](http://blog.64p.org/entry/20111017/1318805026)
* [軽量フレームワークAmon２入門 (7)](http://blog.64p.org/entry/20111120/1321783228)

# 参考

tokuhirom、”Amon2によるWebアプリケーションの高速開発”(『Perl徹底攻略』、pp.44-49)

http://akihiro0228.hatenablog.com/entry/2015/04/18/140458

https://github.com/perl-entrance-org/Perl-Entrance-Textbook/blob/master/amon2/1.md

https://github.com/perl-entrance-org/Perl-Entrance-Textbook/blob/master/amon2/2.md