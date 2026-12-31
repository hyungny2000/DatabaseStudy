1.조건 
테이블 : testuser.employees
건수 : 2,140,000
용량 : 63GB

2.Import 옵션 별 경과시간 비교

- 스키마 + 데이터 모두 한번에 이관 : 06:25

          system/\*\*\*\*\*\*\*\* directory=dir_dbawork dumpfile=employees.dmp logfile=employees_allimport.log remap_tablespace=TB_MIGTEST:TB_MIGDATA

- 스키마 미리 이관 후 데이터만 이관 + PK CONST ENABLE + CONVENTIONAL : 3:03

          system/\*\*\*\*\*\*\*\* directory=dir_dbawork dumpfile=employees.dmp logfile=employees_const_conventional.log content=data_only remap_tablespace=TB_MIGTEST:TB_MIGDATA

- 스키마 미리 이관 후 데이터만 이관 + PK CONST DISABLE + CONVENTIONAL : 02:38

          system/\*\*\*\*\*\*\*\* directory=dir_dbawork dumpfile=employees.dmp logfile=employees_noconst_conventional.log content=data_only remap_tablespace=TB_MIGTEST:TB_MIGDATA

- 스키마 미리 이관 후 데이터만 이관 + PK CONST DISABLE + DIRECT_PATH : 에러

          system/\*\*\*\*\*\*\*\* directory=dir_dbawork dumpfile=employees.dmp logfile=employees_noconst_directpath.log content=data_only remap_tablespace=TB_MIGTEST:TB_MIGDATA access_method=DIRECT_PATH

- 스키마 미리 이관 후 데이터만 이관 + noindex + CONVENTIONAL : 02:33

          system/\*\*\*\*\*\*\*\* directory=dir_dbawork dumpfile=employees.dmp logfile=employees_noindex_conventional.log content=data_only remap_tablespace=TB_MIGTEST:TB_MIGDATA

- 스키마 미리 이관 후 데이터만 이관 + noindex + DIRECT_PATH : 00:51

          system/\*\*\*\*\*\*\*\* directory=dir_dbawork dumpfile=employees.dmp logfile=employees_noindex_directpath.log content=data_only remap_tablespace=TB_MIGTEST:TB_MIGDATA access_method=DIRECT_PATH

3.결론

- 테이블 스키마만 우선 import
- 데이터를 access_method=direct_path 옵션으로 주고 IMPORT
- 인덱스 생성하면 IMPORT 속도가 빨라질 수 있다.

4. 문제 

- 제약조건 복원이 완전하지 않다. check조건은 이관이 되지 않았다....

impdp system/oracle directory=dir_dbawork dumpfile=employees_schema.dmp logfile=employees_tableonly_schemaimp.log remap_tablespace=TB_MIGTEST:TB_MIGDATA content=metadata_only exclude=INDEX, CONSTRAINT 05:42
impdp system/oracle directory=dir_dbawork dumpfile=employees.dmp logfile=employees_dataonly_directpath.log remap_tablespace=TB_MIGTEST:TB_MIGDATA content=data_only access_method=DIRECT_PATH 00:51
impdp system/oracle directory=dir_dbawork dumpfile=employees_schema.dmp logfile=employees_indexonly_schemaimp.log remap_tablespace=TB_MIGTEST:TB_MIGDATA content=metadata_only include=INDEX, CONSTRAINT 00:12

![[employees_allimport.log]]![[employees_indexonly_schemaimp.log]]
![[employees_const_conventional.log]]![[employees_dataonly_directpath.log]]
![[employees_noconst_conventional.log]]
![[employees_noconst_directpath.log]]![[employees_noindex_conventional.log]]![[employees_tableonly_schemaimp.log]]![[employees_noindex_directpath.log]]
