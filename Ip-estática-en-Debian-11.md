# **Configuración ip estática en Debian 11**

Laboratorio : Configurar una ip estática en el servidor local Debian

1. Averiguar la ip actual y la tarjeta de red activa.
~~~
$ip -c addr show

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 5c:9a:d8:58:06:25 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.18/24 brd 192.168.1.255 scope global dynamic noprefixroute eth0
       valid_lft 62991sec preferred_lft 62991sec
    inet6 fe80::3597:8e71:6acb:ba11/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
3: wlan0: <BROADCAST,MULTICAST> mtu 1500 qdisc noqueue state DOWN group default qlen 1000
    link/ether ce:ec:d7:18:44:48 brd ff:ff:ff:ff:ff:ff permaddr 60:d8:19:0e:8d:db
~~~

