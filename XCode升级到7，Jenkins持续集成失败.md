XCode升级到7，Jenkins持续集成失败。解决步骤：

1. xcodebuild报错No identities from profile “…”，解决办法：
* 删除Xcode中的Apple ID。

* 删除全部文件/Users/ett/Library/MobileDevice/Provisioning Profiles。

* 重新导入Apple ID。

2. 删除使用的Provisoning Profiles。
Finder找到项目xcproject，删除Provisioning Profile。XCode打开项目，重新设置。

3. jenkins指定Provisoning Profiles、指定Code Sign Identity。