\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
\*\*\*\*\*\*\*\*\*sit2bill\*\*\*\*\*\*\*\*\*
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

login as: oracle
Using keyboard-interactive authentication.
Password:
Using keyboard-interactive authentication.
Password:
Last login: Wed Jan 25 15:39:50 2017 from 10.222.111.2
Oracle Corporation      SunOS 5.11      11.3    June 2016

                Product          Characterset
                =============================
                1. SIT2BILL      KO16MSWIN949
                2. SIT1REPOM     KO16MSWIN949

Select >
1
selected SIT2BILL

######        #          #####        ######    #   #      #     
#     #      ###        #     #       #     #   #   #      #     
#     #     #   #            #        #     #   #   #      #     
######     #     #         ##         ######    #   #      #     
#         #########      ##           #     #   #   #      #     
#        #         #    #             #     #   #   #      #     
#       #           #   #######       ######    #   #####  #####

\[oracle:sit2billdb01:SIT2BILL|$ /export/home/oracle\] df -h
Filesystem             Size   Used  Available Capacity  Mounted on
rpool/ROOT/solaris-3   171G   7.5G        64G    11%    /
/devices                 0K     0K         0K     0%    /devices
/dev                     0K     0K         0K     0%    /dev
ctfs                     0K     0K         0K     0%    /system/contract
proc                     0K     0K         0K     0%    /proc
mnttab                   0K     0K         0K     0%    /etc/mnttab
swap                    30G   2.9M        30G     1%    /system/volatile
objfs                    0K     0K         0K     0%    /system/object
sharefs                  0K     0K         0K     0%    /etc/dfs/sharetab
fd                       0K     0K         0K     0%    /dev/fd
rpool/ROOT/solaris-3/var
                        20G   619M        18G     4%    /var
swap                    30G    17M        30G     1%    /tmp
rpool/VARSHARE         171G    15M        64G     1%    /var/share
rpool/export           171G   304K        64G     1%    /export
rpool/export/home       20G   4.5G        16G    23%    /export/home
rpool/export/home/d82022626
                        20G   528K        16G     1%    /export/home/d82022626
fspool                 294G    31K       171G     1%    /fspool
fspool/oracle           80G    26G        54G    33%    /oracle
fspool/oralog           60G    19G        41G    33%    /oralog
fspool/orawork         100G    78G        22G    78%    /orawork
rpool                  171G   400K        64G     1%    /rpool
rpool/SRU_REPO         171G    17G        64G    21%    /rpool/SRU_REPO
fspool/swagent          10G    31K        10G     1%    /swagent
rpool/VARSHARE/zones   171G   288K        64G     1%    /system/zones
rpool/tools             30G   3.7G        26G    13%    /tools
rpool/VARSHARE/pkg     171G   304K        64G     1%    /var/share/pkg
rpool/VARSHARE/pkg/repositories
                       171G   288K        64G     1%    /var/share/pkg/repositories
\[oracle:sit2billdb01:SIT2BILL|$ /export/home/oracle\] ss

SQL\*Plus: Release 12.1.0.2.0 Production on Wed Jan 25 16:28:04 2017

Copyright (c) 1982, 2014, Oracle.  All rights reserved.

Connected to:
Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
With the Partitioning, Automatic Storage Management, OLAP, Advanced Analytics
and Real Application Testing options

SQL> select sum(bytes)/1024/1024/1024 from dba_segments where segment_name = 'TMP_PR_PROD_GROUP_COMPOSI_REL';

SUM(BYTES)/1024/1024/1024
\-------------------------
               .000183105

SQL> select \* from dba_directories;

OWNER
\--------------------------------------------------------------------------------------------------------------------------------
DIRECTORY_NAME
\--------------------------------------------------------------------------------------------------------------------------------
DIRECTORY_PATH
\--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
ORIGIN_CON_ID
\-------------
SYS
ORACLE_HOME
/
            0

SYS
ORACLE_BASE
/
            0

SYS
OPATCH_LOG_DIR
/oracle/app/oracle/product/12.1.0/QOpatch
            0

SYS
OPATCH_SCRIPT_DIR
/oracle/app/oracle/product/12.1.0/QOpatch
            0

SYS
OPATCH_INST_DIR
/oracle/app/oracle/product/12.1.0/OPatch
            0

SYS
DATA_PUMP_DIR
/oracle/app/oracle/product/12.1.0/rdbms/log/
            0

SYS
XSDDIR
/oracle/app/oracle/product/12.1.0/rdbms/xml/schema
            0

SYS
PUMP_DIR
/orawork/MIG
            0

SYS
D_MIG
/orawork/kms
            0

SYS
DPMP
/orawork/pump
            0

SYS
D_CRK
/orawork/crk
            0

SYS
YJ_DIR
/orawork/YJ
            0

SYS
JG_DIR
/orawork/JG
            0

SYS
PUMP_PO
/orawork/PO_BACK/SIT2BILL
            0

SYS
J_MIG
/orawork/JSR
            0

SYS
JH_DIR
/orawork/JHYOO
            0

16 rows selected.

SQL> exit
Disconnected from Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
With the Partitioning, Automatic Storage Management, OLAP, Advanced Analytics
and Real Application Testing options
\[oracle:sit2billdb01:SIT2BILL|$ /export/home/oracle\] expdp 'bssdba/\*\*\*\*\*\*' directory=JH_DIR dumpfile=TMP_PR_PROD_GROUP_COMPOSI_REL.dmp logfile=TMP_PR_PROD_GROUP_COMPOSI_REL.log tables=BILBAT.TMP_PR_PROD_GROUP_COMPOSI_REL

Export: Release 12.1.0.2.0 - Production on Wed Jan 25 16:30:25 2017

Copyright (c) 1982, 2014, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
With the Partitioning, Automatic Storage Management, OLAP, Advanced Analytics
and Real Application Testing options
Starting "BSSDBA"."SYS_EXPORT_TABLE_01":  bssdba/\*\*\*\*\*\*\*\* directory=JH_DIR dumpfile=TMP_PR_PROD_GROUP_COMPOSI_REL.dmp logfile=TMP_PR_PROD_GROUP_COMPOSI_REL.log tables=BILBAT.TMP_PR_PROD_GROUP_COMPOSI_REL
Estimate in progress using BLOCKS method...
Processing object type TABLE_EXPORT/TABLE/TABLE_DATA
Total estimation using BLOCKS method: 192 KB
Processing object type TABLE_EXPORT/TABLE/TABLE
Processing object type TABLE_EXPORT/TABLE/GRANT/OWNER_GRANT/OBJECT_GRANT
Processing object type TABLE_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type TABLE_EXPORT/TABLE/STATISTICS/MARKER
. . exported "BILBAT"."TMP_PR_PROD_GROUP_COMPOSI_REL"    150.2 KB    1289 rows
Master table "BSSDBA"."SYS_EXPORT_TABLE_01" successfully loaded/unloaded
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Dump file set for BSSDBA.SYS_EXPORT_TABLE_01 is:
  /orawork/JHYOO/TMP_PR_PROD_GROUP_COMPOSI_REL.dmp
Job "BSSDBA"."SYS_EXPORT_TABLE_01" successfully completed at Wed Jan 25 16:30:43 2017 elapsed 0 00:00:17

\[oracle:sit2billdb01:SIT2BILL|$ /export/home/oracle\] cd /orawork/JHYOO
\[oracle:sit2billdb01:SIT2BILL|$ /orawork/JHYOO\] ls
1.txt                              SIT2BILL_20170113.dmp              crt_view.sql                       sit2bill_exp.par
CALL_PTRN_SUM.sql                  SIT2BILL_20170113.log              exp.sh                             tbl_list.par
PA2_DATA.dmp                       TMP_PR_PROD_GROUP_COMPOSI_REL.dmp  sit2bill_20170112.dmp
PA2_DATA.log                       TMP_PR_PROD_GROUP_COMPOSI_REL.log  sit2bill_20170112.log
\[oracle:sit2billdb01:SIT2BILL|$ /orawork/JHYOO\] ls -rlt TMP_PR_PROD_GROUP_COMPOSI_REL.\*
\-rw-r-----   1 oracle   oinstall  352256 Jan 25 16:30 TMP_PR_PROD_GROUP_COMPOSI_REL.dmp
\-rw-r--r--   1 oracle   oinstall    1397 Jan 25 16:30 TMP_PR_PROD_GROUP_COMPOSI_REL.log
\[oracle:sit2billdb01:SIT2BILL|$ /orawork/JHYOO\] scp ./TMP_PR_PROD_GROUP_COMPOSI_REL.dmp ora11204@10.217.159.237:/ora_pump/
Access to this computer system and associated network, computer resources or data is restricted to authorized individual. This computer and related networks, resources or data may only be used for business purpose of our company and its customers. Use by unauthorized or for an unauthorized purpose is a violation of our Security policy. Violators will be prosecuted.
Password:
Password:
TMP_PR_PROD_GROUP_CO 100% |\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*|   344 KB    00:00   
\[oracle:sit2billdb01:SIT2BILL|$ /orawork/JHYOO\]
\[oracle:sit2billdb01:SIT2BILL|$ /orawork/JHYOO\]

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
\*\*\*\*\*\*\*\*\*mitdb\*\*\*\*\*\*\*\*\*\*\*\*
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
login as: ora11204
Using keyboard-interactive authentication.
Password:
Using keyboard-interactive authentication.
Password:
Last login: Wed Jan 25 16:32:38 2017 from 10.217.159.152
Oracle Corporation      SunOS 5.11      11.2    December 2014
\[ora11204:mitdb01:MITDB1|$ /export/home/ora11204\] cd /ora_pump
\[ora11204:mitdb01:MITDB1|$ /ora_pump\] ls
0310                                     PA2                                      imp_TMP_ERR_M_AB_BAK.log                 solaris.sparc64_12102_grid_2of2.zip
AC_SVC_CONT_PROD_APD_HST.log             TB_BPMHRSLFEEDTLNS.log                   imp_tts_mitdb_20160310.log               tmp
B2B_SVC_CNTR_PRDC_APND_HIST.log          TMP_CNTPLC_ZIP_UPD.dmp                   import.log                               tts
CM_ADM_FEE_ICG_TXN.log                   TMP_ERR_M_AB_BAK.dmp                     install                                  tts.par
ESB_META.dmp                             TMP_PR_PROD_GROUP_COMPOSI_REL.dmp        jhyoo                                    tts_mitdb_20160310.log
ESB_META_exp.log                         TTS_BACK.tgz                             kms                                      tts_mitdb_20160310_02.log
JG                                       YJ                                       solaris.sparc64_12102_database_1of2.zip
JSR                                      YS                                       solaris.sparc64_12102_database_2of2.zip
NBSSD-23856.log                          full_meta_mitdb_20160310.log             solaris.sparc64_12102_grid_1of2.zip
\[ora11204:mitdb01:MITDB1|$ /ora_pump\] scp TMP_PR_PROD_GROUP_COMPOSI_REL.dmp oracle@10.219.10.103:/orawork/JHYOO
^C\[ora11204:mitdb01:MITDB1|$ /ora_pump\] ls
0310                                     PA2                                      imp_TMP_ERR_M_AB_BAK.log                 solaris.sparc64_12102_grid_2of2.zip
AC_SVC_CONT_PROD_APD_HST.log             TB_BPMHRSLFEEDTLNS.log                   imp_tts_mitdb_20160310.log               tmp
B2B_SVC_CNTR_PRDC_APND_HIST.log          TMP_CNTPLC_ZIP_UPD.dmp                   import.log                               tts
CM_ADM_FEE_ICG_TXN.log                   TMP_ERR_M_AB_BAK.dmp                     install                                  tts.par
ESB_META.dmp                             TMP_PR_PROD_GROUP_COMPOSI_REL.dmp        jhyoo                                    tts_mitdb_20160310.log
ESB_META_exp.log                         TTS_BACK.tgz                             kms                                      tts_mitdb_20160310_02.log
JG                                       YJ                                       solaris.sparc64_12102_database_1of2.zip
JSR                                      YS                                       solaris.sparc64_12102_database_2of2.zip
NBSSD-23856.log                          full_meta_mitdb_20160310.log             solaris.sparc64_12102_grid_1of2.zip
\[ora11204:mitdb01:MITDB1|$ /ora_pump\] scp TMP_PR_PROD_GROUP_COMPOSI_REL.dmp oracle@10.219.10.103:/orawork/JHYOO

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
\*\*\*\*\*\*\*\*\*sbilldb\*\*\*\*\*\*\*\*\*\*
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

login as: oracle
Using keyboard-interactive authentication.
Password:
Last login: Wed Jan 25 14:36:30 2017 from 10.222.111.2
Oracle Corporation      SunOS 5.11      11.3    June 2016
\[oracle:sbilldb01:SBILLDB1|$ /export/home/oracle\] ss

SQL\*Plus: Release 12.1.0.2.0 Production on Wed Jan 25 16:34:57 2017

Copyright (c) 1982, 2014, Oracle.  All rights reserved.

Connected to:
Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
With the Partitioning, Real Application Clusters, Automatic Storage Management, OLAP,
Advanced Analytics and Real Application Testing options

SQL> select \* from dba_directories;

OWNER
\--------------------------------------------------------------------------------
DIRECTORY_NAME
\--------------------------------------------------------------------------------
DIRECTORY_PATH
\--------------------------------------------------------------------------------
ORIGIN_CON_ID
\-------------
SYS
ORACLE_HOME
/
            0

OWNER
\--------------------------------------------------------------------------------
DIRECTORY_NAME
\--------------------------------------------------------------------------------
DIRECTORY_PATH
\--------------------------------------------------------------------------------
ORIGIN_CON_ID
\-------------
SYS
ORACLE_BASE
/
            0

OWNER
\--------------------------------------------------------------------------------
DIRECTORY_NAME
\--------------------------------------------------------------------------------
DIRECTORY_PATH
\--------------------------------------------------------------------------------
ORIGIN_CON_ID
\-------------
SYS
OPATCH_LOG_DIR
/oracle/app/oracle/product/12.1.0/QOpatch
            0

OWNER
\--------------------------------------------------------------------------------
DIRECTORY_NAME
\--------------------------------------------------------------------------------
DIRECTORY_PATH
\--------------------------------------------------------------------------------
ORIGIN_CON_ID
\-------------
SYS
OPATCH_SCRIPT_DIR
/oracle/app/oracle/product/12.1.0/QOpatch
            0

OWNER
\--------------------------------------------------------------------------------
DIRECTORY_NAME
\--------------------------------------------------------------------------------
DIRECTORY_PATH
\--------------------------------------------------------------------------------
ORIGIN_CON_ID
\-------------
SYS
OPATCH_INST_DIR
/oracle/app/oracle/product/12.1.0/OPatch
            0

OWNER
\--------------------------------------------------------------------------------
DIRECTORY_NAME
\--------------------------------------------------------------------------------
DIRECTORY_PATH
\--------------------------------------------------------------------------------
ORIGIN_CON_ID
\-------------
SYS
DATA_PUMP_DIR
/oracle/app/oracle/product/12.1.0/rdbms/log/
            0

OWNER
\--------------------------------------------------------------------------------
DIRECTORY_NAME
\--------------------------------------------------------------------------------
DIRECTORY_PATH
\--------------------------------------------------------------------------------
ORIGIN_CON_ID
\-------------
SYS
XSDDIR
/oracle/app/oracle/product/12.1.0/rdbms/xml/schema
            0

OWNER
\--------------------------------------------------------------------------------
DIRECTORY_NAME
\--------------------------------------------------------------------------------
DIRECTORY_PATH
\--------------------------------------------------------------------------------
ORIGIN_CON_ID
\-------------
SYS
D_MIG
/orawork/mig
            0

OWNER
\--------------------------------------------------------------------------------
DIRECTORY_NAME
\--------------------------------------------------------------------------------
DIRECTORY_PATH
\--------------------------------------------------------------------------------
ORIGIN_CON_ID
\-------------
SYS
D_CRK
/orawork/crk
            0

OWNER
\--------------------------------------------------------------------------------
DIRECTORY_NAME
\--------------------------------------------------------------------------------
DIRECTORY_PATH
\--------------------------------------------------------------------------------
ORIGIN_CON_ID
\-------------
SYS
YJ_DIR
/orawork/YJ
            0

OWNER
\--------------------------------------------------------------------------------
DIRECTORY_NAME
\--------------------------------------------------------------------------------
DIRECTORY_PATH
\--------------------------------------------------------------------------------
ORIGIN_CON_ID
\-------------
SYS
J_MIG
/orawork/JSR
            0

OWNER
\--------------------------------------------------------------------------------
DIRECTORY_NAME
\--------------------------------------------------------------------------------
DIRECTORY_PATH
\--------------------------------------------------------------------------------
ORIGIN_CON_ID
\-------------
SYS
YS_DIR
/orawork/YS
            0

OWNER
\--------------------------------------------------------------------------------
DIRECTORY_NAME
\--------------------------------------------------------------------------------
DIRECTORY_PATH
\--------------------------------------------------------------------------------
ORIGIN_CON_ID
\-------------
SYS
JH_DIR
/orawork/JHYOO
            0

OWNER
\--------------------------------------------------------------------------------
DIRECTORY_NAME
\--------------------------------------------------------------------------------
DIRECTORY_PATH
\--------------------------------------------------------------------------------
ORIGIN_CON_ID
\-------------
SYS
JG_DIR
/ORA_PUMP/JG
            0

14 rows selected.

SQL> exit
Disconnected from Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
With the Partitioning, Real Application Clusters, Automatic Storage Management, OLAP,
Advanced Analytics and Real Application Testing options
\[oracle:sbilldb01:SBILLDB1|$ /export/home/oracle\] cd /orawork/JHYOO
\[oracle:sbilldb01:SBILLDB1|$ /orawork/JHYOO\] ls
20170123                           crt_indx.txt                       mig_01_05.log                      mig_01_11.sql
SIT2BILL_20170113.log              crt_indx2.log                      mig_01_05.sql                      mig_01_12.log
TMP_PR_PROD_GROUP_COMPOSI_REL.dmp  crt_indx2.sql                      mig_01_06.log                      mig_01_12.sql
asis_cnt.log                       ex.sh                              mig_01_06.sql                      mig_01_13.log
asis_cnt.sql                       ex_sql.sh                          mig_01_07.log                      mig_01_13.sql
asis_cnt2.log                      mig_01_01.log                      mig_01_07.sql                      mig_01_14.log
asis_cnt2.sql                      mig_01_01.sql                      mig_01_08.log                      mig_01_14.sql
c_mig_object.sql                   mig_01_02.log                      mig_01_08.sql                      mig_01_15.log
c_sc.sh                            mig_01_02.sql                      mig_01_09.log                      mig_01_15.sql
crt_index2.log                     mig_01_03.log                      mig_01_09.sql                      nohup.out
crt_index2.sql                     mig_01_03.sql                      mig_01_10.log                      sit2bill_20170112.dmp
crt_indx.log                       mig_01_04.log                      mig_01_10.sql                      sit2bill_20170112.log
crt_indx.sql                       mig_01_04.sql                      mig_01_11.log
\[oracle:sbilldb01:SBILLDB1|$ /orawork/JHYOO\] impdp 'bssdba/\*\*\*\*\*\*\*\*' directory=JH_DIR dumpfile=TMP_PR_PROD_GROUP_COMPOSI_REL.dmp tables=BILBAT.TMP_PR_PROD_GROUP_COMPOSI_REL

Import: Release 12.1.0.2.0 - Production on Wed Jan 25 16:41:56 2017

Copyright (c) 1982, 2014, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
With the Partitioning, Real Application Clusters, Automatic Storage Management, OLAP,
Advanced Analytics and Real Application Testing options
Master table "BSSDBA"."SYS_IMPORT_TABLE_01" successfully loaded/unloaded
Starting "BSSDBA"."SYS_IMPORT_TABLE_01":  bssdba/\*\*\*\*\*\*\*\* directory=JH_DIR dumpfile=TMP_PR_PROD_GROUP_COMPOSI_REL.dmp tables=BILBAT.TMP_PR_PROD_GROUP_COMPOSI_REL
Processing object type TABLE_EXPORT/TABLE/TABLE
Processing object type TABLE_EXPORT/TABLE/TABLE_DATA
. . imported "BILBAT"."TMP_PR_PROD_GROUP_COMPOSI_REL"    150.2 KB    1289 rows
Processing object type TABLE_EXPORT/TABLE/GRANT/OWNER_GRANT/OBJECT_GRANT
Processing object type TABLE_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type TABLE_EXPORT/TABLE/STATISTICS/MARKER
Job "BSSDBA"."SYS_IMPORT_TABLE_01" successfully completed at Wed Jan 25 16:42:00 2017 elapsed 0 00:00:03

\[oracle:sbilldb01:SBILLDB1|$ /orawork/JHYOO\]
