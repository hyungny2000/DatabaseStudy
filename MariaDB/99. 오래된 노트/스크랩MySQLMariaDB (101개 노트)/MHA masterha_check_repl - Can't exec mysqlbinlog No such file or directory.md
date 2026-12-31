---
source: https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818981345&proxyReferer=https%3A%2F%2Fwww.google.com%2F
---
**[6.오류해결](https://m.blog.naver.com/PostList.nhn?blogId=hanajava&categoryNo=50&logCode=0&categoryName=6.%EC%98%A4%EB%A5%98%ED%95%B4%EA%B2%B0)**

### \[MHA\] masterha_check_repl -> Can't exec "mysqlbinlog": No such file or directory...

[![[img_default.gif|35x35]]](https://m.blog.naver.com/PostList.nhn?blogId=hanajava)
[**하나자바**](https://m.blog.naver.com/PostList.nhn?blogId=hanajava)

2016\. 9. 23. 14:04

[이웃추가](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818981345&proxyReferer=https%3A%2F%2Fwww.google.com%2F#)

	

**1\. 오류 현상**

​\[mhauser@maria2 ~\]$ masterha_check_repl --conf=/etc/mha.cnf
Fri Sep 23 13:51:49 2016 - \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.
Fri Sep 23 13:51:49 2016 - \[info\] Reading application default configuration from /etc/mha.cnf..
\~~~ 중략 ~~~

Fri Sep 23 13:51:50 2016 - \[info\]   Executing command : apply_diff_relay_logs --command=test --slave_user='mhauser' --slave_host=192.168.80.152 --slave_ip=192.168.80.152 --slave_port=3306 --workdir=/home/mhauser --target_version=10.1.16-MariaDB --manager_version=0.56 --relay_log_info=/mariadb/data/relay-log.info  --relay_dir=/mariadb/data/  --slave_pass=xxx
Fri Sep 23 13:51:50 2016 - \[info\]   Connecting to [mhauser@192.168.80.152(192.168.80.152:22](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818981345&proxyReferer=https%3A%2F%2Fwww.google.com%2Fmailto:mhauser@192.168.80.152(192.168.80.152:22))..
Can't exec "mysqlbinlog": No such file or directory at /usr/share/perl5/vendor_perl/MHA/BinlogManager.pm line 106.
mysqlbinlog version command failed with rc 1:0, please verify PATH, LD_LIBRARY_PATH, and client options
 at /usr/bin/apply_diff_relay_logs line 493
Fri Sep 23 13:51:50 2016 - \[error\]\[/usr/share/perl5/vendor_perl/MHA/MasterMonitor.pm, ln205\] Slaves settings check failed!
Fri Sep 23 13:51:50 2016 - \[error\]\[/usr/share/perl5/vendor_perl/MHA/MasterMonitor.pm, ln413\] Slave configuration failed.
Fri Sep 23 13:51:50 2016 - \[error\]\[/usr/share/perl5/vendor_perl/MHA/MasterMonitor.pm, ln424\] Error happened on checking configurations.  at /usr/bin/masterha_check_repl line 48
Fri Sep 23 13:51:50 2016 - \[error\]\[/usr/share/perl5/vendor_perl/MHA/MasterMonitor.pm, ln523\] Error happened on monitoring servers.
Fri Sep 23 13:51:50 2016 - \[info\] Got exit code 1 (Not master dead).

MySQL Replication Health is NOT OK!

​

**2\. 오류 원인**

mysqlbinlog의 심볼릭 링크 경로가 잘못 설정되었기 때문

​\[root@maria2 ~\]$ whereis mysqlbinlog
mysqlbinlog: /usr/bin/mysqlbinlog

\[root@maria2 ~\]$ ll /usr/bin/mysqlbinlog
lrwxrwxrwx 1 root root 32 Sep 23 13:53 /usr/bin/mysqlbinlog -> /mariadb_test/mariadb/bin/mysqlbinlog

​

\--> ​/mariadb_test란 디렉토기가 없음

​

**​3. 오류 해결**

/mariadb_test -> /mariadb로 심볼릭 링크를 재 생성해 줌

​\[root@maria2 ~\]# rm -f  /usr/bin/mysqlbinlog
\[root@maria2 ~\]# ln -s /mariadb/mariadb/bin/mysqlbinlog /usr/bin/mysqlbinlog

\[root@maria2 ~\]$ ll /usr/bin/mysqlbinlog
lrwxrwxrwx 1 root root 32 Sep 23 13:53 /usr/bin/mysqlbinlog -> /mariadb/mariadb/bin/mysqlbinlog

​

**4\. 결과 확인**​

​\[mhauser@maria2 ~\]$ masterha_check_repl --conf=/etc/mha.cnf
Fri Sep 23 13:54:29 2016 - \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.
Fri Sep 23 13:54:29 2016 - \[info\] Reading application default configuration from /etc/mha.cnf..
Fri Sep 23 13:54:29 2016 - \[info\] Reading server configuration from /etc/mha.cnf..
Fri Sep 23 13:54:29 2016 - \[info\] MHA::MasterMonitor version 0.56.
Fri Sep 23 13:54:29 2016 - \[info\] GTID failover mode = 0
Fri Sep 23 13:54:29 2016 - \[info\] Dead Servers:
Fri Sep 23 13:54:29 2016 - \[info\] Alive Servers:
Fri Sep 23 13:54:29 2016 - \[info\]   192.168.80.151(192.168.80.151:3306)
Fri Sep 23 13:54:29 2016 - \[info\]   192.168.80.152(192.168.80.152:3306)
Fri Sep 23 13:54:29 2016 - \[info\] Alive Slaves:
Fri Sep 23 13:54:29 2016 - \[info\]   192.168.80.152(192.168.80.152:3306)  Version=10.1.16-MariaDB (oldest major version between slaves) log-bin:enabled
Fri Sep 23 13:54:29 2016 - \[info\]     Replicating from 192.168.80.151(192.168.80.151:3306)
Fri Sep 23 13:54:29 2016 - \[info\] Current Alive Master: 192.168.80.151(192.168.80.151:3306)
Fri Sep 23 13:54:29 2016 - \[info\] Checking slave configurations..
Fri Sep 23 13:54:29 2016 - \[warning\]  relay_log_purge=0 is not set on slave 192.168.80.152(192.168.80.152:3306).
Fri Sep 23 13:54:29 2016 - \[info\] Checking replication filtering settings..
Fri Sep 23 13:54:29 2016 - \[info\]  binlog_do_db= , binlog_ignore_db=
Fri Sep 23 13:54:29 2016 - \[info\]  Replication filtering check ok.
Fri Sep 23 13:54:29 2016 - \[info\] GTID (with auto-pos) is not supported
Fri Sep 23 13:54:29 2016 - \[info\] Starting SSH connection tests..
Fri Sep 23 13:54:30 2016 - \[info\] All SSH connection tests passed successfully.
Fri Sep 23 13:54:30 2016 - \[info\] Checking MHA Node version..
Fri Sep 23 13:54:30 2016 - \[info\]  Version check ok.
Fri Sep 23 13:54:30 2016 - \[info\] Checking SSH publickey authentication settings on the current master..
Fri Sep 23 13:54:30 2016 - \[info\] HealthCheck: SSH to 192.168.80.151 is reachable.
Fri Sep 23 13:54:30 2016 - \[info\] Master MHA Node version is 0.56.
Fri Sep 23 13:54:30 2016 - \[info\] Checking recovery script configurations on 192.168.80.151(192.168.80.151:3306)..
Fri Sep 23 13:54:30 2016 - \[info\]   Executing command: save_binary_logs --command=test --start_pos=4 --binlog_dir=/mariadb/data --output_file=/home/mhauser/save_binary_logs_test --manager_version=0.56 --start_file=mysql-bin.000015
Fri Sep 23 13:54:30 2016 - \[info\]   Connecting to [mhauser@192.168.80.151(192.168.80.151:22](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818981345&proxyReferer=https%3A%2F%2Fwww.google.com%2Fmailto:mhauser@192.168.80.151(192.168.80.151:22))..
  Creating /home/mhauser if not exists..    ok.
  Checking output directory is accessible or not..
   ok.
  Binlog found at /mariadb/data, up to mysql-bin.000015
Fri Sep 23 13:54:31 2016 - \[info\] Binlog setting check done.
Fri Sep 23 13:54:31 2016 - \[info\] Checking SSH publickey authentication and checking recovery script configurations on all alive slave servers..
Fri Sep 23 13:54:31 2016 - \[info\]   Executing command : apply_diff_relay_logs --command=test --slave_user='mhauser' --slave_host=192.168.80.152 --slave_ip=192.168.80.152 --slave_port=3306 --workdir=/home/mhauser --target_version=10.1.16-MariaDB --manager_version=0.56 --relay_log_info=/mariadb/data/relay-log.info  --relay_dir=/mariadb/data/  --slave_pass=xxx
Fri Sep 23 13:54:31 2016 - \[info\]   Connecting to [mhauser@192.168.80.152(192.168.80.152:22](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818981345&proxyReferer=https%3A%2F%2Fwww.google.com%2Fmailto:mhauser@192.168.80.152(192.168.80.152:22))..
  Checking slave recovery environment settings..
    Opening /mariadb/data/relay-log.info ... ok.
    Relay log found at /mariadb/data, up to maria2-relay-bin.000020
    Temporary relay log file is /mariadb/data/maria2-relay-bin.000020
    Testing mysql connection and privileges.. done.
    Testing mysqlbinlog output.. done.
    Cleaning up test file(s).. done.
Fri Sep 23 13:54:31 2016 - \[info\] Slaves settings check done.
Fri Sep 23 13:54:31 2016 - \[info\]
192.168.80.151(192.168.80.151:3306) (current master)
 +--192.168.80.152(192.168.80.152:3306)

Fri Sep 23 13:54:31 2016 - \[info\] Checking replication health on 192.168.80.152..
Fri Sep 23 13:54:31 2016 - \[info\]  ok.
Fri Sep 23 13:54:31 2016 - \[info\] Checking master_ip_failover_script status:
Fri Sep 23 13:54:31 2016 - \[info\]   /usr/bin/mha_failover --command=status --ssh_user=mhauser --orig_master_host=192.168.80.151 --orig_master_ip=192.168.80.151 --orig_master_port=3306

IN SCRIPT TEST
sudo /sbin/ifconfig eth0:0 down
sudo /sbin/ifconfig eth0:0 192.168.80.153/24

Checking the Status of the script.. OK
Fri Sep 23 13:54:31 2016 - \[info\]  OK.
Fri Sep 23 13:54:31 2016 - \[warning\] shutdown_script is not defined.
Fri Sep 23 13:54:31 2016 - \[info\] Got exit code 0 (Not master dead).

MySQL Replication Health is OK.

[_공감해요_](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818981345&proxyReferer=https%3A%2F%2Fwww.google.com%2F#)

[댓글 _0_](https://m.blog.naver.com/CommentList.nhn?blogId=hanajava&logNo=220818981345) 

[![[img_default.gif|48x48]]
**하나자바**

hanajava님의 블로그입니다.](https://m.blog.naver.com/hanajava)
[이웃추가](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818981345&proxyReferer=https%3A%2F%2Fwww.google.com%2F#)

## [이 블로그  인기글](https://m.blog.naver.com/PostList.nhn?blogId=hanajava)

- [오라클 라이선스 정책과 데이터베이스 종류
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220824719322&targetKeyword=&targetRecommendationCode=1)
- [MySQL테이블 및 컬럼, 코멘트 조회
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220551737824&targetKeyword=&targetRecommendationCode=1)
- [sqlplus ORA-12560: TNS:프로토콜 어댑터 오류
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220810780508&targetKeyword=&targetRecommendationCode=1)
- [Eclipse 에 Decompiler 플러그인 설치하기.
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=221013412405&targetKeyword=&targetRecommendationCode=1)
- [리눅스 디스크 볼륨 확장
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220782712559&targetKeyword=&targetRecommendationCode=1)

- [Oracle 11g 라이선스 정책
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220712767026&targetKeyword=&targetRecommendationCode=1)
- [R 데이터를 엑셀 파일로 저장하기
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220987954394&targetKeyword=&targetRecommendationCode=1)
- [Oracle11g RAC환경에서 리스너 관리하기
	
	_1_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220442951841&targetKeyword=&targetRecommendationCode=1)
- [MariaDB Binary Log 삭제하기
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=221008795923&targetKeyword=&targetRecommendationCode=1)
- [ORA-12547: TNS:lost contact
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220436102650&targetKeyword=&targetRecommendationCode=1)

_이전_ [_다음_](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220818981345&proxyReferer=https%3A%2F%2Fwww.google.com%2F#)
