---
source: http://linux.systemv.pe.kr/m-ha-mysql-%EC%84%A4%EC%A0%95/
---
07/17/2016

# M-HA MySQL 설정

Table of Contents \[[hide](http://linux.systemv.pe.kr/m-ha-mysql-%EC%84%A4%EC%A0%95/#)\]

- [1 구조](http://linux.systemv.pe.kr/m-ha-mysql-%EC%84%A4%EC%A0%95/#i)

- [2 M-HA 특징](http://linux.systemv.pe.kr/m-ha-mysql-%EC%84%A4%EC%A0%95/#M-HA)
- [3 M-HA 구성도](http://linux.systemv.pe.kr/m-ha-mysql-%EC%84%A4%EC%A0%95/#M-HA-2)
- [4 Node 설치](http://linux.systemv.pe.kr/m-ha-mysql-%EC%84%A4%EC%A0%95/#Node)
- [5 Manager 설치](http://linux.systemv.pe.kr/m-ha-mysql-%EC%84%A4%EC%A0%95/#Manager)
- [6 Manager 에 mha.cnf 파일 작성](http://linux.systemv.pe.kr/m-ha-mysql-%EC%84%A4%EC%A0%95/#Manager_mhacnf)
- [7 SSH 접속 설정](http://linux.systemv.pe.kr/m-ha-mysql-%EC%84%A4%EC%A0%95/#SSH)
- [8 Replication 체크](http://linux.systemv.pe.kr/m-ha-mysql-%EC%84%A4%EC%A0%95/#Replication)
- [9 Manager 실행 시키기.](http://linux.systemv.pe.kr/m-ha-mysql-%EC%84%A4%EC%A0%95/#Manager-2)

MySQL 은 인기있는 오픈소스 데이터베이스 시스템이다. 언제나 데이터베이스 시스템이라면 항상 따라오는 것이 Master-Slave 리플리케이션 환경이고 거기에 덧붙여 자동 페일오버(Auto FailOver) 를 어떻게 할 것이라는 골머리 앓는 주제가 따라서 나온다.

MySQL 의 경우에 자체 적인 FailOver 솔루션이 있다. Fabric 이 그것인데, 아직은 많이 쓰이지는 않는 모양이다. 대신에 AutoFailOver 를 지원하는 제3의 툴들이 존재하는데 M-HA 가 바로 이러한 솔루션이다.

M-HA 는 일본인이 Perl 을 이용해서 작성한 솔루션이다. github 저장소에 소스코드는 공개되어 있으며 저장소이름은 mha4mysql-manager 이다.

## **구조**

M-HA 는 Manager 와 Node  로 이루어진다. Node 는 MySQL 이 설치된 서버에 모두 설치해줘야 한다. Mater/Slave 구조라면 Node 를 모두 설치해줘야 한다.

Manager 는 이들 Node 를 감시하고 이들 전체를 컨트롤하는 역활을 한다.

## **M-HA 특징**

M-HA 를 AutoFailover 로 사용할만한 이유는 다음과 같다.

- Short downtime
- MySQL-Replication consistency
- Easy Installation
- No chagne to existing deployments

M-HA  를 고려할때에 중요한 부분이 짧은 다운타임이다.  Master/Slave 구조에서 장애시에  Slave 를 Master 로 빠르게 승격을 시켜주어야 한다. 그래야만 두 서버간에 데이터가 달라지는 데이터 무결성이 깨지지 않게 된다. M-HA 는 비교적 이러한 데이터 무결성을 보장하기 위해서 많은 노력을 기울인 솔루션이라고 보면 된다.

## **M-HA 구성도**

최소한의 환경에서 M-HA 를 구성도는 대략 다음과 같다.

[![[160717-0001.png|486]]](http://linux.systemv.pe.kr/m-ha-mysql-%ec%84%a4%ec%a0%95/160717-0001/)
M-HA Architecture

M-HA Node 는  MySQL 이 설치된 서버라면 전부 설치해주어야 한다. M-HA Manager 는 외부서버에 설치해된다.

## **Node 설치**

설치는 M-HA 구글 저장소에 가면 각 배포판별로 바이너리로 배포하고 있어 쉽게 설치가능하다. 여기서는 소스를 가지고 컴파일 설치하도록 하겠다.

git 저장소에 소스를 다운받거나 Clone 해서 가지고 와도 된다.

Clone M-HA Source code from github.com

ZSH

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7 | \]\# git clone https://github.com/yoshinorim/mha4mysql-node.git<br>Cloning into 'mha4mysql-node'...<br>remote: Counting objects: 374, done.<br>remote: Total 374 (delta 0), reused 0 (delta 0), pack\-reused 373<br>Receiving objects: 100% (374/374), 84.63 KiB \| 0 bytes/s, done.<br>Resolving deltas: 100% (203/203), done.<br>Checking connectivity... done. |

의존성 패키지를 다음과 같이 설치해준다.

Installation dependency package in Ubuntu

|     |     |
| --- | --- |
| 1   | \]\# apt-get install libdbd-mysql-perl libmodule-install-perl build-essential |

Perl 을 이용해서 소스를 코드를 컴파일 하고 설치해주면 된다.

mha node 설치.

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>31<br>32<br>33<br>34<br>35<br>36<br>37<br>38<br>39<br>40<br>41<br>42<br>43<br>44<br>45<br>46<br>47<br>48<br>49<br>50<br>51<br>52<br>53<br>54<br>55<br>56<br>57<br>58<br>59<br>60<br>61<br>62<br>63<br>64<br>65<br>66<br>67 | \# cd mha4mysql-node/<br>\# perl Makefile.PL PREFIX=/usr/local<br>include /usr/src/mha4mysql\-node/inc/Module/Install.pm<br>include inc/Module/Install/Metadata.pm<br>include inc/Module/Install/Base.pm<br>include inc/Module/Install/Makefile.pm<br>include inc/Module/Install/Scripts.pm<br>include inc/Module/Install/AutoInstall.pm<br>include inc/Module/Install/Include.pm<br>include inc/Module/AutoInstall.pm<br>\*\*\* Module::AutoInstall version 1.16<br>\*\*\* Checking for Perl dependencies...<br>\[Core Features\]<br>\- DBI        ...loaded. (1.634)<br>\- DBD::mysql ...loaded. (4.033)<br>\*\*\* Module::AutoInstall configuration finished.<br>include inc/Module/Install/WriteAll.pm<br>include inc/Module/Install/Win32.pm<br>include inc/Module/Install/Can.pm<br>include inc/Module/Install/Fetch.pm<br>Checking if your kit is complete...<br>Warning: the following files are missing in your kit:<br>META.yml<br>Please inform the author.<br>Generating a Unix\-style Makefile<br>Writing Makefile for mha4mysql::node<br>Writing MYMETA.yml and MYMETA.json<br>Writing META.yml<br>\# make<br>cp lib/MHA/NodeUtil.pm blib/lib/MHA/NodeUtil.pm<br>cp lib/MHA/BinlogHeaderParser.pm blib/lib/MHA/BinlogHeaderParser.pm<br>cp lib/MHA/BinlogPosFinder.pm blib/lib/MHA/BinlogPosFinder.pm<br>cp lib/MHA/BinlogPosFinderElp.pm blib/lib/MHA/BinlogPosFinderElp.pm<br>cp lib/MHA/BinlogPosFindManager.pm blib/lib/MHA/BinlogPosFindManager.pm<br>cp lib/MHA/BinlogManager.pm blib/lib/MHA/BinlogManager.pm<br>cp lib/MHA/SlaveUtil.pm blib/lib/MHA/SlaveUtil.pm<br>cp lib/MHA/NodeConst.pm blib/lib/MHA/NodeConst.pm<br>cp lib/MHA/BinlogPosFinderXid.pm blib/lib/MHA/BinlogPosFinderXid.pm<br>cp bin/filter_mysqlbinlog blib/script/filter_mysqlbinlog<br>"/usr/bin/perl" "-Iinc" \-MExtUtils::MY \-e 'MY->fixin(shift)' \-- blib/script/filter_mysqlbinlog<br>cp bin/save_binary_logs blib/script/save_binary_logs<br>"/usr/bin/perl" "-Iinc" \-MExtUtils::MY \-e 'MY->fixin(shift)' \-- blib/script/save_binary_logs<br>cp bin/purge_relay_logs blib/script/purge_relay_logs<br>"/usr/bin/perl" "-Iinc" \-MExtUtils::MY \-e 'MY->fixin(shift)' \-- blib/script/purge_relay_logs<br>cp bin/apply_diff_relay_logs blib/script/apply_diff_relay_logs<br>"/usr/bin/perl" "-Iinc" \-MExtUtils::MY \-e 'MY->fixin(shift)' \-- blib/script/apply_diff_relay_logs<br>Manifying 4 pod documents<br>\# make install<br>Manifying 4 pod documents<br>Installing /usr/local/share/perl/5.22.1/MHA/BinlogHeaderParser.pm<br>Installing /usr/local/share/perl/5.22.1/MHA/BinlogPosFinder.pm<br>Installing /usr/local/share/perl/5.22.1/MHA/SlaveUtil.pm<br>Installing /usr/local/share/perl/5.22.1/MHA/NodeConst.pm<br>Installing /usr/local/share/perl/5.22.1/MHA/BinlogPosFindManager.pm<br>Installing /usr/local/share/perl/5.22.1/MHA/BinlogPosFinderElp.pm<br>Installing /usr/local/share/perl/5.22.1/MHA/BinlogManager.pm<br>Installing /usr/local/share/perl/5.22.1/MHA/BinlogPosFinderXid.pm<br>Installing /usr/local/share/perl/5.22.1/MHA/NodeUtil.pm<br>Installing /usr/local/man/man1/save_binary_logs.1p<br>Installing /usr/local/man/man1/purge_relay_logs.1p<br>Installing /usr/local/man/man1/filter_mysqlbinlog.1p<br>Installing /usr/local/man/man1/apply_diff_relay_logs.1p<br>Installing /usr/local/bin/purge_relay_logs<br>Installing /usr/local/bin/filter_mysqlbinlog<br>Installing /usr/local/bin/apply_diff_relay_logs<br>Installing /usr/local/bin/save_binary_logs<br>Appending installation info to /usr/local/lib/x86_64\-linux\-gnu/perl/5.22.1/perllocal.pod |

위와 같은 설치를 Master/Slave 모든 MySQL 서버에 설치해 준다.

그리고 각 서버에 M-HA 가 접속하기 위한 MySQL 계정을 생성해 준다.

mhausr MySQL 계정 생성

MySQL

|     |     |
| --- | --- |
| 1<br>2 | mysql\> grant all on \*.\* to 'mhauser'@'192.168.96.%'  identified by '14321';<br>mysql\> flush privileges; |

MySQL 각 서버에 /var/log/masterha 디렉토리를 만들어 준다.

디렉토리 생성

ZSH

|     |     |
| --- | --- |
| 1   | \]\# mkdir -p /var/log/masterha |

## **Manager 설치**

한가지 주의해야 할 것은 Manager 를 설치하기 전에 Node 도 같이 설치해줘야 한다는 것이다. Manager 설치도 소스코드를 다운받아 설치한다. 그 전에 다음과 같이 의존성 패키지를 설치해준다.

mha-manager 의존성 패키지 설치.

ZSH

|     |     |
| --- | --- |
| 1   | \]\# apt-get install libdbd-mysql-perl libmodule-install-perl build-essential libconfig-tiny-perl liblog-dispatch-perl libparallel-forkmanager-perl |

소스코드를 다운받는다.

mha manager 설치

ZSH

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6 | \# git clone https://github.com/yoshinorim/mha4mysql-manager.git<br>Cloning into 'mha4mysql-manager'...<br>remote: Counting objects: 1383, done.<br>remote: Total 1383 (delta 0), reused 0 (delta 0), pack\-reused 1383<br>Receiving objects: 100% (1383/1383), 371.44 KiB \| 305.00 KiB/s, done.<br>Resolving deltas: 100% (830/830), done. |

컴파일 설치해 준다.

ZSH

|     |     |
| --- | --- |
| 1<br>2<br>3 | \]\# perl Makefile.PL PREFIX=/usr/local<br>\]\# make<br>\]\# make install |

## **Manager 에 mha.cnf 파일 작성**

Manager 의 mha.cnf 파일을 다음과 같이 작성한다.

mha.cnf 설정 파일

INI

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14 | \[server default\]<br># mysql user and password<br>user\=mhauser<br>password\=14321<br># working directory on the manager<br>manager_workdir\=/var/log/masterha<br># working directory on MySQL servers<br>remote_workdir\=/var/log/masterha<br><br>\[server1\]<br>hostname\=192.168.96.30<br><br>\[server2\]<br>hostname\=192.168.96.32 |

## **SSH 접속 설정**

M-HA 는 내부적으로 SSH를 이용해서  M-HA Node 의 릴레이 로그들을 전송하도록 한다. 그런데 자동으로 이게 되게 할라면 M-HA Manager 와 Node 들간 모두 SSH 를 무인증으로 접속이 가능해야 한다.

SSH RSA 를 생성하는데, 패스워드를 입력하지 않는다. 그러면 무인증 접속이 가능해진다.

SSH RSA 키 생성.

ZSH

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22 | \# ssh-keygen -t rsa<br>Generating public/private rsa key pair.<br>Enter file in which to save the key (/root/.ssh/id_rsa):<br>Created directory '/root/.ssh'.<br>Enter passphrase (empty for no passphrase):<br>Enter same passphrase again:<br>Your identification has been saved in /root/.ssh/id_rsa.<br>Your public key has been saved in /root/.ssh/id_rsa.pub.<br>The key fingerprint is:<br>SHA256:Ac6WpLXcWE58hFcxb3RPiALuejV2XZzMhn5oRb4qbxk root@192.168.96.30<br>The key's randomart image is:<br>+\--\-\[RSA 2048\]\--\--+<br>\|      +.++..+o.oo\|<br>\|     B @o + .+B+o\|<br>\|    . O \=o . .oB+\|<br>\|     . . .  .o+..\|<br>\|        S + .+.o \|<br>\|       . o o.Eo  \|<br>\|      . .  . .o  \|<br>\|       .    oo   \|<br>\|            ..   \|<br>+\--\--\[SHA256\]\--\--\-+ |

각각에 생성한 키들은 ~/.ssh/authorized_keys  파일에 추가해준다. 중요한 것은 각각 서버들은 서로서로 모두 무인증 SSH 접속이 가능해야 한다는 것이다.

SSH 무인증 테스트를 다음과 같이 할 수 있다.

M-HA 의 무인증 SSH 테스트.

ZSH

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12 | masterha_check_ssh \--conf\=/usr/local/etc/mha.cnf<br>Sun Jul 17 21:01:07 2016 \- \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.<br>Sun Jul 17 21:01:07 2016 \- \[info\] Reading application default configuration from /usr/local/etc/mha.cnf..<br>Sun Jul 17 21:01:07 2016 \- \[info\] Reading server configuration from /usr/local/etc/mha.cnf..<br>Sun Jul 17 21:01:08 2016 \- \[info\] Starting SSH connection tests..<br>Sun Jul 17 21:01:09 2016 \- \[debug\]<br>Sun Jul 17 21:01:08 2016 \- \[debug\]  Connecting via SSH from root@192.168.96.30(192.168.96.30:22) to root@192.168.96.32(192.168.96.32:22)..<br>Sun Jul 17 21:01:08 2016 \- \[debug\]   ok.<br>Sun Jul 17 21:01:09 2016 \- \[debug\]<br>Sun Jul 17 21:01:08 2016 \- \[debug\]  Connecting via SSH from root@192.168.96.32(192.168.96.32:22) to root@192.168.96.30(192.168.96.30:22)..<br>Sun Jul 17 21:01:09 2016 \- \[debug\]   ok.<br>Sun Jul 17 21:01:09 2016 \- \[info\] All SSH connection tests passed successfully. |

## **Replication 체크**

다음과 같에 Replication 체크를 해본다.

masterha_check_repl 로 Replication 체크

ZSH

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11 | \# masterha_check_repl --conf=/usr/local/etc/mha.cnf<br>Sun Jul 17 21:26:00 2016 \- \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.<br>Sun Jul 17 21:26:00 2016 \- \[info\] Reading application default configuration from /usr/local/etc/mha.cnf..<br>Sun Jul 17 21:26:00 2016 \- \[info\] Reading server configuration from /usr/local/etc/mha.cnf..<br>Sun Jul 17 21:26:00 2016 \- \[info\] MHA::MasterMonitor version 0.57.<br>Sun Jul 17 21:26:01 2016 \- \[error\]\[/usr/local/share/perl5/MHA/ServerManager.pm, ln188\] There is no alive server. We can't do failover<br>Sun Jul 17 21:26:01 2016 \- \[error\]\[/usr/local/share/perl5/MHA/MasterMonitor.pm, ln427\] Error happened on checking configurations.  at /usr/local/share/perl5/MHA/MasterMonitor.pm line 329.<br>Sun Jul 17 21:26:01 2016 \- \[error\]\[/usr/local/share/perl5/MHA/MasterMonitor.pm, ln525\] Error happened on monitoring servers.<br>Sun Jul 17 21:26:01 2016 \- \[info\] Got exit code 1 (Not master dead).<br><br>MySQL Replication Health is NOT OK! |

여기서 버그가 있다. /usr/local/share/perl5/MHA/DBHelper.pm 파일 198 라인에 $host 변수에 문제가 있다.

$host 변수를 다음과 같이 고친다.

diff

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4 | \- 155     $self->{dsn} = "DBI:mysql:;host=\[$host\];port=$port;mysql_connect_timeout=4";<br>\+ 155     $self->{dsn} = "DBI:mysql:;host=$host;port=$port;mysql_connect_timeout=4";<br>\- 198     $self->{dsn} = "DBI:mysql:;host=\[$host\];port=$port;mysql_connect_timeout=4";<br>\+ 198     $self->{dsn} = "DBI:mysql:;host=$host;port=$port;mysql_connect_timeout=4"; |

위와같이 수정한 후에 다시 한번 해보면 오류를 해결할 수 있다.

이러한 문제는 호스트 이름에 ‘\[‘, ‘\]’ 를 붙임으로 나타는 현상이다. 이러한 문제는 다음의 파일에도 있다.

|     |     |
| --- | --- |
| 1<br>2 | 가 있는 오류"\]HealthCheck.pm:98:    "DBI:mysql:;host\=\[$self\->{ip}\];"<br>NodeUtil.pm:85:  my $ssh_user_host \= $ssh_user . '@\[' . $ssh_host . '\]'; |

## **Manager 실행 시키기.**

반드시 위에 버그를 제거한 후에 다음과 같이 실행을 한다.

mha manager 실행

ZSH

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4 | \# masterha_manager --conf=/usr/local/etc/mha.cnf<br>Mon Jul 18 01:30:43 2016 \- \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.<br>Mon Jul 18 01:30:43 2016 \- \[info\] Reading application default configuration from /usr/local/etc/mha.cnf..<br>Mon Jul 18 01:30:43 2016 \- \[info\] Reading server configuration from /usr/local/etc/mha.cnf.. |

위와같이 실행을 한 후 로그를 보면 다음과 같이 나와야 정상이다.

mha manager 로그.

ZSH

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16 | Mon Jul 18 01:30:49 2016 \- \[info\]<br>192.168.96.32(192.168.96.32:3306) (current master)<br>+\--192.168.96.30(192.168.96.30:3306)<br><br>Mon Jul 18 01:30:49 2016 \- \[warning\] master_ip_failover_script is not defined.<br>Mon Jul 18 01:30:49 2016 \- \[warning\] shutdown_script is not defined.<br>Mon Jul 18 01:30:49 2016 \- \[debug\]  Disconnected from 192.168.96.30(192.168.96.30:3306)<br>Mon Jul 18 01:30:49 2016 \- \[debug\]  Disconnected from 192.168.96.32(192.168.96.32:3306)<br>Mon Jul 18 01:30:49 2016 \- \[debug\] SSH check command: save_binary_logs \--command\=test \--start_pos\=4 \--binlog_dir\=/var/log/mysql \--output_file\=/var/log/masterha/save_binary_logs_test \--manager_version\=0.57 \--binlog_prefix\=mysql\-bin \--debug<br>Mon Jul 18 01:30:49 2016 \- \[info\] Set master ping interval 3 seconds.<br>Mon Jul 18 01:30:49 2016 \- \[warning\] secondary_check_script is not defined. It is highly recommended setting it to check master reachability from two or more routes.<br>Mon Jul 18 01:30:49 2016 \- \[info\] Starting ping health check on 192.168.96.32(192.168.96.32:3306)..<br>Mon Jul 18 01:30:49 2016 \- \[debug\] Connected on master.<br>Mon Jul 18 01:30:49 2016 \- \[debug\] Set short wait_timeout on master: 6 seconds<br>Mon Jul 18 01:30:49 2016 \- \[debug\] Trying to get advisory lock..<br>Mon Jul 18 01:30:49 2016 \- \[info\] Ping(SELECT) succeeded, waiting until MySQL doesn't respond.. |

내용을 보면 192.168.96.32 서버가 현재 Master 고 30번 서버가 Slave 로 인식하고 있다.

FailOver 테스트.

간단한 FailOver 테스트를 해보자. 시나리오는 간단하다. 현재 Master 서버를 정지 시켜 보는 것이다. 그러면 다음과 같이 Manager 로그가 올라온다.

FailOver 로그.

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18 | Mon Jul 18 01:27:19 2016 \- \[debug\]  Disconnected from 192.168.96.32(192.168.96.32:3306)<br>Mon Jul 18 01:27:19 2016 \- \[info\]<br><br>\--\--\- Failover Report \--\--\-<br><br>mha: MySQL Master failover 192.168.96.30(192.168.96.30:3306) to 192.168.96.32(192.168.96.32:3306) succeeded<br><br>Master 192.168.96.30(192.168.96.30:3306) is down!<br><br>Check MHA Manager logs at localhost.localdomain:/var/log/masterha/mha.log for details.<br><br>Started automated(non\-interactive) failover.<br>The latest slave 192.168.96.32(192.168.96.32:3306) has all relay logs for recovery.<br>Selected 192.168.96.32(192.168.96.32:3306) as a new master.<br>192.168.96.32(192.168.96.32:3306): OK: Applying all logs succeeded.<br>Generating relay diff files from the latest slave succeeded.<br>192.168.96.32(192.168.96.32:3306): Resetting slave info succeeded.<br>Master failover to 192.168.96.32(192.168.96.32:3306) completed successfully. |

위와같이 로그가 온다면 FailOver 가 정상적으로 된 것이다. 또, 로그 디렉토리 /var/log/masterha 디렉토리에 mha.failover.complete 파일이 생성되어 있을 것이다. 또한, manager 가 죽어 있다. 그러니까 FailOver 가 발생되면 다음과 같이 실행이 된다.

1. Slave 를 Master 로 승격시킨다.
2. Manager 에 지정한 로그 디렉토리에 mha.failover.complete 파일을 생성한다.
3. Manager 가 죽는다.

FailOver 가 발생할때마다 Manager 는 정해진 동작을 수행하고 자동으로 죽게 된다.

승격된 Master 서버에서는 다음을 체크해봐야 한다.

1. show slave status 명령을 입력했을때 아무것도 나오지 말아야 한다.
2. show variables like ‘%read%’ 명령어를 입력했을때에 read_only 값이 OFF 여야 한다.

위 두가지가 정상적으로 나온다면 M-HA 가 정상적으로 동작한 것이다.

<http://www.facebook.com/sharer.php?u=http://linux.systemv.pe.kr/m-ha-mysql-%ec%84%a4%ec%a0%95/><http://twitter.com/intent/tweet?text=M-HA%20MySQL%20%EC%84%A4%EC%A0%95&url=http://linux.systemv.pe.kr/m-ha-mysql-%ec%84%a4%ec%a0%95/><https://plus.google.com/share?url=http://linux.systemv.pe.kr/m-ha-mysql-%ec%84%a4%ec%a0%95/><http://www.linkedin.com/shareArticle?mini=true&url=http://linux.systemv.pe.kr/m-ha-mysql-%ec%84%a4%ec%a0%95/><http://www.tumblr.com/share/link?url=http%3A%2F%2Flinux.systemv.pe.kr%2Fm-ha-mysql-%25ec%2584%25a4%25ec%25a0%2595%2F&name=M-HA+MySQL+%EC%84%A4%EC%A0%95><http://linux.systemv.pe.kr/m-ha-mysql-%EC%84%A4%EC%A0%95/mailto:?Subject=M-HA%20MySQL%20%EC%84%A4%EC%A0%95&Body=Here%20is%20the%20link%20to%20the%20article:%20http://linux.systemv.pe.kr/m-ha-mysql-%ec%84%a4%ec%a0%95/>
Written by [admin](http://linux.systemv.pe.kr/author/admin/) — Posted in [MariaDB](http://linux.systemv.pe.kr/category/database/mariadb/), [MySQL](http://linux.systemv.pe.kr/category/database/mysql/) — Tagged with [failover](http://linux.systemv.pe.kr/tag/failover/), [mha](http://linux.systemv.pe.kr/tag/mha/), [MySQL](http://linux.systemv.pe.kr/tag/mysql/)

# 3 comments

1. ![[93234a1b6c620111fd25b6945a7f56ad.jpeg|40x40]]
	[07/19/2016 - 06:31](http://linux.systemv.pe.kr/m-ha-mysql-%ec%84%a4%ec%a0%95/#comment-1811) JiNNeY
	
	좋은 자료 잘보고 갑니다!!
	
	[응답](http://linux.systemv.pe.kr/m-ha-mysql-%EC%84%A4%EC%A0%95/#comment-1811)
			![[ddf9b37aebf57e3b14474318c9cbe04c.jpeg|40x40]]
		[07/21/2016 - 14:25](http://linux.systemv.pe.kr/m-ha-mysql-%ec%84%a4%ec%a0%95/#comment-1824) [admin](http://linux.systemv.pe.kr/author/admin/)
		
		이 게시글의 요지는
		
		1\. Master 에 장애를 감지하고
		2\. Slave 를 Master 로 정상적으로 승격(promote)
		
		위 두가지 입니다. 적어주신 로그 내용을 보면 스크립트가 정의되어 있지 않아서 나오는 메시지로 그 스크립트를 사용하지 않을거면 정의해주지 않아도 됩니다.
		
		[응답](http://linux.systemv.pe.kr/m-ha-mysql-%EC%84%A4%EC%A0%95/#comment-1824)
		

### Post a comment

**Comment**

You may use the following HTML:
`<a href="" title=""> <abbr title=""> <acronym title=""> <b> <blockquote cite=""> <cite> <code class="" title="" data-url=""> <del datetime=""> <em> <i> <q cite=""> <s> <strike> <strong> <pre class="" title="" data-url=""> <span class="" title="" data-url="">`

**Name (required)** **Email (required - will be kept a secret)** **Website**

[pom.xml Plugin execution not covered by lifecycle configuration 오류](http://linux.systemv.pe.kr/pom-xml-plugin-execution-not-covered-lifecycle-configuration-%ec%98%a4%eb%a5%98/)
[JBoss EAP 6.x MySQL JNDI 설정](http://linux.systemv.pe.kr/jboss-eap-6-x-mysql-jndi-%ec%84%a4%ec%a0%95/)
