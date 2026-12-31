**Flashback Database Archive 설정**

**1.FDA를 저장할 테이블스페이스 생성 -- 백업정책에 반드시 포함되어야 함**

create tablespace fda_tbs
datafile '/u01/app/oracle/oradata/orcl/fda_tbs01.dbf' size 10m autoextend on next 1m
extent management local uniform size 1m
segment space management auto;
**2. FLASHBACK DATA ARCHIVE 생성**
SQL> create flashback archive fda1 tablespace fda_tbs quota 10m retention 1 year ;
Flashback archive created.
SQL> col FLASHBACK_ARCHIVE_NAME for a30
SQL> col create_time format a35
SQL> select flashback_archive_name, create_time, status from dba_flashback_archive ;
FLASHBACK_ARCHIVE_NAME         CREATE_TIME                         STATUS
\------------------------------ ----------------------------------- -------
FDA1                           16-NOV-12 03.45.35.000000000 AM
SQL> set linsesize 200
SQL> col QUOTA_IN_MB for a20
SQL> col TABLESPACE_NAME for a30
SQL> select \* from dba_flashback_archive_ts ; 
FLASHBACK_ARCHIVE_NAME         FLASHBACK_ARCHIVE# TABLESPACE_NAME                QUOTA_IN_MB
\------------------------------ ------------------ ------------------------------ --------------------
FDA1                                            1 FDA_TBS                        10
**3\. Flashback data archive를 사용할 테이블 지정**
SQL> create table hr.emp_fda1 tablespace example as select \* from hr.employees;
SQL> ==alter table hr.emp_fda1 flashback archive fda1;==
SQL> select \* from ==dba_flashback_archive_tables== ;
TABLE_NAME                     OWNER_NAME
\------------------------------ ------------------------------
FLASHBACK_ARCHIVE_NAME
\--------------------------------------------------------------------------------
ARCHIVE_TABLE_NAME                                    STATUS
\----------------------------------------------------- --------
EMP_FDA1                       HR
FDA1
SYS_FBA_HIST_74568                                    ENABLED

**2. 테이블에 대한 기록 추적 활성화**

ALTER TABLE stock_data FLASHBACK ARCHIVE; \-- fbda를 지정하지 않았다면 default fbda로 지정된다
**3. 기록 추적 비활성화:**

ALTER TABLE stock_data NO FLASHBACK ARCHIVE; \-- archive 비활성화. 비활성화와 동시에 purge된다.

**Flashback Data Archive 유지 관리**
\- 공간 추가
ALTER FLASHBACK ARCHIVE fla1 ADD TABLESPACE tbs3 QUOTA 5G;
  - 새로운 테이블스페이스를 만든 후 하나의 fbda에 추가 가능
\- Retention 시간 변경
ALTER FLASHBACK ARCHIVE fla1 MODIFY RETENTION 2 YEAR;
  - 2년보다 과거의 데이터가 자동으로 삭제되니 주의해야 한다.
\- 인위적으로 데이터 지우기
ALTER FLASHBACK ARCHIVE fla1 PURGE BEFORE  TIMESTAMP(SYSTIMESTAMP - INTERVAL '1' day); 
  - 하루 전 데이터도 삭제 가능

\- Flashback Data Archive 삭제 (하기 전에 fbda 보는 테이블의 설정을 변경해야 한다)
DROP FLASHBACK ARCHIVE fla1;

\-Flashback Data Archive가 생성된 시간 조회
SELECT FLASHBACK_ARCHIVE_NAME, CREATE_TIME, STATUS FROM DBA_FLASHBACK_ARCHIVE;
\- Flashback Data Archive에 사용된 테이블스페이스 정보
SELECT \* FROM DBA_FLASHBACK_ARCHIVE_TS;
\- 특정 테이블에 대한 아카이브 테이블 정보 조회
SELECT ARCHIVE_TABLE_NAME FROM USER_FLASHBACK_ARCHIVE_TABLES WHERE TABLE_NAME = 'EMPLOYEES';
