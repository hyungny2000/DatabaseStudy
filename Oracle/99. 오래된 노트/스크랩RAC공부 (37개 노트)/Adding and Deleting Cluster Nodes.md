---
source: https://docs.oracle.com/database/121/CWADD/adddelclusterware.htm#CWADD1167
---
7 Adding and Deleting Cluster Nodes

This chapter describes how to add nodes to an existing cluster, and how to delete nodes from clusters. This chapter provides procedures for these tasks for Linux, UNIX, and Windows systems.

Notes:

		Unless otherwise instructed, perform all add and delete node steps as the user that installed Oracle Clusterware.
	

		Oracle recommends that you use the cloning procedure described in [Chapter 8, "Cloning Oracle Clusterware"](https://docs.oracle.com/database/121/CWADD/clonecluster.htm#BABEDGHB) to create clusters.
	

The topics in this chapter include the following:

		[Prerequisite Steps for Adding Cluster Nodes](https://docs.oracle.com/database/121/CWADD/adddelclusterware.htm#CHDJFEEA)
	

		[Adding and Deleting Cluster Nodes on Linux and UNIX Systems](https://docs.oracle.com/database/121/CWADD/adddelclusterware.htm#CHDDCJCI)
	
		[Adding and Deleting Cluster Nodes on Windows Systems](https://docs.oracle.com/database/121/CWADD/adddelclusterware.htm#CHDDHEFF)
	

## Prerequisite Steps for Adding Cluster Nodes

Note:

Ensure that you perform the preinstallation tasks listed in [_Oracle Grid Infrastructure Installation Guide for Linux_](https://docs.oracle.com/database/121/CWLIN/prelinux.htm#CWLIN168) before adding a node to a cluster.

_Do not_ install Oracle Clusterware. The software is copied from an existing node when you add a node to the cluster.

Complete the following steps to prepare nodes to add to the cluster:

1. Make physical connections.
	
	Connect the nodes' hardware to the network infrastructure of your cluster. This includes establishing electrical connections, configuring network interconnects, configuring shared disk subsystem connections, and so on. See your hardware vendor documentation for details about this step.
	

		Install the operating system.
	
	Install a cloned image of the operating system that matches the operating system on the other nodes in your cluster. This includes installing required service patches, updates, and drivers. See your operating system vendor documentation for details about this process.
	
	Note:
	
	Oracle recommends that you use a cloned image. However, if the installation fulfills the installation requirements, then install the operating system according to the vendor documentation.
	
		Create Oracle users.
	
	You must create all Oracle users on the new node that exist on the existing nodes. For example, if you are adding a node to a cluster that has two nodes, and those two nodes have different owners for the Oracle Grid Infrastructure home and the Oracle home, then you must create those owners on the new node, even if you do not plan to install an Oracle home on the new node.
	
	Note:
	
	Perform this step only for Linux and UNIX systems.
	
	As `root`, create the Oracle users and groups using the same user ID and group ID as on the existing nodes.
	
		Ensure that SSH is configured on the node.
	
	Note:
	
	SSH is configured when you install Oracle Clusterware 12_c_. If SSH is not configured, then see [_Oracle Grid Infrastructure Installation Guide_](http://www.oracle.com/pls/topic/lookup?ctx=E50529-01&id=CWGEN) for information about configuring SSH.
	1. From the `_Grid_home_``/bin` directory on an existing node, run the CVU command to obtain a detailed comparison of the properties of the reference node with all of the other nodes that are part of your current cluster environment. Replace `_ref_node_` with the name of a node in your existing cluster against which you want CVU to compare the nodes to be added. Specify a comma-delimited list of nodes after the `-n` option. In the following example, `_orainventory_group_` is the name of the Oracle Inventory group, and `_osdba_group_` is the name of the OSDBA group:
		
		$ cluvfy comp peer \[-refnode _ref_node_\] -n _node_list_
		\[-orainv orainventory_group\] \[-osdba osdba_group\] \[-verbose\]
		
		Ensure that the Grid Infrastructure Management Repository has at least an additional 500 MB of space for each node added above four, as follows:
	
	$ oclumon manage -get repsize
	
	Add additional space, if required, as follows:
	
	$ oclumon manage -repos changerepossize _total_in_MB_
	
	See Also:
	
	["OCLUMON Command Reference"](https://docs.oracle.com/database/121/CWADD/troubleshoot.htm#CHDEEIGI) for more information about using OCLUMON
	
		Note:
	
	For the reference node, select a cluster node against which you want CVU to compare, for example, the nodes that you want to add that you specify with the `-n` option.
	

After completing the procedures in this section, you are ready to add the nodes to the cluster.

Note:

Avoid changing host names after you complete the Oracle Clusterware installation, including adding or deleting domain qualifications. Nodes with changed host names must be deleted from the cluster and added back with the new name.

## Adding and Deleting Cluster Nodes on Linux and UNIX Systems

This section explains cluster node addition and deletion on Linux and UNIX systems. The procedure in the section for adding nodes assumes that you have performed the steps in the ["Prerequisite Steps for Adding Cluster Nodes"](https://docs.oracle.com/database/121/CWADD/adddelclusterware.htm#CHDJFEEA) section.

The last step of the node addition process includes extending the Oracle Clusterware home from an Oracle Clusterware home on an existing node to the nodes that you want to add.

This section includes the following topics:

		[Adding a Cluster Node on Linux and UNIX Systems](https://docs.oracle.com/database/121/CWADD/adddelclusterware.htm#BEIHHFAG)
	

		[Deleting a Cluster Node on Linux and UNIX Systems](https://docs.oracle.com/database/121/CWADD/adddelclusterware.htm#BEIFDCAF)
	

Note:

Beginning with Oracle Clusterware 11_g_ release 2 (11.2), Oracle Universal Installer defaults to silent mode when adding nodes.

### Adding a Cluster Node on Linux and UNIX Systems

This procedure describes how to add a node to your cluster. This procedure assumes that:

		There is an existing cluster with two nodes named `node1` and `node2`
	

		You are adding a node named `node3` using a virtual node name, `node3-vip`, that resolves to an IP address, if you are not using DHCP and Grid Naming Service (GNS)
	
		You have successfully installed Oracle Clusterware on `node1` and `node2` in a local (non-shared) home, where `_Grid_home_` represents the successfully installed home
	

To add a node:

1. Ensure that you have successfully installed Oracle Clusterware on at least one node in your cluster environment. To perform the following procedure, `_Grid_home_` must identify your successfully installed Oracle Clusterware home.
	
	See Also:
	
	[_Oracle Grid Infrastructure Installation Guide_](http://www.oracle.com/pls/topic/lookup?ctx=E50529-01&id=CWGEN) for Oracle Clusterware installation instructions
	
2. Verify the integrity of the cluster and `node3`:
	
	$ cluvfy stage -pre nodeadd -n node3 \[-fixup\] \[-verbose\]
	
	You can specify the `-fixup` option to attempt to fix the cluster or node if the verification fails.
	
3. To extend the Oracle Grid Infrastructure home to the `node3`, navigate to the `_Grid_home_``/addnode` directory on `node1` and run the `addnode.sh` script as the user that installed Oracle Clusterware.
	
	To run `addnode.sh` in interactive mode, run `addnode.sh` from `_Grid_home_``/addnode`.
	
	You can also run `addnode.sh` in silent mode for both Oracle Clusterware standard Clusters and Oracle Flex Clusters.
	
	For an Oracle Clusterware standard Cluster:
	
	./addnode.sh -silent "CLUSTER_NEW_NODES={node3}" "CLUSTER_NEW_VIRTUAL\_
	  HOSTNAMES={node3-vip}"
	
	If you are adding `node3` to an Oracle Flex Cluster, then you can specify the node role on the command line, as follows:
	
	./addnode.sh -silent "CLUSTER_NEW_NODES={node3}" "CLUSTER_NEW_VIRTUAL\_
	  HOSTNAMES={node3-vip}" "CLUSTER_NEW_NODE_ROLES={hub}"
	
	Note:
	
	Hub Nodes always have VIPs but Leaf Nodes may not. If you use the preceding syntax to add multiple nodes to the cluster, then you can use syntax similar to the following, where `node3` is a Hub Node and `node4` is a Leaf Node:
	./addnode.sh -silent "CLUSTER_NEW_NODES={node3,node4}" "CLUSTER_NEW_VIRTUAL_HOSTNAMES={node3-vip,}" "CLUSTER_NEW_NODE_ROLES={hub,leaf}"
	
4. If prompted, then run the `orainstRoot.sh` script as root to populate the `/etc/oraInst.loc` file with the location of the central inventory. For example:
	
	\# /opt/oracle/oraInventory/orainstRoot.sh
	
	1. Navigate to the `_Oracle_home_``/addnode` directory on `node1` and run the `addnode.sh` script as the user that installed Oracle RAC using the following syntax:
		
		$ ./addnode.sh "CLUSTER_NEW_NODES={node3}"
		
	2. Run the `_Oracle_home_``/root.sh` script on `node3` as `root`, where `_Oracle_home_` is the Oracle RAC home.
		
5. If you have a shared Oracle home that is shared using Oracle Automatic Storage Management Cluster File System (Oracle ACFS), then do the following to extend the Oracle database home to `node3`:
	
	1. Run the `_Grid_home_``/root.sh` script on `node3` as `root`, where `_Grid_home_` is the Oracle Grid Infrastructure home.
		
6. Run the following command as the user that installed Oracle RAC from the `_Oracle_home_``/oui/bin` directory on the node you are adding to add the Oracle RAC database home:
	
	$ ./runInstaller -attachHome ORACLE_HOME="ORACLE_HOME" "CLUSTER_NODES={node3}"
	LOCAL_NODE="node3" ORACLE_HOME_NAME="_home_name_" -cfs
	
7. Navigate to the `_Oracle_home_``/addnode` directory on `node1` and run the `addnode.sh` script as the user that installed Oracle RAC using the following syntax:
	
	$ ./addnode.sh -noCopy "CLUSTER_NEW_NODES={node3}"
	
	Note:
	
	Use the `-noCopy` option because the Oracle home on the destination node is already fully populated with software.
	

		If you have a shared Oracle home on a shared file system that _is not_ Oracle ACFS, then you must first create a mount point for the Oracle RAC database home on the target node, mount and attach the Oracle RAC database home, and update the Oracle Inventory, as follows:
	
	1. Run the `srvctl config database -db` `_db_name_` command on an existing node in the cluster to obtain the mount point information.
		
		Run the following command as `root` on `node3` to create the mount point:
	
	\# mkdir -p _mount_point_path_
	
		Mount the file system that hosts the Oracle RAC database home.
	
		Run the following command as the user that installed Oracle RAC from the `_Oracle_home_``/oui/bin` directory on the node you are adding to add the Oracle RAC database home:
	
	$ ./runInstaller -attachHome ORACLE_HOME="ORACLE_HOME" "CLUSTER
	\_NODES={_local_node_name_}" LOCAL_NODE="_node_name_" ORACLE_HOME_NAME="_home_name_" -cfs
	
		Navigate to the `_Oracle_home_``/addnode` directory on `node1` and run the `addnode.sh` script as the user that installed Oracle RAC using the following syntax:
	
	$ ./addnode.sh -noCopy "CLUSTER_NEW_NODES={node3}"
	
	Note:
	
	Use the `-noCopy` option because the Oracle home on the destination node is already fully populated with software.
	
		Run the `_Grid_home_``/root.sh` script on the `node3` as `root` and run the subsequent script, as instructed.
	
	Notes:
	
			If you ran the `root.sh` script in the step [5](https://docs.oracle.com/database/121/CWADD/adddelclusterware.htm#CFHFEJIA), then you do not need to run it again.
		
	
		If you have a policy-managed database, then you must ensure that the Oracle home is cloned to the new node before you run the `root.sh` script.
	
		Start the Oracle ACFS resource on the new node by running the following command as `root` from the `_Grid_home_``/bin` directory:
	
	\# srvctl start filesystem -device _volume_device_name_ -node node3
	
	Note:
	
	Ensure the Oracle ACFS resources, including Oracle ACFS registry resource and Oracle ACFS file system resource where the Oracle home is located, are online on the newly added node.
	
		Run the following CVU command as the user that installed Oracle Clusterware to check cluster integrity. This command verifies that any number of specified nodes has been successfully added to the cluster at the network, shared storage, and clusterware levels:
	
	$ cluvfy stage -post nodeadd -n node3 \[-verbose\]
	
	See Also:
	
	`["cluvfy stage -pre | -post nodeadd"](https://docs.oracle.com/database/121/CWADD/cvu.htm#CJGBHBFD)` for more information about this CVU command
	

Check whether either a policy-managed or administrator-managed Oracle RAC database is configured to run on `node3` (the newly added node). If you configured an administrator-managed Oracle RAC database, you may need to use DBCA to add an instance to the database to run on this newly added node.

See Also:

		[_Oracle Real Application Clusters Administration and Deployment Guide_](https://docs.oracle.com/database/121/RACAD/GUID-D1BDC5B3-2041-4D1B-B5B7-ACD092B66AAC.htm#RACAD070) for more information about using DBCA to add administrator-managed Oracle RAC database instances
	

		[_Oracle Real Application Clusters Administration and Deployment Guide_](https://docs.oracle.com/database/121/RACAD/GUID-A46AFF14-33F8-4379-AEC2-5A4F4FC8199E.htm#RACAD8316) to add an Oracle RAC database instance to the target node if you configured a policy-managed Oracle RAC database
	

### Deleting a Cluster Node on Linux and UNIX Systems

This section describes the procedure for deleting a node from a cluster.

Notes:

		You can remove the Oracle RAC database instance from the node before removing the node from the cluster but this step is not required. If you do not remove the instance, then the instance is still configured but never runs. Deleting a node from a cluster does not remove a node's configuration information from the cluster. The residual configuration information does not interfere with the operation of the cluster.
	
	**See Also:** [_Oracle Real Application Clusters Administration and Deployment Guide_](https://docs.oracle.com/database/121/RACAD/GUID-BFA0BA52-0387-4B90-AAC9-9DABA85A36E1.htm#RACAD7358) for more information about deleting an Oracle RAC database instance
	

		If you delete the last node of a cluster that is serviced by GNS, then you must delete the entries for that cluster from GNS.
	
		If you have nodes in the cluster that are unpinned, then Oracle Clusterware ignores those nodes after a time and there is no need for you to remove them.
	
		If one creates node-specific configuration for a node (such as disabling a service on a specific node, or adding the node to the candidate list for a server pool) that node-specific configuration is not removed when the node is deleted from the cluster. Such node-specific configuration must be removed manually.
	
		Voting files are automatically backed up in OCR after any changes you make to the cluster.
	
		When you want to delete a Leaf Node from an Oracle Flex Cluster, you need only complete steps 1 through 4 of this procedure.
	

To delete a node from a cluster:

1. Ensure that `_Grid_home_` correctly specifies the full directory path for the Oracle Clusterware home on each node, where `_Grid_home_` is the location of the installed Oracle Clusterware software.
	
2. Run the following command as either `root` or the user that installed Oracle Clusterware to determine whether the node you want to delete is active and whether it is pinned:
	
	$ olsnodes -s -t
	
	If the node is pinned, then run the `crsctl unpin css` command. Otherwise, proceed to the next step.
	
3. On the node _you want to delete_, run the following command as the user that installed Oracle Clusterware from the `_Grid_home_``/oui/bin` directory where `_node_to_be_deleted_` is the name of the node that you are deleting:
	
	$ ./runInstaller -updateNodeList ORACLE_HOME=_Grid_home_ "CLUSTER_NODES=
	{_node_to_be_deleted_}" CRS=TRUE -silent -local
	
			For a local home, deinstall the Oracle Clusterware home from the node that you want to delete, as follows, by running the following command, where `_Grid_home_` is the path defined for the Oracle Clusterware home:
		
		$ _Grid_home_/deinstall/deinstall -local
		
		Caution:
		
				If you do not specify the `-local` flag, then the command removes the Oracle Grid Infrastructure home from every node in the cluster.
			
		
			If you cut and paste the preceding command, then paste it into a text editor before pasting it to the command line to remove any formatting this document might contain.
		
4. If you have a shared home, then run the following commands in the following order on the node you want to delete.
	
	Run the following command to deconfigure Oracle Clusterware:
	
	$ _Grid_home_/perl/bin/perl _Grid_home_/crs/install/rootcrs.pl -deconfig -force
	
	Run the following command from the `_Grid_home_``/oui/bin` directory to detach the Grid home:
	
	$ ./runInstaller -detachHome ORACLE_HOME=_Grid_home_ -silent -local
	
	Manually delete any configuration files, as prompted by the installation utility.
	
5. On any node other than the node you are deleting (except for a Leaf Node in an Oracle Flex Cluster), run the following command from the `_Grid_home_``/oui/bin` directory where `_remaining_nodes_list_` is a comma-delimited list of the nodes that are going to remain part of your cluster:
	
	$ ./runInstaller -updateNodeList ORACLE_HOME=_Grid_home_ "CLUSTER_NODES=
	{_remaining_nodes_list_}" CRS=TRUE -silent
	
	Notes:
	
			You must run this command a second time from the Oracle RAC home, where `ORACLE_HOME=``_ORACLE__RAC_HOME_` and `CRS=TRUE -silent` is omitted from the syntax, as follows:
		
		$ ./runInstaller -updateNodeList ORACLE_HOME=_ORACLE_HOME_
		 "CLUSTER_NODES={_remaining_nodes_list_}"
		
	
6. Because you do not have to run this command if you are deleting a Leaf Node from an Oracle Flex Cluster, `_remaining_nodes_list_` must list only Hub Nodes.
	
7. If you have a shared Oracle Grid Infrastructure home, then append the `-cfs` option to the command example in this step and provide a complete path location for the cluster file system.
	
8. From any node that you are _not deleting_, run the following command from the `_Grid_home_``/bin` directory as `root` to delete the node from the cluster:
	
	\# crsctl delete node -n _node_to_be_deleted_
	
9. Run the following CVU command to verify that the specified nodes have been successfully deleted from the cluster:
	
	$ cluvfy stage -post nodedel -n _node_list_ \[-verbose\]
	
	See Also:
	
	`["cluvfy stage -post nodedel"](https://docs.oracle.com/database/121/CWADD/cvu.htm#CACFEIHC)` for more information about this CVU command
	
10. If you remove a cluster node on which Oracle Clusterware is down, then determine whether the VIP for the deleted node still exists, as follows:
	
	$ srvctl config vip -node _deleted_node_name_
	
	If the VIP still exists, then delete it, as follows:
	
	$ srvctl stop vip -node _deleted_node_name_
	$ srvctl remove vip -node _deleted_node_name_
	

## Adding and Deleting Cluster Nodes on Windows Systems

This section explains cluster node addition and deletion on Windows systems. This section includes the following topics:

		[Adding a Node to a Cluster on Windows Systems](https://docs.oracle.com/database/121/CWADD/adddelclusterware.htm#CHDGFJFH)
	

		[Deleting a Cluster Node on Windows Systems](https://docs.oracle.com/database/121/CWADD/adddelclusterware.htm#CHDFGCCH)
	

See Also:

[_Oracle Grid Infrastructure Installation Guide_](http://www.oracle.com/pls/topic/lookup?ctx=E50529-01&id=CWGEN) for more information about deleting an entire cluster

### Adding a Node to a Cluster on Windows Systems

Ensure that you complete the prerequisites listed in ["Prerequisite Steps for Adding Cluster Nodes"](https://docs.oracle.com/database/121/CWADD/adddelclusterware.htm#CHDJFEEA) before adding nodes.

This procedure describes how to add a node to your cluster. This procedure assumes that:

		There is an existing cluster with two nodes named `node1` and `node2`
	

		You are adding a node named `node3`
	
		You have successfully installed Oracle Clusterware on `node1` and `node2` in a local home, where `_Grid_home_` represents the successfully installed home
	

Note:

Do not use the procedures described in this section to add cluster nodes in configurations where the Oracle database has been upgraded from Oracle Database 10_g_ release 1 (10.1) on Windows systems.

To add a node:

1. Verify the integrity of the cluster and `node3`:
	
	C:\\>cluvfy stage -pre nodeadd -n node3 \[-fixup\] \[-verbose\]
	
	You can specify the `-fixup` option and a directory into which CVU prints instructions to fix the cluster or node if the verification fails.
	
2. On `node1`, go to the `_Grid_home_``\addnode` directory and run the `addnode.bat` script, as follows:
	
	C:\\>addnode.bat "CLUSTER_NEW_NODES={node3}"
	"CLUSTER_NEW_VIRTUAL_HOSTNAMES={node3-vip}"
	
3. Run the following command on the new node:
	
	C:\\>_Grid_home_\\crs\\config\\gridconfig.bat
	
	1. For each database configured to use Oracle ACFS, run the following command from the Oracle RAC database home:
		
		C:\\> _ORACLE_HOME_/bin/srvctl stop database -db _database_unique_name_
		
		Note:
		
		Run the `srvctl config database` command to list all of the databases configured with Oracle Clusterware. Use the `srvctl config database -db` `_database_unique_name_` to find the database details. If the `_ORACLE_HOME_` path leads to the Oracle ACFS mount path, then the database uses Oracle ACFS. Use the command output to find the database instance name configured to run on the newly added node.
		
	2. Use Windows Server Manager Control to stop and delete services.
		
	3. For each of the databases and database homes collected in step [a](https://docs.oracle.com/database/121/CWADD/adddelclusterware.htm#CFHDFCEI), run the following command:
		
		C:\\> _ORACLE_HOME_/bin/srvctl start database -db _database_unique_name_
		
4. Run the following command to verify the integrity of the Oracle Clusterware components on all of the configured nodes, both the preexisting nodes and the nodes that you have added:
	
	C:\\>cluvfy stage -post crsinst -n all \[-verbose\]
	

After you complete the procedure in this section for adding nodes, you can optionally extend Oracle Database with Oracle RAC components to the new nodes, making them members of an existing Oracle RAC database.

See Also:

[_Oracle Real Application Clusters Administration and Deployment Guide_](https://docs.oracle.com/database/121/RACAD/GUID-924C2E52-4C34-4500-92FB-80A453FE14A9.htm#RACAD7348) for more information about extending Oracle Database with Oracle RAC to new nodes

Creating the OraMTS Service for Microsoft Transaction Server

Oracle Services for Microsoft Transaction Server (OraMTS) permit Oracle databases to be used as resource managers in Microsoft application-coordinated transactions. OraMTS acts as a proxy for the Oracle database to the Microsoft Distributed Transaction Coordinator (MSDTC). As a result, OraMTS provides client-side connection pooling and allows client components that leverage Oracle to participate in promotable and distributed transactions. In addition, OraMTS can operate with Oracle databases running on any operating system, given that the services themselves are run on Windows.

On releases earlier than Oracle Database 12_c_, the OraMTS service was created as part of a software-only installation. Starting with Oracle Database 12_c_, you must use a configuration tool to create this service.

Create the OraMTS service after adding a node or performing a software-only installation for Oracle RAC, as follows:

1. Open a command window.
	
2. Change directories to `%ORACLE_HOME%\bin`.
	
3. Run the OraMTSCtl utility to create the OraMTS Service, where `_host_name_` is a list of nodes on which the service should be created:
	
	C:\\..bin> oramtsctl.exe -new -host _host_name_
	

See Also:

[_Oracle Services for Microsoft Transaction Server Developer's Guide for Microsoft Windows_](https://docs.oracle.com/database/121/NTMTS/toc.htm) for more information about OraMTS, which allows Oracle databases to be used as resource managers in distributed transactions

### Deleting a Cluster Node on Windows Systems

This section describes how to delete a cluster node on Windows systems. This procedure assumes that Oracle Clusterware is installed on `node1`, `node2`, and `node3`, and that you are deleting `node3` from the cluster.

Notes:

		Oracle does not support using Oracle Enterprise Manager to delete nodes on Windows systems.
	

		If you delete the last node of a cluster that is serviced by GNS, then you must delete the entries for that cluster from GNS.
	
		You can remove the Oracle RAC database instance from the node before removing the node from the cluster but this step is not required. If you do not remove the instance, then the instance is still configured but never runs. Deleting a node from a cluster does not remove a node's configuration information from the cluster. The residual configuration information does not interfere with the operation of the cluster.
	
	**See Also:** [_Oracle Real Application Clusters Administration and Deployment Guide_](https://docs.oracle.com/database/121/RACAD/GUID-7CCBB478-056F-4701-864F-2B18D5748E61.htm#RACAD8200) for more information about deleting an Oracle RAC database instance
	

To delete a cluster node on Windows systems:

1. Only if you have a local home, on the node you want to delete, run the following command with `-local` option to update the node list:
	
	C:\\>_Grid_home_\\oui\\bin\\setup.exe -updateNodeList ORACLE_HOME=_Grid_home_ "CLUSTER_NODES=
	{_node_to_be_deleted_}" CRS=TRUE -local
	
	Note:
	
	If you are deleting a Leaf Node from an Oracle Flex Cluster, then you do not have run this command.
	
2. Run the deinstall tool on the node you want to delete to deinstall and deconfigure the Oracle Clusterware home, as follows:
	
	C:\\_Grid_home_\\deinstall\\>deinstall.bat -local
	
	Caution:
	
			If you do not specify the `-local` flag, then the command removes the Oracle Grid Infrastructure home from every node in the cluster.
		
	
3. If you cut and paste the preceding command, then paste it into a text editor before pasting it to the command line to remove any formatting this document might contain.
	
4. On any node that you are _not_ deleting, run the following command from the `_Grid_home_``\oui\bin` directory where `_remaining_nodes_list_` is a comma-delimited list of the nodes that are going to remain part of your cluster:
	
	C:\\>setup.exe –updateNodeList ORACLE_HOME=_Grid_home_
	"CLUSTER_NODES={_remaining_nodes_list_}" CRS=TRUE -silent
	
	Notes:
	
			You must run this command a second time where `ORACLE_HOME=``_ORACLE_HOME_`, and `CRS=TRUE -silent` is omitted from the syntax, as follows:
		
		C:\\>setup.exe -updateNodeList ORACLE_HOME=_ORACLE_HOME_
		 "CLUSTER_NODES={_remaining_nodes_list_}"
		
	
5. If you have a shared Oracle Grid Infrastructure home, then append the `-cfs` option to the command example in this step and provide a complete path location for the cluster file system.
	
6. On a node that you are not deleting, run the following command:
	
	C:\\>_Grid_home_\\bin\\crsctl delete node -n _node_to_be_deleted_
	
7. Run the following CVU command to verify that the specified nodes have been successfully deleted from the cluster:
	
	C:\\>cluvfy stage -post nodedel -n _node_list_ \[-verbose\]
	
	See Also:
	
	`["cluvfy stage -post nodedel"](https://docs.oracle.com/database/121/CWADD/cvu.htm#CACFEIHC)`
	
8. If you remove a cluster node on which Oracle Clusterware is down, then determine whether the VIP for the deleted node still exists, as follows:
	
	C:\\> _ORACLE_HOME_/bin/srvctl config vip -node _deleted_node_name_
	
	If the VIP still exists, then delete it, as follows:
	
	C:\\> _ORACLE_HOME_/bin/srvctl srvctl stop vip -node _deleted_node_name_
	C:\\> _ORACLE_HOME_/bin/srvctl srvctl remove vip -node _deleted_node_name_
