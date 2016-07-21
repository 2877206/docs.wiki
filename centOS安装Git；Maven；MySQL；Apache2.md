https://www.howtoforge.com/apache_php_mysql_on_centos_7_lamp

# Git
#　yum install git

# Maven
# cd /opt
# wget http://mirrors.tuna.tsinghua.edu.cn/apache/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
# tar -xzvf apache-maven-3.3.1-bin.tar.gz 
# vi /etc/profile.d/maven.sh
export M2_HOME=/opt/apache-maven-3.3.9
export PATH=$M2_HOME/bin:$PATH}
export PATH=$M2_HOME:$PATH
# source /etc/profile
# ldconfig
# mkdir -p ~/.m2
# rm -rf ~/.m2/settings.xml
# mvn -version


# MySQL
# yum -y install mariadb-server mariadb
# systemctl start mariadb.service
# systemctl enable mariadb.service
# mysql_secure_installation

# Apache2
yum -y install httpd
systemctl start httpd.service
systemctl enable httpd.service

firewall-cmd --permanent --zone=public --add-service=http
firewall-cmd --permanent --zone=public --add-service=https
firewall-cmd --reload