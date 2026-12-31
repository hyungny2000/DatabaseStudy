**동적 서비스 방식 리스너 생성** 

**LISTENER.ORA 생성**

$ORACLE_HOME/network/admin/listener.ora

SID_LIST_L01 =
  (SID_LIST =
    (SID_DESC =
      (GLOBAL_DBNAME = orcl)
      (ORACLE_HOME = /u01/app/oracle/product/11.2.0/dbhome_1)
      (SID_NAME = orcl)
    )
  )

L01=
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.56.101)(PORT = 1746))
  )

LISTENER =
  (DESCRIPTION_LIST =
    (DESCRIPTION =
      (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.56.101 )(PORT = 1522))
    )
  )

ADR_BASE_LISTENER = /u01/app/oracle

**로컬 리스너 생성**

**첫 번째 방법**

$ORACLE_HOME/network/admin/tnsnames.ora

t01=(ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.56.101 )(PORT = 1522))

**두 번째 방법**

alter system set local_listener='(ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.56.101 )(PORT = 1522))';

**로컬 리스너 사용 설정**

alter system set local_listener='t01';

alter system register;

**TNSNAME.ORA 생성**

클라이언트 측의 $ORACLE_HOME/network/admin/tnsnames.ora

T01 =
  (DESCRIPTION =
    (ADDRESS_LIST =
      (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.56.101)(PORT = 1746))
    )
    (CONNECT_DATA =
      (SERVICE_NAME = orcl)
    )
  )

ORCL =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST =192.168.56.101 )(PORT = 1522))
    (CONNECT_DATA =
      (SERVER = SHARED) -- SHARED SERVER로 설정하면 이렇게 설정해도 된다.
      (SERVICE_NAME = orcl)
    )
  )

**SQLNET.ORA 설정**

**OS인증방식을 사용 못하도록 설정**

$ORACLE_HOME/network/admin/sqlnet.ora
SQLNET.AUTHENTICATION_SERVICES= (NONE)
 
NAMES.DIRECTORY_PATH= (EZCONNECT,TNSNAMES)

**특정한 IP만 접근, 나머지는 모두 접근 거부**

tcp.validnode_checking=yes
tcp.invited_nodes=(192.168.56.1, 192.168.56.2)  --꼭 ,로 구분되며 ,가 사에에 없으면 뒤에있는 모든 IP는 연결 거부 ( ORA-12537 )된다. 
$ lsnrctl reload 

**특정한 IP만 접근 거부, 나머지는 모두 접근 가능**

tcp.validnode_checking=yes
tcp.excluded_nodes=(192.168.56.3, 192.168.56.4)

**혼합**
tcp.validnode_checking=yes
tcp.invited_nodes=(192.168.56.1, 192.168.56.2)
tcp.excluded_nodes=(192.168.56.3, 192.168.56.4)

**Shared Server 설정방법**

**서버에서의 DISPATCHER 설정**

alter system set dispatchers = "(protocol=tcp)(dispatchers=2)"

alter system set max_dispatchers = 10;

**서버에서의 Server Process 설정**

alter system set shared_servers=2;

alter system set max_shared_servers=10;

**클라이언트에서의 tnsname 설정**

tnsnames.ora

ORCL_S =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST =192.168.56.101 )(PORT = 1522))
    (CONNECT_DATA =
      (SERVICE_NAME = orcl)
    )
  )
  \-- SHARED SERVER 설정할 때에는 SERVER 항목은 생략 가능하다.

ORCL_S1 =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST =192.168.56.101 )(PORT = 1522))
    (CONNECT_DATA =
      (SERVER = SHARED) -- SHARED SERVER로 설정하면 이렇게 설정해도 된다.
      (SERVICE_NAME = orcl)
    )
  )

**세션 별 접속 모드 확인 방법**

SQL> select sid, username, server from v$session where username = 'HR';
       SID USERNAME                       SERVER
\---------- ------------------------------ ---------
        27 HR                             NONE
       140 HR                             DEDICATED

\- SERVER : NONE이면 Shared Server 환경을 의미한다.

RAC 환경에서의 listener 생성

1) srvctl로 listener 생성
    - srvctl add listener -l LSNR_RACSRC -p 1551
    - show parameter local 로 조회하여 LSNR_RACSRC로 보이는 LOCAL LISTENER가 있는지 확인
      각 노드마다 만들어야 한다.
      alter system set local_listener='(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.0.141)(PORT=1551))' scope=both;
    - srvctl start listener -l LSNR_RACSRC

**DBLINK 생성**

**DBLINK 제작**
CREATE DATABASE LINK orcl_hr
CONNECT TO HR IDENTIFIED BY hr 
USING 'orcl';
\- 접속 대상 객체의 소유자 계정(아이디, 비밀번호)을 기재해야 함
\- USING 절 뒤에는 TNSNAME을 입력한다. TNSNAME의 HOST, PORT, PROTOCOL, SID 정보로 찾아간다.

**PUBLIC DBLINK 제작 - DBA권한**
CREATE PUBLIC DATABASE LINK orcl_hr
CONNECT TO hr identified by hr
USING 'orcl';

**DBLink 테이블에 대해 Synonym 생성**

**CREATE PUBLIC SYNONYM** orcl_dept FOR departments@orcl_hr;
