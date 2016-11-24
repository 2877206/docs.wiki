http://docs.graylog.org/en/2.1/pages/installation/os/centos.html

http://www.3mc2.com/the-turorail-install-graylog2-under-centos7-linux.html


1)服务启动：
[root@localhost ~]# systemctl start mongod
[root@localhost ~]# systemctl start elasticsearch
[root@localhost ~]# systemctl start graylog-server
2) 开机自启动
[root@localhost ~]# systemctl enable mongod
[root@localhost ~]# systemctl enable elasticsearch
[root@localhost ~]# systemctl enable graylog-server
3)防火墙配置
[root@localhost ~]# firewall-cmd --zone=public --add-port=9000/tcp --permanent
success
[root@localhost ~]# firewall-cmd --zone=public --add-port=12900/tcp --permanent
success
[root@localhost ~]# firewall-cmd --reload
success


1. Elasticsearch 2.x (2.1.0 or later)
1.1.下载tar包，解压。
1.2.编辑修改主机地址：config/elasticsearch.yml。
1.3.Run bin/elasticsearch 
1.4.curl http://ip:9200/
1.5.插件
https://my.oschina.net/imi/blog/754168
plugin install license
plugin install marvel-agent
1.6.kibana
1.6.1.kibana plugin --install elasticsearch/marvel/latest 
1.6.2.编辑elasticsearch-2.4.0\config\elasticsearch.yml，在最后一行添加：
marvel.agent.exporters:
  id1:
    type: http
    host: ["http://127.0.0.1:9200"]
，启动elasticsearch.
1.6.3.编辑kibana\config\kibana.yaml，配置
elasticsearch.url: "http://localhost:9200"
，然后启动kibana即可。
1.6.4.访问http://127.0.0.1:5601/app/marvel点击你的节点，即可看到统计界面。


MongoDB
Installing MongoDB on CentOS should follow the tutorial for RHEL and CentOS from the MongoDB documentation. First add the repository file /etc/yum.repos.d/mongodb-org-3.2.repo with the following contents:

[mongodb-org-3.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.2/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-3.2.asc
After that, install the latest release of MongoDB with sudo yum install mongodb-org.

Additionally, run these last steps to start MongoDB during the operating system’s boot and start it right away:

$ sudo chkconfig --add mongod
$ sudo systemctl daemon-reload
$ sudo systemctl enable mongod.service
$ sudo systemctl start mongod.service
Elasticsearch
Graylog 2.0.0 and higher requires Elasticsearch 2.x, so we took the installation instructions from the Elasticsearch installation guide.

First install the Elastic GPG key with rpm --import https://packages.elastic.co/GPG-KEY-elasticsearch then add the repository file /etc/yum.repos.d/elasticsearch.repo with the following contents:

[elasticsearch-2.x]
name=Elasticsearch repository for 2.x packages
baseurl=https://packages.elastic.co/elasticsearch/2.x/centos
gpgcheck=1
gpgkey=https://packages.elastic.co/GPG-KEY-elasticsearch
enabled=1
followed by the installation of the latest release with sudo yum install elasticsearch.

Make sure to modify the Elasticsearch configuration file (/etc/elasticsearch/elasticsearch.yml) and set the cluster name to graylog:

cluster.name: graylog
After you have modified the configuration, you can start Elasticsearch:

$ sudo chkconfig --add elasticsearch
$ sudo systemctl daemon-reload
$ sudo systemctl enable elasticsearch.service
$ sudo systemctl restart elasticsearch.service
Graylog
Now install the Graylog repository configuration and Graylog itself with the following commands:

$ sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-2.1-repository_latest.rpm
$ sudo yum install graylog-server
Follow the instructions in your /etc/graylog/server/server.conf and add password_secret and root_password_sha2. These settings are mandatory and without them, Graylog will not start!

You need to use the following command to create your root_password_sha2:

echo -n yourpassword | sha256sum
To be able to connect to Graylog you should set rest_listen_uri and web_listen_uri to the public host name or a public IP address of the machine you can connect to. More information about these settings can be found in Configuring the web interface.

Note

If you’re operating a single-node setup and would like to use HTTPS for the Graylog web interface and the Graylog REST API, it’s possible to use NGINX or Apache as a reverse proxy.
The last step is to enable Graylog during the operating system’s startup:

$ sudo chkconfig --add graylog-server
$ sudo systemctl daemon-reload
$ sudo systemctl enable graylog-server.service
$ sudo systemctl start graylog-server.service


1.安装
https://my.oschina.net/imi/blog/754168

pwgen -N 1 -s 96


# graylog 测试
# 1，TCP报文日志
`# echo `date` | nc 192.168.1.135 33333`



任何安装nc的Linux机器上执行：

echo `date` | nc 10.0.0.11 5555
浏览器的http://10.0.0.11:9000/登录后首页 ，点击第三行绿色搜索按钮，看到一条新消息：

Timestamp Source Message 
2015-05-22 08:49:15.280 10.0.0.157  2015年 05月 22日 星期五 16:48:28 CST
说明安装已成功！！

4.2 进入 System > Inputs > Inputs in Cluster > GELF HTTP | Launch new input
取名"http 12201" 完成创建
任何安装curl的Linux机器上执行：

curl -XPOST http://10.0.0.11:12201/gelf  -p0 -d '{"short_message":"Hello there", "host":"example.org", "facility":"test", "_foo":"bar"}'
浏览器的http://10.0.0.11:9000/登录后首页 ，点击第三行绿色搜索按钮，看到一条新消息：

Timestamp Source Message 
2015-05-22 08:49:15.280 10.0.0.157  Hello there
说明GELF HTTP Input设置成功！！




