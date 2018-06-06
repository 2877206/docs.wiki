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



# 本地安装
https://blog.csdn.net/chenhai201/article/details/78856007


# 重启
http://www.cnblogs.com/crazysquirrel/p/7522312.html