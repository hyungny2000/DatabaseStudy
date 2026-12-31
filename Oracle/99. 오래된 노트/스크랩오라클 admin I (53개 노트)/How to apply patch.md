---
source: file:///D:/Oracle/README.html#CJAIDEIA
---
[Go to primary content](file:///#BEGIN)

# Oracle® Database

Patch 23615403 - Combo of OJVM Component 11.2.0.4.160719 DB PSU + GI PSU 11.2.0.4.160719 (Jul2016)

Platform: Linux x86-64, Solaris SPARC, Solaris x86-64, IBM AIX, HP-UX Itanium

Released: July 19, 2016

From CPUJan2016 onwards, the 5th digit of the version number will be changed to reflect the release date in the format YYMMDD. See My Oracle Support Document [2061926.1](https://mosemp.us.oracle.com/epmos/faces/DocContentDisplay?id=2061926.1) for more information.

_In this document Oracle Database Home refers to Enterprise Edition or Standard Edition Database software. GI refers to Grid Infrastructure and PSU refers to Patch Set Update._

This Combo patch includes GIPSU which is RAC Rolling installable and OJVM PSU which can NOT be applied in a rolling fashion.

The GI PSU patch includes updates for both the Clusterware home and Database home.

This patch is Database Vault installable. Review My Oracle Support Document [1195205.1](https://support.oracle.com/epmos/faces/DocumentDisplay?id=1195205.1#aref_section37) for details on how to apply this patch to a Database Vault environment.

This patch is Data Guard Standby First Installable - See My Oracle Support Document [1265700.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1265700.1) _Oracle Patch Assurance - Data Guard Standby-First Patch Apply_ for details on how to remove risk and reduce downtime when applying this patch.

This document is accurate at the time of release. For any changes and additional information regarding GI PSU 11.2.0.4.160719, see these related documents that are available at My Oracle Support (`<http://support.oracle.com/>`):

		Document [854428.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=854428.1) _Patch Set Updates for Oracle Products_
	
		Document [2136752.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=2136752.1) _Oracle Grid Infrastructure Patch Set Update 11.2.0.4.160719 Known Issues_
	
		Document [2136795.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=2136795.1) _Oracle JavaVM Component 11.2.0.4.160719 Database PSU Known Issues_
	

This document includes the following sections:

		[Section 1, "Patch Information"](file:///#CACFHGGH)
	
		[Section 2, "Patch Installation and Deinstallation"](file:///#CACDHBGE)
	
		[Section 3, "Known Issues"](file:///#CACHBFEE)
	
		[Section 4, "Manual Steps for Apply/Rollback Patch"](file:///#CJAJADFE)
	
		[Section 5, "Documentation Accessibility"](file:///#BGBJHGBI)
	

## 1 Patch Information

From CPUJan2016 onwards, the 5th digit of the version number will be changed to reflect the release date in the format YYMMDD. See My Oracle Support Document [2061926.1](https://mosemp.us.oracle.com/epmos/faces/DocContentDisplay?id=2061926.1) for more information.

This is a convenience patch that includes both the OJVM Component 11.2.0.4.160719 patch and the Database GI PSU 11.2.0.4.160719 (Jul2016) patch and can be downloaded via a single zip from My Oracle Support.

The Patch contains the following list of patches:

		Patch 23054319 - OCW Patch Set Update 11.2.0.4.160719 (Jul2016)
	
		Patch 22502505 - ACFS Patch Set Update 11.2.0.4.160419 Database PSU (APR2016)
	
		Patch 23054359 - Database Patch Set Update 11.2.0.4.160719 (Jul2016)
	
		Patch 23177551 - Oracle JavaVM Component 11.2.0.4.160719 Database PSU (Jul2016)
	

## 2 Patch Installation and Deinstallation

This section describes the following topics:

		[Patch Installation Prerequisites](file:///#CJAIDEIA)
	
		[One-off Patch Conflict Detection and Resolution](file:///#CJADJIHH)
	
		[OPatch auto for GI](file:///#CJAEHFAC)
	
		[Patch Installation](file:///#CJAFDGID)
	
		[Patch Post-Installation Instructions](file:///#CJAEIBCC)
	
		[Patch Post-Installation Instructions for Databases Created or Upgraded after Installation of Patch in the Oracle Home](file:///#CJAGDIIH)
	
		[Patch Deinstallation](file:///#CJAHGFEG)
	
		[Patch Post-Deinstallation Instructions for an Oracle RAC Environment](file:///#CJACJGCH)
	

### 2.1 Patch Installation Prerequisites

You must satisfy the conditions in the following sections before applying the patch:

		[OPatch Utility Information](file:///#CJABCIDF)
	
		[OCM Configuration](file:///#CJABJAFD)
	
		[Validation of Oracle Inventory](file:///#CJABAIJD)
	
		[Download and Unzip the Patch](file:///#CJABIFCE)
	

#### 2.1.1 OPatch Utility Information

You must use the OPatch utility version 11.2.0.3.6 or later to apply this patch. Oracle recommends that you use the latest released OPatch version for 11.2 releases, which is available for download from My Oracle Support patch [6880880](https://updates.oracle.com/ARULink/PatchDetails/process_form?patch_num=6880880) by selecting ARU link for the 11.2.0.0.0 release. It is recommended that you download the Opatch utility and the patch in a shared location to be able to access them from any node in the cluster for the patch application on each node.

When patching the GI Home, a shared location on ACFS only needs to be unmounted on the node where the GI Home is being patched.

The new opatch utility should be updated in all the Oracle RAC database homes and the GI home that are being patched.

To update Opatch, use the following instructions:

1. Download the OPatch utility to a temporary directory.
	
2. For each Oracle RAC database home and the GI home that are being patched, run the following commands as the home owner to extract the OPatch utility.
	
	$ unzip <OPATCH-ZIP> -d <ORACLE_HOME>
	$ <ORACLE_HOME>/OPatch/opatch version
	

The version output of the previous command should be 11.2.0.3.6 or later.

For information about OPatch documentation, including any known issues, see My Oracle Support Document [293369.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=293369.1) _OPatch documentation list_.

#### 2.1.2 OCM Configuration

The OPatch utility will prompt for your OCM (Oracle Configuration Manager) response file when it is run. You should enter a complete path of OCM response file if you already have created this in your environment. OCM response file is required and is not optional.

If you do not have the OCM response file (`ocm.rsp`), see the following My Oracle Support Document [966023.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=966023.1) _How To Create An OCM Response File For Opatch Silent Installation_.

#### 2.1.3 Validation of Oracle Inventory

Before beginning patch application, check the consistency of inventory information for GI home and each database home to be patched. Run the following command as respective Oracle home owner to check the consistency.

$ <ORACLE_HOME>/OPatch/opatch lsinventory -detail -oh <ORACLE_HOME>

If this command succeeds, it lists the Oracle components that are installed in the home. Save the output so you have the status prior to the patch apply.

If this command fails, contact Oracle Support Services for assistance.

#### 2.1.4 Download and Unzip the Patch

To apply the patch, it must be accessible from all nodes in the Oracle cluster. Download the patch and unzip it to a shared location, this is called the `<UNZIPPED_PATCH_LOCATION>`. This directory must be empty and not be `/tmp`. Additionally, the directory should have read permission for the `ORA_INSTALL` group.

$ cd <UNZIPPED_PATCH_LOCATION>

Check that the directory is empty.

$ ls

Unzip the patch as grid home owner.

$ unzip p23615403_112040\_<platform>.zip

### 2.2 One-off Patch Conflict Detection and Resolution

See My Oracle Support Document [1061295.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1061295.1) _Patch Set Updates - One-off Patch Conflict Resolution_ to determine, for each conflicting patch, whether a conflict resolution patch is already available, and if you need to request a new conflict resolution patch or if the conflict may be ignored.

The fastest and easiest way to determine whether you have one-off patches in the Oracle home that conflict with the patch, and to get the necessary conflict resolution patches, is to use the **Patch Recommendations** and **Patch Plans** features on the **Patches & Updates** tab in My Oracle Support. These features work in conjunction with the My Oracle Support Configuration Manager. Recorded training sessions on these features can be found in Document [603505.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=603505.1).

However, if you are not using My Oracle Support Patch Plans, the My Oracle Support Conflict Checker tool enables you to upload an OPatch inventory and check the patches that you want to apply to your environment for conflicts.

If no conflicts are found, you can download the patches. If conflicts are found, the tool finds an existing resolution to download. If no resolution is found, it will automatically request a resolution, which you can monitor in the **Plans and Patch Requests** region of the **Patches & Updates** tab.

For more information, see Knowledge Document [1091294.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1091294.1), _How to use the My Oracle Support Conflict Checker Tool_.

Note:

When performing the conflict analysis on the Database Oracle Home inventory, use the Database PSU patch instead of the Grid Infrastructure PSU patch.

### 2.3 OPatch auto for GI

The Opatch utility has automated the patch application for the Oracle Grid Infrastructure (GI) home and the Oracle RAC database homes when run with `root` privileges. It must be executed on each node in the cluster if the GI home or Oracle RAC database home is in non-shared storage. The utility should not be run in parallel on the cluster nodes.

For more information about `opatch auto`, see My Oracle Support Document [1339140.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1339140.1) _FAQ: OPatch/Patch Questions/Issues for Oracle Clusterware (Grid Infrastructure or CRS) and RAC Environments_.

For detailed patch installation instructions, see [Section 2.4, "Patch Installation"](file:///#CJAFDGID).

### 2.4 Patch Installation

The patch instructions will differ based on the configuration of the Grid infrastructure and the Oracle RAC database homes. Patching instructions for Oracle RAC Database Homes and GI together are listed below.

The most common configurations are listed as follows:

		<file:///#CJAJAABH>[**Case 1: GI Home and the Database Homes that are not shared and ACFS file system is not configured**.](file:///#CJAIIJJH)
	
		[**Case 2: GI Home is not shared, Database Home is shared, ACFS may be used**.](file:///#CJAIIJFF)
	

For other configurations listed below, see My Oracle Support Document [1641136.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1641136.1):

		GI Home is not shared, the Database Home is not shared, ACFS may be used.
	
		Patching Oracle RAC Database Homes.
	
		Patching GI Home alone.
	
		Patching Oracle Restart Home.
	
		Patching a software only GI Home installation or before the GI Home is configured.
	

Patching Oracle RAC Database Homes and GI Together

		**Case 1: GI Home and the Database Homes that are not shared and ACFS file system is not configured**.
	
	As root user, execute the following command on each node of the cluster:
	
	\# opatch auto <UNZIPPED_PATCH_LOCATION>/23615403 -ocmrf <ocm response file>
	
		**Case 2: GI Home is not shared, Database Home is shared, ACFS may be used**.
	
	Patching instructions:
	
	1. From the Oracle database home, make sure to stop the Oracle RAC databases running on all nodes. **As the database home owner execute:**
		
		$ <ORACLE_HOME>/bin/srvctl stop database –d <db-unique-name>
		
	2. On the 1st node, unmount the ACFS file systems. See My Oracle Support Document [1494652.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1494652.1) for unmounting ACFS file systems.
		
	3. On the 1st node, apply the patch to the GI Home using the `opatch auto` command. **As root user, execute the following command:**
		
		\# opatch auto <UNZIPPED_PATCH_LOCATION>/23615403 -ocmrf <ocm response file>
		
	4. If the message, "A system reboot is recommended before using ACFS” is shown, then a reboot must be issued before continuing. Failure to do so will result in running with an unpatched ACFS\\ADVM\\OKS driver.
		
	5. On the 1st node, remount ACFS file systems. See My Oracle Support Document [1494652.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1494652.1) for mounting ACFS file systems.
		
	6. On the 1st node, apply the patch to the Database home using the `opatch auto` command. Since the Database home is shared, this operation will patch the Database home across the cluster. Note that a USM only patch cannot be applied to a database home. **As root user, execute the following command:**
		
		\# opatch auto <UNZIPPED_PATCH_LOCATION>/23615403 -oh <DATABASE_HOME> -ocmrf <ocm response file>
		
	7. On the 1st node only, restart the Oracle instance, which you have previously stopped in Step [1](file:///#CJAGHJAC). **As the database home owner execute:**
		
		$ <ORACLE_HOME>/bin/srvctl start instance –d <db-unique-name> -n <nodename>
		
	8. On the 2nd (next) node, unmount the ACFS file systems. See My Oracle Support Document [1494652.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1494652.1) for unmounting ACFS file systems.
		
	9. On the 2nd node, apply the patch to GI Home using the `opatch auto` command. **As root user, execute the following command:**
		
		\# opatch auto <UNZIPPED_PATCH_LOCATION>/23615403 -oh <GI_HOME> -ocmrf <ocm response file>
		
	10. If the message, "A system reboot is recommended before using ACFS” is shown, then a reboot must be issued before continuing. Failure to do so will result in running with an unpatched ACFS\\ADVM\\OKS driver.
		
	11. On the 2nd node, running the `opatch auto` command in Step [9](file:///#CJACICIG) will restart the stack.
		
	12. On the 2nd node, remount ACFS file systems. See My Oracle Support Document [1494652.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1494652.1) for mounting ACFS file systems.
		
	13. On the 2nd node only, restart the Oracle instance, which you have previously stopped in Step [1](file:///#CJAGHJAC). **As the database home owner execute:**
		
		$ <ORACLE_HOME>/bin/srvctl start instance –d <db-unique-name> -n <nodename>
		
	14. Repeat Steps [8](file:///#CJAEGJED) through [13](file:///#CJACHJBH) for all remaining nodes of the cluster.
		

### 2.5 Patch Post-Installation Instructions

After installing the patch, perform the following actions:

1. Apply conflict resolution patches as explained in [Section 2.5.1](file:///#CJAIJDDG).
	
2. If applying a PSU, load modified SQL files into the database, as explained in [Section 2.5.2](file:///#CJABIEHA).
	
3. Upgrade Oracle Recovery Manager catalog, as explained in [Section 2.5.3](file:///#CJADGABI).
	

#### 2.5.1 Applying Conflict Resolution Patches

Apply the patch conflict resolution one-off patches that were determined to be needed when you performed the steps in [Section 2.2, "One-off Patch Conflict Detection and Resolution"](file:///#CJADJIHH).

#### 2.5.2 Loading Modified SQL Files into the Database

The following steps load modified SQL files into the database. For an Oracle RAC environment, perform these steps on _only one node_.

1. For each database instance running on the Oracle home being patched, connect to the database using SQL\*Plus. Connect as `SYSDBA` and run the `catbundle.sql` script as follows:
	
	cd $ORACLE_HOME/rdbms/admin
	sqlplus /nolog
	SQL> CONNECT / AS SYSDBA
	SQL> STARTUP
	SQL> @catbundle.sql psu apply
	SQL> QUIT
	
	The `catbundle.sql` execution is reflected in the `dba_registry_history` view by a row associated with bundle series `PSU`.
	
	For information about the `catbundle.sql` script, see My Oracle Support Document [605795.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=605795.1) _Introduction to Oracle Database catbundle.sql_.
	
2. If the OJVM PSU was applied for a previous GI PSU patch, you may see invalid Java classes after execution of the `catbundle.sql` script in the previous step. If this is the case, run `utlrp.sql` to re-validate these Java classes.
	
	cd $ORACLE_HOME/rdbms/admin
	sqlplus /nolog
	SQL> CONNECT / AS SYSDBA
	SQL> @utlrp.sql
	
3. Check the following log files in `$ORACLE_BASE/cfgtoollogs/catbundle` for any errors:
	
	catbundle_PSU\__<database SID>_\_APPLY\__<TIMESTAMP>_.log
	catbundle_PSU\__<database SID>_\_GENERATE\_<_TIMESTAMP>_.log
	
	where _TIMESTAMP_ is of the form _YYYYMMMDD_HH_MM_SS_. If there are errors, see [Section 3, "Known Issues"](file:///#CACHBFEE).
	
4. This patch now includes the OJVM Mitigation patch (Patch:19721304). If an OJVM PSU is installed or planned to be installed, no further actions are necessary. Otherwise, the workaround of using the OJVM Mitigation patch can be activated. As `SYSDBA` do the following from the `admin` directory:
	
	SQL > @dbmsjdev.sql
	SQL > exec dbms_java_dev.disable
	
	For more information on the OJVM mitigation patch, see Document [1929745.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1929745.1) _Oracle Recommended Patches -- "Oracle JavaVM Component Database PSU" (OJVM PSU) Patches_.
	

#### 2.5.3 Upgrade Oracle Recovery Manager Catalog

If you are using the Oracle Recovery Manager, the catalog needs to be upgraded. Enter the following command to upgrade it:

$ rman catalog username/password@alias
RMAN> UPGRADE CATALOG;

#### 2.5.4 Post install steps for OJVM

The following steps load modified SQL files into the database. For an Oracle RAC environment, perform these steps on only one node.

1. Install the SQL portion of the patch by running the following command for a single instance environment.
	
	cd $ORACLE_HOME/sqlpatch/23177551
	sqlplus /nolog
	SQL> CONNECT / AS SYSDBA
	SQL> startup upgrade
	SQL> @postinstall.sql
	SQL> shutdown
	SQL> startup
	
	For an Oracle RAC environment, reload the packages on one of the nodes using the following commands. Make sure no other instance of the database is up on the remote nodes.
	
	cd $ORACLE_HOME/sqlpatch/23177551
	sqlplus /nolog
	SQL> CONNECT / AS SYSDBA
	SQL> STARTUP
	SQL> alter system set cluster_database=false scope=spfile;
	SQL> SHUTDOWN
	SQL> STARTUP UPGRADE
	SQL> @postinstall.sql
	SQL> alter system set cluster_database=true scope=spfile;
	SQL> SHUTDOWN
	SQL> STARTUP 
	
2. After installing the SQL portion of the patch, some packages could become INVALID. This will get recompiled upon access or you can run `utlrp.sql` to get them back into a VALID state.
	
	cd $ORACLE_HOME/rdbms/admin
	sqlplus /nolog
	SQL> CONNECT / AS SYSDBA
	SQL> @utlrp.sql
	
3. If there are errors, see [Section 3, "Known Issues"](file:///#CACHBFEE).
	

### 2.6 Patch Post-Installation Instructions for Databases Created or Upgraded after Installation of Patch in the Oracle Home

This section describes the following topics:

		[Loading Modified SQL Files into the Database](file:///#CJADABID)
	
		[Post Install Steps for OJVM](file:///#CJADBFJI)
	

#### 2.6.1 Loading Modified SQL Files into the Database

These instructions are for a database that is created or upgraded _**after**_ the installation of the patch.

You must execute the steps in [Section 2.5.2, "Loading Modified SQL Files into the Database"](file:///#CJABIEHA) for any _new_ database _only if_ it was created by any of the following methods:

		Using DBCA (Database Configuration Assistant) to select a sample database (General, Data Warehouse, Transaction Processing)
	
		Using a script that was created by DBCA that creates a database from a sample database
	

There are no actions required for databases that have been _upgraded_.

#### 2.6.2 Post Install Steps for OJVM

You must execute the steps in [Section 2.5.4, "Post install steps for OJVM"](file:///#CJACGFBC) for any new or upgraded database.

### 2.7 Patch Deinstallation

The patch rollback instructions will differ based on the configuration of the Grid infrastructure and the Oracle RAC database homes. Roll Back instructions for Oracle RAC Database Homes and GI are listed below.

The most common configurations are listed as follows:

		[**Case 1: GI Home and Database Homes that are not shared and ACFS file system is not configured.**](file:///#CJAHCJHB)
	
		[**Case 2: GI Home is not shared, Database Home is shared and ACFS may be used.**](file:///#CJABHEII)
	

For other configurations listed below, see My Oracle Support Document [1641136.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1641136.1):

		GI Home is not shared, the Database Home is not shared, ACFS may be used.
	
		Rolling back from Oracle RAC Database Homes.
	
		Rolling back from GI Home alone.
	
		Rolling back the patch from Oracle Restart Home.
	
		Rolling back the patch from a software only GI Home installation or before the GI Home is configured.
	

Roll Back the Oracle RAC Database Homes and GI Together

		**Case 1: GI Home and Database Homes that are not shared and ACFS file system is not configured.**
	
	As root user, execute the following command on each node of the cluster.
	
	\# opatch auto <UNZIPPED_PATCH_LOCATION>/23615403 -rollback -ocmrf <ocm response file>
	
	If the message, "A system reboot is recommended before using ACFS" is shown, then a reboot must be issued before continuing. Failure to do so will result in running with an unpatched ACFS\\ADVM\\OKS driver.
	
		**Case 2: GI Home is not shared, Database Home is shared and ACFS may be used.**
	
	1. From the Oracle database home, make sure to stop the Oracle RAC databases running on all nodes. **As the database home owner execute:**
		
		$ <ORACLE_HOME>/bin/srvctl stop database –d <db-unique-name>
		
	2. On the 1st node, unmount the ACFS file systems. See My Oracle Support Document [1494652.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1494652.1) for unmounting ACFS file systems.
		
	3. On the 1st node, roll back the patch from the GI Home using the `opatch auto` command. **As root user, execute the following command:**
		
		\# opatch auto <UNZIPPED_PATCH_LOCATION>/23615403 -oh <GI_HOME> -rollback -ocmrf <ocm response file>
		
	4. If the message, "A system reboot is recommended before using ACFS” is shown, then a reboot must be issued before continuing. Failure to do so will result in running with an unpatched ACFS\\ADVM\\OKS driver.
		
	5. On the 1st node, remount ACFS file systems. See My Oracle Support Document [1494652.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1494652.1) for mounting ACFS file systems.
		
	6. On the 1st node, roll back the patch to the Database home using the `opatch auto` command. This operation will rollback the patch to the Database home across the cluster given that it is a shared ACFS home. Note that a USM only patch cannot be applied to a Database home. **As root user, execute the following command:**
		
		\# opatch auto <UNZIPPED_PATCH_LOCATION>/23615403 -oh <DATABASE_HOME> -rollback -ocmrf <ocm response file>
		
	7. On the 1st node only, restart the Oracle instance, which you have previously stopped in Step [1](file:///#CJADCAGB). **As the database home owner execute:**
		
		$ <ORACLE_HOME>/bin/srvctl start instance –d <db-unique-name> -n <nodename>
		
	8. On the 2nd (next) node, unmount the ACFS file systems. See My Oracle Support Document [1494652.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1494652.1) for unmounting ACFS file systems.
		
	9. On the 2nd node, roll back the patch to GI Home using the `opatch auto` command. **As root user, execute the following command:**
		
		\# opatch auto <UNZIPPED_PATCH_LOCATION>/23615403 -oh <GI_HOME> -rollback -ocmrf <ocm response file>
		
	10. If the message, "A system reboot is recommended before using ACFS” is shown, then a reboot must be issued before continuing. Failure to do so will result in running with an unpatched ACFS\\ADVM\\OKS driver.
		
	11. On the 2nd node, running the `opatch auto` command in Step [9](file:///#CJAHADDA) will restart the stack.
		
	12. On the 2nd node, remount ACFS file systems. See My Oracle Support Document [1494652.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1494652.1) for mounting ACFS file systems.
		
	13. On the 2nd node only, restart the Oracle instance, which you have previously stopped in Step [1](file:///#CJADCAGB). **As the database home owner execute:**
		
		$ <ORACLE_HOME>/bin/srvctl start instance –d <db-unique-name> -n <nodename>
		
	14. Repeat Steps [8](file:///#CJABBGHI) through [13](file:///#CJAGJIAF) for all remaining nodes of the cluster.
		

### 2.8 Patch Post-Deinstallation Instructions for an Oracle RAC Environment

Follow these steps _**only on**_ the node for which the steps in [Section 2.5.2, "Loading Modified SQL Files into the Database"](file:///#CJABIEHA) were executed during the patch application.:

1. Start all database instances running from the Oracle home. (For more information, see _Oracle Database Administrator's Guide_.)
	
2. For each database instance running out of the `ORACLE_HOME`, connect to the database using SQL\*Plus as `SYSDBA` and run the rollback script as follows:
	
	cd $ORACLE_HOME/rdbms/admin
	sqlplus /nolog
	SQL> CONNECT / AS SYSDBA
	SQL> STARTUP
	SQL> @catbundle_PSU\__<database SID PREFIX>_\_ROLLBACK.sql
	SQL> QUIT
	
	In an Oracle RAC environment, the name of the rollback script will have the format catbundle_PSU\__<database SID PREFIX>_\_ROLLBACK.sql.
	
3. If the OJVM PSU was applied for a previous GI PSU patch, you may see invalid Java classes after execution of the `catbundle.sql` script in the previous step. If this is the case, run `utlrp.sql` to re-validate these Java classes.
	
	cd $ORACLE_HOME/rdbms/admin
	sqlplus /nolog
	SQL> CONNECT / AS SYSDBA
	SQL> @utlrp.sql
	
4. Check the log file for any errors. The log file is found in `$ORACLE_BASE/cfgtoollogs/catbundle` and is named `catbundle_PSU_``_<database SID>_``_ROLLBACK_``_<TIMESTAMP>_``.log` where _TIMESTAMP_ is of the form _YYYYMMMDD_HH_MM_SS_. If there are errors, see [Section 3, "Known Issues"](file:///#CACHBFEE).
	
5. Ensure that you verify the Oracle Inventory and compare the output with the one you ran in [Section 2.1.3, "Validation of Oracle Inventory"](file:///#CJABAIJD) and re-apply any patches that were rolled back as part of this patch apply. To verify the inventory, run the following command:
	
	$ opatch lsinventory
	

All other instances can be started and accessed as usual while you are executing the deinstallation steps.

#### 2.8.1 Post Deinstallation Instructions for OJVM

The following steps load modified SQL files into the database. For an Oracle RAC environment, perform these steps on only one node.

1. Install the SQL portion of the patch by running the following command for a single instance environment.
	
	cd $ORACLE_HOME/sqlpatch/23177551
	sqlplus /nolog
	SQL> CONNECT / AS SYSDBA
	SQL> startup upgrade
	SQL> @postdeinstall.sql
	SQL> shutdown
	SQL> startup
	
	For an Oracle RAC environment, reload the packages on one of the nodes using the following commands. Make sure no other instance of the database is up on the remote nodes.
	
	cd $ORACLE_HOME/sqlpatch/23177551
	sqlplus /nolog
	SQL> CONNECT / AS SYSDBA
	SQL> STARTUP
	SQL> alter system set cluster_database=false scope=spfile
	SQL> SHUTDOWN
	SQL> STARTUP UPGRADE
	SQL> @postdeinstall.sql
	SQL> alter system set cluster_database=true scope=spfile
	SQL> SHUTDOWN
	SQL> STARTUP 
	
2. After installing the SQL portion of the patch, some packages could become INVALID. This will get recompiled upon access or you can run `utlrp.sql` to get them back into a VALID state.
	
	cd $ORACLE_HOME/rdbms/admin
	sqlplus /nolog
	SQL> CONNECT / AS SYSDBA
	SQL> @utlrp.sql
	
3. If there are errors, see [Section 3, "Known Issues"](file:///#CACHBFEE).
	

## 3 Known Issues

For information about OPatch issues, see My Oracle Support Document [293369.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=293369.1) _OPatch documentation list_.

OJVM Known Issues

For issues documented after the release of this Oracle JavaVM Component 11.2.0.4.160719 Database PSU, see My Oracle Support Document [2136783.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=2136783.1) _Oracle JavaVM Component 12.1.0.1.160719 Database PSU Known Issues_.

Issue 1   

Relink fails for make target `jox_refresh_knlopt` when applying or rolling back this Oracle JavaVM Component 11.2.0.4.160719 Database PSU patch to or from a database home.

See My Oracle Support Document [1933203.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1933203.1) _Relink Fails for make target 'jox_refresh_knlopt' with "Oracle JavaVM Component Database PSU" Patch_ for more information.

Issue 2   

There could be errors seen if postinstallation or postdeinstallation steps have not been run correctly. This happens when the Java system `classes.bin` in the database does not match that of the oracle executable.

To recover from this issue, complete the postinstallation (see [Section 2.5.4, "Post install steps for OJVM"](file:///#CJACGFBC)) or postdeinstallation (see [Section 2.8.1, "Post Deinstallation Instructions for OJVM"](file:///#CJAGDAHF)), which will load updated `classes.bin` into memory and resolves the inconsistency.

Issue 3   

If Oracle Database Vault is enabled, the following error can occur during the execution of the Post Installation or Deinstallation steps:

initjvmaux.drop_sros();
 
EXECUTE IMMEDIATE 'create or replace java system';
...
ORA-01031: insufficient privileges
ORA-06512: at "SYS.INITJVMAUX", line 535
ORA-06512: at line 3

To recover from this issue, see the following My Oracle Support Document [1935120.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1935120.1) _ORA-01031 during Post Install / De-install for Database PSU or OJVM PSU_

GIPSU Known Issues

For issues documented after the release of this PSU, see My Oracle Support Document [2136752.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=2136752.1) _Oracle Grid Infrastructure Patch Set Update 11.2.0.4.160719 Known Issues_.

This section includes the following known issues:

Issue 1   

When Trace File Analyzer (TFA) is patched as part of a PSU, any rollback of the PSU will not roll back any patch applied to TFA. This is intended behavior, but if there are any issues with patching TFA itself, then manual steps will be required to recover.

If a PSU has been rolled back and due to some issue with patching TFA it has to be reinstalled, then you should:

1. Remove TFA by executing the following command on each node as the root user:
	
	GIHOME/tfa/<nodename>/tfa_home/bin/uninstalltfa.sh -local
	
2. Reinstall the previous TFA version by executing the following command on each node as the root user:
	
	GIHOME/crs/install/tfa_setup.sh -crshome <path to GIHOME> -silent
	

If a PSU is installed but not rolled back and there are issues with TFA, then contact Oracle Support to help resolve the TFA issues.

Issue 2   

After rolling back using `opatch auto` from the Oracle Grid infrastructure Patch Set Update 11.2.0.4.4, database and listener resources are going to be offline.

You should start the database and listener resources using the `srvctl` command.

When performing any further patching actions, databases and listeners may not be started up automatically for the home being patched on a node. Start up these explicitly by executing `srvctl start database` and `srvctl start listener` commands.

## 4 Manual Steps for Apply/Rollback Patch

See My Oracle Support Document [1641136.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=1641136.1) for cases where `opatch auto` cannot be used.

To install the OJVM patch, follow these steps.

1. Set your current directory to the directory where the patch is located and then run the OPatch utility by entering the following commands:
	
	$ cd <PATCH_TOP_DIR>/23177551
	
2. Install the patch by running the following command:
	
	$ opatch apply
	
3. Verify whether the patch has been successfully installed by running the following command:
	
	$ opatch lsinventory
	
	If apply fails for make target `jox_refresh_knlopt` when applying the patch to the database home, see Issue #1 in [OJVM Known Issues](file:///#CJABCECF) for more information.
	
4. Start the services from the Oracle home after all the nodes are patched.
	
5. If there are errors, see [Section 3, "Known Issues"](file:///#CACHBFEE).
	
6. For Post installation steps for OJVM, follow steps given in Section 2.5.4.
	

To rollback the OJVM patch, follow these steps.

Ensure to follow the Prerequisites as described in [Section 2.1, "Patch Installation Prerequisites"](file:///#CJAIDEIA). To deinstall the patch, follow these steps. For an Oracle RAC environment, perform these steps on each of the nodes:

1. Deinstall the patch by running the following command:
	
	$ opatch rollback -id 23177551
	
2. Start the services from the Oracle home.
	
3. Ensure that you verify the Oracle Inventory and compare the output with the one run before the patch installation and re-apply any patches that were rolled back as part of this patch apply. To verify the inventory, run the following command:
	
	$ opatch lsinventory
	
4. For Post installation steps for OJVM, follow steps given in [Section 2.5.4, "Post install steps for OJVM"](file:///#CJACGFBC)
	

## 5 Documentation Accessibility

For information about Oracle's commitment to accessibility, visit the Oracle Accessibility Program website at `<http://www.oracle.com/pls/topic/lookup?ctx=acc&id=docacc>`.

Access to Oracle Support

Oracle customers have access to electronic support through My Oracle Support. For information, visit `<http://www.oracle.com/pls/topic/lookup?ctx=acc&id=info>` or visit `<http://www.oracle.com/us/corporate/accessibility/support/index.html>` if you are hearing impaired.

* * *

Patch 23615403 - Combo of OJVM Component 11.2.0.4.160719 DB PSU + GI PSU 11.2.0.4.160719 (Jul2016)

Copyright © 2006, 2016, Oracle and/or its affiliates. All rights reserved.

This software and related documentation are provided under a license agreement containing restrictions on use and disclosure and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law, you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish, or display any part, in any form, or by any means. Reverse engineering, disassembly, or decompilation of this software, unless required by law for interoperability, is prohibited.

The information contained herein is subject to change without notice and is not warranted to be error-free. If you find any errors, please report them to us in writing.

If this is software or related documentation that is delivered to the U.S. Government or anyone licensing it on behalf of the U.S. Government, the following notice is applicable:

U.S. GOVERNMENT RIGHTS Programs, software, databases, and related documentation and technical data delivered to U.S. Government customers are "commercial computer software" or "commercial technical data" pursuant to the applicable Federal Acquisition Regulation and agency-specific supplemental regulations. As such, the use, duplication, disclosure, modification, and adaptation shall be subject to the restrictions and license terms set forth in the applicable Government contract, and, to the extent applicable by the terms of the Government contract, the additional rights set forth in FAR 52.227-19, Commercial Computer Software License (December 2007). Oracle America, Inc., 500 Oracle Parkway, Redwood City, CA 94065.

This software or hardware is developed for general use in a variety of information management applications. It is not developed or intended for use in any inherently dangerous applications, including applications that may create a risk of personal injury. If you use this software or hardware in dangerous applications, then you shall be responsible to take all appropriate fail-safe, backup, redundancy, and other measures to ensure its safe use. Oracle Corporation and its affiliates disclaim any liability for any damages caused by use of this software or hardware in dangerous applications.

Oracle and Java are registered trademarks of Oracle and/or its affiliates. Other names may be trademarks of their respective owners.

Intel and Intel Xeon are trademarks or registered trademarks of Intel Corporation. All SPARC trademarks are used under license and are trademarks or registered trademarks of SPARC International, Inc. AMD, Opteron, the AMD logo, and the AMD Opteron logo are trademarks or registered trademarks of Advanced Micro Devices. UNIX is a registered trademark of The Open Group.

This software or hardware and documentation may provide access to or information on content, products, and services from third parties. Oracle Corporation and its affiliates are not responsible for and expressly disclaim all warranties of any kind with respect to third-party content, products, and services. Oracle Corporation and its affiliates will not be responsible for any loss, costs, or damages incurred due to your access to or use of third-party content, products, or services.

* * *

Copyright © 2006, 2016, Oracle and/or its affiliates. All rights reserved.
