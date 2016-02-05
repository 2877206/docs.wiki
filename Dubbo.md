http://www.oschina.net/question/1052667_193426

dubbo分为10层:
config:配置层
proxy：服务代理层
registry：注册中心
cluster：路由曾。封装多个提供者及负载均衡。桥接注册中心
monitor：监控层
protocol：远程调用层
exchange：信息交换层
transport：网络传输层
serialize：数据化序列曾
dubbo也实现软负载均衡。