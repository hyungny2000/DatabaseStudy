---
source: https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/
---
« [Drop a disk in an ASM Disk Group](https://learnwithme11g.wordpress.com/2011/01/08/drop-a-disk-in-an-asm-disk-group/)
[Moving/Renaming database files from ASM to file system](https://learnwithme11g.wordpress.com/2011/01/26/movingrenaming-database-files-from-asm-to-file-system/) »

## Copying files from ASM to file system

Posted by Srikrishna Murthy Annam on January 9, 2011

In the present article i am going to describe the various methods that we have to copy(Not moving,just copying) a datafile from ASM storage to file system storage.

1) Using ASMCMD Utility ( Latest method )
2) Using RMAN ( alternative method )
3) Using DBMS package ( old method )

In each method, we will copy the file from ASM to file system.

**Method 1 : Using ASMCMD Utility**

In this method, we are copying the datafile “TS1.256.739191187” in diskgroup DG1 from ASM to “ts2.dbf” on to the file system. 

\[oracle@dhcppc1 datafiles\]$ **pwd**
/u01/datafiles
\[oracle@dhcppc1 datafiles\]$ **ls**
\[oracle@dhcppc1 datafiles\]$

\[oracle@dhcppc1 ~\]$ **asmcmd**
ASMCMD> **ls -lt**
State    Type    Rebal  Name
MOUNTED  EXTERN  N      DATA/
MOUNTED  EXTERN  N      DG1/
MOUNTED  EXTERN  N      FRA/
MOUNTED  EXTERN  N      OCR/
ASMCMD> **cd dg1**
ASMCMD> **cd testdb/datafile**
ASMCMD> **ls -lt**
Type      Redund  Striped  Time             Sys  Name
DATAFILE  UNPROT  COARSE   DEC 31 13:00:00  Y    TS1.256.739191187
ASMCMD> **cp TS1.256.739191187 /u01/datafiles/ts2.dbf**
copying +dg1/testdb/datafile/TS1.256.739191187 -> /u01/datafiles/ts2.dbf
ASMCMD>

\[oracle@dhcppc1 datafiles\]$ **ls -lrt**
total 525208
\-rw-r—– 1 oracle oinstall 314580992 Dec 31 13:17 ts2.dbf
\[oracle@dhcppc1 datafiles\]$

**Method 2 : Using RMAN**

\[oracle@dhcppc1 datafiles\]$ **pwd**
/u01/datafiles
\[oracle@dhcppc1 datafiles\]$ **ls**
\[oracle@dhcppc1 datafiles\]$ 

**SQL> create tablespace ts1 datafile ‘+DG1’ size 20m;**

Tablespace created.

**SQL> select tablespace_name,status from dba_tablespaces where  tablespace_name=’TS1′;**

TABLESPACE_NAME STATUS
————— ———
TS1             ONLINE

**SQL> select file_name,status from dba_data_files where file_id=8;**

FILE_NAME                                          STATUS
————————————————– ———
+DG1/testdb/datafile/ts1.256.739204397             AVAILABLE

**\[oracle@dhcppc1 datafiles\]$ rman target / nocatalog**

Recovery Manager: Release 11.2.0.1.0 – Production on Fri Dec 31 14:34:15 2010

Copyright (c) 1982, 2009, Oracle and/or its affiliates.  All rights reserved.

connected to target database: TESTDB (DBID=2521935115)
using target database control file instead of recovery catalog

**RMAN> copy datafile 8 to ‘/u01/datafiles/ts1.dbf’;**

Starting backup at 31-DEC-10
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=31 device type=DISK
channel ORA_DISK_1: starting datafile copy
input datafile file number=00008 name=+DG1/testdb/datafile/ts1.256.739204397
output file name=/u01/datafiles/ts1.dbf tag=TAG20101231T143435 RECID=7 STAMP=739204478
channel ORA_DISK_1: datafile copy complete, elapsed time: 00:00:03
Finished backup at 31-DEC-10

RMAN>

\[oracle@dhcppc1 datafiles\]$ **ls -lrt**
total 525208
\-rw-r—– 1 oracle dba      314580992 Dec 31 14:40 ts1.dbf
\[oracle@dhcppc1 datafiles\]$

**Method 3 : Using DBMS package**

**SQL> select file_name from dba_data_files;** 

FILE_NAME
——————————————————————————–
+DATA/testdb/datafile/users.259.738606665
+DATA/testdb/datafile/undotbs1.258.738606665
+DATA/testdb/datafile/sysaux.257.738606663
+DATA/testdb/datafile/system.256.738606661
+DATA/testdb/datafile/example.269.738607053
+DATA/testdb/datafile/test.271.738755277
+TESTDG/testdb/datafile/test1.257.738755445
+DG1/testdb/datafile/ts1.256.739191187

8 rows selected.

**SQL> desc dbms_file_transfer**
PROCEDURE COPY_FILE
Argument Name                  Type                    In/Out Default?
—————————— ———————– —— ——–
SOURCE_DIRECTORY_OBJECT        VARCHAR2                IN
SOURCE_FILE_NAME               VARCHAR2                IN
DESTINATION_DIRECTORY_OBJECT   VARCHAR2                IN
DESTINATION_FILE_NAME          VARCHAR2                IN
PROCEDURE GET_FILE
Argument Name                  Type                    In/Out Default?
—————————— ———————– —— ——–
SOURCE_DIRECTORY_OBJECT        VARCHAR2                IN
SOURCE_FILE_NAME               VARCHAR2                IN
SOURCE_DATABASE                VARCHAR2                IN
DESTINATION_DIRECTORY_OBJECT   VARCHAR2                IN
DESTINATION_FILE_NAME          VARCHAR2                IN
PROCEDURE PUT_FILE
Argument Name                  Type                    In/Out Default?
—————————— ———————– —— ——–
SOURCE_DIRECTORY_OBJECT        VARCHAR2                IN
SOURCE_FILE_NAME               VARCHAR2                IN
DESTINATION_DIRECTORY_OBJECT   VARCHAR2                IN
DESTINATION_FILE_NAME          VARCHAR2                IN
DESTINATION_DATABASE           VARCHAR2                IN

**SQL> create directory TEST_DIR as ‘+DG1/testdb/datafile/’;**

Directory created.

**SQL> create directory TARGET_DIR as ‘/u01/datafiles/’;**

Directory created.

**SQL> !ls -lrt /u01/datafiles/**
total 0

**SQL> BEGIN**
**dbms_file_transfer.copy_file(source_directory_object =>**
**‘TEST_DIR’, source_file_name => ‘ts1.256.739191187’,**
**destination_directory_object => ‘TARGET_DIR’,**
**destination_file_name => ‘ts1.dbf’);**
**END;**
/   2    3    4    5    6    7

PL/SQL procedure successfully completed.

SQL> SQL>
**SQL> !ls -lrt /u01/datafiles/**
total 307512
\-rw-r—– 1 oracle dba 314580992 Dec 31 13:12 ts1.dbf

**SQL> select file_name from dba_data_files where tablespace_name=’TS1′;**

FILE_NAME
——————————————————————————–
+DG1/testdb/datafile/ts1.256.739191187

SQL>

Hope it helps

SRI

Advertisements

### Share this:

- [Share on Facebook (Opens in new window)](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/?share=facebook&nb=1)

- [Click to share on Google+ (Opens in new window)](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/?share=google-plus-1&nb=1)
- [1Click to share on LinkedIn (Opens in new window)1](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/?share=linkedin&nb=1)
- [Click to share on Twitter (Opens in new window)](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/?share=twitter&nb=1)
- [Click to email (Opens in new window)](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/?share=email&nb=1)
- [Click to print (Opens in new window)](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/#print)
- [Click to share on Reddit (Opens in new window)](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/?share=reddit&nb=1)
- [Click to share on Twitter (Opens in new window)](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/?share=custom-1292606582&nb=1)

[ Like](https://widgets.wp.com/likes/#)
Be the first to like this.

### _Related_

[ORA-01157: cannot identify/lock data file](https://learnwithme11g.wordpress.com/2011/01/07/ora-01157-cannot-identifylock-data-file/)In "ASM"

[Moving/Renaming database files from ASM to file system](https://learnwithme11g.wordpress.com/2011/01/26/movingrenaming-database-files-from-asm-to-file-system/)In "ASM"

[relocate spfile from ASM to file system](https://learnwithme11g.wordpress.com/2011/02/03/relocate-spfile-from-asm-to-file-system/)In "ASM"

This entry was posted on January 9, 2011 at 9:00 pm and is filed under [ASM](https://learnwithme11g.wordpress.com/category/asm/), [Database Articles](https://learnwithme11g.wordpress.com/category/oracle-tech/database-articles/), [RMAN](https://learnwithme11g.wordpress.com/category/rman/). Tagged: [asmcmd](https://learnwithme11g.wordpress.com/tag/asmcmd/), [copy asm file](https://learnwithme11g.wordpress.com/tag/copy-asm-file/), [dbms_file_transfer](https://learnwithme11g.wordpress.com/tag/dbms_file_transfer/), [dbms_file_transfer.copy_file](https://learnwithme11g.wordpress.com/tag/dbms_file_transfer-copy_file/), [RMAN](https://learnwithme11g.wordpress.com/tag/rman/). You can follow any responses to this entry through the [RSS 2.0](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/feed/) feed. You can [leave a response](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/#respond), or [trackback](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/trackback/) from your own site.

### 7 Responses to “Copying files from ASM to file system”

1. ![[dd679881ccb454066ea60a3d5dca970a.jpg|32x32]]
	
	### sshdba said
	
	[February 20, 2012 at 9:03 pm](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/#comment-386)
	
	Great Post Murthy. BTW do you have a post for dataguard configuration of a RAC primary(using ASM) to Single Instance Standby (using Filesystem)
	
2. ![[53fb6d00db7407803846ecc6c0e300b2.jpg|32x32]]
	
	### learnwithme11g said
	
	[February 21, 2012 at 3:43 pm](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/#comment-390)
	
	Unfortunately no.
	
3. ![[fc5ea425a05d1eeb19170b2630176469.png|32x32]]
	
	### sasa said
	
	[May 21, 2012 at 10:35 pm](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/#comment-440)
	
	if do you need all datafiles?
	I can use dbms_file_transfer.copy_file(source_directory_object =>
	‘TEST_DIR’, destination_directory_object => ‘TARGET_DIR’);
	END;
	
4. ![[3fef95655dcaa07dccb88cfc29345ad1.png|32x32]]
	
	### nano said
	
	[November 19, 2013 at 5:28 pm](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/#comment-2623)
	
	Method 2 : Using RMAN
	You have to replace:
	SQL> select file_name,status from dba_data_files where file_id=8;
	by
	SQL> select file_id, file_name,status from dba_data_files where tablespace_name=’TS1′;
	FILE_ID FILE_NAME STATUS
	———— ————————————– ———
	8 +DG1/testdb/datafile/ts1.256.739204397 AVAILABLE
	to find datafile’s id number.
	
5. ![[53fb6d00db7407803846ecc6c0e300b2.jpg|32x32]]
	
	### Srikrishna Murthy Annam said
	
	[November 19, 2013 at 9:10 pm](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/#comment-2627)
	
	Thank you Nano
	
6. ![[35d6b9c6485a2908f8672167f789e108.png|32x32]]
	
	### sandeep said
	
	[January 8, 2014 at 3:40 pm](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/#comment-2954)
	
	Can we take cold backup by method 1? If yes how can i validate it?
	
7. ![[53fb6d00db7407803846ecc6c0e300b2.jpg|32x32]]
	
	### Srikrishna Murthy Annam said
	
	[January 29, 2014 at 8:51 pm](https://learnwithme11g.wordpress.com/2011/01/09/copying-files-from-asm-to-file-system/#comment-3079)
	
	Hi Sandeep,
	You can take cold backup by shutting down the db services for which you are taking coldbackup. But before shutting down the db services, pls note all the control file, redolog files and datafile location.
	
	Thanks
	SRI
	

### Leave a Reply

« [Drop a disk in an ASM Disk Group](https://learnwithme11g.wordpress.com/2011/01/08/drop-a-disk-in-an-asm-disk-group/)
[Moving/Renaming database files from ASM to file system](https://learnwithme11g.wordpress.com/2011/01/26/movingrenaming-database-files-from-asm-to-file-system/) »
