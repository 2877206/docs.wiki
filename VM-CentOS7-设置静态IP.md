## 1.通过VMWare，编辑->网络设置，取消DHCP，并查看网关地址。

## 2.进入centos，设置静态ip。

http://blog.csdn.net/johnnycode/article/details/40624403

### 三个配置文件：

### /etc/sysconfig/network

`NETWORKING=yes`

`HOSTNAME=localhost.localdomain`

`GATEWAY=192.168.252.2`


### /etc/sysconfig/network-scripts/ifcfg-eth0

修改和添加：

`#BOOTPROTO="dhcp"`

`BOOTPROTO="static"`

`IPADDR=192.168.129.129`

`NETMASK=255.255.255.0`

`IPV6INIT="no"`

`DNS1=192.168.129.2`


### /etc/resolv.conf：

nameserver 192.168.129.2