---
source: https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database
---
# [How can I optimize a mysqldump of a large database?](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database)

 158  [favorite](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#)
**103**

I have a symfony application with an InnoDB database that is ~2GB with 57 tables. The majority of the size of the database resides in a single table (~1.2GB). I am currently using mysqldump to backup the database nightly.

Due to my comcast connection, oftentimes if I am running a dump manually my connection to the server will timeout before the dump is complete causing me to have to rerun the dump. \[I currently run a cron that does the dump nightly, this is just for dumps that I run manually.\]

Is there a way to speed up the dumps for the connection timeout issue, but also to limit the time the server is occupied with this process?

BTW, I am currently working on reducing the size of the overall database to resolve this issue.

[mysql](https://dba.stackexchange.com/questions/tagged/mysql) [performance](https://dba.stackexchange.com/questions/tagged/performance) [innodb](https://dba.stackexchange.com/questions/tagged/innodb) [backup](https://dba.stackexchange.com/questions/tagged/backup) [mysqldump](https://dba.stackexchange.com/questions/tagged/mysqldump)

[share](https://dba.stackexchange.com/q/20)|[improve this question](https://dba.stackexchange.com/posts/20/edit)

[edited Sep 14 '17 at 21:37](https://dba.stackexchange.com/posts/20/revisions)
[![[Tyn6s.jpg|32x32]]](https://dba.stackexchange.com/users/877/rolandomysqldba)
[RolandoMySQLDBA](https://dba.stackexchange.com/users/877/rolandomysqldba)
**136k**24214363

asked Jan 3 '11 at 21:13
[![[9ea90ddd1bef464cf65d29ae024f9a4f.png|32x32]]](https://dba.stackexchange.com/users/43/patrick)
[Patrick](https://dba.stackexchange.com/users/43/patrick)
**1,889**72225

		2
	
	What parameters (if any) are you passing to the mysqldump command? – [Toby](https://dba.stackexchange.com/users/7/toby) [Jan 3 '11 at 21:16](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment10_20)
	

		Adding --compact may be an option for you. – [Toby](https://dba.stackexchange.com/users/7/toby) [Jan 3 '11 at 21:18](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment77790_20)
	
		nothing really -- `mysqldump [database] -u[user] -p'[password]' > db_backup.sql` – [Patrick](https://dba.stackexchange.com/users/43/patrick) [Jan 3 '11 at 21:18](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment12_20)
	
		4
	
	A simple alternative to `screen` for your situation would be to use `nohup`, it will allow your command to continue running on the server, even if your connection gets dropped. E.g. `nohup mysqldump [options] > backup.sql 2> backup.err &`. If you do not provide an output file for `nohup`, it will create `nohup.out` by default. – [dabest1](https://dba.stackexchange.com/users/2399/dabest1) [Oct 14 '11 at 3:37](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment9561_20)
	
		1
	
	Have a look at `at` and `screen` (the latter if installed, but `at` is standard on all unixes) or the `ServerAliveInterval` options for SSH for ways of dealing with the firewall shutting you down after too long idle connection. – [MattBianco](https://dba.stackexchange.com/users/30694/mattbianco) [Dec 17 '13 at 13:16](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment99146_20)
	

[show **3** more comments](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#)

## 7 Answers

[active](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database?answertab=active#tab-top) [oldest](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database?answertab=oldest#tab-top) [votes](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database?answertab=votes#tab-top)

 122  accepted

The main bottleneck in the dump like this is drive I/O. You are reading a load of data and writing it again. You can speed this up in a number of ways:

- Make sure your output is going to a different drive(s) than the one(s) the database files are stored on - this will make a massive difference with spinning disks as the drive heads will not be constantly flicking between the location being read from and the location being written to.

- The output of mysqldump will be very compressible, so if you can not separate the output from the input as mentioned above pipe the output through `gzip` or similar. This will reduce the amount of writing being done (so reduce the overall IO load, and the amount of head movement) at the expense of some CPU time (which you may have a lot of spare at these times anyway). Also, (as well or instead of compression) pass the output through a pipe utility (like [pv](http://www.ivarch.com/programs/pv.shtml)) that supports large write buffers to group blocks written to the drives together more, again to reduce the effect of head-movement latency - this will make quite a difference if using the `--quick` option to reduce the RAM impact of backing up large tables).
- Only run your backup process when IO load is otherwise low.

You may be fixing the wrong issue though: it might be easier to address the connection drops instead (though reducing the I/O load imposed by your backups will help reduce the effect you have on other users so is worth trying anyway). Could you run your manual backups through [screen](http://www.gnu.org/software/screen/) (or similar tools like [tmux](http://tmux.sourceforge.net/))? That way if your connection to the server drops you can just reconnect and reattach to the `screen` session without any processes getting interrupted.

If you are sending the data directly over the connection (i.e. you are running mysqldump on your local machine against a remote database, so the dump appears locally) you might be better off running the dump on the server first, compressing as needed, then transferring the data over the network using a tool (such as `rsync`) which supports partial transfers so you can resume the transfer (instead of restarting) if a connection drop interrupts it.

As part of your "reducing the size of the overall database to resolve this issue" I would guess that a large chunk of your data does not change. You might be able to move a large chunk of the 1.2Gb from that main table off into another and remove that from those that are copied by the `mysqldump` call. You don't need to backup this data every time if it never changes. Splitting data between tables and databases this way is usually referred to as data partitioning and can also allow you to spread the data and I/O load over multiple drives. High-end database have built in support for automatic partitioning, though in mysql you will probably have to do it manually and alter your data access layer to account for it.

Straying off-topic for this site (so you should probably nip over to ServerFault or SuperUser to ask if you need more detail): If you seem to be losing connections due to inactivity, check the options in your SSH server and SSH client to make sure keep-alive packets are enabled and being sent often enough. If seeing drops even if the connection is active you could also try using OpenVPN or similar to wrap the connection - it should handle a short drop, even a complete drop if your entire connection is down for a few seconds, such that the SSH client and server don't notice.

[share](https://dba.stackexchange.com/a/34)|[improve this answer](https://dba.stackexchange.com/posts/34/edit)

[edited Jul 24 '15 at 8:40](https://dba.stackexchange.com/posts/34/revisions)

answered Jan 3 '11 at 21:36
[![[zWZob.jpg|32x32]]](https://dba.stackexchange.com/users/61/david-spillett)
[David Spillett](https://dba.stackexchange.com/users/61/david-spillett)
**21.3k**23065

		I wish I could reduce the number of dropped ssh connections to my servers. If I expect to not use the terminal for longer than ~60 seconds I run `top` to ensure the connection doesn't drop. (And I'm pretty sure it's the comcast connection as we're only using a standard WRT router & firewall at work and my home comcast connection never drops) – [Patrick](https://dba.stackexchange.com/users/43/patrick) [Jan 3 '11 at 22:12](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment21_34)
	

		I've added a short note specific to the SSH connections. – [David Spillett](https://dba.stackexchange.com/users/61/david-spillett) [Jan 3 '11 at 22:25](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment26_34)
	
		2
	
	Depth and insight in this answer. You should get a +3 for this. Sorry, I can only give you +1. – [RolandoMySQLDBA](https://dba.stackexchange.com/users/877/rolandomysqldba) [Jun 23 '11 at 4:02](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment4580_34)
	

 105 

**INSIGHT INTO DOING BACKUPS WITH mysqldump**

IMHO Doing backups has become more of an art form if you know just how to approach it

You have options

**Option 1 : mysqldump an entire mysql instance**

This is the easiest one, the no-brainer !!!

`mysqldump -h... -u... -p... --hex-blob --routines --triggers --all-databases | gzip > MySQLData.sql.gz`

Everything written in one file: table structures, indexes, triggers, stored procedures, users, encrypted passwords. Other mysqldump options can also export different styles of INSERT commands, log file and position coordinates from binary logs, database creation options, partial data (--where option), and so forth.

**Option 2 : mysqldump separate databases into separate data files**

Start by creating a list of databases (2 techniques to do this)

Technique 1

`mysql -h... -u... -p... -A --skip-column-names -e"SELECT schema_name FROM information_schema.schemata WHERE schema_name NOT IN ('information_schema','mysql')" > ListOfDatabases.txt`

Technique 2

`mysql -h... -u... -p... -A --skip-column-names -e"SELECT DISTINCT table_schema FROM information_schema.tables WHERE table_schema NOT IN ('information_schema','mysql')" > ListOfDatabases.txt`

Technique 1 is the fastest way. Technique 2 is the surest and safest. Technique 2 is better because, sometimes, users create folders for general purposes in /var/lib/mysql (datadir) which are not database related. The information_schema would register the folder as a database in the information_schema.schemata table. Technique 2 would bypass folders that do not contain mysql data.

Once you compile the list of databases, you can proceed to loop through the list and mysqldump them, even in parallel if so desired.

``for DB in `cat ListOfDatabases.txt` do     mysqldump -h... -u... -p... --hex-blob --routines --triggers ${DB} | gzip > ${DB}.sql.gz & done wait``

If there are too many databases to launch at one time, parallel dump them 10 at a time:

``COMMIT_COUNT=0 COMMIT_LIMIT=10 for DB in `cat ListOfDatabases.txt` do     mysqldump -h... -u... -p... --hex-blob --routines --triggers ${DB} | gzip > ${DB}.sql.gz &     (( COMMIT_COUNT++ ))     if [ ${COMMIT_COUNT} -eq ${COMMIT_LIMIT} ]     then         COMMIT_COUNT=0         wait     fi done if [ ${COMMIT_COUNT} -gt 0 ] then     wait fi``

**Option 3 : mysqldump separate tables into separate data files**

Start by creating a list of tables

`mysql -h... -u... -p... -A --skip-column-names -e"SELECT CONCAT(table_schema,'.',table_name) FROM information_schema.tables WHERE table_schema NOT IN ('information_schema','mysql')" > ListOfTables.txt`

Then dump all tables in groups of 10

``COMMIT_COUNT=0 COMMIT_LIMIT=10 for DBTB in `cat ListOfTables.txt` do     DB=`echo ${DBTB} | sed 's/\./ /g' | awk '{print $1}'`     TB=`echo ${DBTB} | sed 's/\./ /g' | awk '{print $2}'`     mysqldump -h... -u... -p... --hex-blob --triggers ${DB} ${TB} | gzip > ${DB}_${TB}.sql.gz &     (( COMMIT_COUNT++ ))     if [ ${COMMIT_COUNT} -eq ${COMMIT_LIMIT} ]     then         COMMIT_COUNT=0         wait     fi done if [ ${COMMIT_COUNT} -gt 0 ] then     wait fi``

**Option 4 : USE YOUR IMAGINATION**

Try variations of the aforementioned Options plus techniques for clean snapshots

Examples

2. Order the list of tables by the size of each tables ascending or descending.

- Using separate process, run "FLUSH TABLES WITH READ LOCK; SELECT SLEEP(86400)" before launching mysqldumps. Kill this process after mysqldumps are complete. This is helpful if a database contains both InnoDB and MyISAM
- Save the mysqldumps in dated folders and rotate out old backup folders.
- Load whole instance mysqldumps into standalone servers.

**CAVEAT**

Only Option 1 brings everything. The drawback is that mysqldumps created this way can only be reloaded into the same majot release version of mysql that the mysqldump was generated. In other words, a mysqldump from a MySQL 5.0 database cannot be loaded in 5.1 or 5.5. The reason ? The mysql schema is total different among major releases.

Options 2 and 3 do not include saving usernames and passwords.

Here is the generic way to dump the SQL Grants for users that is readble and more portable

`mysql -h... -u... -p... --skip-column-names -A -e"SELECT CONCAT('SHOW GRANTS FOR ''',user,'''@''',host,''';') FROM mysql.user WHERE user<>''" | mysql -h... -u... -p... --skip-column-names -A | sed 's/$/;/g' > MySQLGrants.sql`

Option 3 does not save the stored procedures, so you can do the following

`mysqldump -h... -u... -p... --no-data --no-create-info --routines > MySQLStoredProcedures.sql &`

Another point that should be noted is concerning InnoDB. If your have a large InnoDB buffer pool, it makes sense to flush it as best you can before performing any backups. Otherwise, MySQL spends the time flushing tables with leftover dirty page out of the buffer pool. Here is what I suggest:

About 1 hour before performing the backup run this SQL command

`SET GLOBAL innodb_max_dirty_pages_pct = 0;`

In MySQL 5.5 default innodb_max_dirty_pages_pct is 75. In MySQL 5.1 and back, default innodb_max_dirty_pages_pct is 90. By setting innodb_max_dirty_pages_pct to 0, this will hasten the flushing of dirty pages to disk. This will prevent or at least lessen the impact of cleaning up any incomplete two-phase commits of InnoDB data prior to performing any mysqldump against any InnoDB tables.

**FINAL WORD ON mysqldump**

Most people shy away from mysqldump in favor of other tools and those tools are indeed good.

Such tools include

2. MAATKIT (parallel [dump](http://www.maatkit.org/doc/mk-parallel-dump.html)/[restore](http://www.maatkit.org/doc/mk-parallel-restore.html) scripts, from Percona \[Deprecated but great\])
3. [XtraBackup](https://www.percona.com/software/mysql-database/percona-xtrabackup) (TopNotch Snapshot Backup from Percona)
4. [CDP R1Soft](http://www.r1soft.com/linux-cdp/cdp-enterprise-edition/mysql/) ([MySQL Module Option](http://www.prweb.com/releases/R1Soft_CDP_Database/Backup_MySQL_Conference/prweb5239714.htm) that takes point-in-time snapshots)
5. [MySQL Enterprise Backup](http://www.mysql.com/products/enterprise/backup.html) (formerly InnoDB Hot Backups \[commercial\])

**If you have the spirit of a true MySQL DBA, you can embrace mysqldump and have the complete mastery over it that can be attained. May all your backups be a reflection of your skills as a MySQL DBA**.

[share](https://dba.stackexchange.com/a/2227)|[improve this answer](https://dba.stackexchange.com/posts/2227/edit)

[edited Nov 11 '15 at 1:46](https://dba.stackexchange.com/posts/2227/revisions)
[![[f0910b391a977682d29eec6d1395a7c9.jpeg|32x32]]](https://dba.stackexchange.com/users/58416/johannesm)
[JohannesM](https://dba.stackexchange.com/users/58416/johannesm)
**103**3

answered Apr 17 '11 at 3:31
[![[Tyn6s.jpg|32x32]]](https://dba.stackexchange.com/users/877/rolandomysqldba)
[RolandoMySQLDBA](https://dba.stackexchange.com/users/877/rolandomysqldba)
**136k**24214363

		2
	
	+1 for nice use of mysqldump as well as for: If you have the spirit of a true MySQL DBA, you can embrace mysqldump and have the complete mastery over it that can be attained. May all your backups be a reflection of your skills as a MySQL DBA....Great lines!!! – [Abdul Manaf](https://dba.stackexchange.com/users/4846/abdul-manaf) [May 17 '12 at 6:45](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment28312_2227)
	

		3
	
	In InnoDB, dumping tables individually will give you an inconsistent backup. – [Alain Collins](https://dba.stackexchange.com/users/15026/alain-collins) [Nov 13 '12 at 7:10](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment49140_2227)
	
		5
	
	@AlainCollins this is why I run mysqldumps on a replication slave that is read only . Once Seconds_Behind_Master is 0, you run STOP SLAVE. Now you have a consistent point in time for doing mysqldumps in any of the aforementioned styles. I have done this for online trading companies over the past 5 years without so much as a single complaint to me or my company owners. As of this moment, I do parallel mysqldumps every 10 minutes for this client. I also do this for other clients to provide faster backup periods. – [RolandoMySQLDBA](https://dba.stackexchange.com/users/877/rolandomysqldba) [Nov 13 '12 at 7:29](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment49141_2227)
	
		I have a 32GB db so option 3 is exactly what I had in mind! thanks! – [Raymond](https://dba.stackexchange.com/users/7416/raymond) [Jan 9 '14 at 3:10](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment101466_2227)
	
		I have to backup and re-import 1TB of data to shrink extremely large `ibdata1`. In times of SSDs backed by hardware RAID the option 3 is the only solution for me. – [rabudde](https://dba.stackexchange.com/users/5926/rabudde) [Feb 18 at 9:02](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment386830_2227)
	

 16 

Have a look at MySQL replication master to slave. It allows you to clone the database of master to another database server with same database. That includes the master and slave identities. Slave makes itself the exact copy of the master database server and or its databases. There may be one-one, one-many, many-one relation among master(s) and slave(s).

**Slave continuously reads the binary log at master** (bin log stores the queries written at master database server) and get input to its slave database server. ( this means your master database won't be affected at all)

The good news is that it won't affect your MySQL server too much as in you won't notice any downtimes or slow query responses. We use it for 10Gb databases and it works like a charm without any downtime.

[MySQL Replication On The Same Machine](http://www.howtoforge.com/one_machine_mysql_replication)

[share](https://dba.stackexchange.com/a/23)|[improve this answer](https://dba.stackexchange.com/posts/23/edit)

[edited Jul 17 '14 at 11:06](https://dba.stackexchange.com/posts/23/revisions)
[![[6rwnR.png|32x32]]](https://dba.stackexchange.com/users/1192/paul-white)
[Paul White](https://dba.stackexchange.com/users/1192/paul-white)**♦**
**46.1k**14246392

answered Jan 3 '11 at 21:18
[![[0666831663fe03c3dcabd35e0d7cb019.jpeg|32x32]]](https://dba.stackexchange.com/users/22/poelinca)
[poelinca](https://dba.stackexchange.com/users/22/poelinca)
**1,950**31415

		while that would work for me, I think it might be a little overkill. I currently don't need that level of backup, although I will keep this in mind should the requirements of the application change. – [Patrick](https://dba.stackexchange.com/users/43/patrick) [Jan 3 '11 at 22:09](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment19_23)
	

		4
	
	+1 for backing up a replica to remove the IO load of the backup from the main DB, and reduce potential locking related issues, with one significant caveat: be careful with the "replica on the same machine" option as your operations on the slave may compete with the master for IO bandwidth - make sure the slave's data files are a different drive/array than the master in order to mitigate this issue. – [David Spillett](https://dba.stackexchange.com/users/61/david-spillett) [Jan 3 '11 at 22:16](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment23_23)
	
		1
	
	Ditto on David Splllet's Comment. I setup and maintain dozens of Master/Slaves with mysqldump backups on the slaves for My Web Hosting Employer. +1 from me as well. – [RolandoMySQLDBA](https://dba.stackexchange.com/users/877/rolandomysqldba) [Jun 23 '11 at 3:57](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment4578_23)
	

 14 

Plan A: See also Xtrabackup from Percona. This allows online backup of InnoDB, without any significant locking.

Plan B: A Slave can be stopped, and you can take a consistent backup by any of several means (copy files, mysqldump, xtrabackup, etc)

Plan C: LVM Snapshot. After some cryptic setup, the downtime for a backup is less than a minute, regardless of the size of the database. You stop mysqld, do the snapshot, restart mysqld, then copy the snapshot. The last step can take a long time, but MySQL is not down.

Plan D: Snapshot of a Slave -- zero downtime.

[share](https://dba.stackexchange.com/a/2853)|[improve this answer](https://dba.stackexchange.com/posts/2853/edit)

answered May 20 '11 at 20:55
[![[1ee974306d2def46eb69534fbcf95cc5.png|32x32]]](https://dba.stackexchange.com/users/1876/rick-james)
[Rick James](https://dba.stackexchange.com/users/1876/rick-james)
**37.2k**22256

		2
	
	Hoorah to all four plans. I can only give +0.25 per answer !!! +1 (4 x 0.25) – [RolandoMySQLDBA](https://dba.stackexchange.com/users/877/rolandomysqldba) [Jun 8 '11 at 17:03](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment4245_2853)
	

 13 

A few admin points first: Are you connecting to do an ftp or are you ssh'ed in and it's dying? If ssh, then be sure to use _screen_ so that you can resume after the comcast crash. If ftp, then make sure you're compressing it/tar before the send.

Also try the --opt parameter or --quick

\--opt This option turns on a set of additional options to make the dump and reload operations more efficient. Specifically, it's equivalent to using the --add-drop-table, --add-locks, --all, --quick, --extended-insert, --lock-tables, and --disable-keys options together. Note that this option makes the output less portable and less likely to be understood by other database systems.

\--quick This option tells mysqldump to write dump output as it reads each row from the server, which might be useful for large tables. By default, mysqldump reads all rows from a table into memory before writing the output; for large tables, this requires large amounts of memory, possibly causing the dump to fail.

[share](https://dba.stackexchange.com/a/28)|[improve this answer](https://dba.stackexchange.com/posts/28/edit)

[edited Jan 3 '11 at 21:29](https://dba.stackexchange.com/posts/28/revisions)

answered Jan 3 '11 at 21:23
[![[a04c1ef3810c5842baf441c0578a8594.png|32x32]]](https://dba.stackexchange.com/users/14/david-hall)
[David Hall](https://dba.stackexchange.com/users/14/david-hall)
**1,792**1311

		1
	
	Will --opt not increase the size of the file that will eventually get output? – [Toby](https://dba.stackexchange.com/users/7/toby) [Jan 3 '11 at 21:25](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment13_28)
	

		It will add some - I meant to add --quick which is more in answer to his problem .... editing now. Thanks! – [David Hall](https://dba.stackexchange.com/users/14/david-hall) [Jan 3 '11 at 21:29](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment15_28)
	
		+1 for screen, which avoids this problem altogether – [Gaius](https://dba.stackexchange.com/users/63/gaius) [Jan 10 '11 at 10:06](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment521_28)
	
		+1 for a very nice and concise answer for mysqldump's --opt and --quick explanations. – [RolandoMySQLDBA](https://dba.stackexchange.com/users/877/rolandomysqldba) [Jun 23 '11 at 4:00](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment4579_28)
	
		1
	
	\--opt is on by default. – [Jordan](https://dba.stackexchange.com/users/1569/jordan) [Jan 25 '13 at 21:39](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment58275_28)
	

 4 

I used to have problems with timeouts during dumps of big databases as well. I finally solved if by sending individual commands for every table in the db and appending everthing to one file like this:

``TABLES=`mysql -u $USER -p$PWD -Bse 'show tables' $DB` for TABLE in $TABLES do     mysqldump -u $USER -p$PWD $DB $TABLE >> dump.sql done``

[share](https://dba.stackexchange.com/a/3664)|[improve this answer](https://dba.stackexchange.com/posts/3664/edit)

answered Jul 5 '11 at 16:34
[![[46d8eb801893e096a1e98113c5ca025c.jpeg|32x32]]](https://dba.stackexchange.com/users/2326/patrick-heck)
[Patrick Heck](https://dba.stackexchange.com/users/2326/patrick-heck)
**51**1

		3
	
	This is considered an "inconsistent" backup, in that upon restore you may have data in one table that maps to another but doesn't exist. – [Morgan Tocker](https://dba.stackexchange.com/users/1268/morgan-tocker) [Jul 12 '14 at 5:32](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment128017_3664)
	

 2 

I think the question is about how to restore faster from mysqldump's created dump files, not a different backup solution.

One of the ways, you can do this is by creating groups of tables in your schema, and create a separate DB user for each group then finally use MySQL permissions to not allow tables to be inserted to using all but one DB user.

This is a proven, fast, almost parallel technique but not 100% sure, how long it will take to restore from large dumps like 500G or so. But in my humble opinion, you need something parallel. Checkout the link below for an example.

\[Fast, parallel restore from SQL dumps (mysqldump) for MySQL\]\[1\]

<http://geeksww.com/tutorials/database_management_systems/mysql/tips_and_tricks/fast_parallel_restore_from_sql_dumps_mysqldump_for_mysql.php>

"Fast, parallel restore from SQL dumps (mysqldump) for MySQL"

[share](https://dba.stackexchange.com/a/91011)|[improve this answer](https://dba.stackexchange.com/posts/91011/edit)

[edited Sep 1 '17 at 11:21](https://dba.stackexchange.com/posts/91011/revisions)
[![[f3804e081c8603fb7e4578ee27c29b4c.png|32x32]]](https://dba.stackexchange.com/users/25319/sunil-nepali)
[Sunil Nepali](https://dba.stackexchange.com/users/25319/sunil-nepali)
**125**118

answered Feb 4 '15 at 3:56
[![[4068c6902c6a1c950ed5d7dc36935730.png|32x32]]](https://dba.stackexchange.com/users/57932/syed)
[syed](https://dba.stackexchange.com/users/57932/syed)
**31**1

		2
	
	This is an exact copy of [your answer](http://dba.stackexchange.com/a/91010/1192) to another question. You might want to customize it a bit more for this specific question. – [Paul White**♦**](https://dba.stackexchange.com/users/1192/paul-white) [Feb 4 '15 at 4:39](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment163527_91011)
	

		The question is specifically NOT about how to restore faster. – [andrew lorien](https://dba.stackexchange.com/users/86117/andrew-lorien) [Nov 29 '16 at 1:17](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database#comment299712_91011)
	

## **protected** by [Paul White](https://dba.stackexchange.com/users/1192/paul-white)**♦** Feb 4 '15 at 4:41

Thank you for your interest in this question. Because it has attracted low-quality or spam answers that had to be removed, posting an answer now requires 10 [reputation](https://dba.stackexchange.com/help/whats-reputation) on this site (the [association bonus does not count](https://dba.stackexchange.com/help/privileges/new-user)).
Would you like to answer one of these [unanswered questions](https://dba.stackexchange.com/unanswered?fromProtectedNotice=true) instead?

## Not the answer you're looking for? Browse other questions tagged [mysql](https://dba.stackexchange.com/questions/tagged/mysql) [performance](https://dba.stackexchange.com/questions/tagged/performance) [innodb](https://dba.stackexchange.com/questions/tagged/innodb) [backup](https://dba.stackexchange.com/questions/tagged/backup) [mysqldump](https://dba.stackexchange.com/questions/tagged/mysqldump) or [ask your own question](https://dba.stackexchange.com/questions/ask).

|     |     |
| --- | --- |
| asked | **7 years, 8 months ago** |
| viewed | **174,196 times** |
| active | **[11 months ago](https://dba.stackexchange.com/questions/20/how-can-i-optimize-a-mysqldump-of-a-large-database?lastactivity)** |

#### Linked

[0](https://dba.stackexchange.com/q/124460?lq=1)[MySQL Database Dump To Project Folder](https://dba.stackexchange.com/questions/124460/mysql-database-dump-to-project-folder?noredirect=1&lq=1)
[0](https://dba.stackexchange.com/q/190681?lq=1)[how to backup database table wise in mysql](https://dba.stackexchange.com/questions/190681/how-to-backup-database-table-wise-in-mysql?noredirect=1&lq=1)
[57](https://dba.stackexchange.com/q/8982?lq=1)[What is the best way to reduce the size of ibdata in mysql?](https://dba.stackexchange.com/questions/8982/what-is-the-best-way-to-reduce-the-size-of-ibdata-in-mysql?noredirect=1&lq=1)
[8](https://dba.stackexchange.com/q/87100?lq=1)[What are the optimal mysqldump settings?](https://dba.stackexchange.com/questions/87100/what-are-the-optimal-mysqldump-settings?noredirect=1&lq=1)
[12](https://dba.stackexchange.com/q/46129?lq=1)[Does mysqldump -all-databases include all objects](https://dba.stackexchange.com/questions/46129/does-mysqldump-all-databases-include-all-objects?noredirect=1&lq=1)
[9](https://dba.stackexchange.com/q/31865?lq=1)[How to increase fast backup and restore of 500GB database using mysqldump?](https://dba.stackexchange.com/questions/31865/how-to-increase-fast-backup-and-restore-of-500gb-database-using-mysqldump?noredirect=1&lq=1)
[6](https://dba.stackexchange.com/q/45518?lq=1)[MySQL replication: 'Duplicated entry for PRIMARY key'](https://dba.stackexchange.com/questions/45518/mysql-replication-duplicated-entry-for-primary-key?noredirect=1&lq=1)
[4](https://dba.stackexchange.com/q/22612?lq=1)[Mysql backup strategies?](https://dba.stackexchange.com/questions/22612/mysql-backup-strategies?noredirect=1&lq=1)
[6](https://dba.stackexchange.com/q/24862?lq=1)[Is Percona xtrabackup the right choice for my 500GB MySQL backup?](https://dba.stackexchange.com/questions/24862/is-percona-xtrabackup-the-right-choice-for-my-500gb-mysql-backup?noredirect=1&lq=1)
[5](https://dba.stackexchange.com/q/34412?lq=1)[Which hot backup tools for MySQL InnoDB database : Percona XtraBackup, Zmanda Recovery Manager Enterprise or Community or…?](https://dba.stackexchange.com/questions/34412/which-hot-backup-tools-for-mysql-innodb-database-percona-xtrabackup-zmanda-re?noredirect=1&lq=1)
[see more linked questions…](https://dba.stackexchange.com/questions/linked/20?lq=1)

#### Related

[8](https://dba.stackexchange.com/q/4628?rq=1)[Users complain that system runs slow when mysqldump is in progress.](https://dba.stackexchange.com/questions/4628/users-complain-that-system-runs-slow-when-mysqldump-is-in-progress?rq=1)
[2](https://dba.stackexchange.com/q/10618?rq=1)[How to detect a running mysqldump?](https://dba.stackexchange.com/questions/10618/how-to-detect-a-running-mysqldump?rq=1)
[5](https://dba.stackexchange.com/q/14716?rq=1)[Can mysql restore a single table from a large mysqldump?](https://dba.stackexchange.com/questions/14716/can-mysql-restore-a-single-table-from-a-large-mysqldump?rq=1)
[2](https://dba.stackexchange.com/q/47851?rq=1)[Backup / Export data from MySQL 5.5 attachments table keeps failing!](https://dba.stackexchange.com/questions/47851/backup-export-data-from-mysql-5-5-attachments-table-keeps-failing?rq=1)
[18](https://dba.stackexchange.com/q/69598?rq=1)[How can I mysqldump all databases except the mysql schema?](https://dba.stackexchange.com/questions/69598/how-can-i-mysqldump-all-databases-except-the-mysql-schema?rq=1)
[2](https://dba.stackexchange.com/q/119673?rq=1)[What are the minimum persmission required to restore mysql dump](https://dba.stackexchange.com/questions/119673/what-are-the-minimum-persmission-required-to-restore-mysql-dump?rq=1)
[1](https://dba.stackexchange.com/q/154953?rq=1)[Large MYSQL DB on single file](https://dba.stackexchange.com/questions/154953/large-mysql-db-on-single-file?rq=1)
[1](https://dba.stackexchange.com/q/179444?rq=1)[Large transactional log won't shrink after transactional backup](https://dba.stackexchange.com/questions/179444/large-transactional-log-wont-shrink-after-transactional-backup?rq=1)
[1](https://dba.stackexchange.com/q/179627?rq=1)[MySQL Still purging binary logs and ignoring expire_logs_days](https://dba.stackexchange.com/questions/179627/mysql-still-purging-binary-logs-and-ignoring-expire-logs-days?rq=1)
[0](https://dba.stackexchange.com/q/189229?rq=1)[Large discrepancy between information_schema database size vs mysqldump database size](https://dba.stackexchange.com/questions/189229/large-discrepancy-between-information-schema-database-size-vs-mysqldump-database?rq=1)

#### [Hot Network Questions](https://stackexchange.com/questions?tab=hot)

		[Why does classical physics imply every mode of vibration should have the same thermal energy?](https://physics.stackexchange.com/questions/425834/why-does-classical-physics-imply-every-mode-of-vibration-should-have-the-same-th)

		[How many questions are there on Stack Exchange?](https://puzzling.stackexchange.com/questions/70980/how-many-questions-are-there-on-stack-exchange)
		[A Programmers Riddle](https://puzzling.stackexchange.com/questions/71175/a-programmers-riddle)
		[Who is this young 'Prince'?](https://history.stackexchange.com/questions/47891/who-is-this-young-prince)
		[A simple mastermind clone C#](https://codereview.stackexchange.com/questions/202809/a-simple-mastermind-clone-c)
		[Could I use a series of magnetic asteroids to create a magnetic field for mars?](https://worldbuilding.stackexchange.com/questions/123747/could-i-use-a-series-of-magnetic-asteroids-to-create-a-magnetic-field-for-mars)
		[Can the supremum of continuous functions be discontinuous at every point of an interval?](https://mathoverflow.net/questions/309572/can-the-supremum-of-continuous-functions-be-discontinuous-at-every-point-of-an-i)
		[Find any line in VI that has something other than ATCG](https://unix.stackexchange.com/questions/466068/find-any-line-in-vi-that-has-something-other-than-atcg)
		[Inadmissible theorems in research](https://academia.stackexchange.com/questions/116019/inadmissible-theorems-in-research)
		[Fee-only financial advice vs. asset management (which includes advice)?](https://money.stackexchange.com/questions/99176/fee-only-financial-advice-vs-asset-management-which-includes-advice)
		[If conservatism believes in individualism, then why do conservatives often support regulation of personal decisions?](https://politics.stackexchange.com/questions/33257/if-conservatism-believes-in-individualism-then-why-do-conservatives-often-suppo)
		[My Ranger missed picking a "favored enemy language" when I started. Is it fair for me to pick one now that I'm in the midst of a campaign?](https://rpg.stackexchange.com/questions/130891/my-ranger-missed-picking-a-favored-enemy-language-when-i-started-is-it-fair-f)
		[Are there any restrictions on what a national flag should look like?](https://politics.stackexchange.com/questions/33248/are-there-any-restrictions-on-what-a-national-flag-should-look-like)
		[Why do people not notice our enormous, prominent, clear and contrasting purple banner?](https://ux.stackexchange.com/questions/120541/why-do-people-not-notice-our-enormous-prominent-clear-and-contrasting-purple-b)
		[Why don't C++ compilers do better constant folding?](https://stackoverflow.com/questions/52113522/why-dont-c-compilers-do-better-constant-folding)
		[Without using numbers, get the highest salary you can. But don't exaggerate!](https://codegolf.stackexchange.com/questions/171168/without-using-numbers-get-the-highest-salary-you-can-but-dont-exaggerate)
		[If antimatter were common starship fuel, what could prevent it from being commonly weaponized?](https://worldbuilding.stackexchange.com/questions/123691/if-antimatter-were-common-starship-fuel-what-could-prevent-it-from-being-common)
		[Doesn't special relativity predict gravitational bending of light?](https://physics.stackexchange.com/questions/425890/doesnt-special-relativity-predict-gravitational-bending-of-light)
		[Can Dissonant Whispers target an enemy I can't see and who has total cover?](https://rpg.stackexchange.com/questions/130862/can-dissonant-whispers-target-an-enemy-i-cant-see-and-who-has-total-cover)
		[Why would god conduct multiple raptures if he depends on human beings for worship?](https://worldbuilding.stackexchange.com/questions/123403/why-would-god-conduct-multiple-raptures-if-he-depends-on-human-beings-for-worshi)
		[How to try to get my neighbour to park their car in their assigned spot?](https://interpersonal.stackexchange.com/questions/18091/how-to-try-to-get-my-neighbour-to-park-their-car-in-their-assigned-spot)
		[“Equivalent part on my body” or “the equivalent part of my body”?](https://ell.stackexchange.com/questions/178141/equivalent-part-on-my-body-or-the-equivalent-part-of-my-body)
		[Can post-quantum algorithms be run on commercial devices?](https://crypto.stackexchange.com/questions/61936/can-post-quantum-algorithms-be-run-on-commercial-devices)
		[Is password information dumped from the MySQL user table sensitive?](https://security.stackexchange.com/questions/192716/is-password-information-dumped-from-the-mysql-user-table-sensitive)
[question feed](https://dba.stackexchange.com/feeds/question/20)
