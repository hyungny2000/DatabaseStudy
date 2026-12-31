---
source: http://wildchry.tistory.com/183
---
## [MySQL NDB CLUSTER 설치 및 셋팅](http://wildchry.tistory.com/183)

설치는 **Generic Linux (Architecture Independent), Compressed TAR Archive** mysql-cluster-gpl-7.2.8.tar.gz 이 파일을 이용해서 했다.

설치한 서버 사양은

AMD Athlon(tm) 64 X2 Dual Core Processor 4200+

\[root@localhost ~\]# free

             total       used       free     shared    buffers     cached

Mem:       1470096    1396140      73956          0     118236     283760

\-/+ buffers/cache:     994144     475952

Swap:      1933304    1589400     343904

CentOS release 6.3 (Final)

\=> Selinux는 종료한 상태이며

iptable은 3306 port만 추가해 주었다.

인터넷을 뒤져보면 설치방법들이 나오지만 하나의 서버에 설치를 하기에는 부적절 하거나 설치 방법들이 바뀌거나 안맞는경우가 많았다. 그래서 위 파일을 압축을 풀고 안에 있는 INSTALL-SOURCE 이 파일을 참조해서 설치를 했다. 기본적으로 설치는 간단하며 http://reve.saro.me/10 이곳 사이트도 설치 방법이 유사하고 한서버에 설치는 하는 방법이 나와 있어서 참조 했다.

$ vi INSTALL-SOURCE

.

.

\# Preconfiguration setup

shell> groupadd mysql

shell> useradd -r -g mysql mysql

\# Beginning of source-build specific instructions

shell> tar zxvf mysql-VERSION.tar.gz

shell> cd mysql-VERSION

shell> cmake .

shell> make

shell> make install

\# End of source-build specific instructions

\# Postinstallation setup

shell> cd /usr/local/mysql

shell> chown -R mysql .

shell> chgrp -R mysql .

shell> scripts/mysql_install_db --user=mysql

shell> chown -R root .

shell> chown -R mysql data

\# Next command is optional

shell> cp support-files/my-medium.cnf /etc/my.cnf

shell> bin/mysqld_safe --user=mysql &

\# Next command is optional

shell> cp support-files/mysql.server /etc/init.d/mysql.server

.

.

.

.

config.ini 설정

기존에 있던 데이타를 가져오는데 NDBD DEFAULT 항목의 값들이 상당히 중요 하다.

디폴트 값들로 처리 할 경우 에러를 뿌리는데 처음에는 에러내용만 가지고 파악을 하니 게속 알수가 없었다.

실제 내용은 Warning 에서 찾을수 있다.

$ cd /usr/local/mysql

$vi etc/config.ini

\[NDBD DEFAULT\]

NoOfReplicas: 2

DataDir: /usr/local/mysql/data

DataMemory: 600M

IndexMemory: 128M

#MaxNoOfConcurrentTransactions: 4096

MaxNoOfConcurrentOperations: 100000

MaxNoOfLocalOperations: 110000

MaxNoOfOrderedIndexes: 512

MaxNoOfAttributes: 10240

\[MGM DEFAULT\]

PortNumber: 1186

DataDir: /usr/local/mysql/data

\[NDB_MGMD\]

NodeId: 1

HostName: localhost

\[NDBD\]

NodeId: 10

HostName: localhost

\[NDBD\]

NodeId: 11

HostName: localhost

\[API\]

NodeId: 50

HostName: localhost

data import 중이나 작업중 에러로 인해 설정을 변경하고 나면 반드시 --initial 옵션으로 ndb_mgmd 를 다시 시작해 줘야 한다.

$ cd /usr/local/mysql

$ ndb_mgmd -f etc/config.ini --initial

my.cnf 파일 내용

$ vi /etc/my.cnf

.

.

.

\[mysqld\]

ndbcluster

port            = 3306

socket          = /tmp/mysql.sock

skip-external-locking

.

.

.

....

설치중 또는 데이타 Import 중에 에러가 나면 에러메세지가 아닌 Warning 내용을 파악해야 한다. 이것때문에 얼마나 고생을 했는지. ㅡㅡ;

mysql > show warnings;

warning ....

error ....

mysql > show errors;

기본적으로 위 내용중 error 내용만 출력한다.

진행중 에러가 나면 에러 내용만 출력하고 멈춘다. 테이블을 설치할수 없다는 메세지가 주 인데 이 내용가지고는 문제를 파악하기 힘들다. 그래서 warning을 보면 어떠한 옵션을 조절 하라는 아주 친절한(?) 설명을 안내해 준다.

사용중인 메모리 용량을 확인 하거나 현재 상태를 보려면

\[root@localhost ~\]# ndb_mgm

\-- NDB Cluster -- Management Client --

ndb_mgm> show

Connected to Management Server at: localhost:1186

Cluster Configuration

\---------------------

\[ndbd(NDB)\] 2 node(s)

id=10 @127.0.0.1  (mysql-5.5.27 ndb-7.2.8, Nodegroup: 0, Master)

id=11 @127.0.0.1  (mysql-5.5.27 ndb-7.2.8, Nodegroup: 0)

\[ndb_mgmd(MGM)\] 1 node(s)

id=1 @127.0.0.1  (mysql-5.5.27 ndb-7.2.8)

\[mysqld(API)\] 1 node(s)

id=50 @127.0.0.1  (mysql-5.5.27 ndb-7.2.8)

ndb_mgm> all report memory

Node 10: Data usage is 33%(6344 32K pages of total 19200)

Node 10: Index usage is 15%(2555 8K pages of total 16416)

Node 11: Data usage is 33%(6344 32K pages of total 19200)

Node 11: Index usage is 15%(2555 8K pages of total 16416)

ndb_mgm> 

서버를 시작하거나 종료 하는 방법은

$ cd /etc/local/mysql

$ ndb_mgmd -f etc/config.ini \[--initial\]\] <= 설정값을 변경하였을경우 초기화를 다시해 준다.

$ ndbd -c localhost:1186

$ ndbd -c localhost:1186

$ /etc/init.d/mysql.server start

$ ndb_mgm -e show

로 각 노드들의 연결 상태를 확인한다. 데이타가 많거나 하면 \[mysqld(API)\] 노드가 연결이 늦어지가나 안될경우가 발생한다. 이때는 mysqld나 API를 재시작 해 준다.

$/etc/init.d/mysql.server restart

종료

$ ndb_mgm -e shutdonw

$ /etc/init.d/mysql.server stop

참조 :

http://www.solanara.net/solanara/mysqlcluster

<http://creativecommons.org/licenses/by/4.0/deed.ko>
<http://wildchry.tistory.com/toolbar/popup/abuseReport/?entryId=183>

- [[#|카카오스토리]]

- [[#|트위터]]
- [[#|페이스북]]

|     |     |
| :---: | :--- |
|     | 친구들이 무엇을 좋아하는지 알아보려면 [가입하기](https://www.facebook.com/campaign/landing.php?campaign_id=137675572948107&partner_id=wildchry.tistory.com&placement=like_plugin&extra_1=http%3A%2F%2Fwildchry.tistory.com%2F183&extra_2=KR) |

Posted by 야생별 들국화
[**Trackback **0****](http://wildchry.tistory.com/183#tb) [**Comment **0****](http://wildchry.tistory.com/183#rp)
