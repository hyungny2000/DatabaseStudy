#racsrc01 - oracle user

\[oracle@racsrc01 deinstall\]$ ./deinstall
Checking for required files and bootstrapping ...
Please wait ...
Location of logs /tmp/deinstall2017-07-22_03-58-06PM/logs/

############ ORACLE DEINSTALL & DECONFIG TOOL START ############

######################### CHECK OPERATION START #########################
\## \[START\] Install check configuration ##

Checking for existence of the Oracle home location /u01/app/11.2.0/grid
Oracle Home type selected for deinstall is: Oracle Grid Infrastructure for a Cluster
Oracle Base selected for deinstall is: /u01/app/oracle
Checking for existence of central inventory location /u01/app/oraInventory
Checking for existence of the Oracle Grid Infrastructure home /u01/app/11.2.0/grid
The following nodes are part of this cluster: racsrc01,racsrc02
Checking for sufficient temp space availability on node(s) : 'racsrc01,racsrc02'

\## \[END\] Install check configuration ##

Traces log file: /tmp/deinstall2017-07-22_03-58-06PM/logs//crsdc.log
Enter an address or the name of the virtual IP used on node "racsrc01"\[racsrc01-vip\]
 >

The following information can be collected by running "/sbin/ifconfig -a" on node "racsrc01"
Enter the IP netmask of Virtual IP "192.168.0.141" on node "racsrc01"\[255.255.255.0\]
 >

Enter the network interface name on which the virtual IP address "192.168.0.141" is active
 >

Enter an address or the name of the virtual IP used on node "racsrc02"\[racsrc02-vip\]
 >

The following information can be collected by running "/sbin/ifconfig -a" on node "racsrc02"
Enter the IP netmask of Virtual IP "192.168.0.142" on node "racsrc02"\[255.255.255.0\]
 >

Enter the network interface name on which the virtual IP address "192.168.0.142" is active
 >

Enter an address or the name of the virtual IP\[\]
 >

Network Configuration check config START

Network de-configuration trace file location: /tmp/deinstall2017-07-22_03-58-06PM/logs/netdc_check2017-07-22_03-58-42-PM.log

Specify all RAC listeners (do not include SCAN listener) that are to be de-configured \[LISTENER,LISTENER_SCAN1\]:

Network Configuration check config END

Asm Check Configuration START

ASM de-configuration trace file location: /tmp/deinstall2017-07-22_03-58-06PM/logs/asmcadc_check2017-07-22_03-58-59-PM.log

ASM configuration was not detected in this Oracle home. Was ASM configured in this Oracle home (y|n) \[n\]:
ASM was not detected in the Oracle Home

######################### CHECK OPERATION END #########################

####################### CHECK OPERATION SUMMARY #######################
Oracle Grid Infrastructure Home is: /u01/app/11.2.0/grid
The cluster node(s) on which the Oracle home deinstallation will be performed are:racsrc01,racsrc02
Oracle Home selected for deinstall is: /u01/app/11.2.0/grid
Inventory Location where the Oracle home registered is: /u01/app/oraInventory
Following RAC listener(s) will be de-configured: LISTENER,LISTENER_SCAN1
ASM was not detected in the Oracle Home
Do you want to continue (y - yes, n - no)? \[n\]: y'^H
Do you want to continue (y - yes, n - no)? \[n\]: y
A log of this session will be written to: '/tmp/deinstall2017-07-22_03-58-06PM/logs/deinstall_deconfig2017-07-22_03-58-09-PM.out'
Any error messages from this session will be written to: '/tmp/deinstall2017-07-22_03-58-06PM/logs/deinstall_deconfig2017-07-22_03-58-09-PM.err'

######################## CLEAN OPERATION START ########################
ASM de-configuration trace file location: /tmp/deinstall2017-07-22_03-58-06PM/logs/asmcadc_clean2017-07-22_03-59-22-PM.log
ASM Clean Configuration END

Network Configuration clean config START

Network de-configuration trace file location: /tmp/deinstall2017-07-22_03-58-06PM/logs/netdc_clean2017-07-22_03-59-22-PM.log

De-configuring RAC listener(s): LISTENER,LISTENER_SCAN1

De-configuring listener: LISTENER
    Stopping listener: LISTENER
    Warning: Failed to stop listener. Listener may not be running.
Listener de-configured successfully.

De-configuring listener: LISTENER_SCAN1
    Stopping listener: LISTENER_SCAN1
    Warning: Failed to stop listener. Listener may not be running.
Listener de-configured successfully.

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

\---------------------------------------->

The deconfig command below can be executed in parallel on all the remote nodes. Execute the command on  the local node after the execution completes on all the remote nodes.

Run the following command as the root user or the administrator on node "racsrc02".

/tmp/deinstall2017-07-22_03-58-06PM/perl/bin/perl -I/tmp/deinstall2017-07-22_03-58-06PM/perl/lib -I/tmp/deinstall2017-07-22_03-58-06PM/crs/install /tmp/deinstall2017-07-22_03-58-06PM/crs/install/rootcrs.pl -force  -deconfig -paramfile "/tmp/deinstall2017-07-22_03-58-06PM/response/deinstall_Ora11g_gridinfrahome1.rsp"

Run the following command as the root user or the administrator on node "racsrc01".

/tmp/deinstall2017-07-22_03-58-06PM/perl/bin/perl -I/tmp/deinstall2017-07-22_03-58-06PM/perl/lib -I/tmp/deinstall2017-07-22_03-58-06PM/crs/install /tmp/deinstall2017-07-22_03-58-06PM/crs/install/rootcrs.pl -force  -deconfig -paramfile "/tmp/deinstall2017-07-22_03-58-06PM/response/deinstall_Ora11g_gridinfrahome1.rsp" -lastnode

Press Enter after you finish running the above commands

<----------------------------------------

##racsrc02 - root user

\[root@racsrc02 ~\]# /tmp/deinstall2017-07-22_03-58-06PM/perl/bin/perl -I/tmp/deinstall2017-07-22_03-58-06PM/perl/lib -I/tmp/deinstall2017-07-22_03-58-06PM/crs/install /tmp/deinstall2017-07-22_03-58-06PM/crs/install/rootcrs.pl -force  -deconfig -paramfile "/tmp/deinstall2017-07-22_03-58-06PM/response/deinstall_Ora11g_gridinfrahome1.rsp"
Using configuration parameter file: /tmp/deinstall2017-07-22_03-58-06PM/response/deinstall_Ora11g_gridinfrahome1.rsp
PRCR-1119 : Failed to look up CRS resources of ora.cluster_vip_net1.type type
PRCR-1068 : Failed to query resources
Cannot communicate with crsd
PRCR-1070 : Failed to check if resource ora.gsd is registered
Cannot communicate with crsd
PRCR-1070 : Failed to check if resource ora.ons is registered
Cannot communicate with crsd

CRS-2791: Starting shutdown of Oracle High Availability Services-managed resources on 'racsrc02'
CRS-2673: Attempting to stop 'ora.mdnsd' on 'racsrc02'
CRS-2673: Attempting to stop 'ora.crf' on 'racsrc02'
CRS-2677: Stop of 'ora.mdnsd' on 'racsrc02' succeeded
CRS-2677: Stop of 'ora.crf' on 'racsrc02' succeeded
CRS-2673: Attempting to stop 'ora.gipcd' on 'racsrc02'
CRS-2677: Stop of 'ora.gipcd' on 'racsrc02' succeeded
CRS-2673: Attempting to stop 'ora.gpnpd' on 'racsrc02'
CRS-2677: Stop of 'ora.gpnpd' on 'racsrc02' succeeded
CRS-2793: Shutdown of Oracle High Availability Services-managed resources on 'racsrc02' has completed
CRS-4133: Oracle High Availability Services has been stopped.
Removing Trace File Analyzer
Successfully deconfigured Oracle clusterware stack on this node
\[root@racsrc02 ~\]#

racsrc01 - root user (Open new window)

\[root@racsrc01 ~\]# /tmp/deinstall2017-07-22_03-58-06PM/perl/bin/perl -I/tmp/deinstall2017-07-22_03-58-06PM/perl/lib -I/tmp/deinstall2017-07-22_03-58-06PM/crs/install /tmp/deinstall2017-07-22_03-58-06PM/crs/install/rootcrs.pl -force  -deconfig -paramfile "/tmp/deinstall2017-07-22_03-58-06PM/response/deinstall_Ora11g_gridinfrahome1.rsp" -lastnode
Using configuration parameter file: /tmp/deinstall2017-07-22_03-58-06PM/response/deinstall_Ora11g_gridinfrahome1.rsp
CRS-2672: Attempting to start 'ora.cssdmonitor' on 'racsrc01'
CRS-2676: Start of 'ora.cssdmonitor' on 'racsrc01' succeeded
CRS-2672: Attempting to start 'ora.cssd' on 'racsrc01'
CRS-2672: Attempting to start 'ora.diskmon' on 'racsrc01'
CRS-2676: Start of 'ora.diskmon' on 'racsrc01' succeeded
CRS-2676: Start of 'ora.cssd' on 'racsrc01' succeeded
PRCR-1068 : Failed to query resources
Cannot communicate with crsd
PRCR-1068 : Failed to query resources
Cannot communicate with crsd
PRCR-1068 : Failed to query resources
Cannot communicate with crsd
PRCR-1068 : Failed to query resources
Cannot communicate with crsd
PRCR-1119 : Failed to look up CRS resources of ora.cluster_vip_net1.type type
PRCR-1068 : Failed to query resources
Cannot communicate with crsd
PRCR-1070 : Failed to check if resource ora.gsd is registered
Cannot communicate with crsd
PRCR-1070 : Failed to check if resource ora.ons is registered
Cannot communicate with crsd

CRS-4689: Oracle Clusterware is already stopped
CRS-2672: Attempting to start 'ora.cssdmonitor' on 'racsrc01'
CRS-2676: Start of 'ora.cssdmonitor' on 'racsrc01' succeeded
CRS-2672: Attempting to start 'ora.cssd' on 'racsrc01'
CRS-2672: Attempting to start 'ora.diskmon' on 'racsrc01'
CRS-2676: Start of 'ora.diskmon' on 'racsrc01' succeeded
CRS-2676: Start of 'ora.cssd' on 'racsrc01' succeeded
CRS-4611: Successful deletion of voting disk +DATA.
ASM de-configuration trace file location: /tmp/deinstall2017-07-22_03-58-06PM/logs/asmcadc_clean2017-07-22_04-08-23-PM.log
ASM Clean Configuration START
ASM Clean Configuration END

ASM with SID +ASM1 deleted successfully. Check /tmp/deinstall2017-07-22_03-58-06PM/logs/asmcadc_clean2017-07-22_04-08-23-PM.log for details.

CRS-2791: Starting shutdown of Oracle High Availability Services-managed resources on 'racsrc01'
CRS-2673: Attempting to stop 'ora.crf' on 'racsrc01'
CRS-2673: Attempting to stop 'ora.ctssd' on 'racsrc01'
CRS-2673: Attempting to stop 'ora.cluster_interconnect.haip' on 'racsrc01'
CRS-2673: Attempting to stop 'ora.mdnsd' on 'racsrc01'
CRS-2677: Stop of 'ora.cluster_interconnect.haip' on 'racsrc01' succeeded
CRS-2677: Stop of 'ora.crf' on 'racsrc01' succeeded
CRS-2677: Stop of 'ora.mdnsd' on 'racsrc01' succeeded
CRS-2677: Stop of 'ora.ctssd' on 'racsrc01' succeeded
CRS-2673: Attempting to stop 'ora.cssd' on 'racsrc01'
CRS-2677: Stop of 'ora.cssd' on 'racsrc01' succeeded
CRS-2673: Attempting to stop 'ora.gipcd' on 'racsrc01'
CRS-2677: Stop of 'ora.gipcd' on 'racsrc01' succeeded
CRS-2673: Attempting to stop 'ora.gpnpd' on 'racsrc01'
CRS-2677: Stop of 'ora.gpnpd' on 'racsrc01' succeeded
CRS-2793: Shutdown of Oracle High Availability Services-managed resources on 'racsrc01' has completed
CRS-4133: Oracle High Availability Services has been stopped.
Removing Trace File Analyzer
Successfully deconfigured Oracle clusterware stack on this node
\[root@racsrc01 ~\]#  

##racsrc01 - oracle user

Setting the force flag to false
Setting the force flag to cleanup the Oracle Base
Oracle Universal Installer clean START

Detach Oracle home '/u01/app/11.2.0/grid' from the central inventory on the local node : Done

Delete directory '/u01/app/11.2.0/grid' on the local node : Done

Delete directory '/u01/app/oraInventory' on the local node : Done

Delete directory '/u01/app/oracle' on the local node : Done

Detach Oracle home '/u01/app/11.2.0/grid' from the central inventory on the remote nodes 'racsrc02' : Done

Delete directory '/u01/app/11.2.0/grid' on the remote nodes 'racsrc02' : Done

Delete directory '/u01/app/oraInventory' on the remote nodes 'racsrc02' : Done

Delete directory '/u01/app/oracle' on the remote nodes 'racsrc02' : Done

Oracle Universal Installer cleanup was successful.

Oracle Universal Installer clean END

\## \[START\] Oracle install clean ##

Clean install operation removing temporary directory '/tmp/deinstall2017-07-22_03-58-06PM' on node 'racsrc01'
Clean install operation removing temporary directory '/tmp/deinstall2017-07-22_03-58-06PM' on node 'racsrc02'

\## \[END\] Oracle install clean ##

######################### CLEAN OPERATION END #########################

####################### CLEAN OPERATION SUMMARY #######################
Following RAC listener(s) were de-configured successfully: LISTENER,LISTENER_SCAN1
Oracle Clusterware is stopped and successfully de-configured on node "racsrc02"
Oracle Clusterware is stopped and successfully de-configured on node "racsrc01"
Oracle Clusterware is stopped and de-configured successfully.
Successfully detached Oracle home '/u01/app/11.2.0/grid' from the central inventory on the local node.
Successfully deleted directory '/u01/app/11.2.0/grid' on the local node.
Successfully deleted directory '/u01/app/oraInventory' on the local node.
Successfully deleted directory '/u01/app/oracle' on the local node.
Successfully detached Oracle home '/u01/app/11.2.0/grid' from the central inventory on the remote nodes 'racsrc02'.
Successfully deleted directory '/u01/app/11.2.0/grid' on the remote nodes 'racsrc02'.
Successfully deleted directory '/u01/app/oraInventory' on the remote nodes 'racsrc02'.
Successfully deleted directory '/u01/app/oracle' on the remote nodes 'racsrc02'.
Oracle Universal Installer cleanup was successful.

Run 'rm -rf /etc/oraInst.loc' as root on node(s) 'racsrc01,racsrc02' at the end of the session.

Run 'rm -rf /opt/ORCLfmap' as root on node(s) 'racsrc01,racsrc02' at the end of the session.
Run 'rm -rf /etc/oratab' as root on node(s) 'racsrc01' at the end of the session.
Oracle deinstall tool successfully cleaned up temporary directories.
#######################################################################

############# ORACLE DEINSTALL & DECONFIG TOOL END #############

\[oracle@racsrc01 deinstall\]$
