---
source: http://blog.naver.com/mwwm2000/220231467606
---
**[백업 및 복구](https://m.blog.naver.com/PostList.nhn?blogId=mwwm2000&categoryNo=33&logCode=0&categoryName=%EB%B0%B1%EC%97%85+%EB%B0%8F+%EB%B3%B5%EA%B5%AC)**

### EXPDP백업 + NFS File system

[![[etc.JPG.jpg|35x35]]](https://m.blog.naver.com/PostList.nhn?blogId=mwwm2000)
[**mwwm2000**](https://m.blog.naver.com/PostList.nhn?blogId=mwwm2000)

2015\. 1. 6. 14:51

[이웃추가](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=220231467606&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

**<문제>** NFS File system 에서의 oracle expdp를 활용한 백업시 ora-27054 에러가 발생한다.

\[oracle@ccu_oracle ~\]$ sh expdp.sh

Export: Release 10.2.0.1.0 - 64bit Production on Tuesday, 06 January, 2015 12:19:02

Copyright (c) 2003, 2005, Oracle.  All rights reserved.

Connected to: Oracle Database 10g Enterprise Edition Release 10.2.0.1.0 - 64bit Production
With the Partitioning, OLAP and Data Mining options
ORA-39001: invalid argument value
ORA-39000: bad dump file specification
ORA-31641: unable to create dump file "/nfs_mount/test_tbl2.dmp"
ORA-27054: NFS file system where the file is created or resides is not mounted with correct options
Additional information: 3

**<해결>** mount 시 옵션을 사용한다. (hard, rsize, wsize)

           mount -t nfs -o **hard,rsize=32768,wsize=32768** 192.168.68.129:/nfs_share /nfs_mount

<테스트예제: centO/S, oracle( 10.2.0.1.0 )>

\--디렉토리 생성

\[root@ccu_oracle ~\]# mkdir /nfs_share /nfs_mount

\--nfs관련 유틸 설치확인
\[root@ccu_oracle ~\]# rpm -qa | grep nfs
\[root@ccu_oracle ~\]# rpm -qa | grep portmap

\--없으면 설치한다.
\[root@ccu_oracle ~\]# yum install nfs-utils
\[root@ccu_oracle ~\]# yum install portmap

\--vi로 /etc/exports 파일을 열어 공유하려는 디렉토리와 접근하려는 서버 설정을 해줍니다.
\--(\*)는 누구나 접근가능. rw는 읽기/쓰기 권한을 의미. sync는 동기화를 의미
\--특정 유저만 접근하게 한다면, 별표 부분에 아이피를 기재함.

\[root@ccu_oracle ~\]# vi /etc/exports
/nfs_share \*(rw,sync)

\--nfs관련서비스 시작함.

\[root@ccu_oracle ~\]# service portmap restart
\[root@ccu_oracle ~\]# service nfs restart

\--프로세스 확인
\[root@ccu_oracle ~\]# rpcinfo -p

\--export file system을 restart한다는 의미

\[root@ccu_oracle ~\]# exportfs -ra

\--mount시 nolock옵션을 이용할때는 nfslock데몬을 실행한후 사용해야함
\[root@ccu_oracle ~\]# service nfslock start

\--mount 하는 쉘 등록(default : 옵션없음)

\[root@ccu_oracle ~\]# vi mount.sh

chown -R oracle.dba /nfs_share
chmod 777 /nfs_share

umount 192.168.68.129:/nfs_share
mount -t nfs  192.168.68.129:/nfs_share /nfs_mount

\[root@ccu_oracle ~\]# sh mount.sh

**참고로. EXP 사용시에는 에러가 발생하지 않는다.**

\[oracle@ccu_oracle ~\]$ cat exp2.sh
exp [test/test@test_orcl](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=220231467606&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2Fmailto:test/test@test_orcl) file=/nfs_mount/test_tbl.dmp tables=test_tbl log=test_tbl.log direct=y

\[oracle@ccu_oracle ~\]$ sh exp2.sh

Export: Re, ase 10.2.0.1.0 - Production on Tue Jan 6 14:31:59 2015

Copyright (c) 1982, 2005, Oracle.  All rights reserved.

Connected to: Oracle Database 10g Enterprise Edition Release 10.2.0.1.0 - 64bit Production
With the Partitioning, OLAP and Data Mining options
Export done in US7ASCII character set and AL16UTF16 NCHAR character set
server uses AL32UTF8 character set (possible charset conversion)

About to export specified tables via Direct Path ...
Table TEST_TBL will be exported in conventional path.
. . exporting table                       TEST_TBL         29 rows exported
Export terminated successfully without warnings.

**하지만. EXPDP 사용시에는 에러가 발생한다.**

\--유저생성 및 권한

SQL> create user test identified by test; SQL> grant connect, resource to test;

​

\--테이블 및 데이터 생성

SQL> conn test/test

SQL> create table test_tbl (n1 varchar(10), n2 long, n3 clob);

SQL> insert into test_tbl values('aaaaa','bbbbb','ccccc');

1 row created.

​

\--oracle expdp용 디렉토리 생성

SQL> create or replace directory test_dir2 as '/nfs_mount';
SQL> grant read, write on directory test_dir2 to test;

SQL> select \* from dba_directories;

OWNER                          DIRECTORY_NAME          DIRECTORY_PATH
\-------------------- --------------------------- ------------------------------
SYS                               TEST_DIR2                        /nfs_mount
 

\[oracle@ccu_oracle ~\]$ cat expdp.sh
#expdp test/test NETWORK_LINK=remote_db_link  directory=test_dir dumpfile=test_tbl.dmp  logfile=test_tbl.log
expdp test/test directory=test_dir2 dumpfile=test_tbl2.dmp  logfile=test_tbl.log

\[oracle@ccu_oracle ~\]$ sh expdp.sh

Export: Release 10.2.0.1.0 - 64bit Production on Tuesday, 06 January, 2015 14:42:58

Copyright (c) 2003, 2005, Oracle.  All rights reserved.

Connected to: Oracle Database 10g Enterprise Edition Release 10.2.0.1.0 - 64bit Production
With the Partitioning, OLAP and Data Mining options
ORA-39001: invalid argument value
ORA-39000: bad dump file specification
ORA-31641: unable to create dump file "/nfs_mount/test_tbl2.dmp"
ORA-27054: NFS file system where the file is created or resides is not mounted with correct options
Additional information: 3

**mount옵션을 아래와 같이 변경하면 EXPDP 사용시에도 에러가 발생하지 않는다.**

\[root@ccu_oracle ~\]# vi mount.sh

chown -R oracle.dba /nfs_share
chmod 777 /nfs_share

umount 192.168.68.129:/nfs_share
mount -t nfs -o hard,rsize=32768,wsize=32768 192.168.68.129:/nfs_share /nfs_mount

\[oracle@ccu_oracle ~\]$ sh expdp.sh

Export: Release 10.2.0.1.0 - 64bit Production on Tuesday, 06 January, 2015 14:32:38

Copyright (c) 2003, 2005, Oracle.  All rights reserved.

Connected to: Oracle Database 10g Enterprise Edition Release 10.2.0.1.0 - 64bit Production
With the Partitioning, OLAP and Data Mining options
Starting "TEST"."SYS_EXPORT_SCHEMA_01":  test/\*\*\*\*\*\*\*\* directory=test_dir2 dumpfile=test_tbl2.dmp logfile=test_tbl.log
Estimate in progress using BLOCKS method...
Processing object type SCHEMA_EXPORT/TABLE/TABLE_DATA
Total estimation using BLOCKS method: 128 KB
Processing object type SCHEMA_EXPORT/PRE_SCHEMA/PROCACT_SCHEMA
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Processing object type SCHEMA_EXPORT/TABLE/INDEX/INDEX
Processing object type SCHEMA_EXPORT/TABLE/CONSTRAINT/CONSTRAINT
Processing object type SCHEMA_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS
Processing object type SCHEMA_EXPORT/TABLE/COMMENT
. . exported "TEST"."TEST_TBL"                           7.812 KB      29 rows
Master table "TEST"."SYS_EXPORT_SCHEMA_01" successfully loaded/unloaded
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Dump file set for TEST.SYS_EXPORT_SCHEMA_01 is:
  /nfs_mount/test_tbl2.dmp
Job "TEST"."SYS_EXPORT_SCHEMA_01" successfully completed at 14:32:49

<기타옵션 사용예>

mount -t nfs -o rw,bg,hard,noac,nointr,rsize=32768,wsize=32768,proto=tcp,vers=3,timeo=600,lock 192.168.68.129:/nfs_share /nfs_mount

[_0_](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=220231467606&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

[댓글 _0_](https://m.blog.naver.com/CommentList.nhn?blogId=mwwm2000&logNo=220231467606) 

[![[etc.JPG.jpg|48x48]]
**mwwm2000**

처음부터 아무것도 없던것처럼..그렇게 열정적으로](https://m.blog.naver.com/mwwm2000)
[이웃추가](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=220231467606&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

## [이 블로그  **백업 및 복구** 의 다른 글](https://m.blog.naver.com/PostList.nhn?blogId=mwwm2000&categoryNo=33&logCode=0)

- [EXPDP백업 + NFS File system
	2015. 1. 6.](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=220231467606)
- [expdp 원격지(remote)데이터 로컬(local)로 가져오기
	2013. 5. 15.](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=20187683455)

## [이 블로그  인기글](https://m.blog.naver.com/PostList.nhn?blogId=mwwm2000)

- [expdp 원격지(remote)데이터 로컬(local)로 가져오기
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=20187683455&targetKeyword=&targetRecommendationCode=1)
- [AIX 시간 설정 및 동기화
	
	_1_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=20095225471&targetKeyword=&targetRecommendationCode=1)
- [pgpool 설치 및 구성 on Centos
	
	_0_
	
	댓글 2](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=20124070184&targetKeyword=&targetRecommendationCode=1)
- [테라 데이터 명령어
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=20141462731&targetKeyword=&targetRecommendationCode=1)
- [오라클 기본명령어 사용예제
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=20092550329&targetKeyword=&targetRecommendationCode=1)

- [select dbms_metadata.get_ddl('TABLE','EMP','SCOTT') from dual;
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=20097204351&targetKeyword=&targetRecommendationCode=1)
- [index rebuild on composite partition (sub-partition)
	
	_1_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=20118666445&targetKeyword=&targetRecommendationCode=1)
- [AIX_명령어 재실행
	댓글 1](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=20047513782&targetKeyword=&targetRecommendationCode=1)
- [DB2LOOK
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=20047729988&targetKeyword=&targetRecommendationCode=1)

_이전_ [_다음_](https://m.blog.naver.com/PostView.nhn?blogId=mwwm2000&logNo=220231467606&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)
