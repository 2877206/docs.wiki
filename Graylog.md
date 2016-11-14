http://docs.graylog.org/en/2.1/pages/installation/manual_setup.html

http://docs.graylog.org/en/2.1/pages/installation.html#system-requirements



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


2. MongoDB 2.4 or later (latest stable version is recommended)
3. Oracle Java SE 8 or later (OpenJDK 8 also works; latest stable update is recommended)


1.安装
https://my.oschina.net/imi/blog/754168

pwgen -N 1 -s 96




