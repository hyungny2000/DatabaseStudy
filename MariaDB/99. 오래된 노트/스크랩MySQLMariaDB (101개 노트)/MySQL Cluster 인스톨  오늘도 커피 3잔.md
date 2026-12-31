---
source: http://jo.centis1504.net/?p=1405
---
2
6月

# MySQL Cluster 인스톨

## 인스톨하기

http://dev.mysql.com/downloads/cluster/

필요한 rpm등을 다운로드 받아서 설치합니다.

## 환경

나의 경우는 서버 2대를 이용하여 sql01과 sql02를 작성합니다.

sql01에는 관리노드+SQL노드+데이터노드를 구성하며
sql02에는 SQL노드+데이터노드를 구성할 예정입니다.

## sql01

### /etc/my.cnf

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28<br>29 | \[client\]<br>default\-character\-set\=utf8<br><br>\[mysql\]<br>default\-character\-set\=utf8<br><br>\[mysqld\]<br>datadir\=/var/lib/mysql<br>socket\=/var/lib/mysql/mysql.sock<br>user\=mysql<br>old_passwords\=1<br><br>character_set_server\=utf8<br>skip\-character\-set\-client\-handshake<br>wait_timeout\=2592000<br><br>slow_query_log\=ON<br>long_query_time\=2<br>slow_query_log_file\=/var/log/mysql\-slow.log<br><br>ndbcluster<br>ndb\-connectstring\="192.168.10.185"<br><br>\[mysqld_safe\]<br>log\-error\=/var/log/mysqld.log<br>pid\-file\=/var/run/mysqld/mysqld.pid<br><br>\[mysql_cluster\]<br>ndb\-connectstring\="192.168.10.185" |

### /var/lib/mysql-cluster/config.ini

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26 | \[ndbd default\]<br>NoOfReplicas\=2<br>DataMemory\= 80M<br>IndexMemory\= 24M<br>MaxNoOfConcurrentOperations\=10000<br>TimeBetweenWatchDogCheck\= 30000<br>DataDir\=/var/lib/mysql\-cluster<br>MaxNoOfOrderedIndexes\= 512<br><br>\[ndb_mgmd\]<br>NodeId\=1<br>hostname\=192.168.10.185<br>datadir\=/var/lib/mysql\-cluster<br><br>\[ndbd\]<br>NodeId\=2<br>hostname\=192.168.10.185<br>datadir\=/usr/local/mysql/data<br><br>\[ndbd\]<br>NodeId\=3<br>hostname\=192.168.10.186<br>datadir\=/usr/local/mysql/data<br><br>\[mysqld\]<br>\[mysqld\] |

### 데이터 노드의 저장공간 생성

> mkdir -p /usr/local/mysql/data/

위와 같이 미리 디렉토리를 생성하여 둡니다.

## sql02

### /etc/my.cnf

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30 | \[client\]<br>default\-character\-set\=utf8<br><br>\[mysql\]<br>default\-character\-set\=utf8<br><br>\[mysqld\]<br>datadir\=/var/lib/mysql<br>socket\=/var/lib/mysql/mysql.sock<br>user\=mysql<br>\# Disabling symbolic-links is recommended to prevent assorted security risks<br>symbolic\-links\=0<br><br>character_set_server\=utf8<br>skip\-character\-set\-client\-handshake<br>wait_timeout\=2592000<br><br>slow_query_log\=ON<br>long_query_time\=2<br>slow_query_log_file\=/var/log/mysql\-slow.log<br><br>ndbcluster<br>ndb\-connectstring\="192.168.10.185"<br><br>\[mysqld_safe\]<br>log\-error\=/var/log/mysqld.log<br>pid\-file\=/var/run/mysqld/mysqld.pid<br><br>\[mysql_cluster\]<br>ndb\-connectstring\="192.168.10.185" |

### 데이터 노드의 저장공간 생성

> mkdir -p /usr/local/mysql/data/

위와 같이 미리 디렉토리를 생성하여 둡니다.

## 시작하기

### 관리노드의 시작

> ndb_mgmd –skip-config-cache –config-cache=false -f /var/lib/mysql-cluster/config.ini

설정을 바꾸었는데 반영이 안되는 경우가 많으므로
cache를 무효로 해야합니다.

또는 ndb_mgmd -f /var/lib/mysql-cluster/config.ini –reload 로도 가능한것 같습니다.

### 데이터노드의 시작

> \[root@sql02 ~\]# ndbd
> 2013-06-02 13:50:32 \[ndbd\] INFO — Angel connected to ‘192.168.10.185:1186′
> 2013-06-02 13:50:32 \[ndbd\] INFO — Angel allocated nodeid: 3

sql01도 마찬가지입니다.

### SQL노드의 시작

> \[root@sql02 ~\]# service mysql start
> Starting MySQL.. SUCCESS!

sql01도 마찬가지입니다.

### 관리노드에서의 확인

> ndb_mgm> show
> Cluster Configuration
> ———————
> \[ndbd(NDB)\] 2 node(s)
> id=2 @192.168.10.185 (mysql-5.5.30 ndb-7.2.12, Nodegroup: 0, Master)
> id=3 @192.168.10.186 (mysql-5.5.30 ndb-7.2.12, Nodegroup: 0)
> 
> \[ndb_mgmd(MGM)\] 1 node(s)
> id=1 @192.168.10.185 (mysql-5.5.30 ndb-7.2.12)
> 
> \[mysqld(API)\] 2 node(s)
> id=4 @192.168.10.185 (mysql-5.5.30 ndb-7.2.12)
> id=5 @192.168.10.186 (mysql-5.5.30 ndb-7.2.12)

## 동작확인 및 튜닝

한쪽 SQL노드에서 데이터베이스/테이블생성후에 레코드 삽입하여 다른쪽 SQL노드에서 확인이 되면 성공입니다.
단, 테이블 생성시에 engine=ndbcluster 를 지정해야 합니다. (또는 engine=ndb)

메모리등에 대해서는 아래를 참조합니다.

http://d.hatena.ne.jp/winebarrel/20100808/p2

cpan> install DBI
cpan> force install DBD::mysql
cpan> install Class::MethodMaker

> \# ndb_size.pl –hostname=127.0.0.1 –database=mysql –password=password
> DBD::mysql::db selectall_arrayref failed: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ‘)’ at line 1 at /usr/bin/ndb_size.pl line 538.
> WARNING: problem selecing from INFORMATION SCHEMA (select t.TABLE_NAME,t.TABLE_SCHEMA from information_schema.TABLES t where t.TABLE_SCHEMA in ( ) )
> All Databases not supported in 4.1. Please specify –database=
> ndb_size.pl report for database: (0 tables)
> ——————————————–
> Connected to: DBI:mysql:host=127.0.0.1
> 
> Including information for versions: 4.1, 5.0, 5.1
> 
> Parameter Minimum Requirements
> ——————————
> \* indicates greater than default
> 
> Parameter Default 4.1 5.0 5.1
> DataMemory (KB) 81920 0 0 0
> NoOfOrderedIndexes 128 0 0 0
> NoOfTables 128 0 0 0
> IndexMemory (KB) 18432 0 0 0
> NoOfUniqueHashIndexes 64 0 0 0
> NoOfAttributes 1000 0 0 0
> NoOfTriggers 768 0 0 0

This entry was posted in [MySQL](http://jo.centis1504.net/?cat=22). Bookmark the [permalink](http://jo.centis1504.net/?p=1405).
