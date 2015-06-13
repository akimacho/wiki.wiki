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

コンテキストオブジェクトは、Amon2->context()で呼び出すことができる。
