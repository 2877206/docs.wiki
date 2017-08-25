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