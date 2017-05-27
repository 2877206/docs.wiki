[靠谱方案原文](https://communities.vmware.com/thread/95292)

`C:\Program Files (x86)\VMware\VMware Workstation>vmware-vdiskmanager.exe -d "F:\`

`VM\CentOS 6.3 x64\CentOS-6.3-64bit\CentOS-6.3-64bit.vmdk"`

`Defragmentation completed successfully.`

`C:\Program Files (x86)\VMware\VMware Workstation>vmware-vdiskmanager.exe -r "F:\`

`VM\CentOS 6.3 x64\CentOS-6.3-64bit\CentOS-6.3-64bit.vmdk" -t 0 "F:\VM\CentOS 6.3`

`x64\CentOS-6.3-64bit\CentOS-6.3-64bit-Growable.vmdk"`

`Creating disk 'F:\VM\CentOS 6.3 x64\CentOS-6.3-64bit\CentOS-6.3-64bit-Growable.v`

`mdk'`

  `Convert: 100% done.`

`Virtual disk conversion successful.`

`C:\Program Files (x86)\VMware\VMware Workstation>vmware-vdiskmanager.exe -k "F:\`

`VM\CentOS 6.3 x64\CentOS-6.3-64bit\CentOS-6.3-64bit-Growable.vmdk"`

  `Shrink: 100% done.`

`Shrink completed successfully.`


[失败，供参考](http://blog.csdn.net/syspro/article/details/4318792)

虚拟机在使用过程中，虚拟磁盘的大小会不断变大。即使你删除了磁盘中的文件，虚拟磁盘的大小仍然不会缩小。VMWare在VMWare Tools中推出了Shrink这个功能。在安装VMWare Tools后，在没有Snapshot的情况下，在Guest操作系统为Windows的情况下，能有效缩小虚拟磁盘大小。但如果在Guest操作系统为Linux时，此方法效果就不好了，而且有些挂载点无法Shrink。


VMWare还推出了vmware-vdiskmanager工具，也能Shrink虚拟磁盘。在Guest操作系统为Linux时，单独用此工具没有什么效果。需要先在Guest系统中把未使用的 空间清零，在使用vmware-vdiskmanager，效果比较好。可以通过以下步骤有些缩小虚拟磁盘。


    1、 在Shell中运行以上命令，能对未使用空间清零。

`cat /dev/zero > zero.fill;sync;sleep 1;sync;rm -f zero.fill`
        
    2、关闭Guest操作系统，进入VMWare安装目录运行：

`vmware-vdiskmanager.exe -k f:/vmware/Fedora11/Fedora11.vmdk`

就可以有效缩小虚拟磁盘的大小，基本达到你用了多少占用多少的效果。

用此方法分别对Guest系统为Fedora11和OpenSolaris10的VMDK文件进行Shrink，效果明显。