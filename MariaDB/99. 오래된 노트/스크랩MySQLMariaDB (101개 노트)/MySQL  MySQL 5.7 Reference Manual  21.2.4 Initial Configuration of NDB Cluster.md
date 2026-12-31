---
source: https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-install-configuration.html
---
### 21.2.4 Initial Configuration of NDB Cluster

In this section, we discuss manual configuration of an installed NDB Cluster by creating and editing configuration files.

NDB Cluster also provides a GUI installer which can be used to perform the configuration without the need to edit text files in a separate application. For more information, see [Section 21.2.1, “The NDB Cluster Auto-Installer”](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-install-auto.html).

For our four-node, four-host NDB Cluster (see [Cluster nodes and host computers](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-installation.html#mysql-cluster-install-nodes-hosts)), it is necessary to write four configuration files, one per node host.

		Each data node or SQL node requires a `my.cnf` file that provides two pieces of information: a connection string that tells the node where to find the management node, and a line telling the MySQL server on this host (the machine hosting the data node) to enable the [`NDBCLUSTER`](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster.html) storage engine.
	
	For more information on connection strings, see [Section 21.3.3.3, “NDB Cluster Connection Strings”](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-connection-strings.html).
	

		The management node needs a `config.ini` file telling it how many replicas to maintain, how much memory to allocate for data and indexes on each data node, where to find the data nodes, where to save data to disk on each data node, and where to find any SQL nodes.
	

**Configuring the data nodes and SQL nodes.**  The `my.cnf` file needed for the data nodes is fairly simple. The configuration file should be located in the `/etc` directory and can be edited using any text editor. (Create the file if it does not exist.) For example:

    shell> vi /etc/my.cnf2

Note

We show **vi** being used here to create the file, but any text editor should work just as well.

For each data node and SQL node in our example setup, `my.cnf` should look like this:

    [mysqld]
    # Options for mysqld process:
    ndbcluster                      # run NDB storage engine
    
    [mysql_cluster]
    # Options for NDB Cluster processes:
    ndb-connectstring=198.51.100.10  # location of management server2468101214

After entering the preceding information, save this file and exit the text editor. Do this for the machines hosting data node “A”, data node “B”, and the SQL node.

Important

Once you have started a [**mysqld**](https://dev.mysql.com/doc/refman/5.7/en/mysqld.html) process with the `ndbcluster` and `ndb-connectstring` parameters in the `[mysqld]` and `[mysql_cluster]` sections of the `my.cnf` file as shown previously, you cannot execute any [`CREATE TABLE`](https://dev.mysql.com/doc/refman/5.7/en/create-table.html) or [`ALTER TABLE`](https://dev.mysql.com/doc/refman/5.7/en/alter-table.html) statements without having actually started the cluster. Otherwise, these statements will fail with an error. This is by design.

**Configuring the management node.**  The first step in configuring the management node is to create the directory in which the configuration file can be found and then to create the file itself. For example (running as `root`):

    shell> mkdir /var/lib/mysql-cluster
    shell> cd /var/lib/mysql-cluster
    shell> vi config.ini246

For our representative setup, the `config.ini` file should read as follows:

    [ndbd default]
    # Options affecting ndbd processes on all data nodes:
    NoOfReplicas=2    # Number of replicas
    DataMemory=80M    # How much memory to allocate for data storage
    IndexMemory=18M   # How much memory to allocate for index storage
                      # For DataMemory and IndexMemory, we have used the
                      # default values. Since the "world" database takes up
                      # only about 500KB, this should be more than enough for
                      # this example NDB Cluster setup.
    ServerPort=2202   # This the default value; however, you can use any
                      # port that is free for all the hosts in the cluster
                      # Note1: It is recommended that you do not specify the port
                      # number at all and simply allow the default value to be used
                      # instead
                      # Note2: The port was formerly specified using the PortNumber 
                      # TCP parameter; this parameter is no longer available in NDB
                      # Cluster 7.5.
    
    [ndb_mgmd]
    # Management process options:
    HostName=198.51.100.10          # Hostname or IP address of MGM node
    DataDir=/var/lib/mysql-cluster  # Directory for MGM node log files
    
    [ndbd]
    # Options for data node "A":
                                    # (one [ndbd] section per data node)
    HostName=198.51.100.30          # Hostname or IP address
    NodeId=2                        # Node ID for this data node
    DataDir=/usr/local/mysql/data   # Directory for this data node's data files
    
    [ndbd]
    # Options for data node "B":
    HostName=198.51.100.40          # Hostname or IP address
    NodeId=3                        # Node ID for this data node
    DataDir=/usr/local/mysql/data   # Directory for this data node's data files
    
    [mysqld]
    # SQL node options:
    HostName=198.51.100.20          # Hostname or IP address
                                    # (additional mysqld connections can be
                                    # specified for this node for various
                                    # purposes such as running ndb_restore)24681012141618202224262830323436384042444648505254565860626466687072747678808284

Note

The `world` database can be downloaded from [http://dev.mysql.com/doc/index-other.html](https://dev.mysql.com/doc/index-other.html).

After all the configuration files have been created and these minimal options have been specified, you are ready to proceed with starting the cluster and verifying that all processes are running. We discuss how this is done in [Section 21.2.5, “Initial Startup of NDB Cluster”](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-install-first-start.html).

For more detailed information about the available NDB Cluster configuration parameters and their uses, see [Section 21.3.3, “NDB Cluster Configuration Files”](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-config-file.html), and [Section 21.3, “Configuration of NDB Cluster”](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-configuration.html). For configuration of NDB Cluster as relates to making backups, see [Section 21.5.3.3, “Configuration for NDB Cluster Backups”](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-backup-configuration.html).

Note

The default port for Cluster management nodes is 1186; the default port for data nodes is 2202. However, the cluster can automatically allocate ports for data nodes from those that are already free.
