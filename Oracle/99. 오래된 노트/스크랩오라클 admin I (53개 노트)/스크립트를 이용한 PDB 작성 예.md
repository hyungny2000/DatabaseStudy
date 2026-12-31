---
source: http://blog.naver.com/dibidibijp/150180820961
---
스크립트를 이용한 PDB 작성 예

saturn.sql의 마지막 3줄이 PDB를 작성하는 스크립트 였다...  

PDBCreation.sql

plug_atlas.sql

postPDBCreation_atlas.sql

그런데 내용을 보니  plug_atlas.sql 이외에는 쓸데없는 스크립트이다.. (알맹이가 없는 스크립트, 즉, 실행안시켜도 되는 스크립트이다)

plug_atlas.sql의 내용분석과 추가로 janus란 PDB를 만들어 본다...

1\. PDB작성용 스크립트 분석

현재 plug_atlas.sql의 내용은 아래와 같다.

|     |     |     |
| --- | --- | --- |
|     | \[oracle@ora12c01 scripts\]$ **cat plug_atlas.sql** |     |
|     | SET VERIFY OFF |     |
|     | connect "SYS"/"&&sysPassword" as SYSDBA |     |
|     | set echo on |     |
|     | spool /opt/oracle/oraclebase/admin/saturn/scripts/plugDatabase.log append |     |
|     | select  'database_running' from dual; |     |
|     | spool /opt/oracle/oraclebase/admin/saturn/scripts/plugDatabase.log append | <- 불필요.. |
|     | startup ; | <- 불필요.. 이미 DB기둥중 |
|     | host mkdir -p /DB/datafiles/saturn/atlas; | <- 데이타화일이 저장될 곳 |
|     | CREATE PLUGGABLE DATABASE atlas ADMIN USER PDBADMIN IDENTIFIED BY "\*\*\*\*\*\*\*\*" ROLES=(CONNECT)  file_name_convert=('/DB/datafiles/saturn/pdbseed','/DB/datafiles/saturn/atlas'); | <- PDB 생성부 |
|     | alter pluggable database atlas open; |     |
|     | alter system register; | <- 불필요.. 리스너에 서비스 등록 |
|     | alter session set container =atlas; |     |
|     | CREATE SMALLFILE TABLESPACE "USERS" LOGGING  DATAFILE '/DB/datafiles/saturn/atlas/atlas_users01.dbf' SIZE 5M REUSE AUTOEXTEND ON NEXT  1280K MAXSIZE UNLIMITED  EXTENT MANAGEMENT LOCAL SEGMENT SPACE MANAGEMENT  AUTO; | <- 표영역 추가 |
|     | ALTER DATABASE DEFAULT TABLESPACE "USERS"; | <- 디폴트 표영역 추가 |
|     | \[oracle@ora12c01 scripts\]$ |     |

여러 라인에 걸쳐 명령어가 써져 있지만 제일 중요한 명령어는 중간에 빨간색으로 표시하고 밑줄친 명령어 부분이다..(중간의 \*\*\*\*는 PDBADMIN유저의 접속비밀번호에 해당한다... 매너상 \*로 처리) 불필요한 부분도 있다...

중요한 부분을 정리하자면

 1. CDB의 SYSDBA로 로그인 하여 작업해야 하고 CDB가 기동되어 있어야 한다..

 2. 데이타 화일이 저장될 장소를 미리 확보해야 한다. (이 스크립터는 /DB/datafiles/saturn/atlas 라는 디렉토리에 저장)

 3. PDB생성시 관리자 유저(PDBADMIN)를 하나 만들어야 하고(필수인지 아닌지는 잘...) 씨앗(seed)에서 데이타 화일을 카피해 온다.

 4. PDB생성 후에는 데이타화일이 열리지 않으므로 열어(open)해 주어야 한다

 5. SYSDBA유저는 콘테이너를 바꿔주는 (alter system set container... ) 명령어로 해당 PDB에 접속한다.

 6. PDB별로 표영역을 만들 수 있다.(create smallfile tablespace ... )

이미 PDB는 만들어져 있으므로 (saturn.sh실행시 전부 만들므로) 각 디렉토리에 무슨 내용이 저장되어 있는지 확인해 보자면..

|     |     |     |
| --- | --- | --- |
|     | \[oracle@ora12c01 ~\]$ |     |
|     | \[oracle@ora12c01 ~\]$ **id** |     |
|     | uid=60101(oracle) gid=601(oinstall) groups=601(oinstall),602(dba),603(backupdba),604(oper),605(dgdba),606(kmdba) |     |
|     | \[oracle@ora12c01 ~\]$ |     |
|     | \[oracle@ora12c01 ~\]$ **cd /DB/datafiles/saturn** |     |
|     | \[oracle@ora12c01 saturn\]$ **pwd** |     |
|     | /DB/datafiles/saturn |     |
|     | \[oracle@ora12c01 saturn\]$ |     |
|     | \[oracle@ora12c01 saturn\]$ **ls -l** |     |
|     | 합계 1844112 |     |
|     | drwxr-xr-x 2 oracle oinstall      4096 2013-12-07 17:30 atlas | <- PDB atlas용 디렉토리 |
|     | \-rw-r----- 1 oracle oinstall  17973248 2013-12-07 19:48 control01.ctl |     |
|     | \-rw-r----- 1 oracle oinstall  17973248 2013-12-07 19:48 control02.ctl |     |
|     | drwxr-x--- 2 oracle oinstall      4096 2013-12-07 17:11 pdbseed | <- PDB 씨앗용 디렉토리 |
|     | \-rw-r----- 1 oracle oinstall 576724992 2013-12-07 19:46 sysaux01.dbf |     |
|     | \-rw-r----- 1 oracle oinstall 734011392 2013-12-07 19:46 system01.dbf |     |
|     | \-rw-r----- 1 oracle oinstall  20979712 2013-12-07 19:21 temp01.dbf |     |
|     | \-rw-r----- 1 oracle oinstall 534781952 2013-12-07 19:46 undotbs01.dbf |     |
|     | \-rw-r----- 1 oracle oinstall   5251072 2013-12-07 17:30 users01.dbf |     |
|     | \[oracle@ora12c01 saturn\]$ |     |
|     |     |     |

CDB용 제어화일들(control file)과 데이타 화일들을 볼 수 있고 PDB용 디렉토리를 볼 수 있다..

pdbseed디렉토리를 보면

|     |     |     |
| --- | --- | --- |
|     | \[oracle@ora12c01 saturn\]$ **cd pdbseed** |     |
|     | \[oracle@ora12c01 pdbseed\]$ |     |
|     | \[oracle@ora12c01 pdbseed\]$ **pwd** |     |
|     | /DB/datafiles/saturn/pdbseed |     |
|     | \[oracle@ora12c01 pdbseed\]$ |     |
|     | \[oracle@ora12c01 pdbseed\]$ **ls -l** |     |
|     | 합계 385468 |     |
|     | \-rw-r----- 1 oracle oinstall 173023232 2013-12-07 17:30 sysaux01.dbf | <- 보조시스템용 표영역 |
|     | \-rw-r----- 1 oracle oinstall 220209152 2013-12-07 17:30 system01.dbf | <- 시스템용 표영역 |
|     | \-rw-r----- 1 oracle oinstall  20979712 2013-12-07 17:29 temp01.dbf | <- 템프용 표영역 |
|     | \[oracle@ora12c01 pdbseed\]$ |     |

3개의 표영역(tablespace)을 씨앗으로 제공한다... 추가할 수 있는지는 잘 모르겠다..

PDB atlas의 디렉토리를 보면

|     |     |     |
| --- | --- | --- |
|     | \[oracle@ora12c01 saturn\]$ **cd atlas** |     |
|     | \[oracle@ora12c01 atlas\]$ |     |
|     | \[oracle@ora12c01 atlas\]$ **pwd** |     |
|     | /DB/datafiles/saturn/atlas |     |
|     | \[oracle@ora12c01 atlas\]$ |     |
|     | \[oracle@ora12c01 atlas\]$ **ls -l** |     |
|     | 합계 389256 |     |
|     | \-rw-r----- 1 oracle oinstall   5251072 2013-12-07 17:35 atlas_users01.dbf | <- 추가작성된 user표영역 |
|     | \-rw-r----- 1 oracle oinstall 173023232 2013-12-07 17:35 sysaux01.dbf | <- 보조시스템용 표영역 |
|     | \-rw-r----- 1 oracle oinstall 220209152 2013-12-07 19:32 system01.dbf | <- 시스템용 표영역 |
|     | \-rw-r----- 1 oracle oinstall  20979712 2013-12-07 17:30 temp01.dbf | <- 템프용 표영역 |
|     | \[oracle@ora12c01 atlas\]$ |     |

정리하자면

  1. 제어화일(control file), 리두(redo)로그, 언두표영역(undo tablespacee)은 CDB내에서 공유한다..

  2. 일반 표영역(tablespace)은 PDB별 전용으로 만들고 운영한다.. 또한 템프표영역(temp tablespace)도 전용이다.. 

  3. 시스템 표영역(system tablespace)과 보조 시스템 표영역(sysaux tablespace)은 일부는 공유되고 일부는 전용이다..

     -> CDB용도 있고 PDB용도 있는데 PDB용 화일 사이즈가 작다...(사실 메뉴얼에 보면 일부 공유한다고 적혀있다) 

2\. PDB janus 추가 생성

plug_atlas.sql를 수정해서(atlas를 janus로만 바꾸면 된다) PDB를 만들어 본다..

|     |     |     |
| --- | --- | --- |
|     | \[oracle@ora12c01 scripts\]$ **cat plug_janus.sql** |     |
|     | SET VERIFY OFF |     |
|     | connect "SYS"/"&&sysPassword" as SYSDBA |     |
|     | set echo on |     |
|     | spool /opt/oracle/oraclebase/admin/saturn/scripts/plugDatabase.log append |     |
|     | select  'database_running' from dual; |     |
|     | host mkdir -p /DB/datafiles/saturn/janus; |     |
|     | CREATE PLUGGABLE DATABASE janus ADMIN USER PDBADMIN IDENTIFIED BY "\*\*\*\*\*\*\*\*" ROLES=(CONNECT)  file_name_convert=('/DB/datafiles/saturn/pdbseed','/DB/datafiles/saturn/janus'); | <- PDB janus생성부 |
|     | alter pluggable database janus open; |     |
|     | alter session set container =janus; |     |
|     | CREATE SMALLFILE TABLESPACE "USERS" LOGGING  DATAFILE '/DB/datafiles/saturn/janus/janus_users01.dbf' SIZE 5M REUSE AUTOEXTEND ON NEXT  1280K MAXSIZE UNLIMITED  EXTENT MANAGEMENT LOCAL SEGMENT SPACE MANAGEMENT  AUTO; |     |
|     | ALTER DATABASE DEFAULT TABLESPACE "USERS"; |     |
|     | spool off |     |
|     | \[oracle@ora12c01 scripts\]$ |     |
|     | \[oracle@ora12c01 scripts\]$ |     |
|     | \[oracle@ora12c01 scripts\]$ **export ORACLE_SID=saturn** | <- ORACLE_SID를 반드시 세팅 |
|     | \[oracle@ora12c01 scripts\]$ **sqlplus /nolog** |     |
|     |     |     |
|     | SQL\*Plus: Release 12.1.0.1.0 Production on 토 12월 7 20:24:23 2013 |     |
|     |     |     |
|     | Copyright (c) 1982, 2013, Oracle.  All rights reserved. |     |
|     |     |     |
|     | SQL> **@plug_janus.sql** | <- 스크립트 실행 |
|     | syspassword의 값을 입력하십시오: \*\*\*\*\*\* |     |
|     | 연결되었습니다. |     |
|     | SQL> spool /opt/oracle/oraclebase/admin/saturn/scripts/plugDatabase.log append |     |
|     | SQL> select     'database_running' from dual; |     |
|     |     |     |
|     | 'DATABASE_RUNNING' |     |
|     | \------------------------------------------------ |     |
|     | database_running |     |
|     |     |     |
|     | SQL> host mkdir -p /DB/datafiles/saturn/janus; |     |
|     |     |     |
|     | SQL> CREATE PLUGGABLE DATABASE janus ADMIN USER PDBADMIN IDENTIFIED BY "\*\*\*\*\*\*\*\*" ROLES=(CONNECT)  file_name_convert=('/DB/datafiles/saturn/pdbseed', |     |
|     | 2  '/DB/datafiles/saturn/janus'); |     |
|     |     |     |
|     | 플러그인할 수 있는 데이터베이스가 생성되었습니다. |     |
|     |     |     |
|     | SQL> alter pluggable database janus open; |     |
|     |     |     |
|     | 플러그인할 수 있는 데이터베이스가 변경되었습니다. |     |
|     |     |     |
|     | SQL> alter session set container =janus; |     |
|     |     |     |
|     | 세션이 변경되었습니다. |     |
|     |     |     |
|     | SQL> CREATE SMALLFILE TABLESPACE "USERS" LOGGING  DATAFILE '/DB/datafiles/saturn/janus/janus_users01.dbf' SIZE 5M REUSE AUTOEXTEND ON NEXT  1280K MAXSIZE UNLIMITED    EXTENT MANAGEMENT LOCAL SEGMENT SPACE MANAGEMENT  AUTO; |     |
|     |     |     |
|     | 테이블스페이스가 생성되었습니다. |     |
|     |     |     |
|     | SQL> ALTER DATABASE DEFAULT TABLESPACE "USERS"; |     |
|     |     |     |
|     | 데이타베이스가 변경되었습니다. |     |
|     |     |     |
|     | SQL> spool off |     |
|     | SQL> |     |
|     | SQL> **exit** | <- SQL\*Plus 종료 |
|     | Oracle Database 12c Enterprise Edition Release 12.1.0.1.0 - 64bit Production |     |
|     | With the Partitioning, OLAP, Advanced Analytics and Real Application Testing options에서 분리되었습니다. |     |
|     | \[oracle@ora12c01 scripts\]$ |     |
|     | \[oracle@ora12c01 scripts\]$ |     |
|     | \[oracle@ora12c01 scripts\]$ **ls -l /DB/datafiles/saturn/janus** |     |
|     | 합계 389264 |     |
|     | \-rw-r----- 1 oracle oinstall   5251072 2013-12-07 20:24 janus_users01.dbf |     |
|     | \-rw-r----- 1 oracle oinstall 173023232 2013-12-07 20:24 sysaux01.dbf |     |
|     | \-rw-r----- 1 oracle oinstall 220209152 2013-12-07 20:24 system01.dbf |     |
|     | \-rw-r----- 1 oracle oinstall  20979712 2013-12-07 20:24 temp01.dbf |     |
|     | \[oracle@ora12c01 scripts\]$ |     |
|     |     |     |

이렇게 해서 CDB안에 atlas와 janus란 PDB를 2개 생성하였다...
