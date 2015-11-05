```
sudo service nginx start
chkconfig nginx on
```

http://www.atmarkit.co.jp/ait/articles/1407/24/news003_4.html

http://qiita.com/katzueno/items/44e02db2f1bfa0de5860

http://shim0mura.hatenadiary.jp/entry/20120110/1326198429

## CentOS6.xでのインストール

```
# rpm -ivh http://nginx.org/packages/centos/6/noarch/RPMS/nginx-release-centos-6-0.el6.ngx.noarch.rpm
# yum install -y nginx
```

## リバースプロキシ

/etc/nginx/nginx.conf

```
user  nginx;
worker_processes  1;

error_log  /var/log/nginx/error.log warn;
pid        /var/run/nginx.pid;

events {
    worker_connections  1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';
    access_log  /var/log/nginx/access.log  main;
    sendfile        on;
    keepalive_timeout  65;
    gzip  on;
    upstream myapp {
        server 127.0.0.1:8008;
    }
    include /etc/nginx/conf.d/*.conf;
}
```

/etc/nginx/conf.d/default.conf

```
server {
    listen       80;
    server_name  192.168.33.13;
    root /home/akimacho/Projects/HelloAmon2/static;

    location / {
        if (-f $request_filename) { break; }
        add_header X-Content-Type-Options nosniff;
        add_header X-Frame-Options DENY;
        add_header Strict-Transport-Security max-age=3600;
        add_header X-Content-Security-Policy "default-src 'self'";
        add_header X-Download-Options noopen;
        add_header X-XSS-Protection '1; mode=block';
        proxy_set_header    Host            $host;
        proxy_set_header    X-Real-IP       $remote_addr;
        proxy_set_header    X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_pass          http://myapp;
    }
}
```

http://qiita.com/utano320/items/0c0d9b84a9a28525bcb9