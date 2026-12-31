---
source: https://docs.oracle.com/cd/E11882_01/rac.112/e41960/adddelunix.htm#RACAD7348
---
## Adding Oracle RAC to Nodes with Oracle Clusterware Installed

Before beginning this procedure, ensure that your existing nodes have the correct path to the `_Grid_home_` and that the `$ORACLE_HOME` environment variable is set to the Oracle RAC home.

See Also:

[_Oracle Clusterware Administration and Deployment Guide_](https://docs.oracle.com/cd/E11882_01/rac.112/e41959/adddelclusterware.htm#CWADD1167) for information about extending the Oracle Clusterware home to new nodes in a cluster

If you are using a local (non-shared) Oracle home, you must extend the Oracle RAC database home that is on an existing node (`node1` in this procedure) to a target node (`node3` in this procedure).

1. Navigate to the `$ORACLE_HOME/oui/bin` directory on `node1` and run the `addNode.sh` script using the following syntax:
	
	$ ./addNode.sh -silent "CLUSTER_NEW_NODES={node3}"
	

		Run the `$ORACLE_HOME/root.sh` script on `node3` as `root`.
	

If you are using a shared Oracle home (such as storing the Oracle home on Oracle Automatic Storage Management Cluster File System (Oracle ACFS)), then you do not have to extend the Oracle RAC database home to the target nodes because the home is shared across the nodes in the cluster.

Instead, you must first create a mount point for the Oracle RAC database home on the target node, mount and attach the Oracle home, and update the Oracle inventory, as follows:

1. Run the `srvctl config db -d` `_db_name_` command on an existing node in the cluster to obtain the mount point information.
	

		Run the following command as `root` on `node3` to create the mount point:
	
	\# mkdir -p _mount_point_path_
	
		Mount the file system that hosts the Oracle RAC database home.
	
		Run the following command from the `_Oracle_home_``/oui/bin` directory on the node you are adding to add the Oracle RAC database home:
	
	$ ./runInstaller -attachHome ORACLE_HOME="ORACLE_HOME""CLUSTER
	\_NODES={_node_list_}" LOCAL_NODE="_node_name_"
	
		Update the Oracle Inventory, as follows:
	
	$ ./runInstaller -updateNodeList ORACLE_HOME=_mount_point_path_ "CLUSTER
	\_NODES={_node_list_}"
	
	In the preceding command, `_node_list_` refers to a list of all nodes where the Oracle RAC database home is installed, including the node you are adding.
	
		Run the `_Grid_home_``/root.sh` script on the `node3` as `root` and run the subsequent script, as instructed.
	

Note:

Oracle recommends that you back up the OCR after you complete the node addition process.

You can now add an Oracle RAC database instance to the target node using either of the procedures in the following sections.

		[Adding Policy-Managed Oracle RAC Database Instances to Target Nodes](https://docs.oracle.com/cd/E11882_01/rac.112/e41960/adddelunix.htm#CEGCAGGB)
	
		[Adding Administrator-Managed Oracle RAC Database Instances to Target Nodes](https://docs.oracle.com/cd/E11882_01/rac.112/e41960/adddelunix.htm#BEIFIBIB)
	

### Adding Policy-Managed Oracle RAC Database Instances to Target Nodes

Before adding an Oracle RAC database instance, run the following command on an existing node to configure Oracle Enterprise Manager on the node where you plan to add the database instance:

$ emca -addNode db

The Oracle Enterprise Manager Configuration Assistant prompts you for database and node information.

See Also:

[_Oracle Real Application Clusters Installation Guide for Linux and UNIX_](https://docs.oracle.com/cd/E11882_01/install.112/e41962/toc.htm) for more information about configuring Oracle Enterprise Manager

You must manually add undo and redo logs, unless you store your policy-managed database on Oracle Automatic Storage Management (Oracle ASM) and [**Oracle Managed Files**](https://docs.oracle.com/cd/E11882_01/rac.112/e41960/rac_glossary.htm#BABHFFBJ) is enabled.

If there is space in a server pool to add a node and the database has been started at least once, then Oracle Clusterware adds the Oracle RAC database instance to the newly added node and no further action is necessary.

Note:

The database must have been started at least once before you can add the database instance to the newly added node.

If there is no space in any server pool, then the newly added node moves into the Free server pool. Use the `srvctl modify srvpool` command to increase the cardinality of a server pool to accommodate the newly added node, after which the node moves out of the Free server pool and into the modified server pool, and Oracle Clusterware adds the Oracle RAC database instance to the node.

### Adding Administrator-Managed Oracle RAC Database Instances to Target Nodes

Note:

The procedures in this section only apply to administrator-managed databases. Policy-managed databases use nodes when the nodes are available in the databases' server pool.

You can use either Oracle Enterprise Manager or DBCA to add Oracle RAC database instances to the target nodes. To add a database instance to a target node with Oracle Enterprise Manager, see the [_Oracle Database 2 Day + Real Application Clusters Guide_](https://docs.oracle.com/cd/E11882_01/rac.112/e17264/toc.htm) for complete information.

This section describes using DBCA to add Oracle RAC database instances under the following topics:

		[Using DBCA in Interactive Mode to Add Database Instances to Target Nodes](https://docs.oracle.com/cd/E11882_01/rac.112/e41960/adddelunix.htm#CEGEJAIH)
	

		[Using DBCA in Silent Mode to Add Database Instances to Target Nodes](https://docs.oracle.com/cd/E11882_01/rac.112/e41960/adddelunix.htm#CEGJFBJA)
	

These tools guide you through the following tasks:

		Creating a new database instance on each target node
	
		Creating and configuring high availability components
	
		Creating the Oracle Net configuration for a non-default listener from the Oracle home
	
		Starting the new instance
	
		Creating and starting services if you entered services information on the Services Configuration page
	

After adding the instances to the target nodes, you should perform any necessary service configuration procedures, as described in [Chapter 5, "Introduction to Automatic Workload Management"](https://docs.oracle.com/cd/E11882_01/rac.112/e41960/hafeats.htm#BABIAICG).

#### Using DBCA in Interactive Mode to Add Database Instances to Target Nodes

To add a database instance to a target node with DBCA in interactive mode, perform the following steps:

1. Ensure that your existing nodes have the `$ORACLE_HOME` environment variable set to the Oracle RAC home.
	

		Start DBCA by entering `dbca` at the system prompt from the `_Oracle_home_``/bin` directory.
	
	DBCA performs certain CVU checks while running. However, you can also run CVU from the command line to perform various verifications.
	
	See Also:
	
	[_Oracle Clusterware Administration and Deployment Guide_](https://docs.oracle.com/cd/E11882_01/rac.112/e41959/cvu.htm#CWADD1100) for more information about CVU
	
	DBCA displays the Welcome page for Oracle RAC. Click **Help** on any DBCA page for additional information.
	
		Select **Oracle Real Application Clusters (RAC) database**, click **Next**, and DBCA displays the Operations page.
	
		Select **Instance Management**, click **Next**, and DBCA displays the Instance Management page.
	
		Select **Add Instance** and click **Next**. DBCA displays the List of Cluster Databases page that shows the databases and their current status, such as `ACTIVE` or `INACTIVE`.
	
		From the List of Cluster Databases page, select the active Oracle RAC database to which you want to add an instance. Enter user name and password for the database user that has `SYSDBA` privileges. Click **Next** and DBCA displays the List of Cluster Database Instances page showing the names of the existing instances for the Oracle RAC database that you selected.
	
		Click **Next** to add a new instance and DBCA displays the Adding an Instance page.
	
		On the Adding an Instance page, enter the instance name in the field at the top of this page if the instance name that DBCA provides does not match your existing instance naming scheme.
	
		Review file locations for undo tablespaces and redo log groups of the new instance and click **Finish** on the Instance Storage page.
	
		Review the information on the Summary dialog and click **OK** or click **Cancel** to end the instance addition operation. DBCA displays a progress dialog showing DBCA performing the instance addition operation. When DBCA completes the instance addition operation, DBCA displays a dialog asking whether you want to perform another operation.
	
		After you terminate your DBCA session, run the following command to verify the administrative privileges on the target node and obtain detailed information about these privileges where `_nodelist_` consists of the names of the nodes on which you added database instances:
	
	cluvfy comp admprv -o db_config -d _Oracle_home_ -n _nodelist_ \[-verbose\]
	
		Perform any necessary service configuration procedures, as described in [Chapter 5, "Introduction to Automatic Workload Management"](https://docs.oracle.com/cd/E11882_01/rac.112/e41960/hafeats.htm#BABIAICG).
	

#### Using DBCA in Silent Mode to Add Database Instances to Target Nodes

You can use DBCA in silent mode to add instances to nodes on which you have extended an Oracle Clusterware home and an Oracle Database home. Before you run the `dbca` command, ensure that you have set the `ORACLE_HOME` environment variable correctly on the existing nodes. Run DBCA, supplying values for the variables described in [Table 10-1](https://docs.oracle.com/cd/E11882_01/rac.112/e41960/adddelunix.htm#CEGGDIGA),as follows:

dbca -silent -addInstance -nodeList _node_name_ -gdbName _gdb_name_
\[-instanceName _instance_name_ -sysDBAUserName _sysdba_ -sysDBAPassword _password_\]

Table 10-1 Variables in the DBCA Silent Mode Syntax

| Variable | Description |
| :--- | :--- |
| `_node_name_` | The node on which you want to add (or delete) the instance. |
| `_gdb_name_` | Global database name. |
| `_instance_name_` | Name of the instance. Provide an instance name only if you want to override the Oracle naming convention for Oracle RAC instance names. |
| `_sysdba_` | Name of the Oracle user with `SYSDBA` privileges. |
| `_password_` | Password for the `SYSDBA` user. |

Perform any necessary service configuration procedures, as described in [Chapter 5, "Introduction to Automatic Workload Management"](https://docs.oracle.com/cd/E11882_01/rac.112/e41960/hafeats.htm#BABIAICG).
