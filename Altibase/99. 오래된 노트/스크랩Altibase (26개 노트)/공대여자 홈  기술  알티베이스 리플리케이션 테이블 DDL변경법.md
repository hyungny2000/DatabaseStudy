---
source: http://mins01.nayana.kr/mh/tech/read/875?page=12&tq=&q=&ct=
---
# 알티베이스 리플리케이션 테이블 DDL변경법

http://technet.altibase.com/?page_id=13025

### 5.4. Example

Supposing that the name of a replication target table is _t1_, DDL statements can be executed on the replication target table as follows.

- Execution of the `TRUNCATE TABLE`statement.(SYS User)
	 iSQL> ALTER SYSTEM SET REPLICATION_DDL_ENABLE = 1; Alter success.
	
	(Table Owner)
	
	 iSQL> ALTER SESSION SET REPLICATION = DEFAULT; Alter success.  iSQL> TRUNCATE TABLE t1; Truncate success.
	
	(SYS User)
	
	 iSQL> ALTER SYSTEM SET REPLICATION_DDL_ENABLE = 0; Alter success.
