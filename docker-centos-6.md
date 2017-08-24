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