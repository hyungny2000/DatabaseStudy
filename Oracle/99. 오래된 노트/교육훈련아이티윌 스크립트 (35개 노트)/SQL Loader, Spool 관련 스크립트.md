**1) SQL Loader 컨트롤파일 생성**

UNRECOVERABLE LOAD DATA  : 새 데이터 로드가 시작됨을 의미, UNRECOVERABLE로 archive log mode에서 리두로그 정보 생성되지 않는다.
INFILE 'insa.dat'        : 외부 데이터 파일 지정, 포함하지 않을 경우 \* 로 표시
BADFILE 'insa.bad'       : 거부된 레코드를 배치할 파일 이름을 지정
DISCARDFILE 'sample.dsc' : 페기된 레코드를 배치할 파일 이름을 지정
REPLACE                  : 테이블에 데이터를 삽입하는 방법 지정
        - REPLACE        : 테이블의 기존 행을 모두 삭제(delete) 하고 입력
        - APPEND         : 새로운 행을 테이블의 데이터에 추가
        - INSERT         : 비어 있는 테이블에 넣을 때 사용
        - TRUNCATE       : 테이블를 truncate 하고 입력
INTO TABLE test          : 데이터를 로드 할 테이블 지정
WHEN (10) = '.'          : 데이터를 로드하기 전에 만족시켜야 할 각 레코드의 필드 조건을 지정,10번째 문자가 소수점인 경우에만 레코드를 삽입한다
FIELDS TERMINATED BY ',' : 데이터 필드의 종결 문자를 지정

**\- 컨트롤파일에 데이터 내장된 경우**
UNRECOVERABLE LOAD DATA
INFILE \*
INSERT
INTO TABLE test
FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"'
(ID, NAME, PHONE)
BEGINDATA
1, "JAMES", "010-9999-0000"
2, "ORACLE", "010-7777-7777"
3, "HONG", "010-8888-8888"

**\- 텍스트 파일을 참조할 경우의 방식**
UNRECOVERABLE LOAD DATA
INFILE insa.dat
INSERT
INTO TABLE test
FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"'
(ID, NAME, PHONE)

**Direct Path 방식의 SQL Loader 사용 후 PK제약조건 충돌 해결하는 방법**

**1) PK 제약조건을 신속히 disable시켜야 한다. - Unique Index는 삭제된다**
    alter table test disable constraint test_id_pk; 

**2) exceptions 테이블을 스크립트를 통해 생성한다. PK제약조건을 위반하는 rowid를 저장하는데 사용한다.**
    대상 테이블의 소유자 계정으로 접속해서 생성해야 사용 가능하다.
     @$ORACLE_HOME/rdbms/admin/utlexpt1

**3) PK제약조건에 위반되는 rowid를 exceptions 테이블에 입력함. 2)에서 대상 테이블의 소유자 계정으로 접속해서 만든 exceptions**  **테이블이 아니면 오류가 나며 insert가 되지 않았다.**
    alter table test enable validate constraint test_id_pk exceptions into exceptions;

**4) exceptions에 입력된 rowid를 가지고 데이터 조회**

**5) update, delete를 통해 제약조건 충돌을 해소한다**

**6) exceptions 테이블을 Truncate한다**.

**7) PK 제약조건을 다시 Enable한다.**
    alter table test enable validate constraint test_id_pk exceptions into exceptions;

**Spool 스크립트 생성**

vi emp_sal.sql -- 스크립트로 만들어 줘야 한다. 스크립트로 하지 않고 하나씩 하게 되면 쿼리 문장을 표시하지 않게 설정했어도 쿼리문장이 표시된다

set pagesize 0 -- 1000으로 설정했다면 1000 라인 당 컬럼 정보 하나씩 보여준다. 0면 컬럼 정보는 보이지 않는다.
set linesize 200 -- 한 라인에 표시할 수 있는 글자 수
set echo off -- 쿼리 문장 자체는 spool file에 쓸 필요가 없다.
set termout off -- 실제 결과물은 spool file안에만 써라. 화면에는 표시하지 않는다. 
set trimspool on -- 한 행 뒤에 공백 줄을 제거
set feedback off -- 결과 건수를 표시하지 않는다.
spool emp_sal.dat -- 스풀 파일 이름
select employee_id||','||last_name||','|| first_name||','|| salary||','|| department_id from employees order by 1; -- CSV형식으로 출력하기 위해 ','로 구분함. 데이터 가공 가능
spool off -- 스풀 오프

SPOOL 용도에 따른 구분

1) DDL 실행 부인방지용 로그 생성시

set time on -- 수행시간표시
set timing on -- 경과시간 표시
set echo on -- 명령어 표시
spool create_table.log

spool off;

2) 데이터 출력 및 DDL 스크립트 생성시 

set pagesize 0 -- 1000으로 설정했다면 1000 라인 당 컬럼 정보 하나씩 보여준다. 0면 컬럼 정보는 보이지 않는다.
set linesize 200 -- 한 라인에 표시할 수 있는 글자 수
set echo off -- 쿼리 문장 자체는 spool file에 쓸 필요가 없다.
set termout off -- 실제 결과물은 spool file안에만 써라. 화면에는 표시하지 않는다. 
set trimspool on -- 한 행 뒤에 공백 줄을 제거
set feedback off -- 결과 건수를 표시하지 않는다.
spool emp_sal.dat -- 스풀 파일 이름
select employee_id||','||last_name||','|| first_name||','|| salary||','|| department_id from employees order by 1; -- CSV형식으로 출력하기 위해 ','로 구분함. 데이터 가공 가능
spool off -- 스풀 오프
