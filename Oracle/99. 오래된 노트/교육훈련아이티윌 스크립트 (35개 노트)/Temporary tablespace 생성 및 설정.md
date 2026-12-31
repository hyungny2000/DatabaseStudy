**Temporary tablespace 생성**

CREATE TEMPORARY TABLESPACE temp2
TEMPFILE '/u01/app/oracle/oradata/orcl/temp02.dbf' SIZE 20M
EXTENT MANAGEMENT LOCAL UNIFORM SIZE 4M;

Temporary tablespace 확인
 select \* from database_properties where property_name='DEFAULT_TEMP_TABLESPACE';

**기본 Temporary tablespace 변경**

ALTER DATABASE DEFAULT TEMPORARY TABLESPACE temp2;
Temp file information:

\- DBA_TEMP_FILES : 임시 테이블스페이스의 데이터 파일을 확인하는 뷰

\- V$TEMPFILE : 임시 데이터 파일을 확인하는 뷰

\- DATABASE_PROPERTIES : 현재 DB에 DEFAULT로 셋업되어 있는 정보를 확인하는 딕셔너리 뷰

\- DBA_TEMP_FREE_SPACE : 임시 테이블스페이스의 FREE영역을 조회하는 뷰
  - 만일 FREE영역이 부족하다면 추가할 수도 있지만. 업무 별로 임시 테이블스페이스를 분리할 수 있다.
