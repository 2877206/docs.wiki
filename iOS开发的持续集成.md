# 1.搭建环境
## 1.1 虚拟机
## 1.2 XCode
## 1.3 jenkins
## 1.4 Git

# 2.安装证书
## 2.1 导出
## 2.2 导入

# 3.编译项目
## 3.1 git pull
## 3.2 运行

# 4.jenkins的配置
## 4.1 添加插件
## 4.2 添加Credentials
## 4.3 创建Job
## 4.4 配置Job
## 4.5 运行
## 4.6 查看结果

# 5.问题

# 5.1 git访问权限

# 5.2 sign失败

# 5.3 找不到lib

# 5.4 找不到scheme
* 查看scheme：

`xcodebuild -workspace ettNextGen.xcworkspace -list`

输出：

`Information about workspace "ettNextGen":
    Schemes:
        AFNetworking
        DCKeyValueObjectMapping
        ettFramework
        ettFramework-ettFramework
        FMDB
        IQKeyboardManager
        Masonry
        MBProgressHUD
        MJExtension
        MJRefresh
        OCHamcrest
        OCMockito
        Pods-ettNextGen
        ReactiveCocoa
        SDWebImage
        SVProgressHUD
        Toast
        TPKeyboardAvoiding
        Unirest
`

* 配置jenkins：

![配置scheme](https://github.com/2877206/docs/blob/master/ios/images/jenkins-scheme.png)

