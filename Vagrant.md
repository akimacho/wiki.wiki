# Vagrant

## 初期化

```
$ vagrant init [box-name] [box-url]
```

URLは以下のサイトで調べる。

https://atlas.hashicorp.com/boxes/search

exmaple

```bash
vagrant init chef/centos6.5
```

## ボックスを追加する

```bash
$ vagrant box add NAME URL
```

URLは以下のサイトで調べる。

http://www.vagrantbox.es/

example

```bash
$ vagrant box fedora19 https://dl.dropboxusercontent.com/u/86066173/fedora-19.box
```

### 仮想マシンの生成

```bash
$ vagrant up
```

### プロビジョニング

provisioning : 準備、提供、設備

`vagrant up`した時にシェルスクリプトを自動実行させる。

```bash
#!/usr/bin/env bash
sudo yum install -y git gcc
```

```ruby
# filename : Vagrantfile
Vagrant.configure("2") do |config|
  # ...
  config.vm.provision :shell, :path => "bootstrap.sh"
  # ...
end
```

なお、:pathには、gist上のソースコードも指定できる

#### 外部ファイルを用いない場合

```ruby
# filename : Vagrantfile
$script = <<SCRIPT
sudo yum install -y git
SCRIPT
Vagrant.configure("2") do |config|
  # ...
  config.vm.provision :shell, :inline: $script
  # ...
end
```