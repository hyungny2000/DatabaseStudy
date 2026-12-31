---
source: http://ryujeen.tistory.com/entry/MySQL-NDB-Cluster%EC%9D%98-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%85%B8%EB%93%9C%EC%99%80-Management-%EB%85%B8%EB%93%9C-%ED%85%8C%EC%8A%A4%ED%8A%B8
---
MySQL reference에서는 NDB 데이터 노드와 Management 노드를 별도의 시스템으로
구성하는 것을 권장한다.
**1\. MANAGEMENT 노드와 DATA 노드를 한 시스템에 함께 설정하였을 때**
본인은 이전 글의 예처럼 Management 노드와 데이터 노드를 한 시스템에 설정하였다.
여기서 또한 문제가 발생했다!!!
\# ndb_mgm -e "Show"

Connected to Management Server at: 192.168.1.1:1186
Cluster Configuration
\---------------------
\[ndbd(NDB)\]     2 node(s)
id=3    @192.168.1.1  (Version: 5.0.45, Nodegroup: 0)
id=4    @192.168.1.2  (Version: 5.0.45, Nodegroup: 0, Master)
 
\[ndb_mgmd(MGM)\] 2 node(s)
id=1    @192.168.1.1  (Version: 5.0.45)
id=2    @192.168.1.2  (Version: 5.0.45)
 
\[mysqld(API)\]   2 node(s)
id=5    @192.168.1.1  (Version: 5.0.45)
id=6    @192.168.1.2  (Version: 5.0.45)

위의 Master라고 되어 있는 노드의 시스템(192.168.1.12)의 네트워크를 fail을 시키거나 DBMS를 죽이면...
반대쪽 192.168.1.11 시스템도 다시 DBMS를 구동하게 된다. 그러면서...
192.168.1.11 시스템의 DBMS에 접속은 되지만 query를 요청하면 "무슨 어쩌구 locked 되어 있다고"
하면서 query를 수행하지 못한다.
Master 노드가 아닌 Slave 노드를 죽였을 때는 이러한 문제가 없었다.
즉, Master노드를 죽였을 때 두 DB가 모두 Management 노드와 연결이 끊긴 걸로 나와있고 DB가 비정상적
이었다. (접속은 되나 ndbcluster 엔진의 테이블에 대해 쿼리가 실행되지 않았다.) 그래서 강제로 ndbd를
실행하여 정상적으로 구동되는데 3분의 시간이 소요되었다. T.T 뜨아~
**2\. MANAGEMENT 노드와 DATA 노드를 별도의 시스템으로 설정하였을 때
**Management 노드와 데이터 노드를 따로 별도의 시스템으로 설정하였다.
즉 데이터 노드 2대(192.168.1.1, 192.168.1.2), Management 노드 2대(192.168.1.3, 192.168.1.4)
이렇게 구성하였다.
\# ndb_mgm -e "Show"

Connected to Management Server at: 192.168.1.3:1186
Cluster Configuration
\---------------------
\[ndbd(NDB)\]     2 node(s)
id=3    @192.168.1.1  (Version: 5.0.45, Nodegroup: 0, Master)
id=4    @192.168.1.2  (Version: 5.0.45, Nodegroup: 0)
 
\[ndb_mgmd(MGM)\] 2 node(s)
id=1    @192.168.1.3  (Version: 5.0.45)
id=2    @192.168.1.4  (Version: 5.0.45)
 
\[mysqld(API)\]   2 node(s)
id=5    @192.168.1.1  (Version: 5.0.45)
id=6    @192.168.1.2  (Version: 5.0.45)

아래와 같이 7 가지의 failure를 발생시켰다.
case1) 192.168.1.1 Master 데이터 노드를 죽였을 때
: 192.168.1.2 가 Master 데이터 노드가 되면서 192.168.1.1의 DB는 이용할 수 없지만 192.168.1.2의 DB는
  이용 가능함.
case2) 192.168.1.2 Slave 데이터 노드를 죽였을 때
: 192.168.1.2 DB는 이용할 수 없지만 192.168.1.1의 DB는 이용 가능함.
case3) 192.168.1.3 Management 노드를 죽였을 때
: 192.168.1.4 Management 노드가 NDB 동기화를 수행하며 192.168.1.1, 192.168.1.2 데이터 노드 모두
  이용 가능함.
case4) 192.168.1.4 Management 노드를 죽였을 때
: 192.168.1.3 Management 노드가 NDB 동기화를 수행하며 192.168.1.1, 192.168.1.2 데이터 노드 모두
  이용 가능함.
case5) 192.168.1.1 Master 데이터 노드를 죽인 후에 192.168.1.3 Management 노드를 죽였을 때
: 192.168.1.2가 Master 데이터 노드가 된 후 192.168.1.2 DB만 이용 가능함.
case6) 192.168.1.3 Management 노드를 죽인 후에 192.168.1.1 Master 데이터 노드를 죽였을 때
: 192.168.1.2가 Master 데이터 노드가 된 후 192.168.1.2 DB만 이용 가능함.
case7) 192.168.1.1 Master 데이터 노드와 192.168.1.3 Management 노드를 동시에 죽였을 때
: 192.168.1.1, 192.168.1.2 두 데이터 노드 다 Management 노드와 연결이 안 된 상태가 되며...
  두 시스템의 DB를 사용 할 수 없다. 다시 ndbd 명령을 통해 구동시켜줘야 3분 이후에
  이용이 가능함. => 문제 발생
**3\. 결 론
**Management 노드와 Master 데이터 노드를 동시에 죽이면 동기화 DB를 사용 못하게 된다.
그러므로 Management 노드와 Master 데이터 노드를 별도의 시스템으로 따로 설정하는 것이
바람직하다.

<http://ryujeen.tistory.com/toolbar/popup/abuseReport/?entryId=75>
