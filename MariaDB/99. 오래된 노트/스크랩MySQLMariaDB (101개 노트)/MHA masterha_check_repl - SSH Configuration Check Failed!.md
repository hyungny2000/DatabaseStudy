---
source: http://blog.naver.com/hanajava/220818859322
---
**[6.오류해결](https://m.blog.naver.com/PostList.nhn?blogId=hanajava&categoryNo=50&logCode=0&categoryName=6.%EC%98%A4%EB%A5%98%ED%95%B4%EA%B2%B0)**

### \[MHA\] masterha_check_repl -> SSH Configuration Check Failed!

<https://m.blog.naver.com/PostList.nhn?blogId=hanajava>
[**하나자바**](https://m.blog.naver.com/PostList.nhn?blogId=hanajava)

2016\. 9. 23. 11:27

[이웃추가](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818859322&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

**1\. 오류 현상**

masterha_check_repl 실행시 오류 발생

\[mhauser@maria2 ~\]$ **masterha_check_repl --conf=/etc/mha.cnf**
Fri Sep 23 11:16:05 2016 - \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.
Fri Sep 23 11:16:05 2016 - \[info\] Reading application default configuration from /etc/mha.cnf..
Fri Sep 23 11:16:05 2016 - \[info\] Reading server configuration from /etc/mha.cnf..
Fri Sep 23 11:16:05 2016 - \[info\] MHA::MasterMonitor version 0.56.
Fri Sep 23 11:16:05 2016 - \[info\] GTID failover mode = 0
Fri Sep 23 11:16:05 2016 - \[info\] Dead Servers:
Fri Sep 23 11:16:05 2016 - \[info\] Alive Servers:
Fri Sep 23 11:16:05 2016 - \[info\]   192.168.80.151(192.168.80.151:3306)
Fri Sep 23 11:16:05 2016 - \[info\]   192.168.80.152(192.168.80.152:3306)
Fri Sep 23 11:16:05 2016 - \[info\] Alive Slaves:
Fri Sep 23 11:16:05 2016 - \[info\]   192.168.80.152(192.168.80.152:3306)  Version=10.1.16-MariaDB (oldest major version between slaves) log-bin:enabled
Fri Sep 23 11:16:05 2016 - \[info\]     Replicating from 192.168.80.151(192.168.80.151:3306)
Fri Sep 23 11:16:05 2016 - \[info\] Current Alive Master: 192.168.80.151(192.168.80.151:3306)
Fri Sep 23 11:16:05 2016 - \[info\] Checking slave configurations..
Fri Sep 23 11:16:05 2016 - \[warning\]  relay_log_purge=0 is not set on slave 192.168.80.152(192.168.80.152:3306).
Fri Sep 23 11:16:05 2016 - \[info\] Checking replication filtering settings..
Fri Sep 23 11:16:05 2016 - \[info\]  binlog_do_db= , binlog_ignore_db=
Fri Sep 23 11:16:05 2016 - \[info\]  Replication filtering check ok.
Fri Sep 23 11:16:05 2016 - \[info\] GTID (with auto-pos) is not supported
Fri Sep 23 11:16:05 2016 - \[info\] Starting SSH connection tests..
Fri Sep 23 11:16:06 2016 - \[error\]\[/usr/share/perl5/vendor_perl/MHA/MasterMonitor.pm, ln424\] Error happened on checking configurations. SSH Configuration Check Failed!
 at /usr/share/perl5/vendor_perl/MHA/MasterMonitor.pm line 369
Fri Sep 23 11:16:06 2016 - \[error\]\[/usr/share/perl5/vendor_perl/MHA/MasterMonitor.pm, ln523\] Error happened on monitoring servers.
Fri Sep 23 11:16:06 2016 - \[info\] Got exit code 1 (Not master dead).

MySQL Replication Health is NOT OK!

**2\. 오류 원인**

/etc/mha.cnf 로그 경로를 권한이 없는 디렉토리를 설정했기 때문

\[mhauser@maria2 ~\]$ cat /etc/mha.cnf
\[server default\]
\# mysql user and password
user=mhauser
password=mhauser1!
ssh_user=mhauser

​

#  manager log file
manager_log=/home/mysql/mha.log

​

\# working directory on the manager
manager_workdir=/home/mysql

​

\# working directory on MySQL servers
remote_workdir=/home/mysql

master_binlog_dir=/mariadb_mha/data

master_ip_failover_script=/usr/bin/mha_failover
master_ip_online_change_script=/usr/bin/master_ip_online_change

\[server1\]
hostname=192.168.80.151
port=3306

\[server2\]
hostname=192.168.80.152
port=3306

**3\. 오류 조치**

/home/mysql -> /home/mhauser 로 변경

\[mhauser@maria2 ~\]$ cat /etc/mha.cnf
\[server default\]
\# mysql user and password
user=mhauser
password=mhauser1!
ssh_user=mhauser

​

#  manager log file
manager_log=/home/mhauser/mha.log

​

\# working directory on the manager
manager_workdir=/home/mhauser

​

\# working directory on MySQL servers
remote_workdir=/home/mhauser

master_binlog_dir=/mariadb_mha/data

master_ip_failover_script=/usr/bin/mha_failover
master_ip_online_change_script=/usr/bin/master_ip_online_change

\[server1\]
hostname=192.168.80.151
port=3306

\[server2\]
hostname=192.168.80.152
port=3306

**4\. 결과 확인**

\[mhauser@maria2 ~\]$ **masterha_check_repl --conf=/etc/mha.cnf**
Fri Sep 23 11:18:26 2016 - \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.
Fri Sep 23 11:18:26 2016 - \[info\] Reading application default configuration from /etc/mha.cnf..
Fri Sep 23 11:18:26 2016 - \[info\] Reading server configuration from /etc/mha.cnf..
Fri Sep 23 11:18:26 2016 - \[info\] MHA::MasterMonitor version 0.56.
Fri Sep 23 11:18:27 2016 - \[info\] GTID failover mode = 0
Fri Sep 23 11:18:27 2016 - \[info\] Dead Servers:
Fri Sep 23 11:18:27 2016 - \[info\] Alive Servers:
Fri Sep 23 11:18:27 2016 - \[info\]   192.168.80.151(192.168.80.151:3306)
Fri Sep 23 11:18:27 2016 - \[info\]   192.168.80.152(192.168.80.152:3306)
Fri Sep 23 11:18:27 2016 - \[info\] Alive Slaves:
Fri Sep 23 11:18:27 2016 - \[info\]   192.168.80.152(192.168.80.152:3306)  Version=10.1.16-MariaDB (oldest major version between slaves) log-bin:enabled
Fri Sep 23 11:18:27 2016 - \[info\]     Replicating from 192.168.80.151(192.168.80.151:3306)
Fri Sep 23 11:18:27 2016 - \[info\] Current Alive Master: 192.168.80.151(192.168.80.151:3306)
Fri Sep 23 11:18:27 2016 - \[info\] Checking slave configurations..
Fri Sep 23 11:18:27 2016 - \[warning\]  relay_log_purge=0 is not set on slave 192.168.80.152(192.168.80.152:3306).
Fri Sep 23 11:18:27 2016 - \[info\] Checking replication filtering settings..
Fri Sep 23 11:18:27 2016 - \[info\]  binlog_do_db= , binlog_ignore_db=
Fri Sep 23 11:18:27 2016 - \[info\]  Replication filtering check ok.
Fri Sep 23 11:18:27 2016 - \[info\] GTID (with auto-pos) is not supported
Fri Sep 23 11:18:27 2016 - \[info\] Starting SSH connection tests..
Fri Sep 23 11:18:28 2016 - \[info\] All SSH connection tests passed successfully.
Fri Sep 23 11:18:28 2016 - \[info\] Checking MHA Node version..
Fri Sep 23 11:18:28 2016 - \[info\]  Version check ok.
Fri Sep 23 11:18:28 2016 - \[info\] Checking SSH publickey authentication settings on the current master..
Fri Sep 23 11:18:28 2016 - \[info\] HealthCheck: SSH to 192.168.80.151 is reachable.
Fri Sep 23 11:18:28 2016 - \[info\] Master MHA Node version is 0.56.
Fri Sep 23 11:18:28 2016 - \[info\] Checking recovery script configurations on 192.168.80.151(192.168.80.151:3306)..
Fri Sep 23 11:18:28 2016 - \[info\]   Executing command: save_binary_logs --command=test --start_pos=4 --binlog_dir=/mariadb_mha/data --output_file=/home/mhauser/save_binary_logs_test --manager_version=0.56 --start_file=mysql-bin.000014
Fri Sep 23 11:18:28 2016 - \[info\]   Connecting to [mhauser@192.168.80.151(192.168.80.151:22](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818859322&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#mailto:mhauser@192.168.80.151(192.168.80.151:22))..
  Creating /home/mhauser if not exists..    ok.
  Checking output directory is accessible or not..
   ok.
  Binlog found at /mariadb_mha/data, up to mysql-bin.000014
Fri Sep 23 11:18:28 2016 - \[info\] Binlog setting check done.
Fri Sep 23 11:18:28 2016 - \[info\] Checking SSH publickey authentication and checking recovery script configurations on all alive slave servers..
Fri Sep 23 11:18:28 2016 - \[info\]   Executing command : apply_diff_relay_logs --command=test --slave_user='mhauser' --slave_host=192.168.80.152 --slave_ip=192.168.80.152 --slave_port=3306 --workdir=/home/mhauser --target_version=10.1.16-MariaDB --manager_version=0.56 --relay_log_info=/mariadb_mha/data/relay-log.info  --relay_dir=/mariadb_mha/data/  --slave_pass=xxx
Fri Sep 23 11:18:28 2016 - \[info\]   Connecting to [mhauser@192.168.80.152(192.168.80.152:22](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818859322&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#mailto:mhauser@192.168.80.152(192.168.80.152:22))..
  Checking slave recovery environment settings..
    Opening /mariadb_mha/data/relay-log.info ... ok.
    Relay log found at /mariadb_mha/data, up to maria2-relay-bin.000017
    Temporary relay log file is /mariadb_mha/data/maria2-relay-bin.000017
    Testing mysql connection and privileges.. done.
    Testing mysqlbinlog output.. done.
    Cleaning up test file(s).. done.
Fri Sep 23 11:18:28 2016 - \[info\] Slaves settings check done.
Fri Sep 23 11:18:28 2016 - \[info\]
192.168.80.151(192.168.80.151:3306) (current master)
 +--192.168.80.152(192.168.80.152:3306)

Fri Sep 23 11:18:28 2016 - \[info\] Checking replication health on 192.168.80.152..
Fri Sep 23 11:18:28 2016 - \[info\]  ok.
Fri Sep 23 11:18:28 2016 - \[info\] Checking master_ip_failover_script status:
Fri Sep 23 11:18:28 2016 - \[info\]   /usr/bin/mha_failover --command=status --ssh_user=mhauser --orig_master_host=192.168.80.151 --orig_master_ip=192.168.80.151 --orig_master_port=3306

IN SCRIPT TEST
sudo /sbin/ifconfig eth0:0 down
sudo /sbin/ifconfig eth0:0 192.168.80.153/24

Checking the Status of the script.. OK
Fri Sep 23 11:18:29 2016 - \[info\]  OK.
Fri Sep 23 11:18:29 2016 - \[warning\] shutdown_script is not defined.
Fri Sep 23 11:18:29 2016 - \[info\] Got exit code 0 (Not master dead).

MySQL Replication Health is OK.

 

[_0_](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818859322&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

[댓글 _0_](https://m.blog.naver.com/CommentList.nhn?blogId=hanajava&logNo=220818859322) 

[**하나자바**

자기소개가 없습니다.](https://m.blog.naver.com/hanajava)
[이웃추가](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818859322&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

## [이 블로그  **6.오류해결** 의 다른 글](https://m.blog.naver.com/PostList.nhn?blogId=hanajava&categoryNo=50&logCode=0)

- [MariaDBError: Package: MariaDB-server-10.1.18-1.el7.centos.x86_64 (mariadb)
	2016. 10. 7.](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220830194112)
- [MHA masterha_check_repl -> Can't exec "mysqlbinlog": No such file or directory...
	2016. 9. 23.](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818981345)
- [MHA masterha_check_repl -> SSH Configuration Check Failed!
	2016. 9. 23.](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818859322)
- [Warning IP address '10.10.10.212' could not resolved
	2016. 9. 21.](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220817015767)
- [mhafailover시 Master의 vip가 다운 안되는 현상
	2016. 9. 13.](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220811836747)

[_이전_](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818859322&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#) [_다음_](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818859322&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

## [이 블로그  인기글](https://m.blog.naver.com/PostList.nhn?blogId=hanajava)

- [오라클 라이선스 정책과 데이터베이스 종류
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220824719322&targetKeyword=&targetRecommendationCode=1)
- [Oracle 11g 라이선스 정책
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220712767026&targetKeyword=&targetRecommendationCode=1)
- [Doly의 CentOS7 강좌13 4. 원격접속 - 3.Telnet
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220793643023&targetKeyword=&targetRecommendationCode=1)
- ﻿[﻿실시간 로그분석 elasticsearch + logstash + Kibana 간략하게 사용해보기
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220911866912&targetKeyword=&targetRecommendationCode=1)
- [Oracle11g RAC환경에서 리스너 관리하기
	
	_1_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220442951841&targetKeyword=&targetRecommendationCode=1)

- [sqlplus ORA-12560: TNS:프로토콜 어댑터 오류
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220810780508&targetKeyword=&targetRecommendationCode=1)
- [Elasticsearch + Logstash + Kibana 설치하기
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220910545538&targetKeyword=&targetRecommendationCode=1)
- [ORA-12547: TNS:lost contact
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220436102650&targetKeyword=&targetRecommendationCode=1)
- [리눅스 디스크 볼륨 확장
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220782712559&targetKeyword=&targetRecommendationCode=1)
- [미션 : Web Service log를 Log_Data서버에 저장하여 분석 및 그래프를 작성하라!
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220913309031&targetKeyword=&targetRecommendationCode=1)

_이전_ [_다음_](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818859322&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)
