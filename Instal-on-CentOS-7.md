### Page get from (https://wiki.freepbx.org/display/FOP/Installing+FreePBX+14+on+CentOS+7)
### Disable selinux

In /etc/sysconfig/selinux , change the following lines:

    sed -i 's/\(^SELINUX=\).*/\SELINUX=disabled/' /etc/sysconfig/selinux
    sed -i 's/\(^SELINUX=\).*/\SELINUX=disabled/' /etc/selinux/config

reboot, and verify the selinux status by running 'sestatus'. It should say:

### SELinux status: disabled
Update Your System

    yum -y update
    yum -y groupinstall core base "Development Tools"

### Add the Asterisk User
    adduser asterisk -m -c "Asterisk User"

    firewall-cmd --zone=public --add-port=2000/tcp --permanent
    firewall-cmd --zone=public --add-service=tftp --permanent
    firewall-cmd --zone=public --add-port=6970/tcp --permanent
    firewall-cmd --zone=public --add-port=5060/udp --permanent
    firewall-cmd --zone=public --add-port=5061/udp --permanent
    firewall-cmd --zone=public --add-port=4569/udp --permanent
    firewall-cmd --zone=public --add-port=5060/tcp --permanent
    firewall-cmd --zone=public --add-port=5061/tcp --permanent
    firewall-cmd --zone=public --add-port=5038/tcp --permanent
    firewall-cmd --zone=public --add-port=10000-20000/udp --permanent
    firewall-cmd --reload
### Install Additional Required Dependencies

    yum -y install lynx tftp-server unixODBC mysql-connector-odbc mariadb-server mariadb \
     httpd ncurses-devel sendmail sendmail-cf sox newt-devel libxml2-devel libtiff-devel \
     audiofile-devel gtk2-devel subversion kernel-devel git crontabs cronie \
     cronie-anacron wget vim uuid-devel sqlite-devel net-tools gnutls-devel python-devel texinfo \
     libuuid-devel

### Install php 5.6 repositories
 
    rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
    rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm

### Install php5.6w
    yum remove php*
    yum install php56w php56w-pdo php56w-mysql php56w-mbstring php56w-pear php56w-process php56w-xml php56w-opcache    php56w-ldap php56w-intl php56w-soap

#### Install nodejs
    curl -sL https://rpm.nodesource.com/setup_8.x | bash -
    yum install -y nodejs

### Enable and Start MariaDB

You must have MariaDB running for freepbx to operate normally.  It must start automatically, and be running continuously.

    systemctl enable mariadb.service
    systemctl start mariadb

### Enable and Start Apache

FreePBX uses the Apache web server, so this must be started and running.

    systemctl enable httpd.service
    systemctl start httpd.service

Now that our MariaDB database is running, we want to run a simple security script that will remove some dangerous defaults and lock down access to our database system a little bit

    mysql_secure_installation

### Install Additional Required Dependencies 2

    yum install -y install mpg321 lame sox bc mpg123* lame* sox* bc libao libao-devel libmad \
    libmad-devel libsamplerate libsamplerate-devel sox cdparanoia flac-devel id3lib id3lib-devel  \
    libid3tag libid3tag-devel libXmu-devel tftp tftp-server* xinetd* bind 
