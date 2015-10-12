1. 反编译classes
1.1. dex2jar

将apk改名为zip，解压。

拷贝classes.dex，运行dex2jar： `.\dex2jar.bat .\classes.dex`

1.2. jd-gui打开classes.jar，查看源码。


2. 查看资源文件等

2.1. java -jar apktool.jar d abc.apk