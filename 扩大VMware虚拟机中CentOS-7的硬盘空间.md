http://blog.csdn.net/remote_roamer/article/details/50670802



1. 查看挂载点信息：

`[root@localhost]# df -h `
> `文件系统 容量 已用 可用 已用% 挂载点 `

> `/dev/mapper/centos-root 18G 15G 2.9G 84% / `

> `devtmpfs 485M 0 485M 0% /dev `

> `tmpfs 494M 84K 494M 1% /dev/shm `

> `tmpfs 494M 7.1M 487M 2% /run `

> `tmpfs 494M 0 494M 0% /sys/fs/cgroup `

> `/dev/sda1 497M 119M 379M 24% /boot `

> `/dev/sr0 3.9G 3.9G 0 100% /run/media/zoubf/CentOS`


2. 开始扩展

2.1 扩展VMWare硬盘空间

 关闭Vmware 的 Linux系统，这样，才能在VMWare菜单中设置需要增加到的磁盘大小
如果这个选项是灰色的，说明此虚拟机建有快照，把快照全部删除再试试

2.2. 对新增加的硬盘进行分区、格式化

增加了空间的硬盘是 /dev/sda 
分区： 

`[root@localhost]# fdisk /dev/sda　　　　 `

`p　　　　　　　查看已分区数量（我看到有两个 /dev/sda1 /dev/sda2） `

`n　　　　　　　新增加一个分区 `

`p　　　　　　　分区类型我们选择为主分区 `

　　　　　　`分区号选3（因为1,2已经用过了，见上） `

`回车　　　　　　默认（起始扇区） `

`回车　　　　　　默认（结束扇区） `

`t　　　　　　　修改分区类型 `

　　　　　　 `选分区3 `

`8e　　　　　　修改为LVM（8e就是LVM） `

`w　　　　　　写分区表 `

`q　　　　　　完成，退出fdisk命令`

使用partprobe 命令 或者重启机器 


格式化分区

`mkfs.ext3 /dev/sda3`


2.3.添加新LVM到已有的LVM组，实现扩容

`lvm　　　　　　　　　　　　　　　　　　    进入lvm管理`

`lvm>pvcreate /dev/sda3　　　这是初始化刚才的分区，必须的`

`lvm>vgextend centos /dev/sda3  将初始化过的分区加入到虚拟卷组centos (卷和卷组的命令可以通过  vgdisplay )`

`lvm>vgdisplay -v`

`lvm>lvextend -l+21513 /dev/mapper/centos-root　　扩展已有卷的容量（21513 是通过vgdisplay查看的free的大小）`

`lvm>pvdisplay   查看卷容量，这时你会看到一个很大的卷了`

`lvm>quit    　退出`


2.4.以上只是卷扩容了，下面是文件系统的真正扩容，输入以下命令：

CentOS 7 下面 由于使用的是 XFS，所以要用

`xfs_growfs /dev/mapper/centos-root`

CentOS 6 下面 要用

`resize2fs /dev/mapper/centos-root`


2.5.查看新的磁盘空间

`df -h`



# 标准分区，尝试修改
##　http://www.linuxprobe.com/linux-fdisk-size.html

###　[root@linuxprobe ~]# fdisk /dev/sda

WARNING: DOS-compatible mode is deprecated. It's strongly recommended to
         switch off the mode (command 'c') and change display units to
         sectors (command 'u').

###　Command (m for help): p        #查看分区表信息

Disk /dev/sda: 32.2 GB, 32212254720 bytes
255 heads, 63 sectors/track, 3916 cylinders
Units = cylinders of 16065 * 512 = 8225280 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk identifier: 0x0005210c

   Device Boot      Start         End      Blocks   Id  System
/dev/sda1   *           1          26      204800   83  Linux
Partition 1 does not end on cylinder boundary.
/dev/sda2              26        1301    10240000   83  Linux
/dev/sda3            1301        1497     1572864   82  Linux swap / Solaris
/dev/sda4            1497        2611     8952832   83  Linux

###　Command (m for help): d           #删除分区
###　Partition number (1-4): 4         #删除第四个

###　Command (m for help): p       #再次查看分区信息，/dev/sda4已被删除

Disk /dev/sda: 32.2 GB, 32212254720 bytes
255 heads, 63 sectors/track, 3916 cylinders
Units = cylinders of 16065 * 512 = 8225280 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk identifier: 0x0005210c

   Device Boot      Start         End      Blocks   Id  System
/dev/sda1   *           1          26      204800   83  Linux
Partition 1 does not end on cylinder boundary.
/dev/sda2              26        1301    10240000   83  Linux
/dev/sda3            1301        1497     1572864   82  Linux swap / Solaris

###　Command (m for help): n      #创建新的分区
Command action
   e   extended
   p   primary partition (1-4)
###　p             #创建为主分区
Selected partition 4
First cylinder (1497-3916, default 1497):          #经对比，正好和上一个磁盘柱一致，默认即可
Using default value 1497
Last cylinder, +cylinders or +size{K,M,G} (1497-3916, default 3916): 
###　Using default value 3916              #直接默认就可以

###　Command (m for help): p               #查看分区表信息

Disk /dev/sda: 32.2 GB, 32212254720 bytes
255 heads, 63 sectors/track, 3916 cylinders
Units = cylinders of 16065 * 512 = 8225280 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk identifier: 0x0005210c

   Device Boot      Start         End      Blocks   Id  System
/dev/sda1   *           1          26      204800   83  Linux
Partition 1 does not end on cylinder boundary.
/dev/sda2              26        1301    10240000   83  Linux
/dev/sda3            1301        1497     1572864   82  Linux swap / Solaris
/dev/sda4            1497        3916    19436582   83  Linux

###　Command (m for help): wp       #保存并退出，如果创建有误，直接退出不要保存即可
The partition table has been altered!


###　 init 6

**###　 xfs_growfs /dev/sda3**