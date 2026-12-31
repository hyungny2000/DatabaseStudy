---
source: http://skibis.tistory.com/98
---
MYSQL 이중화 테스트 ( 2. MHA ( Mysql High Availability ) )

**1. 초기 서버 세팅**

 장비 사양

장비명 내역

Server Intel 1530 

CPU Xeon Conroe X3220

HDD SATA 1TB \* 4ea

Memory DDR3 PC-10600R 4GB x 4

OS CentOS 6.4 64bit

App MysQL 5.6.16 x86_64

 OS 설치 

\- 패키지 : base

\- 기본 파티션

 Iptables Open port : 22, 3306

 필요 패키지 설치 및 MySQL 설치

\# yum -y update

\# rpm -e mysql

\# rpm -e mysql-libs --nodeps

\- MySQL 설치 : rpm 또는 source 파일로 설치한다. 다만 mysql 설치 디렉터리와 database 디렉터리는

MHA 설치 하는 부분에서 헷갈리지 않게 숙지하고 있어야 한다.

 본 문서에서는 MySQL-5.6.16 버전을 source 파일로 설치하였다.

MySQL Version -> mysqladmin  Ver 8.42 Distrib 5.6.16, for Linux on x86_64

MySQL BaseDIR -> /usr/local/mysql/

MySQL DataDIR -> /usr/local/mysql/data

MySQL command 위치 -> /usr/local/mysql/bin

2. MHA 설치

 Mysql Master 및 slave 설치 후 Replication 설정

\- Rpm 또는 source 설치의 방식으로 Master 서버와 slave 서버 Replication 설정

\- Master / slave 관계

1.224.163.4 (192.168.0.1) : Master 서버

1.224.163.9 (192.168.0.2) : Slave 서버 1

1.224.163.20 (192.168.0.3) : Slave 서버 2

1.224.163.23 (192.168.0.4) : Manager 서버

 Install MHA

\- 패키지 다운로드 및 Yum 설치

 각 node에 mha4mysql-node-0.53-0.el6.noarch 는 전부 설치 하고, manager 서버에는 node 와 manager 모두 설치한다.

\# wget http://download.fedora.redhat.com/pub/epel/6/x86_64/epel-release-6-5.noarch.rpm

\# rpm -i epel-release-6-5.noarch.rpm

 Install MHA node

\# yum -y install perl-DBD-MySQL

\# rpm –ivh mha4mysql-node-X.Y-0.noarch.rpm

 Install MHA Manager

\# yum -y install perl-DBD-MySQL

\# yum -y install perl-Config-Tiny perl-Log-Dispatch perl-Parallel-ForkManager perl-Time-HiRes

 perl module이 yum으로 설치가 제대로 안되면 전부 설치한다.

\# yum –y install perl\*

\# perl -MCPAN -e "install Config::Tiny"

\# perl -MCPAN -e "install Log::Dispatch"

\# perl -MCPAN -e "install Parallel::ForkManager"

\# wget http://mysql-master-ha.googlecode.com/files/mha4mysql-node-0.53-0.el6.noarch.rpm

\# rpm -i mha4mysql-node-0.53-0.el6.noarch.rpm

\# wget http://mysql-master-ha.googlecode.com/files/mha4mysql-manager-0.53-0.el6.noarch.rpm

\# rpm -i mha4mysql-manager-0.53-0.noarch.rpm

 Manager 서버에서 MHA 설치를 하고 나면 MHA 라이브러리가 설치되는데, OS 환경마다 틀리므로 다음과 같이 작업해준다.

우선 MHA 라이브러리를 찾아서 perl lib64 디렉터리에 복사한다.

\# cp –crp /usr/lib/perl5/vendor_perl/MHA  /usr/lib64/perl5/vendor_perl

그런데 기본 위치가 틀릴 수가 있다. 검색을 통하여 MHA 디렉터리를 찾은 후 다시 복사한다.

\# cp –crp /usr/share/perl5/vendor_perl/MHA/ /usr/lib64/perl5/vendor_perl/

 MHA Configure file ( Manager 서버에서 작업 )

\# vi /etc/MHA.cnf      (보통 default 파일이 /etc/MHA/masterha-default.cnf 로 존재하지만 그렇지 않은 경우도 있다.) -> 직접 생성

\[server default\]

user=hauser // 각각의 node에 접속할 mysql 계정

password=fmxkwkd // 패스워드

manager_workdir=/var/log/masterha

manager_log=/var/log/masterha/MHA.log

remote_workdir=/var/log/masterha

\[server1\]

hostname=master1

master_binlog_dir=/usr/local/mysql/data

\[server2\]

hostname=slave1

master_binlog_dir=/usr/local/mysql/data

\[server3\]

hostname=slave2

master_binlog_dir=/usr/local/mysql/data 

 Manager가 각 node에 접속할 계정 추가

mysql> grant all on \*.\* to 'hauser'@'192.168.0.%'  identified by ‘fmxkwkd';  

mysql> flush privileges;

    mysql> show host,user,password from user; // mysql user 테이블 확인

 MHA ssh 통신 테스트와 replication 테스트를 하기 전에 전체 node에서 다음과 같이 작업

\# ln –s /usr/local/mysql/bin/mysqlbinlog /usr/bin/mysqlbinlog

\# ln –s /usr/local/mysql/bin/mysql /usr/bin/mysql

 $PATH 에 /usr/local/mysql/bin 으로 설정되어 있다고 가정했을 때 위와 같이 한다.

 ssh key install ( 이미 manager 서버의 ssh key가 각 node에 설치되어 있다면 할 필요없다. )

\# ssh-keygen -t dsa -f ~/.ssh/id_dsa -N ""

\# cp ~/.ssh/id_dsa.pub ~/.ssh/authorized_keys

\# scp -r ~/.ssh master1:

\# scp -r ~/.ssh slave1:

\# scp -r ~/.ssh slave2:

\# masterha_check_ssh --conf=/etc/MHA.cnf // ssh 체크 명령어

 Connect test ( ssh )

\[root@manager ~\]# masterha_check_ssh --conf=/etc/MHA.cnf 

Wed Jun 10 14:48:49 2015 - \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.

Wed Jun 10 14:48:49 2015 - \[info\] Reading application default configurations from /etc/MHA.cnf..

Wed Jun 10 14:48:49 2015 - \[info\] Reading server configurations from /etc/MHA.cnf..

Wed Jun 10 14:48:49 2015 - \[info\] Starting SSH connection tests..

Wed Jun 10 14:48:49 2015 - \[debug\] 

Wed Jun 10 14:48:49 2015 - \[debug\]  Connecting via SSH from root@master1(192.168.0.1:22) to root@slave1(192.168.0.2:22)..

Wed Jun 10 14:48:49 2015 - \[debug\]   ok.

Wed Jun 10 14:48:49 2015 - \[debug\]  Connecting via SSH from root@master1(192.168.0.1:22) to root@slave2(192.168.0.3:22)..

Wed Jun 10 14:48:49 2015 - \[debug\]   ok.

Wed Jun 10 14:48:50 2015 - \[debug\] 

Wed Jun 10 14:48:49 2015 - \[debug\]  Connecting via SSH from root@slave1(192.168.0.2:22) to root@master1(192.168.0.1:22)..

Wed Jun 10 14:48:49 2015 - \[debug\]   ok.

Wed Jun 10 14:48:49 2015 - \[debug\]  Connecting via SSH from root@slave1(192.168.0.2:22) to root@slave2(192.168.0.3:22)..

Wed Jun 10 14:48:49 2015 - \[debug\]   ok.

Wed Jun 10 14:48:50 2015 - \[debug\] 

Wed Jun 10 14:48:50 2015 - \[debug\]  Connecting via SSH from root@slave2(192.168.0.3:22) to root@master1(192.168.0.1:22)..

Wed Jun 10 14:48:50 2015 - \[debug\]   ok.

Wed Jun 10 14:48:50 2015 - \[debug\]  Connecting via SSH from root@slave2(192.168.0.3:22) to root@slave1(192.168.0.2:22)..

Wed Jun 10 14:48:50 2015 - \[debug\]   ok.

Wed Jun 10 14:48:50 2015 - \[info\] All SSH connection tests passed successfully.

 MHA는 replication 제어가 필요하며 다음 명령어를 통해 테스트가 가능하다.

**\# masterha_check_repl --conf=/etc/MHA.cnf**

Wed Jun 10 14:57:17 2015 - \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.

Wed Jun 10 14:57:17 2015 - \[info\] Reading application default configurations from /etc/MHA.cnf..

Wed Jun 10 14:57:17 2015 - \[info\] Reading server configurations from /etc/MHA.cnf..

Wed Jun 10 14:57:17 2015 - \[info\] MHA::MasterMonitor version 0.53.

Wed Jun 10 14:57:18 2015 - \[info\] Dead Servers:

Wed Jun 10 14:57:18 2015 - \[info\] Alive Servers:

Wed Jun 10 14:57:18 2015 - \[info\]   master1(192.168.0.1:3306)

Wed Jun 10 14:57:18 2015 - \[info\]   slave1(192.168.0.2:3306)

Wed Jun 10 14:57:18 2015 - \[info\]   slave2(192.168.0.3:3306)

Wed Jun 10 14:57:18 2015 - \[info\] Alive Slaves:

Wed Jun 10 14:57:18 2015 - \[info\]   slave1(192.168.0.2:3306)  Version=5.6.16-log (oldest major version between slaves) log-bin:enabled

Wed Jun 10 14:57:18 2015 - \[info\]     Replicating from 192.168.0.1(192.168.0.1:3306)

Wed Jun 10 14:57:18 2015 - \[info\]   slave2(192.168.0.3:3306)  Version=5.6.16-log (oldest major version between slaves) log-bin:enabled

Wed Jun 10 14:57:18 2015 - \[info\]     Replicating from 192.168.0.1(192.168.0.1:3306)

Wed Jun 10 14:57:18 2015 - \[info\] Current Alive Master: master1(192.168.0.1:3306)

Wed Jun 10 14:57:18 2015 - \[info\] Checking slave configurations..

Wed Jun 10 14:57:18 2015 - \[info\] Checking replication filtering settings..

Wed Jun 10 14:57:18 2015 - \[info\]  binlog_do_db= , binlog_ignore_db= 

Wed Jun 10 14:57:18 2015 - \[info\]  Replication filtering check ok.

Wed Jun 10 14:57:18 2015 - \[info\] Starting SSH connection tests..

Wed Jun 10 14:57:19 2015 - \[info\] All SSH connection tests passed successfully.

Wed Jun 10 14:57:19 2015 - \[info\] Checking MHA Node version..

Wed Jun 10 14:57:19 2015 - \[info\]  Version check ok.

Wed Jun 10 14:57:19 2015 - \[info\] Checking SSH publickey authentication settings on the current master..

Wed Jun 10 14:57:20 2015 - \[info\] HealthCheck: SSH to master1 is reachable.

Wed Jun 10 14:57:20 2015 - \[info\] Master MHA Node version is 0.53.

Wed Jun 10 14:57:20 2015 - \[info\] Checking recovery script configurations on the current master..

Wed Jun 10 14:57:20 2015 - \[info\]   Executing command: save_binary_logs --command=test --start_pos=4 --binlog_dir=/usr/local/mysql/data --output_file=/var/log/masterha/save_binary_logs_test --manager_version=0.53 --start_file=mha_bin.000005 

Wed Jun 10 14:57:20 2015 - \[info\]   Connecting to root@master1(master1).. 

  Creating /var/log/masterha if not exists..    ok.

  Checking output directory is accessible or not..

   ok.

  Binlog found at /usr/local/mysql/data, up to mha_bin.000005

Wed Jun 10 14:57:20 2015 - \[info\] Master setting check done.

Wed Jun 10 14:57:20 2015 - \[info\] Checking SSH publickey authentication and checking recovery script configurations on all alive slave servers..

Wed Jun 10 14:57:20 2015 - \[info\]   Executing command : apply_diff_relay_logs --command=test --slave_user=hauser --slave_host=slave1 --slave_ip=192.168.0.2 --slave_port=3306 --workdir=/var/log/masterha --target_version=5.6.16-log --manager_version=0.53 --relay_log_info=/usr/local/mysql/data/relay-log.info  --relay_dir=/usr/local/mysql/data/  --slave_pass=xxx

Wed Jun 10 14:57:20 2015 - \[info\]   Connecting to root@192.168.0.2(slave1:22).. 

  Checking slave recovery environment settings..

    Opening /usr/local/mysql/data/relay-log.info ... ok.

    Relay log found at /usr/local/mysql/data, up to slave1-relay-bin.000014

    Temporary relay log file is /usr/local/mysql/data/slave1-relay-bin.000014

    Testing mysql connection and privileges..Warning: Using a password on the command line interface can be insecure.

 done.

    Testing mysqlbinlog output.. done.

    Cleaning up test file(s).. done.

Wed Jun 10 14:57:21 2015 - \[info\]   Executing command : apply_diff_relay_logs --command=test --slave_user=hauser --slave_host=slave2 --slave_ip=192.168.0.3 --slave_port=3306 --workdir=/var/log/masterha --target_version=5.6.16-log --manager_version=0.53 --relay_log_info=/usr/local/mysql/data/relay-log.info  --relay_dir=/usr/local/mysql/data/  --slave_pass=xxx

Wed Jun 10 14:57:21 2015 - \[info\]   Connecting to root@192.168.0.3(slave2:22).. 

  Checking slave recovery environment settings..

    Opening /usr/local/mysql/data/relay-log.info ... ok.

    Relay log found at /usr/local/mysql/data, up to slave2-relay-bin.000013

    Temporary relay log file is /usr/local/mysql/data/slave2-relay-bin.000013

    Testing mysql connection and privileges..Warning: Using a password on the command line interface can be insecure.

 done.

    Testing mysqlbinlog output.. done.

    Cleaning up test file(s).. done.

Wed Jun 10 14:57:22 2015 - \[info\] Slaves settings check done.

Wed Jun 10 14:57:22 2015 - \[info\] 

master1 (current master)

 +--slave1

 +--slave2

Wed Jun 10 14:57:22 2015 - \[info\] Checking replication health on slave1..

Wed Jun 10 14:57:22 2015 - \[info\]  ok.

Wed Jun 10 14:57:22 2015 - \[info\] Checking replication health on slave2..

Wed Jun 10 14:57:22 2015 - \[info\]  ok.

Wed Jun 10 14:57:22 2015 - \[warning\] master_ip_failover_script is not defined.

Wed Jun 10 14:57:22 2015 - \[warning\] shutdown_script is not defined.

Wed Jun 10 14:57:22 2015 - \[info\] Got exit code 0 (Not master dead).

MySQL Replication Health is OK.

 참고 - my.cnf

\[mysqld\]

log_bin=mha_bin

basedir = /usr/local/mysql

datadir = /usr/local/mysql/data

port = 3306

server_id = 1 // master, slave1, slave2 각각 1, 2, 3 

// manager 서버는 주석 처리

socket = /usr/local/mysql/tmp/mysql.sock

skip-name-resolve

relay_log_purge=0

read_only=1

sql_mode=NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES

관련글

[SQL/Mssql - DB 이중화 솔루션 장단점 비교](http://skibis.tistory.com/33)

**\[ MSSQL \]**

[SQL/Mssql - MSSQL 이중화 테스트 ( 1. 초기 세팅 )](http://skibis.tistory.com/92)

[SQL/Mssql - MSSQL 이중화 테스트 ( 2. 미러링 ( Mirroring ) )](http://skibis.tistory.com/93)

[SQL/Mssql - MSSQL 이중화 테스트 ( 3. 복제 ( Replication ) )](http://skibis.tistory.com/94)

[SQL/Mssql - MSSQL 이중화 테스트 ( 4. 로그 전달 ( Log Shipping ) )](http://skibis.tistory.com/95)

[SQL/Mssql - MSSQL 이중화 테스트 ( 5. MSCS ( MS Cluster Service ) )](http://skibis.tistory.com/96)

**\[ MYSQL \]**

[SQL/Mysql - MYSQL 이중화 테스트 ( 1. MMM ( Multi Master Replication Manager ) )](http://skibis.tistory.com/97)

[SQL/Mysql - MYSQL 이중화 테스트 ( 2. MHA ( Mysql High Availability ) )](http://skibis.tistory.com/98)

[SQL/Mysql - MYSQL 이중화 테스트 ( 3. MariaDB Galera Cluster )](http://skibis.tistory.com/99)
