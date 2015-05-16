# Vagrant

## 初期化

```
$ vagrant init [box-name] [box-url]
```

exmaple

```sh
vagrant init chef/centos6.5
```

## ボックスを追加する

```sh
$ vagrant box add NAME URL
```

URLは以下のサイトで調べる。

http://www.vagrantbox.es/

example

```sh
$ vagrant box fedora19 https://dl.dropboxusercontent.com/u/86066173/fedora-19.box
```

### 仮想マシンの生成

```sh
$ vagrant up
```

