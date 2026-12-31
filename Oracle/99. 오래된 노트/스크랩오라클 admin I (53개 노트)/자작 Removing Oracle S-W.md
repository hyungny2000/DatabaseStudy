0) 전제조건
\- DB가 삭제되므로 디스크 또는 데이터 백업 필수

1) OCR, Voting Disk 위치 옮기기
  - OCRV 디스크그룹 생성하기

  - # /u01/app/11.2.0/grid/bin/ocrconfig -add +OCRV
  - # /u01/app/11.2.0/grid/bin/ocrconfig -delete +DATA
  - # /u01/app/11.2.0/grid/bin/ocrcheck 또는 $ ocrcheck로 ocr 위치 체크하기

  - $ crsctl query css votedisk
  - $ crsctl replace votedisk '+OCRV'

2) DB 삭제
  - DBCA를 통해 삭제 진행하면 됨.

4) DROP DISKGROUP - diskgroup을 다른 DB를 생성할 때 재활용하기 위해 필요한 과정 

\- grid\] sqlplus / as sysasm
\- sql\] alte diskgroup data dismount force;
\- sql\] drop diskgroup data force including contents;

4) Oracle S/W Remove

$ORACLE_HOME/deinstall/deinstall 실행

\[oracle@racsrc01 deinstall\]$ ls
bootstrap.pl  deinstall  deinstall.pl  deinstall.xml  jlib  readme.txt  response  sshUserSetup.sh
\[oracle@racsrc01 deinstall\]$ ./deinstall
Checking for required files and bootstrapping ...
Please wait ...
Location of logs /u01/app/oraInventory/logs/

############ ORACLE DEINSTALL & DECONFIG TOOL START ############

######################### CHECK OPERATION START #########################
\## \[START\] Install check configuration ##

Checking for existence of the Oracle home location /u01/app/oracle/product/11.2.0/dbhome_1
Oracle Home type selected for deinstall is: Oracle Real Application Cluster Database
Oracle Base selected for deinstall is: /u01/app/oracle
Checking for existence of central inventory location /u01/app/oraInventory
Checking for existence of the Oracle Grid Infrastructure home /u01/app/11.2.0/grid
The following nodes are part of this cluster: racsrc01,racsrc02
Checking for sufficient temp space availability on node(s) : 'racsrc01,racsrc02'

\## \[END\] Install check configuration ##

Network Configuration check config START

Network de-configuration trace file location: /u01/app/oraInventory/logs/netdc_check2017-07-26_11-03-42-AM.log

Network Configuration check config END

Database Check Configuration START

Database de-configuration trace file location: /u01/app/oraInventory/logs/databasedc_check2017-07-26_11-03-45-AM.log

Use comma as separator when specifying list of values as input

Specify the list of database names that are configured in this Oracle home \[\]:
Database Check Configuration END

Enterprise Manager Configuration Assistant START

EMCA de-configuration trace file location: /u01/app/oraInventory/logs/emcadc_check2017-07-26_11-04-04-AM.log

Enterprise Manager Configuration Assistant END
Oracle Configuration Manager check START
OCM check log file location : /u01/app/oraInventory/logs//ocm_check2882.log
Oracle Configuration Manager check END

######################### CHECK OPERATION END #########################

####################### CHECK OPERATION SUMMARY #######################
Oracle Grid Infrastructure Home is: /u01/app/11.2.0/grid
The cluster node(s) on which the Oracle home deinstallation will be performed are:racsrc01,racsrc02

WARNING !
Deinstall utility has detected that Oracle Clusterware processes are not running on the local node, hence entries of Real Application Cluster Databases that are being deinstalled will not be removed from Oracle Cluster Registry (OCR). For complete deinstallation of Real Application Cluster Databases, it is recommended to run the deinstall utility with Oracle Clusterware running.

Oracle Home selected for deinstall is: /u01/app/oracle/product/11.2.0/dbhome_1
Inventory Location where the Oracle home registered is: /u01/app/oraInventory
No Enterprise Manager configuration to be updated for any database(s)
No Enterprise Manager ASM targets to update
No Enterprise Manager listener targets to migrate
Checking the config status for CCR
racsrc01 : Oracle Home exists with CCR directory, but CCR is not configured
racsrc02 : Oracle Home exists with CCR directory, but CCR is not configured
CCR check is finished
Do you want to continue (y - yes, n - no)? \[n\]: y
A log of this session will be written to: '/u01/app/oraInventory/logs/deinstall_deconfig2017-07-26_11-03-36-AM.out'
Any error messages from this session will be written to: '/u01/app/oraInventory/logs/deinstall_deconfig2017-07-26_11-03-36-AM.err'

######################## CLEAN OPERATION START ########################

Enterprise Manager Configuration Assistant START

EMCA de-configuration trace file location: /u01/app/oraInventory/logs/emcadc_clean2017-07-26_11-04-04-AM.log

Updating Enterprise Manager ASM targets (if any)
Updating Enterprise Manager listener targets (if any)
Enterprise Manager Configuration Assistant END
Database de-configuration trace file location: /u01/app/oraInventory/logs/databasedc_clean2017-07-26_11-04-08-AM.log

Network Configuration clean config START

Network de-configuration trace file location: /u01/app/oraInventory/logs/netdc_clean2017-07-26_11-04-08-AM.log

De-configuring Listener configuration file on all nodes...
Listener configuration file de-configured successfully.

De-configuring Naming Methods configuration file on all nodes...
Naming Methods configuration file de-configured successfully.

De-configuring Local Net Service Names configuration file on all nodes...
Local Net Service Names configuration file de-configured successfully.

De-configuring Directory Usage configuration file on all nodes...
Directory Usage configuration file de-configured successfully.

De-configuring backup files on all nodes...
Backup files de-configured successfully.

The network configuration has been cleaned up successfully.

Network Configuration clean config END

Oracle Configuration Manager clean START
OCM clean log file location : /u01/app/oraInventory/logs//ocm_clean2882.log
Oracle Configuration Manager clean END
Setting the force flag to false
Setting the force flag to cleanup the Oracle Base
Oracle Universal Installer clean START

Detach Oracle home '/u01/app/oracle/product/11.2.0/dbhome_1' from the central inventory on the local node : Done

Delete directory '/u01/app/oracle/product/11.2.0/dbhome_1' on the local node : Done

The Oracle Base directory '/u01/app/oracle' will not be removed on local node. The directory is in use by Oracle Home '/u01/app/11.2.0/grid'.

Detach Oracle home '/u01/app/oracle/product/11.2.0/dbhome_1' from the central inventory on the remote nodes 'racsrc02' : Done

Delete directory '/u01/app/oracle/product/11.2.0/dbhome_1' on the remote nodes 'racsrc02' : Done

The Oracle Base directory '/u01/app/oracle' will not be removed on node 'racsrc02'. The directory is in use by Oracle Home '/u01/app/11.2.0/grid'.

Oracle Universal Installer cleanup was successful.

Oracle Universal Installer clean END

\## \[START\] Oracle install clean ##

Clean install operation removing temporary directory '/tmp/deinstall2017-07-26_11-03-28AM' on node 'racsrc01'
Clean install operation removing temporary directory '/tmp/deinstall2017-07-26_11-03-28AM' on node 'racsrc02'

\## \[END\] Oracle install clean ##

######################### CLEAN OPERATION END #########################

####################### CLEAN OPERATION SUMMARY #######################
Cleaning the config for CCR
As CCR is not configured, so skipping the cleaning of CCR configuration
CCR clean is finished
Successfully detached Oracle home '/u01/app/oracle/product/11.2.0/dbhome_1' from the central inventory on the local node.
Successfully deleted directory '/u01/app/oracle/product/11.2.0/dbhome_1' on the local node.
Successfully detached Oracle home '/u01/app/oracle/product/11.2.0/dbhome_1' from the central inventory on the remote nodes 'racsrc02'.
Successfully deleted directory '/u01/app/oracle/product/11.2.0/dbhome_1' on the remote nodes 'racsrc02'.
Oracle Universal Installer cleanup was successful.

Oracle deinstall tool successfully cleaned up temporary directories.
#######################################################################

############# ORACLE DEINSTALL & DECONFIG TOOL END #############

\[oracle@racsrc01 deinstall\]$ cd ..
cd: error retrieving current directory: getcwd: cannot access parent directories: No such file or directory
\[oracle@racsrc01 ..\]$ cd $ORACLE_HOME
\-bash: cd: /u01/app/oracle/product/11.2.0/dbhome_1: No such file or directory  <- 삭제된 결과 엔진영역이 조회가 되지 않는다.
