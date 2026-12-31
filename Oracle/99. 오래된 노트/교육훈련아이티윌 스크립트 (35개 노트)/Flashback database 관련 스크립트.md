**Flashback database 설정 방법**

**1) Flash Recovery Area 확인 및 설정**

SQL> show parameter db_recovery_file_dest

NAME                                 TYPE        VALUE
\------------------------------------ ----------- ------------------------------
db_recovery_file_dest                string      /u01/app/oracle/flash_recovery
                                                 \_area
db_recovery_file_dest_size           big integer 1G

SQL> alter system set db_recovery_file_dest='/u01/app/oracle/flash_recovery_area';
System altered.
SQL> alter system set db_recovery_file_dest_size=5G;

System altered.

**2) Flashback database 기능 활성화 여부 확인**

SQL> select flashback_on from v$database;
FLASHBACK_ON
\------------------
NO

**3) Shutdown immediate;**

**4) startup mount;**

**5) flashback retention 기간을 분 단위로 설정**

SQL> alter system set db_flashback_retention_target=2880 scope=both; -- 2880분(2일)

**6) RVWR 프로세스 자동 설정**

SQL> alter database flashback on; -- RVWR 프로세스 자동 설정

Database altered.

**7) DB Open**

**Flash recovery area 관리 뷰**

SQL> SELECT \* FROM v$flash_recovery_area_usage;
FILE_TYPE            PERCENT_SPACE_USED PERCENT_SPACE_RECLAIMABLE NUMBER_OF_FILES
\-------------------- ------------------ ------------------------- ---------------
CONTROL FILE                          0                         0               0
REDO LOG                              0                         0               0
ARCHIVED LOG                          0                         0               0
BACKUP PIECE                        .37                         0               2
IMAGE COPY                            0                         0               0
FLASHBACK LOG                       .15                         0               1
FOREIGN ARCHIVED LOG                  0                         0               0

**restore point 설정**

SQL> create restore point before_hr_emp_trun;

Restore point created.

SQL> select \* from v$restore_point;
       SCN DATABASE_INCARNATION# GUA STORAGE_SIZE TIME                                RESTORE_POINT_TIME   PRE NAME
\---------- --------------------- --- ------------ ----------------------------------- -------------------- --- --------------------
   1095562                     5 NO             0 20-JUL-16 04.43.40.000000000 PM                          NO  BEFORE_HR_EMP_TRUN

**restore point 활용한 flashback database 복구 방법**

**1) shutdown nomally**

**2) startup mount**

**3) restore point 이름을 명기하여 복구**
    flashback database to restore point before_hr_emp_trun;

**4) 복구 결과 확인**
    SQL> alter database open read only;

**5) DB 재시작 후 resetlogs 모드로 Open**

**복구시점을 알 때 복구방법**

**0) 로그마이너를 사용하여 복구 시점을 알아내야 함**

**1) shutdown nomally**

**2) startup mount**

**3) 복구 시점을 입력하여 database 복구**

SQL> flashback database to timestamp to_timestamp('2016-07-20 18:44:56','yyyy-mm-dd hh24:mi:ss');

Flashback complete.

**4) restore point 이름을 명기하여 복구**
    flashback database to restore point before_hr_emp_trun;

**5) 복구 결과 확인**
    SQL> alter database open read only;

**6) DB 재시작 후 resetlogs 모드로 Open**
