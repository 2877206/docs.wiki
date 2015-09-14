# 1.搭建环境
## 1.1 虚拟机
## 1.2 XCode
## 1.3 Jenkins
## 1.4 Git

# 2.安装证书
## 2.1 导出开发者账号
## 2.2 导入

# 3.编译项目
## 3.1 从Git更新源码
## 3.2 编译，使用模拟器运行应用

# 4.jenkins的配置
## 4.1 添加插件
## 4.2 添加Credentials
## 4.3 创建Job
## 4.4 配置Job
## 4.5 运行Job
## 4.6 查看结果

# 5.问题

## 5.1 git访问权限

## 5.2 sign失败

## 5.3 找不到lib

## 5.4 找不到scheme
* 查看scheme：

`xcodebuild -list`

如果使用pods，使用这个命令：

`xcodebuild -workspace ettNextGen.xcworkspace -list`

输出：   
`Information about workspace "ettNextGen":  
 
     Schemes:   
        AFNetworking   
        Pods-ettNextGen`

* 配置jenkins：

![配置scheme](https://github.com/2877206/docs/blob/master/ios/images/jenkins-scheme.png)


# 6. 生成ipa
## 6.1 Apple Deveploper账号添加测试设备号
## 6.2 创建Ad-Hoc Provisioning profiles
* 选择 _**Provisioning profiles**_；
* 点击 _**添加**_；
* 选择 _**Ad Hoc**_；
* 选择 _**App ID**_；
* 选择 _**certificates**_；
* 选择 _**测试设备**_；
* 命名并生成，点击 _**Gernerate**_；
* 点击 _**下载**_；
* 下载到本地，双击安装到XCode。
![生成Provisioning Profiles](https://github.com/2877206/docs/blob/master/ios/images/ad-hoc%20profiles.png)

## 6.3 生成IPA安装包

# 7. 上传Nexus

# 8. 下载并安装ipa

## 8.1 TestFlight

## 8.2 自建应用