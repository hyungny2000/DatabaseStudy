Diskgroup에 LUN 붙이기 작업, 이관 관련 네이밍 룰

\- diskgroup의 FREE_MB가 모자라는 경우가 발생할 때 LUN을 Add하여 Free공간을 늘릴 수 있다.

\- LUN : 테이블스페이스 여유공간을 확보하기 위해 Data File을 Add한다면
        Diskgroup의 여유공간을 확보하기 위해 붙이는 파일을 LUN이라고 한다. 하드디스크라고 생각하면 된다.
        플랫폼 팀에서 1개의 LUN을 400GB 단위로 만들어서 할당을 받는데, BillDB BMIG_UDATA 기준으로 59개의 LUN이 붙어있다. 

1\. DG의 Free공간 조회
\- Free_MB가 적을 경우 테이블스페이스의 data file 추가작업 중 에러가 발생한다.
\- 해당 DG에 LUN을 추가하여 공간을 확보한다. 테이블스페이스에 Data File을 덧붙여 여유를 확보하는 것과 같은 이치이다.

2\. 사용가능한 LUN 찾기
\- select \* from v$asm_disk;
\- Header_Status 컬럼 : LUN이 사용되고 있는 상태를 나타낸다.
  - MEMBER : 어느 DG에 속해있다는 의미의 Member이다. ADD 작업에 사용할 수 없다.
  - CANDIDATE : '후보'란 뜻으로, ADD 작업에 사용할 수 있는 LUN을 말한다.
  - FORMER : 다른 DG에 속해있었으나 현재는 사용하지 않는 상태로, ADD작업에 사용할 수 있다.
\- select \* from v$asm_disk where header_status = 'CANDIDATE';로 사용가능한 LUN을 찾는다.
\- PATH 컬럼 : LUN의 물리적인 절대경로를 표시한다. ADD작업 시 필요하므로 복사해두도록 한다.

3\. DG에 LUN 추가하기
\- su - grid : grid계정으로 로그인
\- sqlplus / as sysdba
\- alter diskgroup BMIG_UDATA ADD DISK '/dev/rdsk/c0t60060E8007DD68000030DD6800002168d0s1' REBALANCE POWER 8;
\- ADD DISK 뒤에 V$ASM_DISK.PATH컬럼의 값을 입력해 준다. REBALANCE POWER 8은 고정이라고 생각하면 된다. 8보다 높게 해도 성능상 차이는 없다.
\- 이 쿼리를 돌린 후 30초가 지나면 ADD DISK 작업이 진행중이더라도 테이블스페이스의 DATAFILE 추가작업을 진행해도 무방하다고 한다.

4\. ADD DISK작업 모니터링
\- SELECT \* FROM V$ASM_OPERATION;
\- ADD DISK 중 발생하는 REBALANCING, COMPRESS 작업을 모니터링할 수 있다.

5\. 딕셔너리 뷰를 까먹었을 때 검색방법
\- SELECT \* FROM DICT WHERE TABLE_NAME LIKE '%ASM%';

6\. 프로젝트 관련 네이밍룰

login as: oracle
Using keyboard-interactive authentication.
Password:
Last login: Fri Nov 25 15:32:48 2016 from 10.222.111.2
Oracle Corporation      SunOS 5.11      11.3    June 2016

                Product          Characterset
                =============================
                1. BILLDB1        KO16MSWIN949  -- 튜닝하시는 분들이 사용하는 DB인스턴스
                2. MIGBILL1       KO16MSWIN949  -- migration 작업용 DB인스턴스는 MIG란 첨두어가 붙는다.

Select >
2
selected MIGBILL1
\[oracle:prd2billdb01:MIGBILL1|$ /export/home/oracle\] ss

SQL\*Plus: Release 12.1.0.2.0 Production on Fri Nov 25 16:15:43 2016

Copyright (c) 1982, 2014, Oracle.  All rights reserved.

Connected to:
Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
With the Partitioning, Real Application Clusters, Automatic Storage Management, OLAP,
Advanced Analytics and Real Application Testing options

SQL> select name from v$asm_diskgroup;

NAME
\------------------------------
BILL_REDO
BILL_FRA
INV_UDATA
BILL_OCRV
BILL_SDATA
BMIG_UDATA
BMIG_STAG
BILL_UDATA -- 유저들의 업무용 DG
BMIG_SDATA -- DB의 기본, 디폴트 정보 DG
BMIG_TEMP
BMIG_REDO

\--BILLDB 인스턴스에서 사용하는 DISK GROUP
\--BMIG가 첨두어가 아닌 DG는 BILLDB의 DG이다.

BILL_FRA
BILL_OCRV
BILL_REDO
BILL_SDATA
BILL_UDATA
INV_UDATA

\--MIGBILL 인스턴스에서 사용하는 DISK GROUP
\--BMIG 첨두어가 있는 DG는 MIGBILL의 DG이다.

BMIG_STAG
BMIG_REDO
BMIG_SDATA
BMIG_UDATA
BMIG_TEMP
