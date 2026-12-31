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

Network de-configuration trace file location: /u01/app/oraInventory/logs/netdc_check2017-07-22_03-33-05-PM.log

Network Configuration check config END

Database Check Configuration START

Database de-configuration trace file location: /u01/app/oraInventory/logs/databasedc_check2017-07-22_03-33-06-PM.log

Use comma as separator when specifying list of values as input

Specify the list of database names that are configured in this Oracle home \[\]: racsrc

\###### For Database 'racsrc' ######

Specify the type of this database (1.Single Instance Database|2.Oracle Restart Enabled Database|3.RAC Database|4.RAC One Node Database) \[2\]: 3  <- DB의 유형 3.RAC DB
Specify the list of nodes on which this database has instances \[\]: racsrc01,racsrc02  <- 삭제대상 S/W와 연관된 노드의 호스트명
Specify the list of instance names \[racsrc\]: racsrc1,racsrc2  <- 삭제대상 S/W와 연관된 INSTANCE_NAME
Specify the local instance name on node   \[\]: racsrc1 <- 현재 DEINSTALL 실행 중인 머신의 INSTANCE_NAME
Specify the diagnostic destination location of the database \[/u01/app/oracle/diag/rdbms/racsrc\]: <- DIAGNOSTIC DESTINATION 기재
Specify the storage type used by the Database ASM|FS \[\]: ASM <- FS는 파일시스템을 의미

Database Check Configuration END

Enterprise Manager Configuration Assistant START

EMCA de-configuration trace file location: /u01/app/oraInventory/logs/emcadc_check2017-07-22_03-33-45-PM.log

Checking configuration for database racsrc
Enterprise Manager Configuration Assistant END
Oracle Configuration Manager check START
OCM check log file location : /u01/app/oraInventory/logs//ocm_check7669.log
Oracle Configuration Manager check END

######################### CHECK OPERATION END #########################

####################### CHECK OPERATION SUMMARY #######################
Oracle Grid Infrastructure Home is: /u01/app/11.2.0/grid
The cluster node(s) on which the Oracle home deinstallation will be performed are:racsrc01,racsrc02
Oracle Home selected for deinstall is: /u01/app/oracle/product/11.2.0/dbhome_1
Inventory Location where the Oracle home registered is: /u01/app/oraInventory
The following databases were selected for de-configuration : racsrc
Database unique name : racsrc
Storage used : ASM
No Enterprise Manager configuration to be updated for any database(s)
No Enterprise Manager ASM targets to update
No Enterprise Manager listener targets to migrate
Checking the config status for CCR
racsrc01 : Oracle Home exists with CCR directory, but CCR is not configured
racsrc02 : Oracle Home exists with CCR directory, but CCR is not configured
CCR check is finished
Do you want to continue (y - yes, n - no)? \[n\]: y
A log of this session will be written to: '/u01/app/oraInventory/logs/deinstall_deconfig2017-07-22_03-33-00-PM.out'
Any error messages from this session will be written to: '/u01/app/oraInventory/logs/deinstall_deconfig2017-07-22_03-33-00-PM.err'

######################## CLEAN OPERATION START ########################

Enterprise Manager Configuration Assistant START

EMCA de-configuration trace file location: /u01/app/oraInventory/logs/emcadc_clean2017-07-22_03-33-45-PM.log

Updating Enterprise Manager ASM targets (if any)
Updating Enterprise Manager listener targets (if any)
Enterprise Manager Configuration Assistant END
Database de-configuration trace file location: /u01/app/oraInventory/logs/databasedc_clean2017-07-22_03-33-52-PM.log
Database Clean Configuration START racsrc
This operation may take few minutes.
Database Clean Configuration END racsrc

Network Configuration clean config START

Network de-configuration trace file location: /u01/app/oraInventory/logs/netdc_clean2017-07-22_03-34-02-PM.log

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
OCM clean log file location : /u01/app/oraInventory/logs//ocm_clean7669.log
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

Clean install operation removing temporary directory '/tmp/deinstall2017-07-22_03-32-55PM' on node 'racsrc01'
Clean install operation removing temporary directory '/tmp/deinstall2017-07-22_03-32-55PM' on node 'racsrc02'

\## \[END\] Oracle install clean ##

######################### CLEAN OPERATION END #########################

####################### CLEAN OPERATION SUMMARY #######################
Successfully de-configured the following database instances : racsrc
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
\[oracle@racsrc01 ..\]$ cd
\[oracle@racsrc01 ~\]$ ls
23615403  Desktop    Downloads  Music      oradiag_oracle                          p13390677_112040_Linux-x86-64_2of7.zip  p23615403_112040_Linux-x86-64.zip  PatchSearch.xml  Public     Videos
database  Documents  grid       nohup.out  p13390677_112040_Linux-x86-64_1of7.zip  p13390677_112040_Linux-x86-64_3of7.zip  p6880880_112000_Linux-x86-64.zip   Pictures         Templates
\[oracle@racsrc01 ~\]$ cd /u01
\[oracle@racsrc01 u01\]$ ls
app
\[oracle@racsrc01 u01\]$ cd app
\[oracle@racsrc01 app\]$ ls
11.2.0  oracle  oraInventory
\[oracle@racsrc01 app\]$ cd 11.2.0/
\[oracle@racsrc01 11.2.0\]$ ls
grid
\[oracle@racsrc01 11.2.0\]$ cd grid
\[oracle@racsrc01 grid\]$ cd ..
\[oracle@racsrc01 11.2.0\]$ cd ..
\[oracle@racsrc01 app\]$ ls
11.2.0  oracle  oraInventory
\[oracle@racsrc01 app\]$ cd oraIN
\-bash: cd: oraIN: No such file or directory
\[oracle@racsrc01 app\]$ cd oraInventory/
\[oracle@racsrc01 oraInventory\]$ ls
backup  ContentsXML  logs  oraInst.loc  orainstRoot.sh  oui
\[oracle@racsrc01 oraInventory\]$ cd ContentsXML/
\[oracle@racsrc01 ContentsXML\]$ ls
comps.xml  inventory.xml  libs.xml
\[oracle@racsrc01 ContentsXML\]$ view inventory.xml

<?xml version="1.0" standalone="yes" ?>
<!-- Copyright (c) 1999, 2013, Oracle and/or its affiliates.
All rights reserved. -->
<!-- Do not modify the contents of this file by hand. -->
<INVENTORY>
<VERSION_INFO>
   <SAVED_WITH>11.2.0.4.0</SAVED_WITH>
   <MINIMUM_VER>2.1.0.6.0</MINIMUM_VER>
</VERSION_INFO>
<HOME_LIST>
<HOME NAME="Ora11g_gridinfrahome1" LOC="/u01/app/11.2.0/grid" TYPE="O" IDX="1" CRS="true">
   <NODE_LIST>
   </NODE_LIST>
</HOME>
</HOME_LIST>
<COMPOSITEHOME_LIST>
</COMPOSITEHOME_LIST>
</INVENTORY>
~                          
 oraInventory 상에도 Oracle DB S/W에 관한 내용은 보이지 않는다. 1번 노드에서 작업했음에도 2번 노드까지 동일하게 삭제되었음을 확인하였다.
