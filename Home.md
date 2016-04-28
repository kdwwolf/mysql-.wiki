在centos 7 上安装 mysql-5.7.12
首先从官网上下载最新版的mysql-5.7.12
网址如下http://dev.mysql.com/downloads/mysql/
选择源码安装包 mysql-5.7.12.tar.gz
##解压源码包

      tar -xzf mysql-5.7.12.tar.gz
      cd mysql-5.7.12

##编译安装
        cmake \
        -DCMAKE_INSTALL_PREFIX=/usr/local/mysql \
        -DMYSQL_DATADIR=/usr/local/mysql/data \
        -DSYSCONFDIR=/etc \
        -DWITH_MYISAM_STORAGE_ENGINE=1 \
        -DWITH_INNOBASE_STORAGE_ENGINE=1 \
        -DWITH_MEMORY_STORAGE_ENGINE=1 \
        -DWITH_READLINE=1 \
        -DMYSQL_UNIX_ADDR=/var/lib/mysql/mysql.sock \
        -DMYSQL_TCP_PORT=3306 \
        -DENABLED_LOCAL_INFILE=1 \
        -DWITH_PARTITION_STORAGE_ENGINE=1 \
        -DEXTRA_CHARSETS=all \
        -DDEFAULT_CHARSET=utf8 \
        -DDEFAULT_COLLATION=utf8_general_ci

        make && make install
#配置mysql

   




