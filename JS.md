# 安装Node.js

下载Node.js程序：http://nodejs.org/。

# 安装NPM

1. 先下载源码：https://github.com/isaacs/npm/tags。

解压后执行：node cli.js install -gf。

2. 再升级或安装指定版本：

node cli.js install npm -gf //安装最新版

node cli.js install npm@1.0.105 -gf //安装指定版本


# 安装uglify
npm install uglify-js -g

1.合并并压缩文件：

1.1. 单个文件：uglifyjs jquery-2.1.1.js -o jquery-2.1.1.min.uglifyjs2.js -p 5 -c -m

1.2. 多个文件：uglifyjs main.js demo.js -o foo.min.js --source-map foo.min.js.map --source-map-root http://onbook.me -p 5 -c -m --wrap --export-all