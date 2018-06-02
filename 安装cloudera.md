1.安装工具
yum install wget net-utils vim

2.设置静态ip：192.168.252.241
https://github.com/2877206/docs/wiki/VM-CentOS7-%E8%AE%BE%E7%BD%AE%E9%9D%99%E6%80%81IP

3.ansible 准备
ssh-copy-id -i /root/.ssh/id_rsa.pub root@cloudera.2877206.ga -f

2.ansible 脚本
2.1.关闭SELinux
2.2. 安装命令
wget http://archive.cloudera.com/cm5/installer/5.14.3/cloudera-manager-installer.bin
 chmod u+x cloudera-manager-installer.bin
./cloudera-manager-installer.bin

提前下载安装包：
http://archive.cloudera.com/cm5/redhat/7/x86_64/cm/5.14.3/RPMS/x86_64/oracle-j2sdk1.7-1.7.0+update67-1.x86_64.rpm


