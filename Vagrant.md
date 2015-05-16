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

### プロビジョニング

provisioning : 準備、提供、設備

`vagrant up`した時にシェルスクリプトを自動実行させる。

```bash
#!/usr/bin/env bash
yum install -y git gcc
```

```ruby
# filename : Vagrantfile
Vagrant.configure("2") do |config|
  # ...
  config.vm.provision :shell, :path => "bootstrap.sh"
  # ...
end
```