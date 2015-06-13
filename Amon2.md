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
## コンテキスト

デフォルトで用意されるコンテキストクラス

```
MyApp.pm   # CLIなどのためのコンテキストオブジェクト
MyApp::Web # Webアプリに特化したコンテキストオブジェクト
```

MyAppとMyApp周辺のクラス図は以下のようになっている。

![MyApp-UML-Class](https://github.com/akimacho/wiki/blob/master/img/Amon2_UML.png)

コンテキストオブジェクトは、Amon2->context()で呼び出すことができる。
