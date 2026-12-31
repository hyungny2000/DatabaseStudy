Altibase 간의 데이터 이관 (SIT2AUTHDB -> PRD2AUTHDB)

이관대상 테이블

1\. AUT_BAS
2\. ROLE_BAS
3\. ROLE_AUT_BAS
4\. EXCEPT_WRKJOB_RULE_BAS
5\. EXCEPT_WRKJOB_RULE_ATRIB_BAS
6\. UI_COMP_LIST_BAS
7\. UI_COMP_RFRN_BAS
8\. UI_COMP_ATRIB_VAL_BAS

\==================================================================
\========================Source 측 작업============================
\==================================================================

1\. 이관대상 테이블의 크기 확인 및 export 받기에 적절한 폴더 선정

파일시스템에서 용량이 적절한 곳을 찾는 방법

(NBSS-SIT2_PA2_3)\[altibase@sit2authdb01 conf\]$ df -h
Filesystem                            Size  Used Avail Use% Mounted on
/dev/mapper/vg_sys-lv_root             29G  4.2G   24G  16% /
tmpfs                                  79G     0   79G   0% /dev/shm
/dev/sda1                             291M   84M  193M  31% /boot
/dev/mapper/vg_sys-lv_home             29G   15G   13G  53% /home
/dev/mapper/vg_sys-lv_tools            29G  2.3G   26G   9% /tools
/dev/mapper/vg_sys-lv_usr              29G  3.1G   25G  12% /usr
/dev/mapper/vg_sys-lv_var              29G  7.0G   21G  26% /var
/dev/mapper/vg_altibase-lv_altibase    20G  1.2G   18G   6% /altibase
/dev/mapper/vg_altibase-lv_altiwork    50G  5.1G   42G  11% /altiwork
/dev/mapper/vg_altibase-lv_altiredo    79G  2.4G   73G   4% /altiredo
/dev/mapper/vg_data-lv_altidata       985G  355G  580G  38% /altidata
/dev/mapper/vg_data-lv_altidatam      394G   15G  360G   4% /altidatam
/dev/mapper/vg_altibase-lv_altibase2  9.9G  419M  9.0G   5% /altibase2
/dev/mapper/vg_altibase-lv_altiarch    50G  180M   47G   1% /altiarch

\- 이관대상 테이블의 총 합이 40G를 넘지 않았다. 여기서 altiwork가 42G정도로 가장 적절해 보여 이 아래에 작업을 할 예정임

2\. #ALTIBASE_HOME/conf의 aexport_properties -> iloader option 주석 해제

(NBSS-SIT2_PA2_3)\[altibase@sit2authdb01 conf\]$ ls
aexport.properties  aexport.properties.sample  alti  altibase.properties  altibase.properties.bak  altibase.properties.sample  altibase_user.env  dblink.conf.sample  license  syspassword
(NBSS-SIT2_PA2_3)\[altibase@sit2authdb01 conf\]$ vi aexport.properties
#######################
\# Execute
#######################
OPERATION = OUT   # IN
EXECUTE   = OFF   # ON

########################
\# Script Option
########################
INVALID_SCRIPT   = OFF # ON
TWO_PHASE_SCRIPT = OFF # ON

########################
#  Schema
########################
INDEX      = ON  # OFF
DROP       = OFF # ON
#USER_PASSWORD = altibase
VIEW_FORCE = OFF # ON

#######################
\# Script File Name
#######################
ISQL               = run_is.sh
ISQL_CON           = run_is_con.sh
ISQL_INDEX         = run_is_index.sh
ILOADER_OUT        = run_il_out.sh
ILOADER_IN         = run_il_in.sh
ISQL_FOREIGN_KEY   = run_is_fk.sh
ISQL_REPL          = run_is_repl.sh
ISQL_REFRESH_MVIEW = run_is_refresh_mview.sh
ISQL_JOB           = run_is_job.sh

#######################
\# iloader option
#######################
ILOADER_FIELD_TERM = ^C_c^ -- 주석해제(필드구분자)
ILOADER_ROW_TERM = ^R_r^%n -- 주석해제(로우구분자)
ILOADER_PARTITION = OFF #ON
~

3\. $ALTIBASE_HOME/bin/aexport 실행

4\. 이관 대상 스키마의 비밀번호만 입력하고 나머지는 그냥 엔터 침

5\. run_il_out.sh, run_il_in.sh 두 개의 파일이 만들어짐
  - run_il_out.sh : 데이터를 export하는 스크립트가 있음
  - run_il_in.sh : 데이터를 import하는 스크립트가 있음

6\. run_il_out.sh, run_il_in.sh로부터 이관대상 테이블에 대한 것만 추출하여 별도로 쉘을 만든다.

6-1. 테이블 목록 파일 만들기.

(NBSS-SIT2_PA2_3)\[altibase@sit2authdb01 ohg_work\]$ vi table_list.txt
AUTHOWN_AUT_BAS
AUTHOWN_OFPOS_BAS
AUTHOWN_OFPOS_ROLE_BAS
AUTHOWN_ORG_BAS
AUTHOWN_ORG_ROLE_BAS
AUTHOWN_ORG_TYPE_BAS
AUTHOWN_ORG_TYPE_ROLE_BAS
AUTHOWN_ROLE_AUT_BAS
AUTHOWN_ROLE_BAS
AUTHOWN_USER_BAS
AUTHOWN_USER_ORG_BAS
AUTHOWN_USER_ROLE_BAS
AUTHOWN_USER_WRKJOB_GROUP_BAS

:wq

6-2. 이관대상 테이블 스크립트 추출 쉘 만들기.

(NBSS-SIT2_PA2_3)\[altibase@sit2authdb01 ohg_work\]$ vi extract.sh
for i in \`cat table_list.txt\`
do
        grep $i run_il_out.sh
done
~

:wq

6-3. 쉘을 통하여 이관대상 테이블 스크립트 추출
  - 테이블명이 포함된 스크립트를 추출하므로 이름이 유사하나 대상이 아닌 테이블의 스크립트도 같이 추출된다. 이관 대상 테이블에 대한 스크립트만 정확히 골라내야 한다.
  - -r 옵션은 로우 구분자 옵션인데 오라클에 이관할 목적이면 로우 구분자를 쓰지 않는다.

(NBSS-SIT2_PA2_3)\[altibase@sit2authdb01 ohg_work\]$ chmod 777 extract.sh
(NBSS-SIT2_PA2_3)\[altibase@sit2authdb01 ohg_work\]$ ./extract.sh > out_script.txt
iloader -s localhost -u AUTHOWN -p AUTH1234! formout -f AUTHOWN_TMP_ITO_USER_ORG_BAS_0918.fmt -T TMP_ITO_USER_ORG_BAS_0918
iloader -s localhost -u AUTHOWN -p AUTH1234! out -f AUTHOWN_TMP_ITO_USER_ORG_BAS_0918.fmt -d AUTHOWN_TMP_ITO_USER_ORG_BAS_0918.dat -t "^C_c^" -log AUTHOWN_TMP_ITO_USER_ORG_BAS_0918.log
iloader -s localhost -u AUTHOWN -p AUTH1234! formout -f AUTHOWN_TMP_NOT_PRSNL_ORG_BAS.fmt -T TMP_NOT_PRSNL_ORG_BAS
iloader -s localhost -u AUTHOWN -p AUTH1234! out -f AUTHOWN_TMP_NOT_PRSNL_ORG_BAS.fmt -d AUTHOWN_TMP_NOT_PRSNL_ORG_BAS.dat -t "^C_c^" -log AUTHOWN_TMP_NOT_PRSNL_ORG_BAS.log
iloader -s localhost -u AUTHOWN -p AUTH1234! formout -f AUTHOWN_TMP_USER_ORG_BAS.fmt -T TMP_USER_ORG_BAS
iloader -s localhost -u AUTHOWN -p AUTH1234! out -f AUTHOWN_TMP_USER_ORG_BAS.fmt -d AUTHOWN_TMP_USER_ORG_BAS.dat -t "^C_c^" -log AUTHOWN_TMP_USER_ORG_BAS.log
iloader -s localhost -u AUTHOWN -p AUTH1234! formout -f AUTHOWN_USER_EMP_ORG_BAS.fmt -T USER_EMP_ORG_BAS
iloader -s localhost -u AUTHOWN -p AUTH1234! out -f AUTHOWN_USER_EMP_ORG_BAS.fmt -d AUTHOWN_USER_EMP_ORG_BAS.dat -t "^C_c^" -log AUTHOWN_USER_EMP_ORG_BAS.log
iloader -s localhost -u AUTHOWN -p AUTH1234! formout -f AUTHOWN_USER_ORG_BAS.fmt -T USER_ORG_BAS
iloader -s localhost -u AUTHOWN -p AUTH1234! out -f AUTHOWN_USER_ORG_BAS.fmt -d AUTHOWN_USER_ORG_BAS.dat -t "^C_c^" -log AUTHOWN_USER_ORG_BAS.log
iloader -s localhost -u AUTHOWN -p AUTH1234! formout -f AUTHOWN_USER_ORG_BAS_0121.fmt -T USER_ORG_BAS_0121
iloader -s localhost -u AUTHOWN -p AUTH1234! out -f AUTHOWN_USER_ORG_BAS_0121.fmt -d AUTHOWN_USER_ORG_BAS_0121.dat -t "^C_c^" -log AUTHOWN_USER_ORG_BAS_0121.log
iloader -s localhost -u AUTHOWN -p AUTH1234! formout -f AUTHOWN_USER_ORG_BAS_0203.fmt -T USER_ORG_BAS_0203
iloader -s localhost -u AUTHOWN -p AUTH1234! out -f AUTHOWN_USER_ORG_BAS_0203.fmt -d AUTHOWN_USER_ORG_BAS_0203.dat -t "^C_c^" -log AUTHOWN_USER_ORG_BAS_0203.log
iloader -s localhost -u AUTHOWN -p AUTH1234! formout -f AUTHOWN_USER_ORG_BAS_AUTH2OVER.fmt -T USER_ORG_BAS_AUTH2OVER
iloader -s localhost -u AUTHOWN -p AUTH1234! out -f AUTHOWN_USER_ORG_BAS_AUTH2OVER.fmt -d AUTHOWN_USER_ORG_BAS_AUTH2OVER.dat -t "^C_c^" -log AUTHOWN_USER_ORG_BAS_AUTH2OVER.log
iloader -s localhost -u AUTHOWN -p AUTH1234! formout -f AUTHOWN_USER_ORG_BAS_BK.fmt -T USER_ORG_BAS_BK
iloader -s localhost -u AUTHOWN -p AUTH1234! out -f AUTHOWN_USER_ORG_BAS_BK.fmt -d AUTHOWN_USER_ORG_BAS_BK.dat -t "^C_c^" -log AUTHOWN_USER_ORG_BAS_BK.log
iloader -s localhost -u AUTHOWN -p AUTH1234! formout -f AUTHOWN_USER_ORG_BAS_BK_1120.fmt -T USER_ORG_BAS_BK_1120
iloader -s localhost -u AUTHOWN -p AUTH1234! out -f AUTHOWN_USER_ORG_BAS_BK_1120.fmt -d AUTHOWN_USER_ORG_BAS_BK_1120.dat -t "^C_c^" -log AUTHOWN_USER_ORG_BAS_BK_1120.log

7\. out에 해당하는 쉘을 돌려 데이터를 뽑아낸 후 스크립트와 데이터 모두 압축하여 타겟으로 전송한다.
\- 각 테이블에 대한 폼파일이 먼저 실행되고 데이터 추출 명령이 실행되므로 폼파일 생성, 데이터 추출을 별도로 실행할 필요가 없다.

\==================================================================
\========================Target 측 작업============================
\==================================================================

8\. Altibase는 이중화 대상 테이블의 경우 DDL을 불허하므로 replication_ddl_enable=1로 설정하여 DDL을 허용하도록 한 후
   이관대상 서버 세 군데에 이관대상 테이블을 truncate한다. 이중화된 서버 세 군데에 모두 한다.
   alter system set replication_ddl_enable=1;

iSQL> desc v$property
\[ ATTRIBUTE \]                                                         
\------------------------------------------------------------------------------
NAME                                     TYPE                         
\------------------------------------------------------------------------------
NAME                                     VARCHAR(256)   
STOREDCOUNT                              INTEGER       
ATTR                                     BIGINT         
MIN                                      VARCHAR(256)   
MAX                                      VARCHAR(256)   
VALUE1                                   VARCHAR(256)   
VALUE2                                   VARCHAR(256)   
VALUE3                                   VARCHAR(256)   
VALUE4                                   VARCHAR(256)   
VALUE5                                   VARCHAR(256)   
VALUE6                                   VARCHAR(256)   
VALUE7                                   VARCHAR(256)   
VALUE8                                   VARCHAR(256)   
iSQL> select name, value1 from v$property where name like '%REPLICATION_DDL%';
NAME                                                                                                                                                                                                                                                             
\--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
VALUE1                                                                                                                                                                                                                                                           
\--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
REPLICATION_DDL_ENABLE                                                                                                                                                                                                                                           
1                                                                                                                                                                                                                                                                 
1 row selected.

9\. in에 해당하는 쉘을 타겟DB에 맞게 비밀번호 등을 수정한 다음 구동하여 data import를 실시한다.
   1개 노드에만 import하면 이중화된 노드에 모두 적용된다.

10\. \*.bad 파일의 용량을 확인한다. bad파일은 이관오류가 발생한 데이터를 보여주는 파일인데 이 파일이 비어있으면 이관이 정상적으로 완료되었음을 의미한다.
    세 군데 서버 간의 데이터 이관건수를 상호비교하여 최종확인한다.

altibase Tip
\- $ALTIBASE_HOME/bin/is 쉘을 보면 비번을 알 수 있다.
\- 13종 테이블을 in으로 이관할 때 in 구문을 각각 nohup으로 돌리면 시간을 단축할 수 있다.
