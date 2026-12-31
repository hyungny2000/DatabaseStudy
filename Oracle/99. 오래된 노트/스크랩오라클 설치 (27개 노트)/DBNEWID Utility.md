---
source: http://docs.oracle.com/cd/B28359_01/server.111/b28319/dbnewid.htm#i1004683
---
## Changing the DBID and DBNAME of a Database

This section contains these topics:

		[Changing the DBID and Database Name](http://docs.oracle.com/cd/B28359_01/server.111/b28319/dbnewid.htm#i1004683)
	

		[Changing Only the Database ID](http://docs.oracle.com/cd/B28359_01/server.111/b28319/dbnewid.htm#CHDHADDH)
	
		[Changing Only the Database Name](http://docs.oracle.com/cd/B28359_01/server.111/b28319/dbnewid.htm#i1004734)
	
		[Troubleshooting DBNEWID](http://docs.oracle.com/cd/B28359_01/server.111/b28319/dbnewid.htm#i1004775)
	

### Changing the DBID and Database Name

The following steps describe how to change the DBID of a database. Optionally, you can change the database name as well.

1. Ensure that you have a recoverable whole database backup.
	

		Ensure that the target database is mounted but not open, and that it was shut down consistently prior to mounting. For example:
	
	SHUTDOWN IMMEDIATE
	STARTUP MOUNT
	
		Invoke the DBNEWID utility on the command line, specifying a valid user with the `SYSDBA` privilege. You will be prompted for a password. For example:
	
	% nid TARGET=SYS
	
	DBNEWID: Release 11.1.0.6.0 - Production on Tue Aug 21 05:25:22 2007
	
	Copyright (c) 1982, 2007, Oracle. All rights reserved.
	
	Password: _password_
	
	To change the database name in addition to the DBID, also specify the `DBNAME` parameter on the command line. You will be prompted for a password. This example changes the database name to `test_db`:
	
	% nid TARGET=SYS DBNAME=test_db
	
	DBNEWID: Release 11.1.0.6.0 - Production on Tue Aug 21 05:35:18 2007
	
	Copyright (c) 1982, 2007, Oracle. All rights reserved.
	
	Password: _password_
	
	The DBNEWID utility performs validations in the headers of the datafiles and control files before attempting I/O to the files. If validation is successful, then DBNEWID prompts you to confirm the operation (unless you specify a log file, in which case it does not prompt), changes the DBID (and the DBNAME, if specified, as in this example) for each datafile, including offline normal and read-only datafiles, shuts down the database, and then exits. The following is an example of what the output for this would look like:
	
	.
	.
	.
	Connected to database PROD (DBID=86997811)
	.
	.
	.
	Control Files in database:
		/oracle/TEST_DB/data/cf1.f
		/oracle/TEST_DB/data/cf2.f
	
	The following datafiles are offline clean:
		/oracle/TEST_DB/data/tbs_61.f (23)
		/oracle/TEST_DB/data/tbs_62.f (24)
		/oracle/TEST_DB/data/temp3.f (3)
	These files must be writable by this utility.
	
	The following datafiles are read-only:
		/oracle/TEST_DB/data/tbs_51.f (15)
		/oracle/TEST_DB/data/tbs_52.f (16)
		/oracle/TEST_DB/data/tbs_53.f (22)
	These files must be writable by this utility.
	
	Changing database ID from 86997811 to 1250654267
	Changing database name from PROD to TEST_DB
		Control File /oracle/TEST_DB/data/cf1.f - modified
		Control File /oracle/TEST_DB/data/cf2.f - modified
		Datafile /oracle/TEST_DB/data/tbs_01.f - dbid changed, wrote new name
		Datafile /oracle/TEST_DB/data/tbs_ax1.f - dbid changed, wrote new name
		Datafile /oracle/TEST_DB/data/tbs_02.f - dbid changed, wrote new name
		Datafile /oracle/TEST_DB/data/tbs_11.f - dbid changed, wrote new name
		Datafile /oracle/TEST_DB/data/tbs_12.f - dbid changed, wrote new name
		Datafile /oracle/TEST_DB/data/temp1.f - dbid changed, wrote new name
		Control File /oracle/TEST_DB/data/cf1.f - dbid changed, wrote new name
		Control File /oracle/TEST_DB/data/cf2.f - dbid changed, wrote new name
		Instance shut down
	
	Database name changed to TEST_DB.
	Modify parameter file and generate a new password file before restarting.
	Database ID for database TEST_DB changed to 1250654267.
	All previous backups and archived redo logs for this database are unusable.
	Database has been shutdown, open database with RESETLOGS option.
	Successfully changed database name and ID.
	DBNEWID - Completed successfully.
	
	If validation is not successful, then DBNEWID terminates and leaves the target database intact, as shown in the following sample output. You can open the database, fix the error, and then either resume the DBNEWID operation or continue using the database without changing its DBID.
	
	.
	.
	.
	Connected to database PROD (DBID=86997811)
	.
	.
	.  
	Control Files in database:
		/oracle/TEST_DB/data/cf1.f
		/oracle/TEST_DB/data/cf2.f
	 
	The following datafiles are offline clean:
		/oracle/TEST_DB/data/tbs_61.f (23)
		/oracle/TEST_DB/data/tbs_62.f (24)
		/oracle/TEST_DB/data/temp3.f (3)
	These files must be writable by this utility.
	 
	The following datafiles are read-only:
		/oracle/TEST_DB/data/tbs_51.f (15)
		/oracle/TEST_DB/data/tbs_52.f (16)
		/oracle/TEST_DB/data/tbs_53.f (22)
	These files must be writable by this utility.
	 
	The following datafiles are offline immediate:
		/oracle/TEST_DB/data/tbs_71.f (25)
		/oracle/TEST_DB/data/tbs_72.f (26)
	 
	NID-00122: Database should have no offline immediate datafiles
	  
	Change of database name failed during validation - database is intact.
	DBNEWID - Completed with validation errors.
	
		Mount the database. For example:
	
	STARTUP MOUNT
	
		Open the database in `RESETLOGS` mode and resume normal use. For example:
	
	ALTER DATABASE OPEN RESETLOGS;
	
	Make a new database backup. Because you reset the online redo logs, the old backups and archived logs are no longer usable in the current incarnation of the database.
	

### Changing Only the Database ID

To change the database ID without changing the database name, follow the steps in [Changing the DBID and Database Name](http://docs.oracle.com/cd/B28359_01/server.111/b28319/dbnewid.htm#i1004683), but in Step 3 do not specify the optional database name (DBNAME). The following is an example of the type of output that is generated when only the database ID is changed.

.
.
.
Connected to database PROD (DBID=86997811)
.
.
.  
Control Files in database:
    /oracle/TEST_DB/data/cf1.f
    /oracle/TEST_DB/data/cf2.f
 
The following datafiles are offline clean:
    /oracle/TEST_DB/data/tbs_61.f (23)
    /oracle/TEST_DB/data/tbs_62.f (24)
    /oracle/TEST_DB/data/temp3.f (3)
These files must be writable by this utility.
 
The following datafiles are read-only:
    /oracle/TEST_DB/data/tbs_51.f (15)
    /oracle/TEST_DB/data/tbs_52.f (16)
    /oracle/TEST_DB/data/tbs_53.f (22)
These files must be writable by this utility.
 
Changing database ID from 86997811 to 4004383693
    Control File /oracle/TEST_DB/data/cf1.f - modified
    Control File /oracle/TEST_DB/data/cf2.f - modified
    Datafile /oracle/TEST_DB/data/tbs_01.f - dbid changed
    Datafile /oracle/TEST_DB/data/tbs_ax1.f - dbid changed
    Datafile /oracle/TEST_DB/data/tbs_02.f - dbid changed
    Datafile /oracle/TEST_DB/data/tbs_11.f - dbid changed
    Datafile /oracle/TEST_DB/data/tbs_12.f - dbid changed
    Datafile /oracle/TEST_DB/data/temp1.f - dbid changed
    Control File /oracle/TEST_DB/data/cf1.f - dbid changed
    Control File /oracle/TEST_DB/data/cf2.f - dbid changed
    Instance shut down
 
Database ID for database TEST_DB changed to 4004383693.
All previous backups and archived redo logs for this database are unusable.
Database has been shutdown, open database with RESETLOGS option.
Succesfully changed database ID.
DBNEWID - Completed succesfully.

### Changing Only the Database Name

The following steps describe how to change the database name without changing the DBID.

1. Ensure that you have a recoverable whole database backup.
	

		Ensure that the target database is mounted but not open, and that it was shut down consistently prior to mounting. For example:
	
	SHUTDOWN IMMEDIATE
	STARTUP MOUNT
	
		Invoke the utility on the command line, specifying a valid user with the `SYSDBA` privilege (you will be prompted for a password). You must specify both the `DBNAME` and `SETNAME` parameters. This example changes the name to `test_db`:
	
	% nid TARGET=SYS DBNAME=test_db SETNAME=YES
	
	DBNEWID: Release 11.1.0.6.0 - Production on Tue Aug 21 05:40:21 2007
	
	Copyright (c) 1982, 2007, Oracle. All rights reserved.
	
	Password: _password_
	
	DBNEWID performs validations in the headers of the control files (not the datafiles) before attempting I/O to the files. If validation is successful, then DBNEWID prompts for confirmation, changes the database name in the control files, shuts down the database and exits. The following is an example of what the output for this would look like:
	
	.
	.
	.
	Control Files in database:
		/oracle/TEST_DB/data/cf1.f
		/oracle/TEST_DB/data/cf2.f
	
	The following datafiles are offline clean:
		/oracle/TEST_DB/data/tbs_61.f (23)
		/oracle/TEST_DB/data/tbs_62.f (24)
		/oracle/TEST_DB/data/temp3.f (3)
	These files must be writable by this utility.
	
	The following datafiles are read-only:
		/oracle/TEST_DB/data/tbs_51.f (15)
		/oracle/TEST_DB/data/tbs_52.f (16)
		/oracle/TEST_DB/data/tbs_53.f (22)
	These files must be writable by this utility.
	
	Changing database name from PROD to TEST_DB
		Control File /oracle/TEST_DB/data/cf1.f - modified
		Control File /oracle/TEST_DB/data/cf2.f - modified
		Datafile /oracle/TEST_DB/data/tbs_01.f - wrote new name
		Datafile /oracle/TEST_DB/data/tbs_ax1.f - wrote new name
		Datafile /oracle/TEST_DB/data/tbs_02.f - wrote new name
		Datafile /oracle/TEST_DB/data/tbs_11.f - wrote new name
		Datafile /oracle/TEST_DB/data/tbs_12.f - wrote new name
		Datafile /oracle/TEST_DB/data/temp1.f - wrote new name
		Control File /oracle/TEST_DB/data/cf1.f - wrote new name
		Control File /oracle/TEST_DB/data/cf2.f - wrote new name
		Instance shut down
	
	Database name changed to TEST_DB.
	Modify parameter file and generate a new password file before restarting.
	Successfully changed database name.
	DBNEWID - Completed successfully.
	
	If validation is not successful, then DBNEWID terminates and leaves the target database intact. You can open the database, fix the error, and then either resume the DBNEWID operation or continue using the database without changing the database name. (For an example of what the output looks like for an unsuccessful validation, see Step 3 in [Changing the DBID and Database Name](http://docs.oracle.com/cd/B28359_01/server.111/b28319/dbnewid.htm#i1004683).)
	
		Set the `DB_NAME` initialization parameter in the initialization parameter file (PFILE) to the new database name.
	
	Note:
	
	The DBNEWID utility does not change the server parameter file (`SPFILE`). Therefore, if you use `SPFILE` to start your Oracle database, you must re-create the initialization parameter file from the server parameter file, remove the server parameter file, change the `DB_NAME` in the initialization parameter file, and then re-create the server parameter file.
	
		Create a new password file.
	
		Start up the database and resume normal use. For example:
	
	STARTUP
	
	Because you have changed only the database name, and not the database ID, it is not necessary to use the `RESETLOGS` option when you open the database. This means that all previous backups are still usable.
	

### Troubleshooting DBNEWID

If the DBNEWID utility succeeds in its validation stage but detects an error while performing the requested change, then the utility stops and leaves the database in the middle of the change. In this case, you cannot open the database until the DBNEWID operation is either completed or reverted. DBNEWID displays messages indicating the status of the operation.

Before continuing or reverting, fix the underlying cause of the error. Sometimes the only solution is to restore the whole database from a recent backup and perform recovery to the point in time before DBNEWID was started. This underscores the importance of having a recent backup available before running DBNEWID.

If you choose to continue with the change, then re-execute your original command. The DBNEWID utility resumes and attempts to continue the change until all datafiles and control files have the new value or values. At this point, the database is shut down. You should mount it prior to opening it with the `RESETLOGS` option.

If you choose to revert a DBNEWID operation, and if the reversion succeeds, then DBNEWID reverts all performed changes and leaves the database in a mounted state.

If DBNEWID is run against a release 10.1 or later Oracle database, a summary of the operation is written to the alert file. For example, for a change of database name and database ID, you might see something similar to the following:

\*\*\* DBNEWID utility started \*\*\*
DBID will be changed from 86997811 to new DBID of 1250452230 for
database PROD
DBNAME will be changed from PROD to new DBNAME of TEST_DB
Starting datafile conversion
Setting recovery target incarnation to 1
Datafile conversion complete
Database name changed to TEST_DB.
Modify parameter file and generate a new password file before restarting.
Database ID for database TEST_DB changed to 1250452230.
All previous backups and archived redo logs for this database are unusable.
Database has been shutdown, open with RESETLOGS option.
Successfully changed database name and ID.
\*\*\* DBNEWID utility finished successfully \*\*\*

For a change of just the database name, the alert file might show something similar to the following:

\*\*\* DBNEWID utility started \*\*\*
DBNAME will be changed from PROD to new DBNAME of TEST_DB
Starting datafile conversion
Datafile conversion complete
Database name changed to TEST_DB.
Modify parameter file and generate a new password file before restarting.
Successfully changed database name.
\*\*\* DBNEWID utility finished successfully \*\*\*
 
In case of failure during DBNEWID the alert will also log the failure:
\*\*\* DBNEWID utility started \*\*\*
DBID will be changed from 86997811 to new DBID of 86966847 for database
AV3
Change of database ID failed.
Must finish change or REVERT changes before attempting any database
operation.
\*\*\* DBNEWID utility finished with errors \*\*\*
