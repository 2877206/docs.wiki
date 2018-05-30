https://hub.docker.com/r/quentinv/cmdbuild/

1.docker pull quentinv/cmdbuild

2.docker-compose
https://docs.docker.com/compose/install/#install-compose
curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
docker-compose --version

3.docker-compose 
cd /opt/docker-cmdbuild/tomcat7/t7-2.5.1/Docker-Compose/Network
修改文件，设置端口和密码：
 pgsql:
  image: postgres:9.3
  restart: always
  ports:
   - 5400:5432
  environment:
   - POSTGRES_PASSWORD=YOUR_POSTGRES_PASSWORD

$ docker-compose up
# 若是要后台运行： $ docker-compose up -d
# 若不使用默认的docker-compose.yml 文件名：
$ docker-compose -f server.yml up -d 

4.启动、配置
http://192.168.252.145:8080/?language=zh_CN
主机：192.168.252.145
端口：5400
用户：postgres
密码：YOUR_POSTGRES_PASSWORD

5.登录
用户名、密码：admin/admin

