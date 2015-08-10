```
$ iptables -L
Chain INPUT (policy ACCEPT)
target     prot opt source               destination

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination
```

## iptablesの設定

```
*filter
:INPUT    DROP    [0:0]
:FORWARD  DROP    [0:0]
:OUTPUT   ACCEPT  [0:0]
:SERVICES -       [0:0]
-A  INPUT -i  lo  -j  ACCEPT
-A  INPUT -p  icmp  --icmp-type echo-request  -m  limit --limit 1/s --limit-burst 4 -j  ACCEPT
-A  INPUT -p  tcp --tcp-flags ALL NONE -j DROP
-A  INPUT -p  tcp ! --syn -m state --state NEW -j DROP
-A  INPUT -p  tcp -m  state --state ESTABLISHED,RELATED -j  ACCEPT
-A  INPUT -p  tcp -m  state --state NEW -j  SERVICES
-A  INPUT -p  udp --sport 53  -j  ACCEPT
-A  INPUT -p  udp --sport 123 --dport 123 -j  ACCEPT
-A  SERVICES  -p  tcp --dport xxx -j  ACCEPT
-A  SERVICES  -p  tcp --dport 80    -j  ACCEPT
-A  SEAVICES  -p  tcp --dport 443   -j  ACCEPT
COMMIT
```

# 参考

* [iptablesの設定方法](https://help.sakura.ad.jp/app/answers/detail/a_id/2423)
