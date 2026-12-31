---
source: https://blog.onlab.kr/2016/11/29/mha%eb%a5%bc-%ec%9d%b4%ec%9a%a9%ed%95%9c-mariadbmysql-replication-auto-failover/
---
# MHA를 이용한 MariaDB(MySQL) Replication Auto failover

2016년 11월 29일 [onlab](https://blog.onlab.kr/author/admin/)  [6d Comments](https://blog.onlab.kr/2016/11/29/mha%eb%a5%bc-%ec%9d%b4%ec%9a%a9%ed%95%9c-mariadbmysql-replication-auto-failover/#comments)

## MHA 개요

`Mariadb` 혹은 `MySQL` 리플리케이션을 운영하다 보면 Master 장애 복구시 상당히 번거로운 부분이 있다.
`MHA`는 최소한의 Down Time으로 Master를 장애 조치하고 Slave를 새로운 Master로 자동승격 하도록 하는 auto failover 솔루션이다.

## MHA 아키텍쳐

### 장애 발생 전

> 장애 발생 전 `MHA`는 replication을 감시함.

![[mha_normal_status-1.png|973]]

### 장애 발생

> 장애 발생시 Slave 한대를 Master로 승격시키고 나머지 한대의 Slave를 승격된 Master 서버로 `CHANGE MASTER` 해 준다.

![[mha_failover_status.png|973]]

### 테스트 환경

> 한대의 master와 두대의 slave로 mariadb replication 환경을 구성하고 IP정보는 다음과 같다.
> `MHA`의 설치는 간단하다. master, slave1, slave2 에는 `mha4mysql-node`를 manager 서버에는 `mha4mysql-manager`, `mha4mysql-node`를 설치 해준다.

- master : 172.16.254.110

- slave1 : 172.16.254.111
- slave2 : 172.16.254.112
- MHA manager : 172.16.254.113

### MHA 설치 – download

본 내용에서는 `MHA` source code를 이용해서 설치를 하려고 한다. 다음 링크에서 `tarball` 소스를 다운 받는다.
<https://code.google.com/p/mysql-master-ha/wiki//p/mysql-master-ha/wiki/Downloads?tm=2?tm=2>

### MHA 설치 – 의존성 패키지 설치

- 각 replication 노드들에서 실행

Shell

|     |     |
| :--- | :--- |
| 1<br>2 | yum \-y install perl\-CPAN perl\-DBD\-MySQL perl\-Module\-Install |

- manager 서버에서 실행

Shell

|     |     |
| :--- | :--- |
| 1<br>2 | yum \-y install perl\-CPAN perl\-DBD\-MySQL perl\-Config\-Tiny perl\-Log\-Dispatch perl\-Parallel\-ForkManager perl\-Module\-Install |

### MHA 설치 – 소스코드 컴파일

> perl 을 이용해서 컴파일 해주고 설치하면 된다.

- 각 replication 노드들에서 실행
	노드 설치

Shell

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6 | tar xvzf mha4mysql\-node\-0.56.tar.gz.tar.gz<br>cd mha4mysql\-node\-0.56.tar.gz<br>perl Makefile.PL<br>make<br>make install |

- manager 서버에서 실행
	노드 설치

Shell

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6 | tar xvzf mha4mysql\-node\-0.56.tar.gz.tar.gz<br>cd mha4mysql\-node\-0.56.tar.gz<br>perl Makefile.PL<br>make<br>make install |

mha-manager 설치

Shell

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6 | tar xvzf mha4mysql\-manager\-0.56.tar.gz<br>cd mha4mysql\-manager\-0.56<br>perl Makefile.PL<br>make<br>make install |

### MHA 설치 – MHA 접속계정 생성

Shell

|     |     |
| :--- | :--- |
| 1<br>2<br>3 | MariaDB \[(none)\]\> GRANT ALL PRIVILEGES ON \*.\* TO 'mhauser'@'172.16.254.%' IDENTIFIED BY '12345';<br>MariaDB \[(none)\]\> FLUSH PRIVILEGES; |

### MHA 설치 – 설정파일 생성

manager 서버에 설정파일을 생성한다. 설정 파일에 대한 자세한 설명은 다음 링크를 참고 한다.
<https://code.google.com/p/mysql-master-ha/wiki/Configuration>

Shell

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28 | vi /etc/app1.cnf<br>...<br>\[server default\]<br>\# mysql user and password<br>user\=mhauser<br>password\=12345<br>\# working directory on the manager<br>manager_workdir\=/var/log/masterha/app1<br>\# manager log file<br>manager_log\=/var/log/masterha/app1/app1.log<br>\# working directory on MySQL servers<br>remote_workdir\=/var/log/masterha/app1<br><br>\[server1\]<br>hostname\=172.16.254.110<br>master_binlog_dir\=/usr/local/mariadb/data<br>candidate_master\=1<br><br>\[server2\]<br>hostname\=172.16.254.111<br>master_binlog_dir\=/usr/local/mariadb/data<br>candidate_master\=1<br><br>\[server3\]<br>hostname\=172.16.254.112<br>master_binlog_dir\=/usr/local/mariadb/data<br>no_master\=1 |

설정파일 Parameter에 대한 내용은 다음 링크에서 자세히 볼 수 있다.
<https://code.google.com/p/mysql-master-ha/wiki/Parameters>

### MHA 설치 – SSH 접속 설정

`MHA`는 내부적으로 `ssh`를 통해서 각 노드들에 연결하고 `scp`를 통해 릴레이 로그들을 전송한다. 이런 절차들을 자동화 하기 위해 각 노드간 `ssh` 비밀번호 인증없이 접속 할 수 있게 해준다.
자세한 내용은 (<https://opentutorials.org/module/432/3742>)을 참고한다.

**각 노드 및 manager 서버에서 실행**

Shell

|     |     |
| :--- | :--- |
| 1<br>2<br>3 | ssh\-keyget \-t rsa<br>엔터 3번 |

각 서버들에서 생성한 키를 `ssh-copy-id` 명령을 이용해 다른 서버들에 복사 한다.(모든 서버에서 실행함)
예를 들어 `master` 서버에서는 `slave1`, `slave2`, `manager` 서버에 복사, `manager` 서버에서는 `master`, `slave1`, `slave2` 서버에 복사한다.

Shell

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4 | ssh\-copy\-id root@172.16.254.111<br>ssh\-copy\-id root@172.16.254.112<br>ssh\-copy\-id root@172.16.254.113 |

**ssh 인증 설정을 테스트**
`masterha_check_ssh`명령을 이용해 노드 상호간에 `ssh` 인증 설정을 체크 할 수 있다.

Shell

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23 | masterha_check_ssh \--conf\=/etc/app1.cnf<br><br>Tue Nov 29 15:31:58 2016 \- \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.<br>Tue Nov 29 15:31:58 2016 \- \[info\] Reading application default configuration from /etc/app1.cnf..<br>Tue Nov 29 15:31:58 2016 \- \[info\] Reading server configuration from /etc/app1.cnf..<br>Tue Nov 29 15:31:58 2016 \- \[info\] Starting SSH connection tests..<br>Tue Nov 29 15:32:00 2016 \- \[debug\]<br>Tue Nov 29 15:31:58 2016 \- \[debug\]  Connecting via SSH from root@172.16.254.110(172.16.254.110:22) to root@172.16.254.111(172.16.254.111:22)..<br>Tue Nov 29 15:31:59 2016 \- \[debug\]   ok.<br>Tue Nov 29 15:31:59 2016 \- \[debug\]  Connecting via SSH from root@172.16.254.110(172.16.254.110:22) to root@172.16.254.112(172.16.254.112:22)..<br>Tue Nov 29 15:32:00 2016 \- \[debug\]   ok.<br>Tue Nov 29 15:32:01 2016 \- \[debug\]<br>Tue Nov 29 15:31:59 2016 \- \[debug\]  Connecting via SSH from root@172.16.254.111(172.16.254.111:22) to root@172.16.254.110(172.16.254.110:22)..<br>Tue Nov 29 15:32:00 2016 \- \[debug\]   ok.<br>Tue Nov 29 15:32:00 2016 \- \[debug\]  Connecting via SSH from root@172.16.254.111(172.16.254.111:22) to root@172.16.254.112(172.16.254.112:22)..<br>Tue Nov 29 15:32:01 2016 \- \[debug\]   ok.<br>Tue Nov 29 15:32:01 2016 \- \[debug\]<br>Tue Nov 29 15:31:59 2016 \- \[debug\]  Connecting via SSH from root@172.16.254.112(172.16.254.112:22) to root@172.16.254.110(172.16.254.110:22)..<br>Tue Nov 29 15:32:00 2016 \- \[debug\]   ok.<br>Tue Nov 29 15:32:00 2016 \- \[debug\]  Connecting via SSH from root@172.16.254.112(172.16.254.112:22) to root@172.16.254.111(172.16.254.111:22)..<br>Tue Nov 29 15:32:01 2016 \- \[debug\]   ok.<br>Tue Nov 29 15:32:01 2016 \- \[info\] All SSH connection tests passed successfully. |

### MHA 설치 – replication 체크

`masterha_check_repl` 명령을 이용해 replicaiton 을 체크 해 볼 수 있다.

Shell

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>31<br>32<br>33<br>34<br>35<br>36<br>37<br>38<br>39<br>40<br>41<br>42<br>43<br>44<br>45<br>46<br>47<br>48<br>49<br>50<br>51<br>52<br>53<br>54<br>55<br>56<br>57<br>58<br>59<br>60<br>61<br>62<br>63<br>64<br>65<br>66<br>67<br>68<br>69<br>70<br>71<br>72<br>73 | masterha_check_repl \--conf\=/etc/app1.cnf<br>Tue Nov 29 15:34:25 2016 \- \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.<br>Tue Nov 29 15:34:25 2016 \- \[info\] Reading application default configuration from /etc/app1.cnf..<br>Tue Nov 29 15:34:25 2016 \- \[info\] Reading server configuration from /etc/app1.cnf..<br>Tue Nov 29 15:34:25 2016 \- \[info\] MHA::MasterMonitor version 0.56.<br>Tue Nov 29 15:34:25 2016 \- \[info\] GTID failover mode \= 0<br>Tue Nov 29 15:34:25 2016 \- \[info\] Dead Servers:<br>Tue Nov 29 15:34:25 2016 \- \[info\] Alive Servers:<br>Tue Nov 29 15:34:25 2016 \- \[info\]   172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:34:25 2016 \- \[info\]   172.16.254.111(172.16.254.111:3306)<br>Tue Nov 29 15:34:25 2016 \- \[info\]   172.16.254.112(172.16.254.112:3306)<br>Tue Nov 29 15:34:25 2016 \- \[info\] Alive Slaves:<br>Tue Nov 29 15:34:25 2016 \- \[info\]   172.16.254.111(172.16.254.111:3306)  Version\=10.1.19\-MariaDB (oldest major version between slaves) log\-bin:enabled<br>Tue Nov 29 15:34:25 2016 \- \[info\]     Replicating from 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:34:25 2016 \- \[info\]   172.16.254.112(172.16.254.112:3306)  Version\=10.1.19\-MariaDB (oldest major version between slaves) log\-bin:enabled<br>Tue Nov 29 15:34:25 2016 \- \[info\]     Replicating from 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:34:25 2016 \- \[info\] Current Alive Master: 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:34:25 2016 \- \[info\] Checking slave configurations..<br>Tue Nov 29 15:34:25 2016 \- \[info\]  read_only\=1 is not set on slave 172.16.254.111(172.16.254.111:3306).<br>Tue Nov 29 15:34:25 2016 \- \[info\] Checking replication filtering settings..<br>Tue Nov 29 15:34:25 2016 \- \[info\]  binlog_do_db\= , binlog_ignore_db\=<br>Tue Nov 29 15:34:25 2016 \- \[info\]  Replication filtering check ok.<br>Tue Nov 29 15:34:25 2016 \- \[info\] GTID (with auto\-pos) is not supported<br>Tue Nov 29 15:34:25 2016 \- \[info\] Starting SSH connection tests..<br>Tue Nov 29 15:34:28 2016 \- \[info\] All SSH connection tests passed successfully.<br>Tue Nov 29 15:34:28 2016 \- \[info\] Checking MHA Node version..<br>Tue Nov 29 15:34:29 2016 \- \[info\]  Version check ok.<br>Tue Nov 29 15:34:29 2016 \- \[info\] Checking SSH publickey authentication settings on the current master..<br>Tue Nov 29 15:34:30 2016 \- \[info\] HealthCheck: SSH to 172.16.254.110 is reachable.<br>Tue Nov 29 15:34:30 2016 \- \[info\] Master MHA Node version is 0.56.<br>Tue Nov 29 15:34:30 2016 \- \[info\] Checking recovery script configurations on 172.16.254.110(172.16.254.110:3306)..<br>Tue Nov 29 15:34:30 2016 \- \[info\]   Executing command: save_binary_logs \--command\=test \--start_pos\=4 \--binlog_dir\=/usr/local/mariadb/data \--output_file\=/var/log/masterha/app1/save_binary_logs_test \--manager_version\=0.56 \--start_file\=mysql\-bin.000009<br>Tue Nov 29 15:34:30 2016 \- \[info\]   Connecting to root@172.16.254.110(172.16.254.110:22)..<br>  Creating /var/log/masterha/app1 if not exists..    ok.<br>  Checking output directory is accessible or not..<br>   ok.<br>  Binlog found at /usr/local/mariadb/data, up to mysql\-bin.000009<br>Tue Nov 29 15:34:31 2016 \- \[info\] Binlog setting check done.<br>Tue Nov 29 15:34:31 2016 \- \[info\] Checking SSH publickey authentication and checking recovery script configurations on all alive slave servers..<br>Tue Nov 29 15:34:31 2016 \- \[info\]   Executing command : apply_diff_relay_logs \--command\=test \--slave_user\='mhauser' \--slave_host\=172.16.254.111 \--slave_ip\=172.16.254.111 \--slave_port\=3306 \--workdir\=/var/log/masterha/app1 \--target_version\=10.1.19\-MariaDB \--manager_version\=0.56 \--relay_log_info\=/usr/local/mariadb/data/relay\-log.info  \--relay_dir\=/usr/local/mariadb/data/  \--slave_pass\=xxx<br>Tue Nov 29 15:34:31 2016 \- \[info\]   Connecting to root@172.16.254.111(172.16.254.111:22)..<br>  Checking slave recovery environment settings..<br>    Opening /usr/local/mariadb/data/relay\-log.info ... ok.<br>    Relay log found at /usr/local/mariadb/data, up to mariadb_S1\-relay\-bin.000005<br>    Temporary relay log file is /usr/local/mariadb/data/mariadb_S1\-relay\-bin.000005<br>    Testing mysql connection and privileges.. done.<br>    Testing mysqlbinlog output.. done.<br>    Cleaning up test file(s).. done.<br>Tue Nov 29 15:34:31 2016 \- \[info\]   Executing command : apply_diff_relay_logs \--command\=test \--slave_user\='mhauser' \--slave_host\=172.16.254.112 \--slave_ip\=172.16.254.112 \--slave_port\=3306 \--workdir\=/var/log/masterha/app1 \--target_version\=10.1.19\-MariaDB \--manager_version\=0.56 \--relay_log_info\=/usr/local/mariadb/data/relay\-log.info  \--relay_dir\=/usr/local/mariadb/data/  \--slave_pass\=xxx<br>Tue Nov 29 15:34:31 2016 \- \[info\]   Connecting to root@172.16.254.112(172.16.254.112:22)..<br>  Checking slave recovery environment settings..<br>    Opening /usr/local/mariadb/data/relay\-log.info ... ok.<br>    Relay log found at /usr/local/mariadb/data, up to mariadb_S2\-relay\-bin.000005<br>    Temporary relay log file is /usr/local/mariadb/data/mariadb_S2\-relay\-bin.000005<br>    Testing mysql connection and privileges.. done.<br>    Testing mysqlbinlog output.. done.<br>    Cleaning up test file(s).. done.<br>Tue Nov 29 15:34:32 2016 \- \[info\] Slaves settings check done.<br>Tue Nov 29 15:34:32 2016 \- \[info\]<br>172.16.254.110(172.16.254.110:3306) (current master)<br>+\--172.16.254.111(172.16.254.111:3306)<br>+\--172.16.254.112(172.16.254.112:3306)<br><br>Tue Nov 29 15:34:32 2016 \- \[info\] Checking replication health on 172.16.254.111..<br>Tue Nov 29 15:34:32 2016 \- \[info\]  ok.<br>Tue Nov 29 15:34:32 2016 \- \[info\] Checking replication health on 172.16.254.112..<br>Tue Nov 29 15:34:32 2016 \- \[info\]  ok.<br>Tue Nov 29 15:34:32 2016 \- \[warning\] master_ip_failover_script is not defined.<br>Tue Nov 29 15:34:32 2016 \- \[warning\] shutdown_script is not defined.<br>Tue Nov 29 15:34:32 2016 \- \[info\] Got exit code 0 (Not master dead).<br><br>MySQL Replication Health is OK. |

### MHA 설치 – 실제 failover 테스트

`masterha_manager` 명령을 이용해 manager 를 구동한다.

Shell

|     |     |
| :--- | :--- |
| 1<br>2 | masterha_manager \--conf\=/etc/app1.cnf |

구동시 manager 로그

Shell

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>31<br>32<br>33<br>34<br>35<br>36<br>37<br>38<br>39<br>40<br>41<br>42<br>43<br>44<br>45<br>46<br>47<br>48<br>49<br>50<br>51<br>52<br>53<br>54<br>55<br>56<br>57<br>58<br>59<br>60<br>61<br>62<br>63<br>64<br>65<br>66<br>67<br>68<br>69<br>70 | tail \-f /var/log/masterha/app1/app1.log<br><br>Tue Nov 29 15:39:27 2016 \- \[info\] MHA::MasterMonitor version 0.56.<br>Tue Nov 29 15:39:28 2016 \- \[info\] GTID failover mode \= 0<br>Tue Nov 29 15:39:28 2016 \- \[info\] Dead Servers:<br>Tue Nov 29 15:39:28 2016 \- \[info\] Alive Servers:<br>Tue Nov 29 15:39:28 2016 \- \[info\]   172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:39:28 2016 \- \[info\]   172.16.254.111(172.16.254.111:3306)<br>Tue Nov 29 15:39:28 2016 \- \[info\]   172.16.254.112(172.16.254.112:3306)<br>Tue Nov 29 15:39:28 2016 \- \[info\] Alive Slaves:<br>Tue Nov 29 15:39:28 2016 \- \[info\]   172.16.254.111(172.16.254.111:3306)  Version\=10.1.19\-MariaDB (oldest major version between slaves) log\-bin:enabled<br>Tue Nov 29 15:39:28 2016 \- \[info\]     Replicating from 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:39:28 2016 \- \[info\]     Primary candidate for the new Master (candidate_master is set)<br>Tue Nov 29 15:39:28 2016 \- \[info\]   172.16.254.112(172.16.254.112:3306)  Version\=10.1.19\-MariaDB (oldest major version between slaves) log\-bin:enabled<br>Tue Nov 29 15:39:28 2016 \- \[info\]     Replicating from 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:39:28 2016 \- \[info\]     Not candidate for the new Master (no_master is set)<br>Tue Nov 29 15:39:28 2016 \- \[info\] Current Alive Master: 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:39:28 2016 \- \[info\] Checking slave configurations..<br>Tue Nov 29 15:39:28 2016 \- \[info\]  read_only\=1 is not set on slave 172.16.254.111(172.16.254.111:3306).<br>Tue Nov 29 15:39:28 2016 \- \[info\] Checking replication filtering settings..<br>Tue Nov 29 15:39:28 2016 \- \[info\]  binlog_do_db\= , binlog_ignore_db\=<br>Tue Nov 29 15:39:28 2016 \- \[info\]  Replication filtering check ok.<br>Tue Nov 29 15:39:28 2016 \- \[info\] GTID (with auto\-pos) is not supported<br>Tue Nov 29 15:39:28 2016 \- \[info\] Starting SSH connection tests..<br>Tue Nov 29 15:39:31 2016 \- \[info\] All SSH connection tests passed successfully.<br>Tue Nov 29 15:39:31 2016 \- \[info\] Checking MHA Node version..<br>Tue Nov 29 15:39:32 2016 \- \[info\]  Version check ok.<br>Tue Nov 29 15:39:32 2016 \- \[info\] Checking SSH publickey authentication settings on the current master..<br>Tue Nov 29 15:39:32 2016 \- \[info\] HealthCheck: SSH to 172.16.254.110 is reachable.<br>Tue Nov 29 15:39:33 2016 \- \[info\] Master MHA Node version is 0.56.<br>Tue Nov 29 15:39:33 2016 \- \[info\] Checking recovery script configurations on 172.16.254.110(172.16.254.110:3306)..<br>Tue Nov 29 15:39:33 2016 \- \[info\]   Executing command: save_binary_logs \--command\=test \--start_pos\=4 \--binlog_dir\=/usr/local/mariadb/data \--output_file\=/var/log/masterha/app1/save_binary_logs_test \--manager_version\=0.56 \--start_file\=mysql\-bin.000009<br>Tue Nov 29 15:39:33 2016 \- \[info\]   Connecting to root@172.16.254.110(172.16.254.110:22)..<br>  Creating /var/log/masterha/app1 if not exists..    ok.<br>  Checking output directory is accessible or not..<br>   ok.<br>  Binlog found at /usr/local/mariadb/data, up to mysql\-bin.000009<br>Tue Nov 29 15:39:33 2016 \- \[info\] Binlog setting check done.<br>Tue Nov 29 15:39:33 2016 \- \[info\] Checking SSH publickey authentication and checking recovery script configurations on all alive slave servers..<br>Tue Nov 29 15:39:33 2016 \- \[info\]   Executing command : apply_diff_relay_logs \--command\=test \--slave_user\='mhauser' \--slave_host\=172.16.254.111 \--slave_ip\=172.16.254.111 \--slave_port\=3306 \--workdir\=/var/log/masterha/app1 \--target_version\=10.1.19\-MariaDB \--manager_version\=0.56 \--relay_log_info\=/usr/local/mariadb/data/relay\-log.info  \--relay_dir\=/usr/local/mariadb/data/  \--slave_pass\=xxx<br>Tue Nov 29 15:39:33 2016 \- \[info\]   Connecting to root@172.16.254.111(172.16.254.111:22)..<br>  Checking slave recovery environment settings..<br>    Opening /usr/local/mariadb/data/relay\-log.info ... ok.<br>    Relay log found at /usr/local/mariadb/data, up to mariadb_S1\-relay\-bin.000005<br>    Temporary relay log file is /usr/local/mariadb/data/mariadb_S1\-relay\-bin.000005<br>    Testing mysql connection and privileges.. done.<br>    Testing mysqlbinlog output.. done.<br>    Cleaning up test file(s).. done.<br>Tue Nov 29 15:39:34 2016 \- \[info\]   Executing command : apply_diff_relay_logs \--command\=test \--slave_user\='mhauser' \--slave_host\=172.16.254.112 \--slave_ip\=172.16.254.112 \--slave_port\=3306 \--workdir\=/var/log/masterha/app1 \--target_version\=10.1.19\-MariaDB \--manager_version\=0.56 \--relay_log_info\=/usr/local/mariadb/data/relay\-log.info  \--relay_dir\=/usr/local/mariadb/data/  \--slave_pass\=xxx<br>Tue Nov 29 15:39:34 2016 \- \[info\]   Connecting to root@172.16.254.112(172.16.254.112:22)..<br>  Checking slave recovery environment settings..<br>    Opening /usr/local/mariadb/data/relay\-log.info ... ok.<br>    Relay log found at /usr/local/mariadb/data, up to mariadb_S2\-relay\-bin.000005<br>    Temporary relay log file is /usr/local/mariadb/data/mariadb_S2\-relay\-bin.000005<br>    Testing mysql connection and privileges.. done.<br>    Testing mysqlbinlog output.. done.<br>    Cleaning up test file(s).. done.<br>Tue Nov 29 15:39:34 2016 \- \[info\] Slaves settings check done.<br>Tue Nov 29 15:39:34 2016 \- \[info\]<br>172.16.254.110(172.16.254.110:3306) (current master)<br>+\--172.16.254.111(172.16.254.111:3306)<br>+\--172.16.254.112(172.16.254.112:3306)<br><br>Tue Nov 29 15:39:34 2016 \- \[warning\] master_ip_failover_script is not defined.<br>Tue Nov 29 15:39:34 2016 \- \[warning\] shutdown_script is not defined.<br>Tue Nov 29 15:39:34 2016 \- \[info\] Set master ping interval 3 seconds.<br>Tue Nov 29 15:39:35 2016 \- \[warning\] secondary_check_script is not defined. It is highly recommended setting it to check master reachability from two or more routes.<br>Tue Nov 29 15:39:35 2016 \- \[info\] Starting ping health check on 172.16.254.110(172.16.254.110:3306)..<br>Tue Nov 29 15:39:35 2016 \- \[info\] Ping(SELECT) succeeded, waiting until MySQL doesn't respond.. |

위 로그 60~62행을 보면 현재 `172.16.254.110` 서버가 `master` 이고 `172.16.254.111`, `172.16.254.112` 서버가 `slave` 임을 알 수 있다.

**master 장애 재현**
`master`의 장애를 재현하기 위해 간단하게 `mariadb`를 정지해보면 다음과 같은 로그들이 출력된다.

Shell

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>31<br>32<br>33<br>34<br>35<br>36<br>37<br>38<br>39<br>40<br>41<br>42<br>43<br>44<br>45<br>46<br>47<br>48<br>49<br>50<br>51<br>52<br>53<br>54<br>55<br>56<br>57<br>58<br>59<br>60<br>61<br>62<br>63<br>64<br>65<br>66<br>67<br>68<br>69<br>70<br>71<br>72<br>73<br>74<br>75<br>76<br>77<br>78<br>79<br>80<br>81<br>82<br>83<br>84<br>85<br>86<br>87<br>88<br>89<br>90<br>91<br>92<br>93<br>94<br>95<br>96<br>97<br>98<br>99<br>100<br>101<br>102<br>103<br>104<br>105<br>106<br>107<br>108<br>109<br>110<br>111<br>112<br>113<br>114<br>115<br>116<br>117<br>118<br>119<br>120<br>121<br>122<br>123<br>124<br>125<br>126<br>127<br>128<br>129<br>130<br>131<br>132<br>133<br>134<br>135<br>136<br>137<br>138<br>139<br>140<br>141<br>142<br>143<br>144<br>145<br>146<br>147<br>148<br>149<br>150<br>151<br>152<br>153<br>154<br>155<br>156<br>157<br>158<br>159<br>160<br>161<br>162<br>163<br>164<br>165<br>166<br>167<br>168<br>169<br>170<br>171<br>172<br>173<br>174<br>175<br>176<br>177<br>178<br>179<br>180<br>181<br>182<br>183<br>184<br>185<br>186<br>187<br>188<br>189<br>190<br>191<br>192<br>193<br>194<br>195<br>196<br>197<br>198<br>199<br>200<br>201<br>202<br>203<br>204<br>205<br>206<br>207<br>208<br>209<br>210<br>211<br>212<br>213<br>214<br>215<br>216<br>217<br>218<br>219<br>220<br>221<br>222<br>223<br>224 | Tue Nov 29 15:46:26 2016 \- \[warning\] Got error on MySQL select ping: 2006 (MySQL server has gone away)<br>Tue Nov 29 15:46:26 2016 \- \[info\] Executing SSH check script: save_binary_logs \--command\=test \--start_pos\=4 \--binlog_dir\=/usr/local/mariadb/data \--output_file\=/var/log/masterha/app1/save_binary_logs_test \--manager_version\=0.56 \--binlog_prefix\=mysql\-bin<br>Tue Nov 29 15:46:26 2016 \- \[info\] HealthCheck: SSH to 172.16.254.110 is reachable.<br>Tue Nov 29 15:46:29 2016 \- \[warning\] Got error on MySQL connect: 2013 (Lost connection to MySQL server at 'reading initial communication packet', system error: 111)<br>Tue Nov 29 15:46:29 2016 \- \[warning\] Connection failed 2 time(s)..<br>Tue Nov 29 15:46:32 2016 \- \[warning\] Got error on MySQL connect: 2013 (Lost connection to MySQL server at 'reading initial communication packet', system error: 111)<br>Tue Nov 29 15:46:32 2016 \- \[warning\] Connection failed 3 time(s)..<br>Tue Nov 29 15:46:35 2016 \- \[warning\] Got error on MySQL connect: 2013 (Lost connection to MySQL server at 'reading initial communication packet', system error: 111)<br>Tue Nov 29 15:46:35 2016 \- \[warning\] Connection failed 4 time(s)..<br>Tue Nov 29 15:46:35 2016 \- \[warning\] Master is not reachable from health checker!<br>Tue Nov 29 15:46:35 2016 \- \[warning\] Master 172.16.254.110(172.16.254.110:3306) is not reachable!<br>Tue Nov 29 15:46:35 2016 \- \[warning\] SSH is reachable.<br>Tue Nov 29 15:46:35 2016 \- \[info\] Connecting to a master server failed. Reading configuration file /etc/masterha_default.cnf and /etc/app1.cnf again, and trying to connect to all servers to check server status..<br>Tue Nov 29 15:46:35 2016 \- \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.<br>Tue Nov 29 15:46:35 2016 \- \[info\] Reading application default configuration from /etc/app1.cnf..<br>Tue Nov 29 15:46:35 2016 \- \[info\] Reading server configuration from /etc/app1.cnf..<br>Tue Nov 29 15:46:35 2016 \- \[info\] GTID failover mode \= 0<br>Tue Nov 29 15:46:35 2016 \- \[info\] Dead Servers:<br>Tue Nov 29 15:46:35 2016 \- \[info\]   172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:46:35 2016 \- \[info\] Alive Servers:<br>Tue Nov 29 15:46:35 2016 \- \[info\]   172.16.254.111(172.16.254.111:3306)<br>Tue Nov 29 15:46:35 2016 \- \[info\]   172.16.254.112(172.16.254.112:3306)<br>Tue Nov 29 15:46:35 2016 \- \[info\] Alive Slaves:<br>Tue Nov 29 15:46:35 2016 \- \[info\]   172.16.254.111(172.16.254.111:3306)  Version\=10.1.19\-MariaDB (oldest major version between slaves) log\-bin:enabled<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Replicating from 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Primary candidate for the new Master (candidate_master is set)<br>Tue Nov 29 15:46:35 2016 \- \[info\]   172.16.254.112(172.16.254.112:3306)  Version\=10.1.19\-MariaDB (oldest major version between slaves) log\-bin:enabled<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Replicating from 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Not candidate for the new Master (no_master is set)<br>Tue Nov 29 15:46:35 2016 \- \[info\] Checking slave configurations..<br>Tue Nov 29 15:46:35 2016 \- \[info\]  read_only\=1 is not set on slave 172.16.254.111(172.16.254.111:3306).<br>Tue Nov 29 15:46:35 2016 \- \[info\] Checking replication filtering settings..<br>Tue Nov 29 15:46:35 2016 \- \[info\]  Replication filtering check ok.<br>Tue Nov 29 15:46:35 2016 \- \[info\] Master is down!<br>Tue Nov 29 15:46:35 2016 \- \[info\] Terminating monitoring script.<br>Tue Nov 29 15:46:35 2016 \- \[info\] Got exit code 20 (Master dead).<br>Tue Nov 29 15:46:35 2016 \- \[info\] MHA::MasterFailover version 0.56.<br>Tue Nov 29 15:46:35 2016 \- \[info\] Starting master failover.<br>Tue Nov 29 15:46:35 2016 \- \[info\]<br>Tue Nov 29 15:46:35 2016 \- \[info\] \* Phase 1: Configuration Check Phase..<br>Tue Nov 29 15:46:35 2016 \- \[info\]<br>Tue Nov 29 15:46:35 2016 \- \[info\] GTID failover mode \= 0<br>Tue Nov 29 15:46:35 2016 \- \[info\] Dead Servers:<br>Tue Nov 29 15:46:35 2016 \- \[info\]   172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:46:35 2016 \- \[info\] Checking master reachability via MySQL(double check)...<br>Tue Nov 29 15:46:35 2016 \- \[info\]  ok.<br>Tue Nov 29 15:46:35 2016 \- \[info\] Alive Servers:<br>Tue Nov 29 15:46:35 2016 \- \[info\]   172.16.254.111(172.16.254.111:3306)<br>Tue Nov 29 15:46:35 2016 \- \[info\]   172.16.254.112(172.16.254.112:3306)<br>Tue Nov 29 15:46:35 2016 \- \[info\] Alive Slaves:<br>Tue Nov 29 15:46:35 2016 \- \[info\]   172.16.254.111(172.16.254.111:3306)  Version\=10.1.19\-MariaDB (oldest major version between slaves) log\-bin:enabled<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Replicating from 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Primary candidate for the new Master (candidate_master is set)<br>Tue Nov 29 15:46:35 2016 \- \[info\]   172.16.254.112(172.16.254.112:3306)  Version\=10.1.19\-MariaDB (oldest major version between slaves) log\-bin:enabled<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Replicating from 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Not candidate for the new Master (no_master is set)<br>Tue Nov 29 15:46:35 2016 \- \[info\] Starting Non\-GTID based failover.<br>Tue Nov 29 15:46:35 2016 \- \[info\]<br>Tue Nov 29 15:46:35 2016 \- \[info\] \*\* Phase 1: Configuration Check Phase completed.<br>Tue Nov 29 15:46:35 2016 \- \[info\]<br>Tue Nov 29 15:46:35 2016 \- \[info\] \* Phase 2: Dead Master Shutdown Phase..<br>Tue Nov 29 15:46:35 2016 \- \[info\]<br>Tue Nov 29 15:46:35 2016 \- \[info\] Forcing shutdown so that applications never connect to the current master..<br>Tue Nov 29 15:46:35 2016 \- \[warning\] master_ip_failover_script is not set. Skipping invalidating dead master IP address.<br>Tue Nov 29 15:46:35 2016 \- \[warning\] shutdown_script is not set. Skipping explicit shutting down of the dead master.<br>Tue Nov 29 15:46:35 2016 \- \[info\] \* Phase 2: Dead Master Shutdown Phase completed.<br>Tue Nov 29 15:46:35 2016 \- \[info\]<br>Tue Nov 29 15:46:35 2016 \- \[info\] \* Phase 3: Master Recovery Phase..<br>Tue Nov 29 15:46:35 2016 \- \[info\]<br>Tue Nov 29 15:46:35 2016 \- \[info\] \* Phase 3.1: Getting Latest Slaves Phase..<br>Tue Nov 29 15:46:35 2016 \- \[info\]<br>Tue Nov 29 15:46:35 2016 \- \[info\] The latest binary log file/position on all slaves is mysql\-bin.000009:23400456<br>Tue Nov 29 15:46:35 2016 \- \[info\] Latest slaves (Slaves that received relay log files to the latest):<br>Tue Nov 29 15:46:35 2016 \- \[info\]   172.16.254.111(172.16.254.111:3306)  Version\=10.1.19\-MariaDB (oldest major version between slaves) log\-bin:enabled<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Replicating from 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Primary candidate for the new Master (candidate_master is set)<br>Tue Nov 29 15:46:35 2016 \- \[info\]   172.16.254.112(172.16.254.112:3306)  Version\=10.1.19\-MariaDB (oldest major version between slaves) log\-bin:enabled<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Replicating from 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Not candidate for the new Master (no_master is set)<br>Tue Nov 29 15:46:35 2016 \- \[info\] The oldest binary log file/position on all slaves is mysql\-bin.000009:23400456<br>Tue Nov 29 15:46:35 2016 \- \[info\] Oldest slaves:<br>Tue Nov 29 15:46:35 2016 \- \[info\]   172.16.254.111(172.16.254.111:3306)  Version\=10.1.19\-MariaDB (oldest major version between slaves) log\-bin:enabled<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Replicating from 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Primary candidate for the new Master (candidate_master is set)<br>Tue Nov 29 15:46:35 2016 \- \[info\]   172.16.254.112(172.16.254.112:3306)  Version\=10.1.19\-MariaDB (oldest major version between slaves) log\-bin:enabled<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Replicating from 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:46:35 2016 \- \[info\]     Not candidate for the new Master (no_master is set)<br>Tue Nov 29 15:46:35 2016 \- \[info\]<br>Tue Nov 29 15:46:35 2016 \- \[info\] \* Phase 3.2: Saving Dead Master's Binlog Phase..<br>Tue Nov 29 15:46:35 2016 \- \[info\]<br>Tue Nov 29 15:46:35 2016 \- \[info\] Fetching dead master's binary logs..<br>Tue Nov 29 15:46:35 2016 \- \[info\] Executing command on the dead master 172.16.254.110(172.16.254.110:3306): save_binary_logs \--command\=save \--start_file\=mysql\-bin.000009  \--start_pos\=23400456 \--binlog_dir\=/usr/local/mariadb/data \--output_file\=/var/log/masterha/app1/saved_master_binlog_from_172.16.254.110_3306_20161129154635.binlog \--handle_raw_binlog\=1 \--disable_log_bin\=0 \--manager_version\=0.56<br>  Creating /var/log/masterha/app1 if not exists..    ok.<br>Concat binary/relay logs from mysql\-bin.000009 pos 23400456 to mysql\-bin.000009 EOF into /var/log/masterha/app1/saved_master_binlog_from_172.16.254.110_3306_20161129154635.binlog ..<br>Binlog Checksum enabled<br>  Dumping binlog format description event, from position 0 to 249.. ok.<br>  Dumping effective binlog data from /usr/local/mariadb/data/mysql\-bin.000009 position 23400456 to tail(23400475).. ok.<br>Binlog Checksum enabled<br>Concat succeeded.<br>Tue Nov 29 15:46:37 2016 \- \[info\] scp from root@172.16.254.110:/var/log/masterha/app1/saved_master_binlog_from_172.16.254.110_3306_20161129154635.binlog to local:/var/log/masterha/app1/saved_master_binlog_from_172.16.254.110_3306_20161129154635.binlog succeeded.<br>Tue Nov 29 15:46:37 2016 \- \[info\] HealthCheck: SSH to 172.16.254.111 is reachable.<br>Tue Nov 29 15:46:38 2016 \- \[info\] HealthCheck: SSH to 172.16.254.112 is reachable.<br>Tue Nov 29 15:46:39 2016 \- \[info\]<br>Tue Nov 29 15:46:39 2016 \- \[info\] \* Phase 3.3: Determining New Master Phase..<br>Tue Nov 29 15:46:39 2016 \- \[info\]<br>Tue Nov 29 15:46:39 2016 \- \[info\] Finding the latest slave that has all relay logs for recovering other slaves..<br>Tue Nov 29 15:46:39 2016 \- \[info\] All slaves received relay logs to the same position. No need to resync each other.<br>Tue Nov 29 15:46:39 2016 \- \[info\] Searching new master from slaves..<br>Tue Nov 29 15:46:39 2016 \- \[info\]  Candidate masters from the configuration file:<br>Tue Nov 29 15:46:39 2016 \- \[info\]   172.16.254.111(172.16.254.111:3306)  Version\=10.1.19\-MariaDB (oldest major version between slaves) log\-bin:enabled<br>Tue Nov 29 15:46:39 2016 \- \[info\]     Replicating from 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:46:39 2016 \- \[info\]     Primary candidate for the new Master (candidate_master is set)<br>Tue Nov 29 15:46:39 2016 \- \[info\]  Non\-candidate masters:<br>Tue Nov 29 15:46:39 2016 \- \[info\]   172.16.254.112(172.16.254.112:3306)  Version\=10.1.19\-MariaDB (oldest major version between slaves) log\-bin:enabled<br>Tue Nov 29 15:46:39 2016 \- \[info\]     Replicating from 172.16.254.110(172.16.254.110:3306)<br>Tue Nov 29 15:46:39 2016 \- \[info\]     Not candidate for the new Master (no_master is set)<br>Tue Nov 29 15:46:39 2016 \- \[info\]  Searching from candidate_master slaves which have received the latest relay log events..<br>Tue Nov 29 15:46:39 2016 \- \[info\] New master is 172.16.254.111(172.16.254.111:3306)<br>Tue Nov 29 15:46:39 2016 \- \[info\] Starting master failover..<br>Tue Nov 29 15:46:39 2016 \- \[info\]<br>From:<br>172.16.254.110(172.16.254.110:3306) (current master)<br>+\--172.16.254.111(172.16.254.111:3306)<br>+\--172.16.254.112(172.16.254.112:3306)<br><br>To:<br>172.16.254.111(172.16.254.111:3306) (new master)<br>+\--172.16.254.112(172.16.254.112:3306)<br>Tue Nov 29 15:46:39 2016 \- \[info\]<br>Tue Nov 29 15:46:39 2016 \- \[info\] \* Phase 3.3: New Master Diff Log Generation Phase..<br>Tue Nov 29 15:46:39 2016 \- \[info\]<br>Tue Nov 29 15:46:39 2016 \- \[info\]  This server has all relay logs. No need to generate diff files from the latest slave.<br>Tue Nov 29 15:46:39 2016 \- \[info\] Sending binlog..<br>Tue Nov 29 15:46:40 2016 \- \[info\] scp from local:/var/log/masterha/app1/saved_master_binlog_from_172.16.254.110_3306_20161129154635.binlog to root@172.16.254.111:/var/log/masterha/app1/saved_master_binlog_from_172.16.254.110_3306_20161129154635.binlog succeeded.<br>Tue Nov 29 15:46:40 2016 \- \[info\]<br>Tue Nov 29 15:46:40 2016 \- \[info\] \* Phase 3.4: Master Log Apply Phase..<br>Tue Nov 29 15:46:40 2016 \- \[info\]<br>Tue Nov 29 15:46:40 2016 \- \[info\] \*NOTICE: If any error happens from this phase, manual recovery is needed.<br>Tue Nov 29 15:46:40 2016 \- \[info\] Starting recovery on 172.16.254.111(172.16.254.111:3306)..<br>Tue Nov 29 15:46:40 2016 \- \[info\]  Generating diffs succeeded.<br>Tue Nov 29 15:46:40 2016 \- \[info\] Waiting until all relay logs are applied.<br>Tue Nov 29 15:46:40 2016 \- \[info\]  done.<br>Tue Nov 29 15:46:40 2016 \- \[info\] Getting slave status..<br>Tue Nov 29 15:46:40 2016 \- \[info\] This slave(172.16.254.111)'s Exec_Master_Log_Pos equals to Read_Master_Log_Pos(mysql\-bin.000009:23400456). No need to recover from Exec_Master_Log_Pos.<br>Tue Nov 29 15:46:40 2016 \- \[info\] Connecting to the target slave host 172.16.254.111, running recover script..<br>Tue Nov 29 15:46:40 2016 \- \[info\] Executing command: apply_diff_relay_logs \--command\=apply \--slave_user\='mhauser' \--slave_host\=172.16.254.111 \--slave_ip\=172.16.254.111  \--slave_port\=3306 \--apply_files\=/var/log/masterha/app1/saved_master_binlog_from_172.16.254.110_3306_20161129154635.binlog \--workdir\=/var/log/masterha/app1 \--target_version\=10.1.19\-MariaDB \--timestamp\=20161129154635 \--handle_raw_binlog\=1 \--disable_log_bin\=0 \--manager_version\=0.56 \--slave_pass\=xxx<br>Tue Nov 29 15:46:40 2016 \- \[info\]<br>MySQL client version is 10.1.19. Using \--binary\-mode.<br>Applying differential binary/relay log files /var/log/masterha/app1/saved_master_binlog_from_172.16.254.110_3306_20161129154635.binlog on 172.16.254.111:3306. This may take long time...<br>Applying log files succeeded.<br>Tue Nov 29 15:46:40 2016 \- \[info\]  All relay logs were successfully applied.<br>Tue Nov 29 15:46:40 2016 \- \[info\] Getting new master's binlog name and position..<br>Tue Nov 29 15:46:40 2016 \- \[info\]  mysql\-bin.000013:991791<br>Tue Nov 29 15:46:40 2016 \- \[info\]  All other slaves should start replication from here. Statement should be: CHANGE MASTER TO MASTER_HOST\='172.16.254.111', MASTER_PORT\=3306, MASTER_LOG_FILE\='mysql-bin.000013', MASTER_LOG_POS\=991791, MASTER_USER\='repl_user', MASTER_PASSWORD\='xxx';<br>Tue Nov 29 15:46:40 2016 \- \[warning\] master_ip_failover_script is not set. Skipping taking over new master IP address.<br>Tue Nov 29 15:46:40 2016 \- \[info\] \*\* Finished master recovery successfully.<br>Tue Nov 29 15:46:40 2016 \- \[info\] \* Phase 3: Master Recovery Phase completed.<br>Tue Nov 29 15:46:40 2016 \- \[info\]<br>Tue Nov 29 15:46:40 2016 \- \[info\] \* Phase 4: Slaves Recovery Phase..<br>Tue Nov 29 15:46:40 2016 \- \[info\]<br>Tue Nov 29 15:46:40 2016 \- \[info\] \* Phase 4.1: Starting Parallel Slave Diff Log Generation Phase..<br>Tue Nov 29 15:46:40 2016 \- \[info\]<br>Tue Nov 29 15:46:40 2016 \- \[info\] \-- Slave diff file generation on host 172.16.254.112(172.16.254.112:3306) started, pid: 17907. Check tmp log /var/log/masterha/app1/172.16.254.112_3306_20161129154635.log if it takes time..<br>Tue Nov 29 15:46:40 2016 \- \[info\]<br>Tue Nov 29 15:46:40 2016 \- \[info\] Log messages from 172.16.254.112 ...<br>Tue Nov 29 15:46:40 2016 \- \[info\]<br>Tue Nov 29 15:46:40 2016 \- \[info\]  This server has all relay logs. No need to generate diff files from the latest slave.<br>Tue Nov 29 15:46:40 2016 \- \[info\] End of log messages from 172.16.254.112.<br>Tue Nov 29 15:46:40 2016 \- \[info\] \-- 172.16.254.112(172.16.254.112:3306) has the latest relay log events.<br>Tue Nov 29 15:46:40 2016 \- \[info\] Generating relay diff files from the latest slave succeeded.<br>Tue Nov 29 15:46:40 2016 \- \[info\]<br>Tue Nov 29 15:46:40 2016 \- \[info\] \* Phase 4.2: Starting Parallel Slave Log Apply Phase..<br>Tue Nov 29 15:46:40 2016 \- \[info\]<br>Tue Nov 29 15:46:40 2016 \- \[info\] \-- Slave recovery on host 172.16.254.112(172.16.254.112:3306) started, pid: 17909. Check tmp log /var/log/masterha/app1/172.16.254.112_3306_20161129154635.log if it takes time..<br>Tue Nov 29 15:46:42 2016 \- \[info\]<br>Tue Nov 29 15:46:42 2016 \- \[info\] Log messages from 172.16.254.112 ...<br>Tue Nov 29 15:46:42 2016 \- \[info\]<br>Tue Nov 29 15:46:40 2016 \- \[info\] Sending binlog..<br>Tue Nov 29 15:46:41 2016 \- \[info\] scp from local:/var/log/masterha/app1/saved_master_binlog_from_172.16.254.110_3306_20161129154635.binlog to root@172.16.254.112:/var/log/masterha/app1/saved_master_binlog_from_172.16.254.110_3306_20161129154635.binlog succeeded.<br>Tue Nov 29 15:46:41 2016 \- \[info\] Starting recovery on 172.16.254.112(172.16.254.112:3306)..<br>Tue Nov 29 15:46:41 2016 \- \[info\]  Generating diffs succeeded.<br>Tue Nov 29 15:46:41 2016 \- \[info\] Waiting until all relay logs are applied.<br>Tue Nov 29 15:46:41 2016 \- \[info\]  done.<br>Tue Nov 29 15:46:41 2016 \- \[info\] Getting slave status..<br>Tue Nov 29 15:46:41 2016 \- \[info\] This slave(172.16.254.112)'s Exec_Master_Log_Pos equals to Read_Master_Log_Pos(mysql\-bin.000009:23400456). No need to recover from Exec_Master_Log_Pos.<br>Tue Nov 29 15:46:41 2016 \- \[info\] Connecting to the target slave host 172.16.254.112, running recover script..<br>Tue Nov 29 15:46:41 2016 \- \[info\] Executing command: apply_diff_relay_logs \--command\=apply \--slave_user\='mhauser' \--slave_host\=172.16.254.112 \--slave_ip\=172.16.254.112  \--slave_port\=3306 \--apply_files\=/var/log/masterha/app1/saved_master_binlog_from_172.16.254.110_3306_20161129154635.binlog \--workdir\=/var/log/masterha/app1 \--target_version\=10.1.19\-MariaDB \--timestamp\=20161129154635 \--handle_raw_binlog\=1 \--disable_log_bin\=0 \--manager_version\=0.56 \--slave_pass\=xxx<br>Tue Nov 29 15:46:42 2016 \- \[info\]<br>MySQL client version is 10.1.19. Using \--binary\-mode.<br>Applying differential binary/relay log files /var/log/masterha/app1/saved_master_binlog_from_172.16.254.110_3306_20161129154635.binlog on 172.16.254.112:3306. This may take long time...<br>Applying log files succeeded.<br>Tue Nov 29 15:46:42 2016 \- \[info\]  All relay logs were successfully applied.<br>Tue Nov 29 15:46:42 2016 \- \[info\]  Resetting slave 172.16.254.112(172.16.254.112:3306) and starting replication from the new master 172.16.254.111(172.16.254.111:3306)..<br>Tue Nov 29 15:46:42 2016 \- \[info\]  Executed CHANGE MASTER.<br>Tue Nov 29 15:46:42 2016 \- \[info\]  Slave started.<br>Tue Nov 29 15:46:42 2016 \- \[info\] End of log messages from 172.16.254.112.<br>Tue Nov 29 15:46:42 2016 \- \[info\] \-- Slave recovery on host 172.16.254.112(172.16.254.112:3306) succeeded.<br>Tue Nov 29 15:46:42 2016 \- \[info\] All new slave servers recovered successfully.<br>Tue Nov 29 15:46:42 2016 \- \[info\]<br>Tue Nov 29 15:46:42 2016 \- \[info\] \* Phase 5: New master cleanup phase..<br>Tue Nov 29 15:46:42 2016 \- \[info\]<br>Tue Nov 29 15:46:42 2016 \- \[info\] Resetting slave info on the new master..<br>Tue Nov 29 15:46:42 2016 \- \[info\]  172.16.254.111: Resetting slave info succeeded.<br>Tue Nov 29 15:46:42 2016 \- \[info\] Master failover to 172.16.254.111(172.16.254.111:3306) completed successfully.<br>Tue Nov 29 15:46:42 2016 \- \[info\]<br><br>\--\--\- Failover Report \--\--\-<br><br>app1: MySQL Master failover 172.16.254.110(172.16.254.110:3306) to 172.16.254.111(172.16.254.111:3306) succeeded<br><br>Master 172.16.254.110(172.16.254.110:3306) is down!<br><br>Check MHA Manager logs at localhost.localdomain:/var/log/masterha/app1/app1.log for details.<br><br>Started automated(non\-interactive) failover.<br>The latest slave 172.16.254.111(172.16.254.111:3306) has all relay logs for recovery.<br>Selected 172.16.254.111(172.16.254.111:3306) as a new master.<br>172.16.254.111(172.16.254.111:3306): OK: Applying all logs succeeded.<br>172.16.254.112(172.16.254.112:3306): This host has the latest relay log events.<br>Generating relay diff files from the latest slave succeeded.<br>172.16.254.112(172.16.254.112:3306): OK: Applying all logs succeeded. Slave started, replicating from 172.16.254.111(172.16.254.111:3306)<br>172.16.254.111(172.16.254.111:3306): Resetting slave info succeeded.<br>Master failover to 172.16.254.111(172.16.254.111:3306) completed successfully. |

로그 제일 하단에 보면 `Master failover to 172.16.254.111(172.16.254.111:3306) completed successfully.` 메시지에서도 확인 할 수 있듯이 `172.16.254.111` 서버가 `master`로 승격됨을 알 수 있다.

실제로 `172.16.254.111` 서버에 접속해서 `show slave status\G` 명령을 실행해보면 다음과 같은 메시지가 출력된다.(현재 slave 가 아니라는 말이다.)

Shell

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4 | MariaDB \[(none)\]\> show slave status\\G<br>Empty set (0.00 sec) |

`172.16.254.112` 서버에서 `show slave status\G`를 실행하면 112번이 바라보는 master ip가 `172.16.254.111`번으로 변경됐음을 확인 할 수 있다.

Shell

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>31<br>32<br>33<br>34<br>35<br>36<br>37<br>38<br>39<br>40<br>41<br>42<br>43<br>44<br>45<br>46<br>47<br>48<br>49<br>50<br>51 | MariaDB \[(none)\]\> show slave status\\G<br>\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\* 1. row \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br>               Slave_IO_State: Waiting for master to send event<br>                  Master_Host: 172.16.254.111<br>                  Master_User: repl_user<br>                  Master_Port: 3306<br>                Connect_Retry: 60<br>              Master_Log_File: mysql\-bin.000013<br>          Read_Master_Log_Pos: 991791<br>               Relay_Log_File: mariadb_S2\-relay\-bin.000002<br>                Relay_Log_Pos: 537<br>        Relay_Master_Log_File: mysql\-bin.000013<br>             Slave_IO_Running: Yes<br>            Slave_SQL_Running: Yes<br>              Replicate_Do_DB:<br>          Replicate_Ignore_DB:<br>           Replicate_Do_Table:<br>       Replicate_Ignore_Table:<br>      Replicate_Wild_Do_Table:<br>  Replicate_Wild_Ignore_Table:<br>                   Last_Errno: 0<br>                   Last_Error:<br>                 Skip_Counter: 0<br>          Exec_Master_Log_Pos: 991791<br>              Relay_Log_Space: 840<br>              Until_Condition: None<br>               Until_Log_File:<br>                Until_Log_Pos: 0<br>           Master_SSL_Allowed: No<br>           Master_SSL_CA_File:<br>           Master_SSL_CA_Path:<br>              Master_SSL_Cert:<br>            Master_SSL_Cipher:<br>               Master_SSL_Key:<br>        Seconds_Behind_Master: 0<br>Master_SSL_Verify_Server_Cert: No<br>                Last_IO_Errno: 0<br>                Last_IO_Error:<br>               Last_SQL_Errno: 0<br>               Last_SQL_Error:<br>  Replicate_Ignore_Server_Ids:<br>             Master_Server_Id: 3<br>               Master_SSL_Crl:<br>           Master_SSL_Crlpath:<br>                   Using_Gtid: No<br>                  Gtid_IO_Pos:<br>      Replicate_Do_Domain_Ids:<br>  Replicate_Ignore_Domain_Ids:<br>                Parallel_Mode: conservative<br>1 row in set (0.00 sec) |

이상.

`MHA`에 대한 자세한 내용은 공식 사이트인 <https://code.google.com/p/mysql-master-ha/> 를 참고하시면 됩니다.

[__](http://www.facebook.com/sharer.php?u=https%3A%2F%2Fblog.onlab.kr%2F2016%2F11%2F29%2Fmha%25eb%25a5%25bc-%25ec%259d%25b4%25ec%259a%25a9%25ed%2595%259c-mariadbmysql-replication-auto-failover%2F)[__](https://twitter.com/share?url=https%3A%2F%2Fblog.onlab.kr%2F2016%2F11%2F29%2Fmha%25eb%25a5%25bc-%25ec%259d%25b4%25ec%259a%25a9%25ed%2595%259c-mariadbmysql-replication-auto-failover%2F&text=MHA%EB%A5%BC+%EC%9D%B4%EC%9A%A9%ED%95%9C+MariaDB%28MySQL%29+Replication+Auto+failover)[__](https://plus.google.com/share?url=https%3A%2F%2Fblog.onlab.kr%2F2016%2F11%2F29%2Fmha%25eb%25a5%25bc-%25ec%259d%25b4%25ec%259a%25a9%25ed%2595%259c-mariadbmysql-replication-auto-failover%2F)[__](https://www.linkedin.com/shareArticle?mini=true&title=MHA%EB%A5%BC+%EC%9D%B4%EC%9A%A9%ED%95%9C+MariaDB%28MySQL%29+Replication+Auto+failover&url=https%3A%2F%2Fblog.onlab.kr%2F2016%2F11%2F29%2Fmha%25eb%25a5%25bc-%25ec%259d%25b4%25ec%259a%25a9%25ed%2595%259c-mariadbmysql-replication-auto-failover%2F)[__](http://www.tumblr.com/share/link?url=https%3A%2F%2Fblog.onlab.kr%2F2016%2F11%2F29%2Fmha%25eb%25a5%25bc-%25ec%259d%25b4%25ec%259a%25a9%25ed%2595%259c-mariadbmysql-replication-auto-failover%2F&name=MHA%EB%A5%BC+%EC%9D%B4%EC%9A%A9%ED%95%9C+MariaDB%28MySQL%29+Replication+Auto+failover&description=MHA+%EA%B0%9C%EC%9A%94+Mariadb+%ED%98%B9%EC%9D%80+MySQL+%EB%A6%AC%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98%EC%9D%84+%EC%9A%B4%EC%98%81%ED%95%98%EB%8B%A4+%EB%B3%B4%EB%A9%B4+Master+%EC%9E%A5%EC%95%A0+%EB%B3%B5%EA%B5%AC%EC%8B%9C+%EC%83%81%EB%8B%B9%ED%9E%88+%EB%B2%88%EA%B1%B0%EB%A1%9C%EC%9A%B4+%EB%B6%80%EB%B6%84%EC%9D%B4+%EC%9E%88%EB%8B%A4.+MHA%EB%8A%94+%EC%B5%9C%EC%86%8C%ED%95%9C%EC%9D%98+Down+Time%EC%9C%BC%EB%A1%9C+Master%EB%A5%BC+%EC%9E%A5%EC%95%A0+%EC%A1%B0%EC%B9%98%ED%95%98%EA%B3%A0+Slave%EB%A5%BC+%EC%83%88%EB%A1%9C%EC%9A%B4+Master%EB%A1%9C+%EC%9E%90%EB%8F%99%EC%8A%B9%EA%B2%A9+%ED%95%98%EB%8F%84%EB%A1%9D+%ED%95%98%EB%8A%94+auto+failover+%EC%86%94%EB%A3%A8%EC%85%98%EC%9D%B4%EB%8B%A4.+MHA+%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90+%EC%9E%A5%EC%95%A0+%EB%B0%9C%EC%83%9D+%EC%A0%84+%EC%9E%A5%EC%95%A0+%EB%B0%9C%EC%83%9D+%EC%A0%84+MHA%EB%8A%94+replication%EC%9D%84+%EA%B0%90%EC%8B%9C%ED%95%A8.+%EC%9E%A5%EC%95%A0+%EB%B0%9C%EC%83%9D+%EC%9E%A5%EC%95%A0+%EB%B0%9C%EC%83%9D%EC%8B%9C+Slave+%ED%95%9C%EB%8C%80%EB%A5%BC+Master%EB%A1%9C+%EC%8A%B9%EA%B2%A9%EC%8B%9C%ED%82%A4%EA%B3%A0+%EB%82%98%EB%A8%B8%EC%A7%80+%ED%95%9C%EB%8C%80%EC%9D%98+Slave%EB%A5%BC+%EC%8A%B9%EA%B2%A9%EB%90%9C+Master%26hellip%3B)[__](https://blog.onlab.kr/2016/11/29/mha%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-mariadbmysql-replication-auto-failover/mailto:?subject=MHA%EB%A5%BC%20%EC%9D%B4%EC%9A%A9%ED%95%9C%20MariaDB(MySQL)%20Replication%20Auto%20failover%20%E2%80%93%20Onlab&body=https%3A%2F%2Fblog.onlab.kr%2F2016%2F11%2F29%2Fmha%25EB%25A5%25BC-%25EC%259D%25B4%25EC%259A%25A9%25ED%2595%259C-mariadbmysql-replication-auto-failover%2F).

Posted in: [Database](https://blog.onlab.kr/category/database/), [mariadb](https://blog.onlab.kr/category/database/mariadb/), [mysql](https://blog.onlab.kr/category/database/mysql/) Filed under: [failover](https://blog.onlab.kr/tag/failover/), [mariadb](https://blog.onlab.kr/tag/mariadb/), [mha](https://blog.onlab.kr/tag/mha/), [mysql](https://blog.onlab.kr/tag/mysql/)

## 글 내비게이션

[← KVM 설치 후 에러 대응](https://blog.onlab.kr/2016/08/25/kvm-%ec%84%a4%ec%b9%98-%ed%9b%84-%ec%97%90%eb%9f%ac-%eb%8c%80%ec%9d%91/)
[mac 에서 homebrew 설치 하기 →](https://blog.onlab.kr/2016/12/06/mac-%ec%97%90%ec%84%9c-homebrew-%ec%84%a4%ec%b9%98-%ed%95%98%ea%b8%b0/)

## 6 thoughts on “MHA를 이용한 MariaDB(MySQL) Replication Auto failover”

1. ![[67e4bce08db4d562552780a9d92c6526.jpg|32]] **onlab** 댓글:
	[2017년 7월 4일 3:40 오후](https://blog.onlab.kr/2016/11/29/mha%eb%a5%bc-%ec%9d%b4%ec%9a%a9%ed%95%9c-mariadbmysql-replication-auto-failover/#comment-349)
	
	ssh / replication 체크가 문제 없이 완료 되셨다면 별 문제가 없을것 같은데 이상하네요..
	댓글에 남겨주신 내용만을 가지고 뭔가 유추해 보기는 어려울것 같습니다.
	mha.cnf 설정을 제 문서와 동일하게 맞춰 보시고 실행하면서 로그를 찍어 확인해 보는 방법밖에 없을듯 합니다.
	
	도움이 되지 않는 답변이라 죄송합니다.
	설정 맞춰보시고 로그 찍어서 한번 올려봐주세요~
	저도 다시한번 구성하면서 확인해봐야겠네요~
	
	[응답](https://blog.onlab.kr/2016/11/29/mha%eb%a5%bc-%ec%9d%b4%ec%9a%a9%ed%95%9c-mariadbmysql-replication-auto-failover/?replytocom=349#respond)
	

1. ![[67e4bce08db4d562552780a9d92c6526.jpg|32]] **[onlab](https://blog.onlab.kr/)** 댓글:
	[2017년 10월 26일 3:47 오후](https://blog.onlab.kr/2016/11/29/mha%eb%a5%bc-%ec%9d%b4%ec%9a%a9%ed%95%9c-mariadbmysql-replication-auto-failover/#comment-420)
	
	혹시 vip로 선언을 한 IP라는게 제 글에서 어떤 부분인가요??
	master / slave 구조에서 vip로 묶을 수 있는 부분은 다수의 slave에 읽기 분산을 할 경우일것 같은데요~
	mha는 단순히 유일한 master가 죽었을때 slave중 한대를 master로 자동 승격하는 역할을 하는 건데요~
	vip를 어떻게 선언했는지 알려주실 수 있으신가요??
	저도 구성 테스트를 해본지가 오래되서 기억이 가물 가물 하네요 ㅠㅠ
	
	[응답](https://blog.onlab.kr/2016/11/29/mha%eb%a5%bc-%ec%9d%b4%ec%9a%a9%ed%95%9c-mariadbmysql-replication-auto-failover/?replytocom=420#respond)
	

### 답글 남기기

이메일은 공개되지 않습니다. 필수 입력창은 \* 로 표시되어 있습니다.

**댓글**

**이름 \***

**이메일 \***

**웹사이트**
