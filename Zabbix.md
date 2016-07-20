# **Zabbix安装**

* nginx
* php-5.6.23
* zabbix-3.0.3


* zabbix端口：10051
web访问地址：http://localhost/zabbix/


[官方安装教程](https://www.zabbix.com/documentation/3.0/manual/installation/install#installation_from_sources)

[安装教程](http://www.centoscn.com/image-text/install/2015/0827/6071.html)

[参考：CentOS 7编译安装Nginx、MariaDB、PHP](https://idoseek.com/1111)



###  **Web端安装**
`#cp -a zabbix-3.0.3/frontends/php /usr/share/nginx/html/zabbix`

# **问题**

* 编译php
`./configure --with-mysql --with-gettext --enable-mbstring --enable-bcmath --enable-sockets --with-gd \`

`--with-zlib-dir=/usr/local/zlib \`

`--with-png-dir=/usr/local/libpng \`

`--with-jpeg-dir=/usr/local/jpeg \`

`--with-freetype-dir=/usr/local/include/freetype2 `


[找不到mysql数据库](http://www.cnblogs.com/rusking/p/4471503.html)

`./configure --prefix=/usr/local/mysqli \`

`--with-php-config=/usr/local/bin/php-config \`

`--with-mysqli=/usr/bin/mysql_config`


[找不到bcmath/mbstring/gd](http://www.cnblogs.com/rusking/p/4472794.html)
* bcmath

`# phpize`

`# make clean`

`# ./configure --with-php-config=/usr/local/bin/php-config`

`# make  && make install`

`# vi /usr/local/lib/php.ini`

添加：

`extension=/usr/local/lib/php/extensions/no-debug-non-zts-20131226/bcmath.so`


* mbstring

`# phpize`

`# make clean`

`# ./configure --with-php-config=/usr/local/bin/php-config`

`# make  && make install`

`# vi /usr/local/lib/php.ini`

添加：

`extension=/usr/local/lib/php/extensions/no-debug-non-zts-20131226/mbstring.so`


* gettext

`extension=/usr/local/lib/php/extensions/no-debug-non-zts-20131226/gettext.so`

* 在linux下给PHP安装socket扩展，参考方法如下：

`# cd /usr/soft/php/ext/sockets (进入原php安装文件下的sockets目录)`

`# phpize (运行安装后的php安装文件下的phpize)`

`# ./configure --prefix=/usr/local/php/lib --with-php-config=/usr/local/bin/php-config --enable-sockets`

`# make`

`# make install`

`# vi /usr/local/lib/php.ini`

`# extension=/usr/local/lib/php/extensions/no-debug-non-zts-20131226/sockets.so (php5.4版本以上不用加扩展路径)`



* freetype

先下载、安装freetype。

再进入php/ext/gd目录，运行phpize/configure/make && make install，可能报错，找不到.h文件。此时执行：

`ln -s /usr/include/freetype2/freetype/ /usr/include/freetype`

即可完成安装。

find / -name php-config
/root/php-5.6.23/scripts/php-config
/usr/local/bin/php-config


find / -name mysql_config
/etc/alternatives/mysql_config
/var/lib/alternatives/mysql_config
/usr/bin/mysql_config
/usr/lib64/mysql/mysql_config




/usr/local/bin/php-config

./configure --with-jpeg-dir=/usr/local/jpeg --with-php-config=/usr/local/bin/php-config
./configure --with-jpeg-dir=/usr/local/libpng --with-php-config=/usr/local/bin/php-config




wget http://ftp.twaren.net/Unix/NonGNU/freetype/freetype-2.5.5.tar.gz