---
source: http://ldcc.tistory.com/entry/DBUA%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-Oracle-Upgrade
---
## [DBUA를 이용한 Oracle Upgrade](http://ldcc.tistory.com/entry/DBUA%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-Oracle-Upgrade)

2008.05.06 18:43

[#DBUA](http://ldcc.tistory.com/tag/DBUA), [#ORA-20000](http://ldcc.tistory.com/tag/ORA-20000)

오라클 DBUA를 이용한 DBMS Upgrade에 대해 알아보겠습니다.
진행 프로세스는 아래와 같습니다.
기존 오라클 데이터베이스
 |- Change $ORACLE_HOME
 |- Install 10g Software
 |- Startup old Database
 |- Start DBUA
 |- Apply New Config
10g 오라클 데이터베이스 업그레이드 완료.
업그레이드 할 9.2.0 DB를 정지 한 후 .profile의 $ORACLE_HOME (#cd ~)을 새로운 홈 디렉토리로 변경.
#export ORACLE_HOME=/ora9/app/oracle/product/920
export ORACLE_HOME=/ora9/app/oracle/product/102
(예: 새로이 설치 할 10.2.0 DB의 홈 디렉토리로 변경 후 기존 디렉토리는 주석 처리)
진행 과정 중 Display 설정 오류가 뜬다면 xhost + hostname 명령어로 재설정,
noexec_user_stack 오류가 뜬다면 /etc/system 파일에 set noexec_user_stack=1 라인 추가 후 저장.
Oracle 10g 설치를 마친 후  기존 databas(9.2.0)에 접속하여 DB를 오픈 시킨 후 DBUA 작업을 진행 한다.
설치 완료 직후 DB 접속을 시도하면 접속할 수 없을 것이다. 홈 디렉토리가 새롭게 설치 될 디렉토리로
설정 되어 있기 때문 .profile 에서 홈 디렉토리를 기존 9.2.0으로 설정, DB Open 후 다시 디렉토리 변경 한다.
.profile의 설정을 반영하기 위해 Oracle user 계정을 재접속해야 한다.
ora9/app/oracle/product/102/bin 디렉토리에서 DBUA를 실행.
DBUA를 통해 업그레이드 될 Database 버전 및 구성 정보를 불러 온다.
실제 업그레이드 될 기존 DB를 선택 한 후 계속 진행.
진행 중 아래와 같은 오류 메세지와 함께 계속 진행 할 수 없었다.
While using the Database Upgrade Assistant (DBUA) to upgrade from 9.2.0.x or 10.1.0.x to 10.2.0.x, DBUA fails with the error: **"The upgrade of Orcalenull release database to Oracle Database 10g release 10.2.0.x is not supported by this Assistant."**
단순히 버전간의 패치 불가로 생각했으나 Oracle meta link 검색 결과
This issue can be caused by invalid components or invalid objects in the source database 임을 알게 됨.
해결 방법으로 아래와 같이 제시 되어 있음.

To implement the solution, please execute the following steps :
1\. Check whether all the components and objects in the source database are valid :

SQL> SELECT substr(comp_id,1,12) comp_id, status, substr(version,1,10) version,
substr(comp_name,1,40) comp_name FROM dba_registry ORDER BY 1;

SQL> SELECT substr(comp_id,1,12) comp_id, status, substr(version,1,10) version,
  2  substr(comp_name,1,40) comp_name FROM dba_registry ORDER BY 1;
COMP_ID                  STATUS      VERSION
\------------------------ ----------- --------------------
COMP_NAME
\--------------------------------------------------------------------------------
AMD                      INVALID     9.2.0.1.0
OLAP Catalog
APS                      LOADED      9.2.0.1.0
OLAP Analytic Workspace
CATALOG                  LOADING     9.2.0.1.0
Oracle9i Catalog Views

COMP_ID                  STATUS      VERSION
\------------------------ ----------- --------------------
COMP_NAME
\--------------------------------------------------------------------------------
CATJAVA                  VALID       9.2.0.1.0
Oracle9i Java Packages
CATPROC                  VALID       9.2.0.1.0
Oracle9i Packages and Types
CONTEXT                  VALID       9.2.0.1.0
Oracle Text

COMP_ID                  STATUS      VERSION
\------------------------ ----------- --------------------
COMP_NAME
\--------------------------------------------------------------------------------
JAVAVM                   VALID       9.2.0.1.0
JServer JAVA Virtual Machine
ODM                      LOADED      9.2.0.1.0
Oracle Data Mining
ORDIM                    LOADED      9.2.0.1.0
Oracle interMedia

COMP_ID                  STATUS      VERSION
\------------------------ ----------- --------------------
COMP_NAME
\--------------------------------------------------------------------------------
OWM                      VALID       9.2.0.1.0
Oracle Workspace Manager
SDO                      LOADED      9.2.0.1.0
Spatial
WK                       VALID       9.2.0.1.0
Oracle Ultra Search

COMP_ID                  STATUS      VERSION
\------------------------ ----------- --------------------
COMP_NAME
\--------------------------------------------------------------------------------
XDB                      VALID       9.2.0.1.0
Oracle XML Database
XML                      VALID       9.2.0.2.0
Oracle XDK for Java
XOQ                      LOADED      9.2.0.1.0
Oracle OLAP API

15 rows selected.

SQL> SELECT owner, count(\*), object_type FROM dba_objects WHERE status = 'INVALID'
GROUP BY owner, object_type;

SQL> SELECT owner, count(\*), object_type FROM dba_objects WHERE status = 'INVALID'
G  2  ROUP BY owner, object_type;
OWNER                            COUNT(\*) OBJECT_TYPE
\------------------------------ ---------- ------------------
HR                                      2 TRIGGER
HR                                      2 PROCEDURE
OE                                     27 TYPE
OE                                      5 VIEW
OE                                      3 TRIGGER
OE                                      3 TYPE BODY
PM                                      3 TYPE
ODM                                    42 TYPE
ODM                                    15 PACKAGE
ODM                                     1 TRIGGER
ODM                                     2 PROCEDURE
OWNER                            COUNT(\*) OBJECT_TYPE
\------------------------------ ---------- ------------------
ODM                                    12 PACKAGE BODY
SYS                                    83 TYPE
SYS                                     3 VIEW
SYS                                    15 PACKAGE
SYS                                     1 FUNCTION
SYS                                    10 PACKAGE BODY
XDB                                    65 TYPE
XDB                                     2 VIEW
XDB                                    10 PACKAGE
XDB                                     8 TRIGGER
XDB                                     2 FUNCTION
OWNER                            COUNT(\*) OBJECT_TYPE
\------------------------------ ---------- ------------------
XDB                                     6 OPERATOR
XDB                                     2 INDEXTYPE
XDB                                     2 PROCEDURE
XDB                                     2 TYPE BODY
XDB                                     5 XML SCHEMA
XDB                                    11 PACKAGE BODY
MDSYS                                   9 TYPE
MDSYS                                  12 VIEW
MDSYS                                   6 TRIGGER
MDSYS                                   1 TYPE BODY
MDSYS                                   3 PACKAGE BODY
OWNER                            COUNT(\*) OBJECT_TYPE
\------------------------------ ---------- ------------------
WKSYS                                  20 TYPE
WKSYS                                  27 VIEW
WKSYS                                  18 PACKAGE
WKSYS                                  23 TRIGGER
WKSYS                                   3 FUNCTION
WKSYS                                   3 PROCEDURE
WKSYS                                  16 PACKAGE BODY
QS_ADM                                  5 TYPE
QS_ADM                                  1 PACKAGE
QS_ADM                                  1 PACKAGE BODY
OLAPSYS                                 2 TYPE
OWNER                            COUNT(\*) OBJECT_TYPE
\------------------------------ ---------- ------------------
OLAPSYS                               123 VIEW
OLAPSYS                                32 PACKAGE
OLAPSYS                                31 TRIGGER
OLAPSYS                                33 PACKAGE BODY
48 rows selected.

2\. If any components or objects are invalid, re-run catpatch.sql and utlrp.sql :

SQL> startup migrate
SQL> spool patch.log
SQL> @?/rdbms/admin/catpatch.sql
SQL> spool off
SQL> shutdown immediate
SQL> startup
SQL> @?/rdbms/admin/utlrp.sql

SQL> startup migrate
ORACLE instance started.
Total System Global Area  404194512 bytes
Fixed Size                   730320 bytes
Variable Size             369098752 bytes
Database Buffers           33554432 bytes
Redo Buffers                 811008 bytes
Database mounted.
Database opened.
SQL> spool patch.log
SQL> @?/rdbms/admin/catpatch.sql
Comment created.
Comment created.
Comment created.
Comment created.
         ......
SQL> spool off
SQL> shutdown immediate
SQL> startup
SQL> @?/rdbms/admin/utlrp.sql

3\. After running catpatch.sql an utlrp.sql, verify again that the source database has all components valid and no invalid objects :

SQL> SELECT substr(comp_id,1,12) comp_id, status, substr(version,1,10) version,
substr (comp_name,1,40) comp_name FROM dba_registry ORDER BY 1;
SQL> SELECT owner, count(\*), object_type FROM dba_objects WHERE status = 'INVALID'
GROUP BY owner, object_type;
4\. If all the components and objects are now valid, try running DBUA again.
스크립트 실행 후에도 AMD invalid 뜸,
결국 9.2.0.7로 패치 후 다시 10.2.0.1 설치 - DBUA 실행 -

<http://ldcc.tistory.com/toolbar/popup/abuseReport/?entryId=37>

#### '[IT](http://ldcc.tistory.com/category/IT) > [Oracle](http://ldcc.tistory.com/category/IT/Oracle)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [Tablespace 공간이 부족할 때](http://ldcc.tistory.com/entry/Tablespace-%EA%B3%B5%EA%B0%84%EC%9D%B4-%EB%B6%80%EC%A1%B1%ED%95%A0-%EB%95%8C)  (0) | 2008.06.16 |
| [Oracle 에러 조치 사항](http://ldcc.tistory.com/entry/Oracle-%EC%97%90%EB%9F%AC-%EC%A1%B0%EC%B9%98-%EC%82%AC%ED%95%AD)  (0) | 2008.06.16 |
| [DBUA를 이용한 Oracle Upgrade](http://ldcc.tistory.com/entry/DBUA%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-Oracle-Upgrade)  (1) | 2008.05.06 |
| [oracle migration export and import](http://ldcc.tistory.com/entry/oracle-migration-export-and-import)  (0) | 2008.04.28 |
| [오라클 데이터베이스 백업/복구](http://ldcc.tistory.com/entry/%EC%98%A4%EB%9D%BC%ED%81%B4-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EB%B0%B1%EC%97%85%EB%B3%B5%EA%B5%AC)  (0) | 2008.04.25 |
| [uDPM을 이용한 튜닝](http://ldcc.tistory.com/entry/uDPM%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-%ED%8A%9C%EB%8B%9D)  (0) | 2008.04.23 |

NAME
PASSWORD
HOMEPAGE

SECRET

1. 지나가는선비 _2009.04.27 17:35 [신고](http://ldcc.tistory.com/toolbar/popup/abuseReport/?entryId=37&commentId=2106998)_
	
	마지막이 압권이네요.. 패치후 10그람 설치후 dbua 실행.. 잘보고 갑니다 꾸벅
	좋은글 써주셔서 감사합니다.
	
	[#](http://ldcc.tistory.com/37#comment2106998) [Delete](http://ldcc.tistory.com/entry/DBUA%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-Oracle-Upgrade#) [Reply](http://ldcc.tistory.com/entry/DBUA%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-Oracle-Upgrade#)
	

[PREV](http://ldcc.tistory.com/entry/Oracle-%EC%97%90%EB%9F%AC-%EC%A1%B0%EC%B9%98-%EC%82%AC%ED%95%AD) [1](http://ldcc.tistory.com/entry/%EB%B6%80%EB%8F%99%EC%82%B0-%ED%88%AC%EC%9E%90-%EC%88%98%EC%9D%B5%EB%A5%A0-%EA%B1%B0%EB%9E%98-%EC%A4%91-%EB%93%B1%EA%B8%B0-%EB%B3%80%EA%B2%BD-%EC%9E%84%EB%8C%80-%EA%B3%84%EC%95%BD-%EA%B4%80%EB%A6%AC-%EB%93%B1-%ED%95%9C%EB%B0%A9%EC%97%90-%ED%98%B8%EA%B0%B1%EB%85%B8%EB%85%B8)[572](http://ldcc.tistory.com/entry/Export-Import)[573](http://ldcc.tistory.com/entry/Analyzed)[574](http://ldcc.tistory.com/entry/Tablespace-%EA%B3%B5%EA%B0%84%EC%9D%B4-%EB%B6%80%EC%A1%B1%ED%95%A0-%EB%95%8C)[575](http://ldcc.tistory.com/entry/Oracle-%EC%97%90%EB%9F%AC-%EC%A1%B0%EC%B9%98-%EC%82%AC%ED%95%AD)[577](http://ldcc.tistory.com/entry/AIX-%EC%A0%90%EA%B2%80-%EB%AA%85%EB%A0%B9%EC%96%B4)[578](http://ldcc.tistory.com/entry/oracle-migration-export-and-import)[579](http://ldcc.tistory.com/entry/SPARC-SUN-%EC%8B%9C%EC%8A%A4%ED%85%9C%EC%9D%98-%ED%95%98%EB%93%9C%EC%9B%A8%EC%96%B4-%EC%A0%90%EA%B2%80%EB%B0%A9%EB%B2%95)[580](http://ldcc.tistory.com/entry/%EC%98%A4%EB%9D%BC%ED%81%B4-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EB%B0%B1%EC%97%85%EB%B3%B5%EA%B5%AC)[600](http://ldcc.tistory.com/entry/DBA-%EA%B0%80%EC%9D%B4%EB%93%9C) [NEXT](http://ldcc.tistory.com/entry/AIX-%EC%A0%90%EA%B2%80-%EB%AA%85%EB%A0%B9%EC%96%B4)

#### [+ Recent posts](http://ldcc.tistory.com/category)

-  [![[21CD3B3359776ED70FC045 1.png|218x210]] 부동산 투자 수익률, 거래 중..](http://ldcc.tistory.com/entry/%EB%B6%80%EB%8F%99%EC%82%B0-%ED%88%AC%EC%9E%90-%EC%88%98%EC%9D%B5%EB%A5%A0-%EA%B1%B0%EB%9E%98-%EC%A4%91-%EB%93%B1%EA%B8%B0-%EB%B3%80%EA%B2%BD-%EC%9E%84%EB%8C%80-%EA%B3%84%EC%95%BD-%EA%B4%80%EB%A6%AC-%EB%93%B1-%ED%95%9C%EB%B0%A9%EC%97%90-%ED%98%B8%EA%B0%B1%EB%85%B8%EB%85%B8)

-  [![[21040E335975D59C04531F 1.png|218x150]] 공무원연금 재직기간산정 및..](http://ldcc.tistory.com/entry/%EA%B3%B5%EB%AC%B4%EC%9B%90%EC%97%B0%EA%B8%88-%EC%9E%AC%EC%A7%81%EA%B8%B0%EA%B0%84%EC%82%B0%EC%A0%95-%EB%B0%8F-%EA%B8%B0%EC%97%AC%EA%B8%88-%EA%B8%B0%EC%A4%80-%EB%B0%8F-%ED%8F%89%EA%B7%A0%EC%86%8C%EB%93%9D%EC%9B%94%EC%95%A1-%EA%B3%84%EC%82%B0%EB%B2%95)
-  [![[261EEA335975CD8F256582 1.png|218x170]] 델(DELL) 해외 직구 제품 국내..](http://ldcc.tistory.com/entry/%EB%8D%B8DELL-%ED%95%B4%EC%99%B8-%EC%A7%81%EA%B5%AC-%EC%A0%9C%ED%92%88-%EA%B5%AD%EB%82%B4%EB%A1%9C-%EC%9B%8C%EB%9F%B0%ED%8B%B0-%EC%9D%B4%EC%A0%84-%EB%B0%A9%EB%B2%95)
-  [![[21AB0233597496F9075A7F 1.png|218x182]] 버스 도착시간 위치 실시간 확..](http://ldcc.tistory.com/entry/%EB%B2%84%EC%8A%A4-%EB%8F%84%EC%B0%A9%EC%8B%9C%EA%B0%84-%EC%9C%84%EC%B9%98-%EC%8B%A4%EC%8B%9C%EA%B0%84-%ED%99%95%EC%9D%B8-%EB%B0%A9%EB%B2%95-%EB%8B%A4%EC%9D%8C)

Powered by [Tistory](http://www.tistory.com/), Designed by [wallel](http://wallel.com/)
[Rss Feed](http://ldcc.tistory.com/rss) and [Twitter](https://www.twitter.com/), [Facebook](https://www.facebook.com/), [Youtube](https://www.youtube.com/), [Google+](https://plus.google.com/)
