压缩
http://www.ttlsa.com/nginx/nginx-ngx_http_gzip_static_module/

证书
http://blog.sina.com.cn/s/blog_4fd50c390101891c.html

反向代理
 ./configure   --prefix=/opt/nginx-1.7.8   --with-pcre=../pcre-8.38   --with-openssl=../openssl-1.0.1j  \ 
--with-zlib=../zlib-1.2.8   --with-http_ssl_module   --add-module=../ngx_http_google_filter_module   \
--add-module=../ngx_http_substitutions_filter_module  --with-http_gzip_static_module 

https://github.com/cuber/ngx_http_google_filter_module/blob/master/README.zh-CN.md
http://www.v2ex.com/t/202435
https://github.com/cuber/ngx_http_google_filter_module

nginx编译选项-压缩
 ./configure --with-http_gzip_static_module
	

配置nginx

gzip_static on;
gzip_http_version 1.1;
gzip_proxied expired no-cache no-store private auth;
gzip_disable "MSIE [1-6] .";
gzip_vary on;
#找不到预压缩文件，进行动态压缩
gzip on;
gzip_min_length 1000;
gzip_buffers 4 16k;
gzip_comp_level 5;
gzip_types text/plain application/x-javascript text/css application/xml;
#gzip公共配置
gzip_http_version 1.1
gzip_proxied expired no-cache no-store private auth;
1
2
3
4
5
6
7
8
9
10
11
12
13
14
	
gzip_static on;
gzip_http_version 1.1;
gzip_proxied expired no-cache no-store private auth;
gzip_disable "MSIE [1-6] .";
gzip_vary on;
#找不到预压缩文件，进行动态压缩
gzip on;
gzip_min_length 1000;
gzip_buffers 4 16k;
gzip_comp_level 5;
gzip_types text/plain application/x-javascript text/css application/xml;
#gzip公共配置
gzip_http_version 1.1
gzip_proxied expired no-cache no-store private auth;

gzip_vary on说明

对于支持gzip的请求反向代理缓存服务器将返回gzip内容，不支持gzip的客户端返回原始内容。
其他说明

    gzip_static配置优先级高于gzip
    开启nginx_static后，对于任何文件都会先查找是否有对应的gz文件
    gzip_types设置对gzip_static无效
