---
source: https://docs.oracle.com/cd/B28359_01/server.111/b32009/cnfg_prd.htm#UNXAR003
---
3.3 Relinking Executables

You can relink the product executables manually by using the `relink` shell script located in the `$ORACLE_HOME/bin` directory. You must relink the product executables every time you apply an operating system patch or after an operating system upgrade.

Note:

Before relinking executables, you must shut down all executables that are running in the Oracle home directory that you are relinking. In addition, shut down applications linked with Oracle shared libraries.

Running the `relink` shell script for clusterware installations is not supported.

Depending on the products that have been installed in the Oracle home directory, the `relink` script relinks Oracle product executables.

To relink product executables, run the following command:

$ relink _argument_

In this command, _argument_ is one of the values listed in [Table 3-1](https://docs.oracle.com/cd/B28359_01/server.111/b32009/cnfg_prd.htm#g95310).

[Table 3-1](https://docs.oracle.com/cd/B28359_01/server.111/b32009/cnfg_prd.htm#g95310) describes _arguments_ for the `relink` script.

Table 3-1 Relink Script Arguments

| Argument | Description |
| :--- | :--- |
| `all` | Every product executable that has been installed |
| `oracle` | Oracle Database executable only |
| `network` | `net_client`, `net_server`, `cman` |
| `client` | `net_client`, `plsql`. Supported for client installations |
| `client_sharedlib` | Supported for client shared library |
| `Oracle Multimedia` | `ctx` |
| `ctx` | Oracle Text utilities |
| `precomp` | All precompilers that have been installed |
| `utilities` | All utilities that have been installed |
| `oemagent` | `oemagent`<br><br>**Note:** To give the correct permissions to the `nmo` and `nmb` executables, you must run the `root.sh` script after relinking `oemagent`. |
| `ldap` | `ldap`, `oid` |

[Previous Page](https://docs.oracle.com/cd/B28359_01/server.111/b32009/strt_stp.htm)
Page 6 of 19
[Next Page](https://docs.oracle.com/cd/B28359_01/server.111/b32009/admn_sqlpls.htm)
