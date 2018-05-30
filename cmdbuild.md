https://hub.docker.com/r/quentinv/cmdbuild/

1.docker pull quentinv/cmdbuild

2.docker-compose
https://docs.docker.com/compose/install/#install-compose
curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
docker-compose --version

3.docker-compose 
cd /opt/docker-cmdbuild/tomcat7/t7-2.5.1/Docker-Compose/Network
$ docker-compose up
# 若是要后台运行： $ docker-compose up -d
# 若不使用默认的docker-compose.yml 文件名：
$ docker-compose -f server.yml up -d 


4.http://192.168.252.145:8080/?language=zh_CN
Database configuration
Networks
Host: pgsql_container_name
Port: 5432
Username: postgres
Password: your_postgres_password
Links
Host: name_of_the_link (database in my docker-compose files)
Port: 5432
Username: postgres
Password: your_postgres_password

