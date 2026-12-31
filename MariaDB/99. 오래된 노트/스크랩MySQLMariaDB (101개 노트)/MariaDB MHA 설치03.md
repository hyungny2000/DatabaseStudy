---
source: http://blog.naver.com/hanajava/220393850265
---
**■ MariaDB 10.1.16 MHA 설치 최종 정리**

​

**1\. OS레벨 준비 작업**

**1) IP**

ㅇ node1 : 192.168.80.151​ <- MASTER

ㅇ node2 : 192.168.80.152 <- SLAVE

ㅇ VIP   : ​​192.168.80.153

​

**2) user**

ㅇ mysql : mysqld을 시작/중지, mysql 클라이언트를 사용할 계정 

ㅇ mhauser : mha를 시작/중지, Master/Slave간 failover를 담당할 계정, ssh 통신 계정

ㅇ 사용자 그룹 및 계정 생성

\# groupadd mysql
\# useradd -g mysql mysql
\# useradd -g mysql mhauser

​

**3) directory**

ㅇ /mariadb/mysql <- $BASEDIR

ㅇ ​/mariadb/data   <- $DATADIR

​

**4) 주요 설정파일**

ㅇ /etc/init.d/mysqld

​ㅇ /etc/my.cnf

ㅇ /etc/mha.cnf

ㅇ /usr/bin/mha_failover

​

**5) 주요 명령어**

​ㅇ 방화벽 해제

\# service iptables status
\# service iptables stop
\# chkconfig iptables off

ㅇ mhausr에 sudo 권한 부여

\[root@mariadb-test2 ~\]# vi /etc/sudoers

....

\## Read drop-in files from /etc/sudoers.d (the # here does not mean a comment)
#includedir /etc/sudoers.d
mhauser ALL=NOPASSWD: ALL

**​2. MariaDB MHA 설치**

**1) rpm 설치**

\# rpm -Uvh <http://dl.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm> <-- 32bit
\# rpm -Uvh <http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm> <-- 64bit
\# yum -y install perl-Config-Tiny
\# yum -y install perl-Log-Dispatch
\# yum -y install perl-Parallel-ForkManager
\# yum -y install perl-Time-HiRes
​

​\[root@maria1 mysql\]# wget <https://packagecloud.io/twindb/main/packages/el/6/mha4mysql-node-0.56-0.el6.noarch.rpm/download>

\# rpm -Uvh mha4mysql-node-0.56-0.el6.noarch.rpm
​

​\[root@maria1 mysql\]# wget  <https://packagecloud.io/twindb/main/packages/el/6/mha4mysql-manager-0.56-0.el6.noarch.rpm/download>

\# rpm -Uvh mha4mysql-manager-0.56-0.el6.noarch.rpm

**2) Mariadb 설치**

\# tar -zxvf mariadb-10.0.19-linux-x86_64.tar.gz.gz

\# mkdir -p /mariadb/mysql

\# cp my-large.cnf /etc/my.cnf

\# cat /etc/my.cnf
\------------------------------------
basedir = /mariadb/mysql
datadir = /mariadb/data
\------------------------------------

\--최초 database 생성하기 ($MYSQL_HOME에서 실행할 것)

\# cd $MYSQL_HOME <-- /mariadb/mysql
\# ./scripts/mysql_install_db --defaults-file=/etc/my.cnf

\--서비스 등록하기

\# cp mysql.server /etc/init.d/mysqld

\--소유권 부여

\# chown -R mysql.mysql /mariadb

**3) 서버간 데이터 전송을 위한 key 생성**

​--node1

\[mysql@maria1 ~\]$ ssh-keygen -t rsa

​\[mysql@maria1 ~\]$ ssh-copy-id [mysql@maria2](http://blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220393850265&parentCategoryNo=&categoryNo=45&viewDate=&isShowPopularPosts=false&from=postViewmailto:mysql@maria2)

​

​--node2

​\[mysql@maria2 ~\]$ ssh-keygen -t rsa

\[mysql@maria2 ~\]$ ssh-copy-id [mysql@maria1](http://blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220393850265&parentCategoryNo=&categoryNo=45&viewDate=&isShowPopularPosts=false&from=postViewmailto:mysql@maria1)

​

\--ssh test​

​\[mysql@maria1 ~\]$ ssh maria2 date
Wed Aug 31 15:42:34 KST 2016

​

\[mysql@maria2 ~\]$ ssh maria1 date
Wed Aug 31 15:42:36 KST 2016​

​

​--old version

\[mhauser@maria1 ~\]$ ssh-keygen -t rsa
\[mhauser@maria1 .ssh\]$ cp id_rsa.pub authorized_keys

\[mhauser@maria2 ~\]$ ssh-keygen -t -rsa
\[mhauser@maria2 ~\]$ cat id_rsa.pub ?
\[mhauser@maria1 .ssh\]$ scp authorized_keys [mhauser@maria2:/home/mhauser/.ssh](http://blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220393850265&parentCategoryNo=&categoryNo=45&viewDate=&isShowPopularPosts=false&from=postViewmailto:mhauser@maria2:/home/mhauser/.ssh)

\--1번에서 2번 호출
\[mhauser@maria1 .ssh\]$ ssh maria2 date
Tue Jun 16 17:06:19 KST 2015

\--2번에서 1번 호출
\[mhauser@maria2 .ssh\]$ ssh maria1 date
Tue Jun 16 17:06:12 KST 2015

​

**4) mariadb 계정 생성 (1, 2번 서버 모두 생성)**

mysql> grant all privileges on \*.\* to [root@'localhost'](http://blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220393850265&parentCategoryNo=&categoryNo=45&viewDate=&isShowPopularPosts=false&from=postViewmailto:root@'localhost') identified by 'root1!' with grant option;
mysql> grant all privileges on \*.\* to [root@'192.168.80.%'](http://blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220393850265&parentCategoryNo=&categoryNo=45&viewDate=&isShowPopularPosts=false&from=postViewmailto:root@'192.168.80.%') identified by 'root1!' with grant option;
mysql> grant all privileges on \*.\* to [mhauser@'192.168.80.%'](http://blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220393850265&parentCategoryNo=&categoryNo=45&viewDate=&isShowPopularPosts=false&from=postViewmailto:mhauser@'192.168.80.%') identified by 'mhauser1!';
mysql> grant replication slave on \*.\* to [repl@'192.168.80.%'](http://blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220393850265&parentCategoryNo=&categoryNo=45&viewDate=&isShowPopularPosts=false&from=postViewmailto:repl@'192.168.80.%') identified by 'repl1!';
mysql> flush privileges;

\--권한 조회

mysql> show grants for ['계정명'@localhost](http://blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220393850265&parentCategoryNo=&categoryNo=45&viewDate=&isShowPopularPosts=false&from=postViewmailto:'%EA%B3%84%EC%A0%95%EB%AA%85'@localhost);

**​3. MariaDB MHA 설정**

​**1) Master-Slave 상태확인**

\--1번서버 상태 확인
mysql> show master status;
mysql> show slave status\\G 

​

\--2번서버 상태 확인
mysql> show master status;
mysql> show slave status\\G 

**2) node2에서 SLAVE 설정 실행**

mysql> stop slave;
mysql> CHANGE MASTER TO MASTER_HOST='192.168.80.151', MASTER_PORT=3306, MASTER_USER='repl',
MASTER_PASSWORD='repl1!', master_log_file='mysql-bin.000003', master_log_pos=1312;

​

\--Line별 정리
mysql> CHANGE MASTER TO \\
MASTER_HOST='192.168.80.151', \\
MASTER_PORT=3306, \\
MASTER_USER='repl', \\
MASTER_PASSWORD='repl1!', \\
master_log_file='mysql-bin.000003', \\
master_log_pos=1312;

mysql> start slave;

mysql> show slave status\\G

**3) node2에서 mha 실행**

\[mhauser@maria2 ~\]$ masterha_check_ssh --conf=/etc/mha.cnf
\[mhauser@maria2 ~\]$ masterha_check_repl --conf=/etc/mha.cnf
\[mhauser@maria2 ~\]$ masterha_check_status --conf=/etc/mha.cnf
\[mhauser@maria2 ~\]$ nohup masterha_manager --conf=/etc/mha.cnf < /dev/null > /home/mhauser/logs/mha_d.log 2>&1 &

**4) node1에서 VIP 실행하기**

\[mhauser@maria1 ~\]$ sudo ifconfig eth0:0 192.168.80.153 up
\[mhauser@maria1 ~\]$ sudo /sbin/arping -c3 -D -I eth0 -s 192.168.80.153 192.168.80.153

**4\. MariaDB MHA 테스트**

​**1) VIP 띄우기**

\[mhauser@maria1 ~\]$ ifconfig
eth0      Link encap:Ethernet  HWaddr 00:0C:29:D5:98:73
          inet addr:192.168.80.171  Bcast:192.168.80.255  Mask:255.255.255.0
          inet6 addr: fe80::20c:29ff:fed5:9873/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:103765 errors:0 dropped:0 overruns:0 frame:0
          TX packets:12488 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:7096856 (6.7 MiB)  TX bytes:3188241 (3.0 MiB)

lo        Link encap:Local Loopback
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:92 errors:0 dropped:0 overruns:0 frame:0
          TX packets:92 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:16204 (15.8 KiB)  TX bytes:16204 (15.8 KiB)

​

​

\[mhauser@maria1 ~\]$ sudo ifconfig eth0:0 192.168.80.153 up
\[mhauser@maria1 ~\]$ sudo /sbin/arping -c3 -D -I eth0 -s 192.168.80.153 192.168.80.153
ARPING 192.168.80.153 from 192.168.80.153 eth0
Sent 3 probes (3 broadcast(s))
Received 0 response(s)

\[mhauser@maria1 ~\]$ ifconfig
eth0      Link encap:Ethernet  HWaddr 00:0C:29:D5:98:73
          inet addr:192.168.80.171  Bcast:192.168.80.255  Mask:255.255.255.0
          inet6 addr: fe80::20c:29ff:fed5:9873/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:104124 errors:0 dropped:0 overruns:0 frame:0
          TX packets:12579 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:7123248 (6.7 MiB)  TX bytes:3200091 (3.0 MiB)

eth0:0    Link encap:Ethernet  HWaddr 00:0C:29:D5:98:73
          inet addr:192.168.80.153  Bcast:192.168.80.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1

lo        Link encap:Local Loopback
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:92 errors:0 dropped:0 overruns:0 frame:0
          TX packets:92 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:16204 (15.8 KiB)  TX bytes:16204 (15.8 KiB)

**2) SSH 테스트**

\[mhauser@maria2 ~\]$ **masterha_check_ssh --conf=/etc/mha.cnf
**Wed Aug 31 10:50:57 2016 - \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.
Wed Aug 31 10:50:57 2016 - \[info\] Reading application default configuration from /etc/mha.cnf..
Wed Aug 31 10:50:57 2016 - \[info\] Reading server configuration from /etc/mha.cnf..
Wed Aug 31 10:50:57 2016 - \[info\] Starting SSH connection tests..
Wed Aug 31 10:50:58 2016 - \[debug\]
Wed Aug 31 10:50:57 2016 - \[debug\]  Connecting via SSH from [mhauser@192.168.80.171(192.168.80.171:22](http://blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220393850265&parentCategoryNo=&categoryNo=45&viewDate=&isShowPopularPosts=false&from=postViewmailto:mhauser@192.168.80.171(192.168.80.171:22)) to [mhauser@192.168.80.172(192.168.80.172:22](http://blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220393850265&parentCategoryNo=&categoryNo=45&viewDate=&isShowPopularPosts=false&from=postViewmailto:mhauser@192.168.80.172(192.168.80.172:22))..
Wed Aug 31 10:50:58 2016 - \[debug\]   ok.
Wed Aug 31 10:50:58 2016 - \[debug\]
Wed Aug 31 10:50:58 2016 - \[debug\]  Connecting via SSH from [mhauser@192.168.80.172(192.168.80.172:22](http://blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220393850265&parentCategoryNo=&categoryNo=45&viewDate=&isShowPopularPosts=false&from=postViewmailto:mhauser@192.168.80.172(192.168.80.172:22)) to [mhauser@192.168.80.171(192.168.80.171:22](http://blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220393850265&parentCategoryNo=&categoryNo=45&viewDate=&isShowPopularPosts=false&from=postViewmailto:mhauser@192.168.80.171(192.168.80.171:22))..
Wed Aug 31 10:50:58 2016 - \[debug\]   ok.
Wed Aug 31 10:50:58 2016 - \[info\] All SSH connection tests passed successfully.

**3) 복제 테스트**

\[mhauser@maria2 ~\]$ **masterha_check_repl --conf=/etc/mha.cnf
**Wed Aug 31 11:09:30 2016 - \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.
Wed Aug 31 11:09:30 2016 - \[info\] Reading application default configuration from /etc/mha.cnf..
Wed Aug 31 11:09:30 2016 - \[info\] Reading server configuration from /etc/mha.cnf..
Wed Aug 31 11:09:30 2016 - \[info\] MHA::MasterMonitor version 0.56.
Wed Aug 31 11:09:30 2016 - \[info\] GTID failover mode = 0
Wed Aug 31 11:09:30 2016 - \[info\] Dead Servers:
Wed Aug 31 11:09:30 2016 - \[info\] Alive Servers:
Wed Aug 31 11:09:30 2016 - \[info\]   192.168.80.171(192.168.80.171:3306)
Wed Aug 31 11:09:30 2016 - \[info\]   192.168.80.172(192.168.80.172:3306)
Wed Aug 31 11:09:30 2016 - \[info\] Alive Slaves:
Wed Aug 31 11:09:30 2016 - \[info\]   192.168.80.172(192.168.80.172:3306)  Version=10.1.16-MariaDB (oldest major version between slaves) log-bin:enabled
Wed Aug 31 11:09:30 2016 - \[info\]     Replicating from 192.168.80.171(192.168.80.171:3306)
Wed Aug 31 11:09:30 2016 - \[info\] Current Alive Master: 192.168.80.171(192.168.80.171:3306)
Wed Aug 31 11:09:30 2016 - \[info\] Checking slave configurations..
Wed Aug 31 11:09:30 2016 - \[warning\]  relay_log_purge=0 is not set on slave 192.168.80.172(192.168.80.172:3306).
Wed Aug 31 11:09:30 2016 - \[info\] Checking replication filtering settings..
Wed Aug 31 11:09:30 2016 - \[info\]  binlog_do_db= , binlog_ignore_db=
Wed Aug 31 11:09:30 2016 - \[info\]  Replication filtering check ok.
Wed Aug 31 11:09:30 2016 - \[info\] GTID (with auto-pos) is not supported
Wed Aug 31 11:09:30 2016 - \[info\] Starting SSH connection tests..
Wed Aug 31 11:09:31 2016 - \[info\] All SSH connection tests passed successfully.
Wed Aug 31 11:09:31 2016 - \[info\] Checking MHA Node version..
Wed Aug 31 11:09:31 2016 - \[info\]  Version check ok.
Wed Aug 31 11:09:31 2016 - \[info\] Checking SSH publickey authentication settings on the current master..
Wed Aug 31 11:09:31 2016 - \[info\] HealthCheck: SSH to 192.168.80.171 is reachable.
Wed Aug 31 11:09:31 2016 - \[info\] Master MHA Node version is 0.56.
Wed Aug 31 11:09:31 2016 - \[info\] Checking recovery script configurations on 192.168.80.171(192.168.80.171:3306)..
Wed Aug 31 11:09:31 2016 - \[info\]   Executing command: save_binary_logs --command=test --start_pos=4 --binlog_dir=/mariadb_mha/data --output_file=/home/mhauser/save_binary_logs_test --manager_version=0.56 --start_file=mysql-bin.000004
Wed Aug 31 11:09:31 2016 - \[info\]   Connecting to [mhauser@192.168.80.171(192.168.80.171:22](http://blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220393850265&parentCategoryNo=&categoryNo=45&viewDate=&isShowPopularPosts=false&from=postViewmailto:mhauser@192.168.80.171(192.168.80.171:22))..
  Creating /home/mhauser if not exists..    ok.
  Checking output directory is accessible or not..
   ok.
  Binlog found at /mariadb_mha/data, up to mysql-bin.000004
Wed Aug 31 11:09:31 2016 - \[info\] Binlog setting check done.
Wed Aug 31 11:09:31 2016 - \[info\] Checking SSH publickey authentication and checking recovery script configurations on all alive slave servers..
Wed Aug 31 11:09:31 2016 - \[info\]   Executing command : apply_diff_relay_logs --command=test --slave_user='mhauser' --slave_host=192.168.80.172 --slave_ip=192.168.80.172 --slave_port=3306 --workdir=/home/mhauser --target_version=10.1.16-MariaDB --manager_version=0.56 --relay_log_info=/mariadb_mha/data/relay-log.info  --relay_dir=/mariadb_mha/data/  --slave_pass=xxx
Wed Aug 31 11:09:31 2016 - \[info\]   Connecting to [mhauser@192.168.80.172(192.168.80.172:22](http://blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220393850265&parentCategoryNo=&categoryNo=45&viewDate=&isShowPopularPosts=false&from=postViewmailto:mhauser@192.168.80.172(192.168.80.172:22))..
  Checking slave recovery environment settings..
    Opening /mariadb_mha/data/relay-log.info ... ok.
    Relay log found at /mariadb_mha/data, up to maria2-relay-bin.000002
    Temporary relay log file is /mariadb_mha/data/maria2-relay-bin.000002
    Testing mysql connection and privileges.. done.
    Testing mysqlbinlog output.. done.
    Cleaning up test file(s).. done.
Wed Aug 31 11:09:32 2016 - \[info\] Slaves settings check done.
Wed Aug 31 11:09:32 2016 - \[info\]
192.168.80.171(192.168.80.171:3306) (current master)
 +--192.168.80.172(192.168.80.172:3306)

Wed Aug 31 11:09:32 2016 - \[info\] Checking replication health on 192.168.80.172..
Wed Aug 31 11:09:32 2016 - \[info\]  ok.
Wed Aug 31 11:09:32 2016 - \[info\] Checking master_ip_failover_script status:
Wed Aug 31 11:09:32 2016 - \[info\]   /usr/bin/mha_failover --command=status --ssh_user=mhauser --orig_master_host=192.168.80.171 --orig_master_ip=192.168.80.171 --orig_master_port=3306

IN SCRIPT TEST
sudo /sbin/ifconfig bond0:0 down
sudo /sbin/ifconfig bond0:0 192.168.80.173/24

Checking the Status of the script.. OK
SIOCSIFADDR: No such device
SIOCSIFNETMASK: No such device
SIOCGIFADDR: No such device
SIOCSIFBROADCAST: No such device
bond0:0: unknown interface: No such device
Wed Aug 31 11:09:32 2016 - \[info\]  OK.
Wed Aug 31 11:09:32 2016 - \[warning\] shutdown_script is not defined.
Wed Aug 31 11:09:32 2016 - \[info\] Got exit code 0 (Not master dead).

MySQL Replication Health is OK.

**4) MHA 데몬 실행**

\[mhauser@maria2 ~\]$ masterha_check_status --conf=/etc/mha.cnf
mha is stopped(2:NOT_RUNNING).

​

\[mhauser@maria2 ~\]$ **nohup masterha_manager --conf=/etc/mha.cnf < /dev/null > /home/mhauser/mha_d.log 2>&1 &**
\[1\] 6826

\[mhauser@maria2 ~\]$ masterha_check_status --conf=/etc/mha.cnf
mha (pid:6826) is running(0:PING_OK), master:192.168.80.171
