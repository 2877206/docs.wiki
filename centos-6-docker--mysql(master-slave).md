centos6

https://www.liquidweb.com/kb/how-to-install-docker-on-centos-6/

https://groups.google.com/forum/#!topic/docker-user/kjokcJJs5Jo


rpm -iUvh http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm

yum update -y

yum -y install docker-io

No package docker-io available.

then:

yum --enablerepo=epel install docker-io



service docker start

docker pull centos

docker search centos

docker run -i -t centos /bin/bash


chkconfig docker on



docker run --name wordpress825-mariadb -e MYSQL_ROOT_PASSWORD= -d mariadb:latest

docker run -it --link wordpress825-mariadb:mysql --rm mariadb sh -c 'exec mysql -h"$MYSQL_PORT_3306_TCP_ADDR" -P"$MYSQL_PORT_3306_TCP_PORT" -uroot -p"$MYSQL_ENV_MYSQL_ROOT_PASSWORD"'




docker run --name local8253-wordpress --link wordpress8253-mariadb:mysql -d wordpress

docker run -e WORDPRESS_DB_PASSWORD= -d --name local8253-wordpress --link wordpress825-mariadb:mysql  wordpress

docker inspect wordpress

docker run -e WORDPRESS_DB_PASSWORD=  -d --name local8252-wordpress --link wordpress825-mariadb:mysql -p 127.0.0.1:80:80 -v "$PWD/":/var/www/html  wordpress




sudo systemctl enable docker.service # Enable the service
sudo systemctl start docker          # Start the Docker daemon.
sudo docker images                   # Show local images
sudo docker run -d -p 80:80 tutum/wordpress  "blog"  # Run container
sudo docker stop "blog"              # Stop container
sudo docker ps -a                    # Show container list
sudo docker export 7691a814370e > blog.tar                          # Export container
cat blog.tar | sudo docker import - tutum/wordpress blog.tar        # Import container


# mysql in docker

## 如果系统开启了SELinux 需要设置文件夹权限，否则mariadb启动不了。

`mkdir -p /data/mysql/data`

`chcon -Rt svirt_sandbox_file_t /data/mysql/data` 

`docker run -v /data/mysql/data:/var/lib/mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root --name mariadb -d mariadb:latest`

MYSQL_ROOT_PASSWORD 是设置root的密码。 


然后使用查看，启动成功，并且绑定了端口 3306 可以使用mysql了。 

`docker ps`

`docker exec -it mariadb bash`

`root@XXXX:/# mysql -uroot -proot`
