# initプロセス

RHEL6では、一番はじめに起動するプロセスはsystemdではなくinit。

initから起動するサービスの設定・操作は、`chckconfig`と`service`。


## サービスが自動で起動するか否かの確認

```
$ chkconfig --list
```

## サービスの自動起動の有効・無効化

```
# chkconfig hoge off
# chkconfig hoge on
```

## 特定のランレベルのサービスの自動起動の有効・無効化

```
# chkconfig --level 3 hoge off
# chkconfig --level 3 hoge on
```

## サービスの手動による起動・停止

```
# service hoge start
# service hoge stop
```

## サービスの再起動

```
# service hoge restart
```

## サービスの状態確認

```
# service hoge status
```

## サービスの設定ファイルの再読み込み

```
# service hoge reload
```