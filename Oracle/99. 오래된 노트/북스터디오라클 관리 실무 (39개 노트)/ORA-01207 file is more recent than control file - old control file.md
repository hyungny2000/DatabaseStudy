---
source: http://dbaguide.tistory.com/26
---
**\* startup 할때 에러 ORA-01207: file is more recent than control file - old control file**

원인: 데이터 파일의 SCN이 컨트롤 파일의 것보다 큼. 잘못된 컨트롤 파일을 사용중
해결: 최신 컨트롤 파일을 찾아서 설정하거나, 컨트롤 파일을 새로 생성

**\>> BACKUP CONTROLFILE RECOVERY를 통해서 컨트롤파일을 생성**

**\>> 현재 인스턴스 상태 확인**

SQL> select status from v$instance;

STATUS

\------------

MOUNTED

**\>>  컨트롤 파일 생성 스크립트 생성**

SQL> alter database backup controlfile to trace as '/home/oracle/newcontrolfile.sql';

Database altered.

**\>> CHARACTER SET KO16MSWIN949 ;   밑에 부분 전부 제거**

**\>> Redo Logfile에 문제가 생겼으면 NORESETLOGS -> RESETLOGS로 변경**

SQL> !

\[oracle@localhost ~\]$ vi /home/oracle/newcontrolfile.sql

\[oracle@localhost ~\]$ exit

exit

**\>> 셧다운**

SQL> shutdown

ORA-01109: database not open

Database dismounted.

ORACLE instance shut down.

**\>> 스크립트 실행**

SQL> @/home/oracle/newcontrolfile

ORACLE instance started.

Total System Global Area  422670336 bytes

Fixed Size                  1365068 bytes

Variable Size             306187188 bytes

Database Buffers          109051904 bytes

Redo Buffers                6066176 bytes

Control file created.

**\>> 데이터베이스 오픈** 

**\* Redo Logfile에 문제가 생겼으면 resetlogs 아니면 noresetlogs**

SQL> alter database open resetlogs;

Database altered.

SQL> select status from v$instance;

STATUS

\------------

OPEN

ref - http://www.dba-oracle.com/t_ora_01207.htm

<http://creativecommons.org/licenses/by/4.0/deed.ko>

#### '[Oracle-Backup & Recovery](http://dbaguide.tistory.com/category/Oracle-Backup%20%26%20Recovery)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [Oracle DB 무정지 상태에서 복구 Clone DB를 사용한 exp/imp 복구](http://dbaguide.tistory.com/73)  (0) | 2015.04.23 |
| [컨트롤 파일 덤프 - 에디터로 볼 수 있도록](http://dbaguide.tistory.com/58)  (0) | 2015.04.17 |
| [Archive Log 모드로 변경하기, 압축 저장](http://dbaguide.tistory.com/51)  (0) | 2015.04.16 |
| [Log Miner 실습 - Update table 확인](http://dbaguide.tistory.com/44)  (0) | 2015.04.15 |
| [Log miner 실습 - drop table 정보 찾기](http://dbaguide.tistory.com/43)  (0) | 2015.04.15 |
| [ORA-01207: file is more recent than control file - old control file](http://dbaguide.tistory.com/26)  (0) | 2015.03.31 |
