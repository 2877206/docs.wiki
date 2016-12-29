			
			zabbix active agent					(/root/zabbix-3.0.4)	
			
			java								(/opt/jdk1.7.0_79/)
			git									(/usr/bin/git)
			maven								(/opt/apache-maven-3.3.9/)
			nginx								(/usr/share/nginx/html; /etc/nginx)
			mysql								(/usr/share/mysql)
			tomcat								(/opt/apache-tomcat-7.0.70)
			
			
centos7-template-software
						vmware-tools
						net-tools(ifconfig)/wget/ntp/nmap/dstat/nethogs/nc/nload/iftop/
						openssh-tools/gcc/tcpdump/zip/perl
						jdk-1.8/scala-2.12.0/git-1.8/maven-3.0.5/gradle-3.2.1/sdkman-5.1.7
						----------------------------------------------------------------------------------
						nxlog
						nginx
						zookeeper-3.4.6(服务自启动)
						redis-2.8.19
						kafka-2.11.8
						mysql-5.5
						python3/pip/gsdata-python-sdk
						----------------------------------------------------------------------------------
						JAVA_HOME" and "JRE_HOME
						----------------------------------------------------------------------------------
						1.关闭SELinux sed -i "s/^SELINUX=enforcing/SELINUX=disabled/g" /etc/selinux/config
									
			
			
centos7-00	zabbix								(/usr/local/etc/; /usr/local/sbin)
			php
			rabbitmq							(/opt/)
			activemq							(/opt/)
			dubbo-monitor						(/opt/)
			hadoop-2.7-src						(/opt/)
			open-falcon							(/opt/)
			spark-2.0-hadoop-2.7				(/opt/)
			ant
			redis
						
			
centos7-01 	zookeeper							(/opt/zookeeper-3.4.6)

centos7-02	zookeeper							(/opt/zookeeper-3.4.6)
			ntp

centos7-03 	zookeeper							(/opt/zookeeper-3.4.6)
			zabbix active agent					(/root/zabbix-3.0.4)
			kafka								(/root/kafka_2.11-0.10.0.1)
			ntp
			iftop
			iperf
			nload
			nethogs
			cloudera							(/usr/share/cmf)
			shadowsocks  	./shadowsocks.sh 	(/etc/shadowsocks.json)
			Privoxy			./shadowsocks.sh	(/opt/privoxy-3.0.26-stable; /usr/local/etc/privoxy/config)


cloudera  	134 centos7-03	NameNode 	DateNode
			133	centos7-02			DateNode
			
			
			
centos7-11(128)	hadoop								单机/伪分布
				zookeeper							dataDir=/home/liuyw/zookeeper-3.4.6/data
				hbase								单机/伪分布
				hive
				java			
				tomcat
				redis(开机启动)	
				mysql(开机启动)
				graylog-server
			
			
centos7-21		mongodb-3.4								service mongod start / chkconfig mongod on  //var/log/mongodb/mongod.log
				Elasticsearch-2.3.5						/domain:port/_plugin/hq/
				graylog-2.1.2
				jdk-1.8
				

			
centos7-51-zookeeper 	（基于centos7-template-software）
						nxlog