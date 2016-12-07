## 2、Apache Shiro 的三大核心组件：

### 2.1、Subject ：当前用户的操作
### 2.2、SecurityManager：用于管理所有的Subject
### 2.3、Realms：用于进行权限信息的验证

Subject：即当前用户，在权限管理的应用程序里往往需要知道谁能够操作什么，谁拥有操作该程序的权利，shiro中则需要通过Subject来提供基础的当前用户信息，Subject 不仅仅代表某个用户，也可以是第三方进程、后台帐户（Daemon Account）或其他类似事物。

SecurityManager：即所有Subject的管理者，这是Shiro框架的核心组件，可以把他看做是一个Shiro框架的全局管理组件，用于调度各种Shiro框架的服务。

Realms：Realms则是用户的信息认证器和用户的权限人证器，我们需要自己来实现Realms来自定义的管理我们自己系统内部的权限规则。



## 3、Authentication 和 Authorization

在shiro的用户权限认证过程中其通过两个方法来实现：

### 3.1、Authentication：是验证用户身份的过程。

### 3.2、Authorization：是授权访问控制，用于对用户进行的操作进行人证授权，证明该用户是否允许进行当前操作，如访问某个链接，某个资源文件等。




## 4、其他组件：

除了以上几个组件外，Shiro还有几个其他组件：

### 4.1、SessionManager ：Shiro为任何应用提供了一个会话编程范式。

### 4.2、CacheManager :对Shiro的其他组件提供缓存支持。 