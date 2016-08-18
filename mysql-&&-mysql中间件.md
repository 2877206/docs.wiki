[mysql中间件研究（Atlas，cobar，TDDL）](http://www.guokr.com/blog/475765/)



# MySQL服务器配置参数详解
http://www.ttlsa.com/mysql/mysql-config-args/
log_query_not_using_indexes
long_query_time

innodb_buffer_pool_instances
innodb_read_io_threads
innodb_write_io_threads={1 .. 64}
innodb_rollback_on_timeout
innodb_thread_concurrency=一般推荐为CPU个数的2倍加上磁盘的个数。默认值为0，表示无上限(不检查并发数量)

max_heap_table_size
log_error=/PATH/TO/ERROR_LOG_FILENAME
have_query_cache 

innodb_io_capacity=1500
innodb_buffer_pool_size 42949672960
innodb_log_file_size 1342177280
innodb_io_capacity 2000
innodb_max_dirty_pages_pct 25
innodb_adaptive_flushing ON
innodb_write_io_threads 4
innodb_read_io_threads 4

innodb_max_dirty_pages_pct 


# MySQL 在大型网站的应用架构演变
http://www.ttlsa.com/mysql/mysql-large-sites-in-the-evolution-of-application-architecture/
## V1.0  简单网站架构
1.数据量的总大小  一个机器放不下时
2.数据的索引（B+ Tree）一个机器的内存放不下时
3.访问量(读写混合)一个实例不能承受
## V2.0 垂直拆分
1.单实例单业务 依然存在V1.0所述瓶颈
## V3.0  主从架构
1.写入量主库不能承受
## V4.0  水平拆分
cluster扩容的时候重做数据的成本。
## V5.0  云计算


# 优化
优化慢查有三宝：
pt-query-digest explain show profiling
## 首先，使用pt-query-digest可以定位到定位影响最中的慢查是哪条。
## 然后通过explain具体分析慢查晓的问题所在。
重点查看type，rows和extra这三个字段。
其中type的顺序如下：
system > const > eq_ref > ref > fulltext > ref_or_null > index_merge > unique_subquery > index_subquery > range > index > ALL
## 最后，如果问题还是比较严重，可以通过show profiling来定位一下到底是那个环节出现的问题。

## 架构
### cache为王
热点数据必须使用Redis或者mc之类的cache抗量，让MySQL抗流量是不明智的。
### 使用队列消峰
众所周知MySQL的异步同步机制是单线程的，所有主库上的并发到从库上都是通过io-thread来慢慢做的，即使主库写入速度再快，从库延迟了，整个集群还是不可用，所以最好采用队列来进行一定的写入消峰，使写入维持在一个较为均衡的水平。
### 适度的过度设计
很多产品最开始的时候比较小，但是有可能上线之后广受好评一下用活跃度就上来了，这个时候如果数据库出现瓶颈需要拆分需要开发、DBA、架构师等等一起配合来做，而且很有可能没有时间。所以在产品初期进行一定的过度设计会为未来这种情况打好铺垫。最明显的就是拆库拆表，最好在一开始就对业务进行适度的垂直拆分和比较过度的水平拆分，以便应对业务的高速增长。


MySQL翻页优化
http://www.ttlsa.com/mysql/millions_of_millions_data_paging/

禁用mysql query cache
http://www.ttlsa.com/mysql/disable-mysql-query-cache


MySQL运行状态show status详解
http://www.ttlsa.com/mysql/mysql_show_status_descriptsions/

#####工具与架构

101个MySQL的调优技巧
http://www.ttlsa.com/mysql/101-mysql-tuning-techniques/
SHOW PROCESSLIST


MySQL 慢查询日志分析及可视化结果
http://blog.csdn.net/seteor/article/details/24017913
http://www.ttlsa.com/mysql/mysql-slow-query-log-analysis-and-visualization-of-results/
http://keithlan.github.io/2015/07/15/mysqsla/
pt-query-digest

MySQL管理工具MySQL Utilities — 介绍与安装(1)
http://www.ttlsa.com/mysql/mysql-utilities-introduction-and-install/

MySQL基线测试
http://www.ttlsa.com/mysql/mysql-test-for-baseline

性能测试
http://www.ttlsa.com/mysql/mysql-mysqlslap-test/
mysqlslap -a --concurrency=50,100 --number-of-queries 4000 --iterations 5 --debug-info -uroot -p

MySQL读写分离与负载均衡
http://www.ttlsa.com/mysql/read-and-write-separation-and-load-balanced/
http://dev.mysql.com/doc/connector-j/5.1/en/


MySQL水平分区代理Spock Proxy
http://www.ttlsa.com/mysql/mysql-proxy-spock-proxy-1/


MySQL自带的性能压力测试工具mysqlslap详解
http://www.ttlsa.com/mysql/mysql-mysqlslap-test/


Percona Toolkit介绍
http://www.cnblogs.com/zhanjindong/p/3472804.html
https://www.percona.com/doc/percona-toolkit/2.1/index.html#tools
yum install perl-Digest-MD5.x86_64



18、找使用CPU多的用户session
cpu used by this session
select a.sid,spid,status,substr(a.program,1,40) prog,a.terminal,osuser,value/60/100 value
from v$session a,v$process b,v$sesstat c
where c.statistic#=12 and c.sid=a.sid and a.paddr=b.addr order by value desc;

要统计数据库的连接数，我们通常情况下是统计总数，没有细分到每个IP上。现在要监控每个IP的连接数，实现方式如下：
select SUBSTRING_INDEX(host,':',1) as ip , count(*) from information_schema.processlist group by ip;

mysql -u root -p  -e"show processlist\G;"| egrep "Host\:" | awk -F: '{ print $2 }'| sort | uniq -c 
mysql -u root -p  --skip-column-names -e"show processlist;"|awk '{print $3}'|awk -F":" '{print $1}'|sort|uniq -










