http://www.pubyun.com/blog/deveops/%E7%BD%91%E7%BB%9C%E8%B4%A8%E9%87%8F%E6%8C%87%E6%A0%87%E5%8F%8A%E6%B5%8B%E8%AF%95%E5%B7%A5%E5%85%B7iperf/

# 网络质量的指标，主要有以下几个：

    
### 带宽(throughput)

网络的吞吐率，端到端之间可以传输的最大速率。比如服务器之间的千兆网络带宽是1000Mbps，或者用户adsl上网速率是 2Mbps。
    
### 延时(latency)

数据包从本地传输到对端之间需要的时间，一般是来回的时间。如果延时过大，就会觉得网络慢，特别是一些交互性强的应用。比如延时超过300ms，通过ssh就会明显感到服务器响应比较慢，跟不上键盘输入的速度。延时一方面和两地之间的传输距离有关，比如中美之间通过海底光缆传输半个地球，来回距离加起来最起码4万公里，光速是30万公里每秒，所以理论延时最起码是130ms，再加上光缆需要转接和绕路，以及其他损耗，所以中美之间网络延时最好的时候也在170ms左右。延时另外一个原因是网络带宽的占用率，如果占用率高，则延时也高，比如天朝的特色，电信和网通之间，互相掐架，互联带宽很小，网络瓶颈，造成互相之间延时很高。很多时候，同一个城市的网通到电信，比到美国去绕一圈还要慢。延时的其他原因，是cpu处理跟不上等。
    
### 丢包(loss)

由于线路带宽占用过高，数据包从一端到另外一端传输的途中，会产生丢失。丢包率是网络的一个重要指标，一旦产生丢包，说明网络带宽不足，系统会自动重传，导致继续劣化，所以丢包率超过10%以后，网络质量会迅速劣化。
    
### 抖动(jitter)

如果延时不稳定，忽快忽慢，网络就存在抖动。抖动这个指标，在VOIP，视频会议等场合，是一个非常重要的指标，如果产生抖动，往往声音和图像也会抖动，无法听清楚或者看清楚。

各种应用，对上述指标的敏感性不一，比如http等应用，往往只对带宽和延时敏感，而游戏类应用，对延时、丢包、带宽敏感，及时语音和视频对上述几个指标都比较敏感。




# 普通用户测试网络质量的工具，通常的有：

## 1、ping

谁最常用的一个测试网络质量的一个工具，在各种操作系统、网络设备中一般都自带该工具。ping可以测试网络的延时、丢包率，优点是使用方便，不用安装。

ping的缺陷也比较明显：

    测试的时候，仅仅发送很小的负载icmp包，无法测试真实负载下的网络质量，比如单位里的网络平时是正常的，但是开一个迅雷下载，就很糟糕了。
    测试的指标单一，对于带宽、抖动无法测试


## 2、iperf——下载工具，可以测试带宽

这里介绍一个优秀的网络质量测试工具iperf，这个工具在我们的 asterisk 网络电话项目中，立下了汗马功劳。iperf 可以测试真实载荷下的网络质量，可以测试端到端的网络质量，可以测试一定吞吐率下的丢包、抖动。


# bmon——CentOS下安装实时检测网络带宽的小工具bmon

[CentOS下安装实时检测网络带宽的小工具bmon](http://blog.csdn.net/dieyong/article/details/46728333)

wget http://www.sudu.us/Tools/bmon/rpmforge-release-0.3.6-1.el5.rf.x86_64.rpm

rpm -Uhv rpmforge-release-0.3.6-1.el5.rf.i386.rpm或rpmforge-release-0.3.6-1.el5.rf.x86_64.rpm

`# bmon -p eth0`

随后 bmon 会显示监控界面，输入 g 打开图形监控栏，输入 d 可以开启详细模式（如果没有显示的话请放大终端窗口）。


# [Linux服务器上监控网络带宽的18个常用命令](http://os.51cto.com/art/201404/435279.htm)

## nload

nload是一个命令行工具，让用户可以分开来监控入站流量和出站流量。它还可以绘制图表以显示入站流量和出站流量，视图比例可以调整。用起来很简单，不支持许多选项。

yum install -y nload

`# nload`

## iftop

iftop可测量通过每一个套接字连接传输的数据；它采用的工作方式有别于nload。iftop使用pcap库来捕获进出网络适配器的数据包，然后汇总数据包大小和数量，搞清楚总的带宽使用情况。


`# iftop -n`


# nethogs

nethogs是一款小巧的"net top"工具，可以显示每个进程所使用的带宽，并对列表排序，将耗用带宽最多的进程排在最上面。

NetHogs is not available in official RHEL/CentOS repositories, so let us add EPEL repository to install NetHogs:
# rpm -Uhv http://dl.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm
Then install NetHogs using the command:
 # yum install nethogs -y

`# nethogs`


# iotop – 简单的类似top的I/O监控器

yum -y install iotop

iotop是IO实时监控器。使用它们附属的详细输入输出（IO）使用方法可以展示出你系统中每个进程线程的信息。



# iptraf