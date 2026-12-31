---
source: https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o)
---
<https://adclick.g.doubleclick.net/pcs/click%253Fxai%253DAKAOjsvOwIf-DPGl2OWDtEsDXnRFheOw9MzYU6C8_pi2hQAC9BrXJlAFvY8R9VO_8oWcMk-0qFsYyTpDILht39Si2gk0aPnhHk1x_6p3sxhhU69lAEkGmh23Gy1Ts3GdvoBFuIAgcmaKAArV4Y46Zrk5QpRLxlFKdJKN8eZZ1XbJJ_dhUucBpiho2Bt4CxOxjIOCWykXxmxVQjqFlcu7_Hm43vYIYzapy1od6NZcLYgJhgRcs8SygE33q9JGzkR9JvVGkvl-qSxd4mQw_yqF-ARhAqBhq8BbwQ%2526sig%253DCg0ArKJSzJdnIO5Z6VoTEAE%2526urlfix%253D1%2526adurl%253Dhttps://bs.serving-sys.com/BurstingPipe/adServer.bs?cn=brd&FlightID=23217882&Page=&PluID=0&Pos=1320313362>
![[975bf811-707b-4f4e-bf58-3d0a6175e16f.png|728x90]]

 108  [favorite](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#)
**112**

Mysql `Server1` is running as **MASTER**.
Mysql `Server2` is running as **SLAVE**.

Now DB replication is happening from **MASTER** to **SLAVE**.

`Server2` is removed from network and re-connect it back after 1 day. After this there is mismatch in database in master and slave.

How to re-sync the DB again as after restoring DB taken from Master to Slave also doesn't solve the problem ?

[mysql](https://stackoverflow.com/questions/tagged/mysql) [database](https://stackoverflow.com/questions/tagged/database) [database-replication](https://stackoverflow.com/questions/tagged/database-replication)

|     |     |     |
| --- | ---: | :--- |
| [share](https://stackoverflow.com/q/2366018/4964097)\|[edit](https://stackoverflow.com/posts/2366018/edit) | [edited Feb 26 '13 at 17:19](https://stackoverflow.com/posts/2366018/revisions)<br>[![[b9e2d7ef70e61ce1c509e556c453626d.jpg\|32x32]]](https://stackoverflow.com/users/239879/shamoon)<br>[Shamoon](https://stackoverflow.com/users/239879/shamoon)<br>**9,248**49144306 | asked Mar 2 '10 at 19:20<br>[![[ee4a961039d57cd347d2d43efed76f41.png\|32x32]]](https://stackoverflow.com/users/284699/indu-sharma)<br>[Indu Sharma](https://stackoverflow.com/users/284699/indu-sharma)<br>**541**355 |

## 12 Answers

[active](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o?answertab=active#tab-top) [oldest](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o?answertab=oldest#tab-top) [votes](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o?answertab=votes#tab-top)

 217 

This is the full step-by-step procedure to resync a master-slave replication from scratch:

**At the master:**

    RESET MASTER;
    FLUSH TABLES WITH READ LOCK;
    SHOW MASTER STATUS;

And **copy the values of the result** of the last command somewhere.

Without closing the connection to the client (because it would release the read lock) issue the command to get a dump of the master:

    mysqldump -u root -p --all-databases > /a/path/mysqldump.sql

Now you can release the lock, even if the dump hasn't ended yet. To do it, perform the following command in the MySQL client:

    UNLOCK TABLES;

Now copy the dump file to the slave using scp or your preferred tool.

**At the slave:**

Open a connection to mysql and type:

    STOP SLAVE;

Load master's data dump with this console command:

    mysql -uroot -p < mysqldump.sql

Sync slave and master logs:

    RESET SLAVE;
    CHANGE MASTER TO MASTER_LOG_FILE='mysql-bin.000001', MASTER_LOG_POS=98;

Where the values of the above fields are the ones you copied before.

Finally, type:

    START SLAVE;

To check that everything is working again, after typing:

    SHOW SLAVE STATUS;

you should see:

    Slave_IO_Running: Yes
    Slave_SQL_Running: Yes

That's it!

|     |     |     |
| --- | ---: | ---: |
| [share](https://stackoverflow.com/a/3229580/4964097)\|[edit](https://stackoverflow.com/posts/3229580/edit) | [edited Aug 15 '16 at 10:12](https://stackoverflow.com/posts/3229580/revisions)<br>[![[7CqGI.png\|32x32]]](https://stackoverflow.com/users/5712053/vauhochzett)<br>[vauhochzett](https://stackoverflow.com/users/5712053/vauhochzett)<br>**165**114 | answered Jul 12 '10 at 15:08<br>[![[08cf7efc854b32c6cc24c3ed6ec2b040.png\|32x32]]](https://stackoverflow.com/users/64132/david-espart)<br>[David Espart](https://stackoverflow.com/users/64132/david-espart)<br>**7,271**62643 |

|     |     |
| --- | --- |
| 5   |     |

With INNODB typed dabatase and other complex column types like BLOB and DATE defined, I recommend using the following switches: `--opt --single-transaction --comments --hex-blob --dump-date --no-autocommit --all-databases` – [Ken Pega](https://stackoverflow.com/users/252950/ken-pega) [May 31 '11 at 2:21](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment7189961_3229580)

|     |     |
| --- | --- |
| 3   |     |

Is `RESET_SLAVE` necessary? Note that these instructions reset the replication user and password, so you'll have to reenter those with `CHANGE MASTER TO...` – [Mike S.](https://stackoverflow.com/users/731486/mike-s) [May 31 '12 at 15:35](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment14109690_3229580)

|     |     |
| --- | --- |
| 13  |     |

If you use the --master-data flag when calling mysqldump on the master, the CHANGE MASTER TO command is written into the dump file and thus saves the step of executing it after importing the dump file into the slave. – [udog](https://stackoverflow.com/users/1238986/udog) [Apr 14 '13 at 23:04](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment22824998_3229580)

|     |     |
| --- | --- |
| 3   |     |

Not locking the master (doesn't require Percona) [plusbryan.com/mysql-replication-without-downtime](http://plusbryan.com/mysql-replication-without-downtime) Another benefit of this is the SQL dump also comes with the necessary "CHANGE MASTER" line (commented out) – [mahemoff](https://stackoverflow.com/users/18706/mahemoff) [Apr 19 '13 at 6:17](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment22985683_3229580)

|     |     |
| --- | --- |
| 2   |     |

Is there a way to automate this? – [Metafaniel](https://stackoverflow.com/users/1119621/metafaniel) [Jan 5 '15 at 20:49](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment43985163_3229580)

[show **14** more comments](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#)

 21 

The documentation for this at the MySQL site is woefully out of date and riddled with foot-guns (such as interactive_timeout). Issuing FLUSH TABLES WITH READ LOCK as part of your export of the master generally only makes sense when coordinated with a storage/filesystem snapshot such as LVM or zfs.

If you are going to use mysqldump, you should rely instead on the --master-data option to guard against human error and release the locks on the master as quickly as possible.

Assume the master is 192.168.100.50 and the slave is 192.168.100.51, each server has a distinct server-id configured, the master has binary logging on and the slave has read-only=1 in my.cnf

To stage the slave to be able to start replication just after importing the dump, issue a CHANGE MASTER command but omit the log file name and position:

    slaveserver> CHANGE MASTER TO MASTER_HOST='192.168.100.50', MASTER_USER='replica', MASTER_PASSWORD='asdmk3qwdq1';

Issue the GRANT on the master for the slave to use:

    masterserver> GRANT REPLICATION SLAVE ON *.* TO 'replica'@'192.168.100.51' IDENTIFIED BY 'asdmk3qwdq1';

Export the master (in screen) using compression and automatically capturing the correct binary log coordinates:

    mysqldump --master-data --all-databases --flush-privileges | gzip -1 > replication.sql.gz

Copy the replication.sql.gz file to the slave and then import it with zcat to the instance of MySQL running on the slave:

    zcat replication.sql.gz | mysql

Start replication by issuing the command to the slave:

    slaveserver> START SLAVE;

Optionally update the /root/.my.cnf on the slave to store the same root password as the master.

If you are on 5.1+, it is best to first set the master's binlog_format to MIXED or ROW. Beware that row logged events are slow for tables which lack a primary key. This is usually better than the alternative (and default) configuration of binlog_format=statement (on master), since it is less likely to produce the wrong data on the slave.

If you must (but probably shouldn't) filter replication, do so with slave options replicate-wild-do-table=dbname.% or replicate-wild-ignore-table=badDB.% and use only binlog_format=row

This process will hold a global lock on the master for the duration of the mysqldump command but will not otherwise impact the master.

If you are tempted to use mysqldump --master-data --all-databases --single-transaction (because you only using InnoDB tables), you are perhaps better served using MySQL Enterprise Backup or the open source implementation called xtrabackup (courtesy of Percona)

|     |     |     |
| --- | ---: | ---: |
| [share](https://stackoverflow.com/a/19665076/4964097)\|[edit](https://stackoverflow.com/posts/19665076/edit) | [edited Oct 29 '13 at 18:14](https://stackoverflow.com/posts/19665076/revisions) | answered Oct 29 '13 at 17:22<br>[![[8fd2df20b6fcae81c0288a5969c9ef80.png\|32x32]]](https://stackoverflow.com/users/2933238/outdated)<br>[Outdated](https://stackoverflow.com/users/2933238/outdated)<br>**211**23 |

|     |     |
| --- | --- |
| 3   |     |

If you want to simply rebuild an existing slave, you can follow the above process, skipping a couple of steps: The GRANT and manual CHANGE MASTER command – [Outdated](https://stackoverflow.com/users/2933238/outdated) [Oct 29 '13 at 17:25](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment29203251_19665076)

|     |     |
| --- | --- |
|     |     |

Question 1: On windows, what would be an equivalent of `zcat`. Question 2: How does this `mysqldump` fare with large databases in terms of performance? Any way to use `SELECT INTO OUTFILE` and `LOAD DATA` smoothly in your suggested process? (Since they generally perform faster) – [Ifedi Okonkwo](https://stackoverflow.com/users/2554788/ifedi-okonkwo) [Jul 12 '16 at 19:35](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment64089108_19665076)

 15 

Unless you are writing directly to the slave (Server2) the only problem should be that Server2 is missing any updates that have happened since it was disconnected. Simply restarting the slave with "START SLAVE;" should get everything back up to speed.

|     |     |
| --- | ---: |
| [share](https://stackoverflow.com/a/2405206/4964097)\|[edit](https://stackoverflow.com/posts/2405206/edit) | answered Mar 8 '10 at 22:14<br>[![[d561950a0761a89b9506b8222eba4529.png\|32x32]]](https://stackoverflow.com/users/211097/malonso)<br>[malonso](https://stackoverflow.com/users/211097/malonso)<br>**1,564**11630 |

|     |     |
| --- | --- |
| 1   |     |

You can check the bin logs and see if they cover the period in time your system was out of sync. If you are missing days this might be a bigger problem and require you to do a full dump to restore missing data. – [nelaaro](https://stackoverflow.com/users/619760/nelaaro) [May 17 at 16:19](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment75086704_2405206)

 6 

I think, Maatkit utilits helps for you! You can use mk-table-sync. Please see this link: <http://www.maatkit.org/doc/mk-table-sync.html>

|     |     |
| --- | ---: |
| [share](https://stackoverflow.com/a/2366213/4964097)\|[edit](https://stackoverflow.com/posts/2366213/edit) | answered Mar 2 '10 at 19:45<br>[![[469fa67973b72efce68218a66f2c105e.jpg\|32x32]]](https://stackoverflow.com/users/266869/minor)<br>[Minor](https://stackoverflow.com/users/266869/minor)<br>**126**7 |

|     |     |
| --- | --- |
|     |     |

I think he'll need to temporarily stop writes while running the script. – [Ztyx](https://stackoverflow.com/users/260805/ztyx) [Mar 12 '14 at 9:08](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment33963765_2366213)

|     |     |
| --- | --- |
|     |     |

This still works great. The tools have been renamed though and it's now called pt-table-sync. Actually, though, I've found that their pt-slave-restart tool works like magic. – [mlerley](https://stackoverflow.com/users/550199/mlerley) [Oct 9 '15 at 19:02](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment53911669_2366213)

 4 

Following up on David's answer...

Using `SHOW SLAVE STATUS\G` will give human-readable output.

|     |     |
| --- | ---: |
| [share](https://stackoverflow.com/a/16149223/4964097)\|[edit](https://stackoverflow.com/posts/16149223/edit) | answered Apr 22 '13 at 14:07<br>[![[9a6d7b579a3fb06d90883fed6b896e62.png\|32x32]]](https://stackoverflow.com/users/2250794/greg-ackerson)<br>[Greg Ackerson](https://stackoverflow.com/users/2250794/greg-ackerson)<br>**41**2 |

|     |     |
| --- | --- |
|     |     |

Any way to page the output? – [flickerfly](https://stackoverflow.com/users/264881/flickerfly) [Mar 1 '16 at 16:36](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment59131635_16149223)

 4 

Here is what I typically do when a mysql slave gets out of sync. I have looked at mk-table-sync but thought the Risks section was scary looking.

On Master:

    SHOW MASTER STATUS

The outputted columns (File, Position) will be of use to us in a bit.

On Slave:

    STOP SLAVE

Then dump the master db and import it to the slave db.

Then run the following:

    CHANGE MASTER TO
      MASTER_LOG_FILE='[File]',
      MASTER_LOG_POS=[Position];
    START SLAVE;

Where \[File\] and \[Position\] are the values outputted from the "SHOW MASTER STATUS" ran above.

Hope this helps!

|     |     |
| --- | ---: |
| [share](https://stackoverflow.com/a/2479335/4964097)\|[edit](https://stackoverflow.com/posts/2479335/edit) | answered Mar 19 '10 at 17:30<br>[![[519e6a072a91f5ee30fa443165ac4dde.png\|32x32]]](https://stackoverflow.com/users/296934/bryson)<br>[Bryson](https://stackoverflow.com/users/296934/bryson)<br>**1,566**1104 |

|     |     |
| --- | --- |
| 5   |     |

This seems broken, since apparently you don't `FLUSH TABLES WITH READ LOCK;` before you `SHOW MASTER STATUS` and dump the master database. I think this might result in e.g. duplicate key errors on the slave since you effectively set the master status to a point in time before the dump was taken, so you'll replay history that's already included in the dump. (If you do things in the order you described.) – [KajMagnus](https://stackoverflow.com/users/694469/kajmagnus) [Apr 4 '14 at 10:54](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment34876509_2479335)

 3 

sometimes you just need to give the slave a kick too

try

stop slave;
reset slave;
start slave;
show slave status;

quite often, slaves, they just get stuck guys :)

|     |     |
| --- | ---: |
| [share](https://stackoverflow.com/a/26387120/4964097)\|[edit](https://stackoverflow.com/posts/26387120/edit) | answered Oct 15 '14 at 16:07<br>[![[42c4c3cfd026c268b06b8a30a728a865.png\|32x32]]](https://stackoverflow.com/users/4146412/the-masked-coder-of-crapness)<br>[The Masked Coder of Crapness](https://stackoverflow.com/users/4146412/the-masked-coder-of-crapness)<br>**57**1 |

|     |     |
| --- | --- |
|     |     |

...and monitor `Position` on the master using `show master status;` against `Exec_Master_Log_Pos:` on the Slave using `show slave status \G` . The slave should catch up to the master. Worked for me using mysql 5.6 just now after a short network outage. – [Mike S](https://stackoverflow.com/users/3768749/mike-s) [Jun 12 '15 at 15:25](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment49661518_26387120)

|     |     |
| --- | --- |
| 4   |     |

This is misleading, once you reset the slave, the salve totally lost knowledge about where the master is. – [Elgs Qian Chen](https://stackoverflow.com/users/1663023/elgs-qian-chen) [Dec 16 '15 at 9:47](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment56358843_26387120)

 3 

I am very late to this question, however I did encounter this problem and, after much searching, I found this information from Bryan Kennedy: <http://plusbryan.com/mysql-replication-without-downtime>

On Master take a backup like this:
**mysqldump --skip-lock-tables --single-transaction --flush-logs --hex-blob --master-data=2 -A > ~/dump.sql**

Now, examine the head of the file and jot down the values for MASTER_LOG_FILE and MASTER_LOG_POS. You will need them later: **head dump.sql -n80 | grep "MASTER_LOG"**

Copy the "dump.sql" file over to Slave and restore it: **mysql -u mysql-user -p < ~/dump.sql**

Connect to Slave mysql and run a command like this: **CHANGE MASTER TO MASTER_HOST='master-server-ip', MASTER_USER='replication-user', MASTER_PASSWORD='slave-server-password', MASTER_LOG_FILE='value from above', MASTER_LOG_POS=value from above; START SLAVE;**

To check the progress of Slave: **SHOW SLAVE STATUS;**

If all is well, Last_Error will be blank, and Slave_IO_State will report “Waiting for master to send event”. Look for Seconds_Behind_Master which indicates how far behind it is. YMMV. :)

|     |     |
| --- | ---: |
| [share](https://stackoverflow.com/a/34908508/4964097)\|[edit](https://stackoverflow.com/posts/34908508/edit) | answered Jan 20 '16 at 19:13<br>[![[jnU31.jpg\|32x32]]](https://stackoverflow.com/users/5817674/jeffery7)<br>[Jeffery7](https://stackoverflow.com/users/5817674/jeffery7)<br>**31**2 |

|     |     |
| --- | --- |
| 1   |     |

This works, and if the slave already is set up and only fell out of sync, you need not run CHANGE MASTER; just specify `--master-data=1` (or just `--master-data`). – [LSerni](https://stackoverflow.com/users/1428679/lserni) [Oct 13 '16 at 9:06](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment67310437_34908508)

<div class="joplin-table-wrapper"><table style="border:0px;font-size:inherit;font-style:inherit;font-variant:inherit;margin:0px;padding:0px;font-weight:inherit;font-stretch:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;border-collapse:collapse;border-spacing:0px;"><tbody style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;"><tr style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;"><td style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:top;padding-right:15px;"><div style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;text-align:center;min-width:46px;"><a title="This answer is useful" style="color:rgb(0, 119, 204);margin:0px auto 2px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;font-size:1px;line-height:inherit;font-family:inherit;vertical-align:baseline;padding:0px;text-decoration:none;cursor:pointer;background-image:url(&amp;quot;https://cdn.sstatic.net/Sites/stackoverflow/img/sprites.svg?v=1b3cdae197be&amp;quot;), none;background-size:initial;background-repeat:no-repeat;overflow:hidden;display:block;text-indent:-9999em;width:40px;height:30px;background-position:0px -170px;">up vote</a> <span style="font-stretch:inherit;color:rgb(106, 115, 124);border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:20px;line-height:inherit;font-family:inherit;vertical-align:baseline;display:block;margin:8px 0px;">1</span> <a title="This answer is not useful" style="text-decoration:none;margin:0px auto 2px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;font-size:1px;line-height:inherit;font-family:inherit;vertical-align:baseline;color:rgb(0, 119, 204);padding:0px;cursor:pointer;background-image:url(&amp;quot;https://cdn.sstatic.net/Sites/stackoverflow/img/sprites.svg?v=1b3cdae197be&amp;quot;), none;background-size:initial;background-repeat:no-repeat;overflow:hidden;display:block;text-indent:-9999em;width:40px;height:30px;background-position:0px -220px;margin-bottom:10px;">down vote</a></div></td><td style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:top;"><div style="font-size:15px;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;vertical-align:baseline;font-family:inherit;line-height:1.3;width:660px;margin-bottom:5px;word-wrap:break-word;"><p style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;clear:both;margin-bottom:1em;margin-top:0px;">Here is a complete answer that will hopefully help others...</p><hr style="border:0px;height:1px;margin-bottom:20px;color:rgb(214, 217, 220);background-color:rgb(214, 217, 220);"><p style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;clear:both;margin-bottom:1em;margin-top:0px;">I want to setup mysql replication using master and slave, and since the only thing I knew was that it uses log file(s) to synchronize, if the slave goes offline and gets out of sync, in theory it should only need to connect back to its master and keep reading the log file from where it left off, as user malonso mentioned.</p><p style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;clear:both;margin-bottom:1em;margin-top:0px;">So here are the test result after configuring the master and slave as mentioned by: <a href="http://dev.mysql.com/doc/refman/5.0/en/replication-howto.html" rel="nofollow" style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;color:rgb(0, 119, 204);text-decoration:none;cursor:pointer;">http://dev.mysql.com/doc/refman/5.0/en/replication-howto.html</a> ...</p><p style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;clear:both;margin-bottom:1em;margin-top:0px;">Provided you use the recommended master/slave configuration and don't write to the slave, he and I where right (as far as mysql-server 5.x is concerned). I didn't even need to use "START SLAVE;", it just caught up to its master. But there is a default 88000 something retries every 60 second so I guess if you exhaust that you might have to start or restart the slave. Anyways, for those like me who wanted to know if having a slave going offline and back up again requires manual intervention.. no, it doesn't.</p><p style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;clear:both;margin-bottom:1em;margin-top:0px;">Maybe the original poster had corruption in the log-file(s)? But most probably not just a server going off-line for a day.</p><hr style="border:0px;height:1px;margin-bottom:20px;color:rgb(214, 217, 220);background-color:rgb(214, 217, 220);"><p style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;clear:both;margin-bottom:1em;margin-top:0px;">pulled from /usr/share/doc/mysql-server-5.1/README.Debian.gz which probably makes sense to non debian servers as well:</p><pre style="line-height:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;font-size:13px;padding:5px;font-family:Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, sans-serif;vertical-align:baseline;width:auto;max-height:600px;overflow:auto;background-color:rgb(239, 240, 241);margin-bottom:1em;word-wrap:normal;">* FURTHER NOTES ON REPLICATION
===============================
If the MySQL server is acting as a replication slave, you should not
set --tmpdir to point to a directory on a memory-based filesystem or to
a directory that is cleared when the server host restarts. A replication
slave needs some of its temporary files to survive a machine restart so
that it can replicate temporary tables or LOAD DATA INFILE operations. If
files in the temporary file directory are lost when the server restarts,
replication fails.
</pre><p style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;clear:both;margin-bottom:1em;margin-top:0px;"><em style="font-weight:inherit;margin:0px;border:0px;font-style:italic;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;">you can use something sql like: <strong style="font-weight:bold;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;">show variables like 'tmpdir';</strong> to find out.</em></p></div><table style="font-stretch:inherit;font-size:inherit;font-style:inherit;font-variant:inherit;margin:0px;padding:0px;border:0px;font-weight:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;border-collapse:collapse;border-spacing:0px;margin-bottom:4px;width:100%;"><tbody style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;"><tr style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;"><td style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:top;"><div style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;padding-top:2px;"><a href="https://stackoverflow.com/a/7656012/4964097" title="short permalink to this answer" style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;cursor:pointer;line-height:inherit;font-family:inherit;vertical-align:baseline;text-decoration:none;display:inline-block;color:rgb(132, 141, 149);padding:0px 3px 2px;">share</a><span style="font-size:1px;display:inline-block;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;visibility:hidden;line-height:inherit;font-family:inherit;vertical-align:baseline;color:rgb(27, 64, 114);padding:0px;margin:0px;">|</span><a href="https://stackoverflow.com/posts/7656012/edit" title="revise and improve this post" style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;cursor:pointer;line-height:inherit;font-family:inherit;vertical-align:baseline;text-decoration:none;display:inline-block;color:rgb(132, 141, 149);padding:0px 3px 2px;">edit</a></div></td><td align="right" style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:top;text-align:left;width:200px;"><div style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;vertical-align:baseline;line-height:inherit;font-family:inherit;padding:5px 6px 7px 7px;box-sizing:border-box;width:200px;color:rgb(106, 115, 124);"><span style="font-style:inherit;font-variant:inherit;font-weight:inherit;font-size:inherit;line-height:inherit;font-family:inherit;color:rgb(106, 115, 124);display:table;"></span><div style="font-size:12px;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;margin-top:1px;margin-bottom:4px;white-space:nowrap;"><a href="https://stackoverflow.com/posts/7656012/revisions" title="show all edits to this post" style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;color:rgb(0, 119, 204);text-decoration:none;cursor:pointer;">edited <span title="2011-12-03 05:21:40Z" style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;text-decoration:none;">Dec 3 '11 at 5:21</span></a></div><div style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;float:left;width:32px;height:32px;border-radius:1px;"><a href="https://stackoverflow.com/users/331508/brock-adams" style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;color:rgb(0, 119, 204);text-decoration:none;cursor:pointer;"><div style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;vertical-align:baseline;line-height:inherit;font-family:inherit;padding:0px;overflow:hidden;width:32px;height:32px;"><img src="08ad3e87a75ff0936395b59325d8b151.jpg" width="32" height="32" alt="08ad3e87a75ff0936395b59325d8b151.jpg"></div></a></div><div style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;vertical-align:baseline;font-family:inherit;line-height:17px;word-wrap:break-word;float:left;margin-left:8px;width:calc(100% - 40px);"><a href="https://stackoverflow.com/users/331508/brock-adams" style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;color:rgb(0, 119, 204);text-decoration:none;cursor:pointer;">Brock Adams</a><div style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;display:block;"><span title="reputation score 60,697" dir="ltr" style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;vertical-align:baseline;padding:0px;font-family:inherit;line-height:inherit;font-size:12px;font-weight:bold;margin-right:2px;">60.7k</span><span title="11 gold badges" style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;margin-right:3px;margin-left:2px;"><span style="vertical-align:text-bottom;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;font-size:inherit;padding:0px;font-family:inherit;background-position:-102px -398px;line-height:inherit;overflow:hidden;width:6px;height:14px;display:inline-block;background-image:url(&amp;quot;https://cdn.sstatic.net/Sites/stackoverflow/img/sprites.svg?v=1b3cdae197be&amp;quot;), none;background-size:initial;background-repeat:no-repeat;margin-right:3px;margin-left:2px;"></span><span style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;vertical-align:baseline;padding:0px;font-family:inherit;line-height:inherit;padding-left:0px;color:rgb(106, 115, 124);font-size:12px;font-weight:400;">11</span></span><span title="132 silver badges" style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;margin-right:3px;margin-left:2px;"><span style="vertical-align:text-bottom;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;font-size:inherit;padding:0px;font-family:inherit;background-position:-82px -398px;line-height:inherit;overflow:hidden;width:6px;height:14px;display:inline-block;background-image:url(&amp;quot;https://cdn.sstatic.net/Sites/stackoverflow/img/sprites.svg?v=1b3cdae197be&amp;quot;), none;background-size:initial;background-repeat:no-repeat;margin-right:3px;margin-left:2px;"></span><span style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;vertical-align:baseline;padding:0px;font-family:inherit;line-height:inherit;padding-left:0px;color:rgb(106, 115, 124);font-size:12px;font-weight:400;">132</span></span><span title="190 bronze badges" style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;margin-right:3px;margin-left:2px;"><span style="vertical-align:text-bottom;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;font-size:inherit;padding:0px;font-family:inherit;background-position:-62px -398px;line-height:inherit;overflow:hidden;width:6px;height:14px;display:inline-block;background-image:url(&amp;quot;https://cdn.sstatic.net/Sites/stackoverflow/img/sprites.svg?v=1b3cdae197be&amp;quot;), none;background-size:initial;background-repeat:no-repeat;margin-right:3px;margin-left:2px;"></span><span style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;vertical-align:baseline;padding:0px;font-family:inherit;line-height:inherit;padding-left:0px;color:rgb(106, 115, 124);font-size:12px;font-weight:400;">190</span></span></div></div><span style="font-style:inherit;font-variant:inherit;font-weight:inherit;font-size:inherit;line-height:inherit;font-family:inherit;color:rgb(106, 115, 124);display:table;clear:both;"></span></div></td><td align="right" style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:top;text-align:left;width:200px;"><div style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;vertical-align:baseline;line-height:inherit;font-family:inherit;padding:5px 6px 7px 7px;box-sizing:border-box;width:200px;color:rgb(106, 115, 124);"><span style="font-style:inherit;font-variant:inherit;font-weight:inherit;font-size:inherit;line-height:inherit;font-family:inherit;color:rgb(106, 115, 124);display:table;"></span><div style="font-size:12px;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;margin-top:1px;margin-bottom:4px;white-space:nowrap;">answered <span title="2011-10-05 02:07:47Z" style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;text-decoration:none;">Oct 5 '11 at 2:07</span></div><div style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;float:left;width:32px;height:32px;border-radius:1px;"><a href="https://stackoverflow.com/users/723303/bksunday" style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;color:rgb(0, 119, 204);text-decoration:none;cursor:pointer;"><div style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;vertical-align:baseline;line-height:inherit;font-family:inherit;padding:0px;overflow:hidden;width:32px;height:32px;"><img src="2f63190d59dfbd1ae74e9969e8100bff.jpg" width="32" height="32" alt="2f63190d59dfbd1ae74e9969e8100bff.jpg"></div></a></div><div style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;vertical-align:baseline;font-family:inherit;line-height:17px;word-wrap:break-word;float:left;margin-left:8px;width:calc(100% - 40px);"><a href="https://stackoverflow.com/users/723303/bksunday" style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;color:rgb(0, 119, 204);text-decoration:none;cursor:pointer;">bksunday</a><div style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;display:block;"><span title="reputation score " dir="ltr" style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;vertical-align:baseline;padding:0px;font-family:inherit;line-height:inherit;font-size:12px;font-weight:bold;margin-right:2px;">488</span><span title="2 silver badges" style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;margin-right:3px;margin-left:2px;"><span style="vertical-align:text-bottom;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;font-size:inherit;padding:0px;font-family:inherit;background-position:-82px -398px;line-height:inherit;overflow:hidden;width:6px;height:14px;display:inline-block;background-image:url(&amp;quot;https://cdn.sstatic.net/Sites/stackoverflow/img/sprites.svg?v=1b3cdae197be&amp;quot;), none;background-size:initial;background-repeat:no-repeat;margin-right:3px;margin-left:2px;"></span><span style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;vertical-align:baseline;padding:0px;font-family:inherit;line-height:inherit;padding-left:0px;color:rgb(106, 115, 124);font-size:12px;font-weight:400;">2</span></span><span title="18 bronze badges" style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;margin-right:3px;margin-left:2px;"><span style="vertical-align:text-bottom;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;font-size:inherit;padding:0px;font-family:inherit;background-position:-62px -398px;line-height:inherit;overflow:hidden;width:6px;height:14px;display:inline-block;background-image:url(&amp;quot;https://cdn.sstatic.net/Sites/stackoverflow/img/sprites.svg?v=1b3cdae197be&amp;quot;), none;background-size:initial;background-repeat:no-repeat;margin-right:3px;margin-left:2px;"></span><span style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;vertical-align:baseline;padding:0px;font-family:inherit;line-height:inherit;padding-left:0px;color:rgb(106, 115, 124);font-size:12px;font-weight:400;">18</span></span></div></div><span style="font-style:inherit;font-variant:inherit;font-weight:inherit;font-size:inherit;line-height:inherit;font-family:inherit;color:rgb(106, 115, 124);display:table;clear:both;"></span></div></td></tr></tbody></table></td></tr><tr style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;"><td style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:top;padding-right:15px;"></td><td style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;"><div style="line-height:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;font-size:inherit;padding:0px;font-family:inherit;vertical-align:baseline;width:660px;margin-top:10px;padding-bottom:10px;border-top:1px solid rgb(228, 230, 232);-webkit-tap-highlight-color:rgba(255, 255, 255, 0);"><table style="font-stretch:inherit;font-size:inherit;font-style:inherit;font-variant:inherit;margin:0px;padding:0px;border:0px;font-weight:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;border-collapse:collapse;border-spacing:0px;width:100%;"><tbody style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;"><tr style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;"><td style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-family:inherit;font-size:inherit;line-height:1.3;padding:6px 6px 6px 0px;vertical-align:top;border-bottom:1px solid rgb(239, 240, 241);"><table style="border:0px;font-size:inherit;font-style:inherit;font-variant:inherit;margin:0px;padding:0px;font-weight:inherit;font-stretch:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;border-collapse:collapse;border-spacing:0px;"><tbody style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;"><tr style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;"><td style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;">&nbsp;&nbsp;</td><td style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;">&nbsp;</td></tr></tbody></table></td><td style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-family:inherit;font-size:13px;line-height:1.3;padding:6px 6px 6px 0px;vertical-align:top;border-bottom:1px solid rgb(239, 240, 241);"><div style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;display:block;"><span style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;">Will both the database sync automatically between each other? Eg i Write to Master, Will Slave get updated automatically?</span> –&nbsp;<a href="https://stackoverflow.com/users/1188234/transformbinary" title="180 reputation" style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;cursor:pointer;line-height:inherit;font-family:inherit;vertical-align:baseline;color:rgb(0, 119, 204);text-decoration:none;padding:0px;white-space:nowrap;">TransformBinary</a> <span dir="ltr" style="font-stretch:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;padding:0px;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;color:rgb(145, 153, 161);border-bottom:none;"><a href="https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment30845836_7656012" style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;padding:0px;line-height:inherit;font-family:inherit;vertical-align:baseline;cursor:pointer;text-decoration:none;color:rgb(145, 153, 161);border-bottom:none;"><span title="2013-12-16 13:56:37Z" style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;">Dec 16 '13 at 13:56</span></a></span></div></td></tr></tbody></table></div><div style="font-weight:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;padding:0px;font-stretch:inherit;font-size:inherit;line-height:inherit;font-family:inherit;vertical-align:baseline;"><a title="Use comments to ask for more information or suggest improvements. Avoid comments like “+1” or “thanks”." style="font-size:inherit;margin:0px;border:0px;font-style:inherit;font-variant:inherit;font-weight:inherit;font-stretch:inherit;cursor:pointer;line-height:inherit;font-family:inherit;vertical-align:baseline;text-decoration:none;color:rgb(132, 141, 149);padding:0px 3px 2px;opacity:0.6;">add a comment</a></div></td></tr></tbody></table></div>

 1 

Adding to the popular answer to include this error:

    "ERROR 1200 (HY000): The server is not configured as slave; fix in config file or with CHANGE MASTER TO",

Replication from slave in one shot:

In one terminal window:

    mysql -h <Master_IP_Address> -uroot -p

After connecting,

    RESET MASTER;
    FLUSH TABLES WITH READ LOCK;
    SHOW MASTER STATUS;

The status appears as below: Note that position number varies!

    +------------------+----------+--------------+------------------+
    | File             | Position | Binlog_Do_DB | Binlog_Ignore_DB |
    +------------------+----------+--------------+------------------+
    | mysql-bin.000001 |      98  | your_DB      |                  |
    +------------------+----------+--------------+------------------+

Export the dump similar to how he described "**using another terminal**"!

Exit and connect to your own DB(which is the slave):

    mysql -u root -p

The type the below commands:

    STOP SLAVE;

Import the Dump as mentioned (in another terminal, of course!) and type the below commands:

    RESET SLAVE;
    CHANGE MASTER TO 
      MASTER_HOST = 'Master_IP_Address', 
      MASTER_USER = 'your_Master_user', // usually the "root" user
      MASTER_PASSWORD = 'Your_MasterDB_Password', 
      MASTER_PORT = 3306, 
      MASTER_LOG_FILE = 'mysql-bin.000001', 
      MASTER_LOG_POS = 98; // In this case

Once logged, set the server_id parameter (usually, for new / non-replicated DBs, this is not set by default),

    set global server_id=4000;

Now, start the slave.

    START SLAVE;
    SHOW SLAVE STATUS\G;

The output should be the same as he described.

      Slave_IO_Running: Yes
      Slave_SQL_Running: Yes

Note: Once replicated, the master and slave share the same password!

|     |     |     |
| --- | ---: | ---: |
| [share](https://stackoverflow.com/a/16683622/4964097)\|[edit](https://stackoverflow.com/posts/16683622/edit) | [edited Jun 17 '13 at 6:29](https://stackoverflow.com/posts/16683622/revisions) | answered May 22 '13 at 4:44<br>[![[ab79c071387ff1ac42f9573fe4c431b2.jpg\|32x32]]](https://stackoverflow.com/users/936715/curlyreggie)<br>[curlyreggie](https://stackoverflow.com/users/936715/curlyreggie)<br>**1,067**21527 |

|     |     |
| --- | --- |
|     |     |

Will both the database sync automatically between each other? Eg i Write to Master, Will Slave get updated automatically? – [TransformBinary](https://stackoverflow.com/users/1188234/transformbinary) [Dec 16 '13 at 13:55](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment30845809_16683622)

|     |     |
| --- | --- |
|     |     |

Yes! They sync well. – [curlyreggie](https://stackoverflow.com/users/936715/curlyreggie) [Dec 17 '13 at 12:08](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment30883769_16683622)

 0 

**Rebuilding the slave using LVM**

Here is the method we use to rebuild MySQL slaves using Linux LVM. This guarantees a consistent snapshot while requiring very minimal downtime on your master.

Set innodb max dirty pages percent to zero on the master MySQL server. This will force MySQL to write all the pages to the disk which will significantly speed up the restart.

    set global innodb_max_dirty_pages_pct = 0;

To monitor the number of dirty pages run the command

    mysqladmin ext -i10 | grep dirty

Once the number stop decreasing you have reach the point to continue. Next reset the master to clear the old bin logs / relay logs:

    RESET MASTER;

Execute lvdisplay to get LV Path

    lvdisplay

Output will look like this

    --- Logical volume ---
    LV Path                /dev/vg_mysql/lv_data
    LV Name                lv_data
    VG Name                vg_mysql

Shutdown the master database with command

    service mysql stop

Next take a snaphot, mysql_snapshot will be the new logical volume name. If binlogs are place on the OS drive those need to be snapshot as well.

    lvcreate --size 10G --snapshot --name mysql_snapshot /dev/vg_mysql/lv_data

Start master again with command

    service mysql start

Restore dirty pages setting to the default

    set global innodb_max_dirty_pages_pct = 75;

Run lvdisplay again to make sure the snapshot is there and visible

    lvdisplay

Output:

    --- Logical volume ---
    LV Path                /dev/vg_mysql/mysql_snapshot
    LV Name                mysql_snapshot
    VG Name                vg_mysql

Mount the snapshot

    mkdir /mnt/mysql_snapshot
    mount /dev/vg_mysql/mysql_snapshot /mnt/mysql_snapshot

If you have an existing MySQL slave running you need to stop it

    service mysql stop

Next you need to clear MySQL data folder

    cd /var/lib/mysql
    rm -fr *

Back to master. Now rsync the snapshot to the MySQL slave

    rsync --progress -harz /mnt/mysql_snapshot/ targethostname:/var/lib/mysql/

Once rsync has completed you may unmount and remove the snapshot

    umount /mnt/mysql_snapshot
    lvremove -f /dev/vg_mysql/mysql_snapshot

Create replication user on the master if the old replication user doesn't exist or password is unknown

    GRANT REPLICATION SLAVE on *.* to 'replication'@'[SLAVE IP]' identified by 'YourPass';

Verify that /var/lib/mysql data files are owned by the mysql user, if so you can omit the following command:

    chown -R mysql:mysql /var/lib/mysql

Next record the binlog position

    ls -laF | grep mysql-bin

You will see something like

    ..
    -rw-rw----     1 mysql mysql  1073750329 Aug 28 03:33 mysql-bin.000017
    -rw-rw----     1 mysql mysql  1073741932 Aug 28 08:32 mysql-bin.000018
    -rw-rw----     1 mysql mysql   963333441 Aug 28 15:37 mysql-bin.000019
    -rw-rw----     1 mysql mysql    65657162 Aug 28 16:44 mysql-bin.000020

Here the master log file is the highest file number in sequence and bin log position is the file size. Record these values:

    master_log_file=mysql-bin.000020
    master_log_post=65657162

Next start the slave MySQL

    service mysql start

Execute change master command on the slave by executing the following:

    CHANGE MASTER TO 
    master_host="10.0.0.12", 
    master_user="replication", 
    master_password="YourPass", 
    master_log_file="mysql-bin.000020", 
    master_log_pos=65657162; 

Finally start the slave

    SLAVE START;

Check slave status:

    SHOW SLAVE STATUS\G

Make sure Slave IO is running and there are no connection errors. Good luck!

BR, Juha Vehnia

I recently wrote this on my blog which is found here... There are few more details there but the story is the same.

<http://www.juhavehnia.com/2015/05/rebuilding-mysql-slave-using-linux-lvm.html>

|     |     |     |
| --- | ---: | ---: |
| [share](https://stackoverflow.com/a/30383371/4964097)\|[edit](https://stackoverflow.com/posts/30383371/edit) | [edited May 21 '15 at 20:11](https://stackoverflow.com/posts/30383371/revisions) | answered May 21 '15 at 20:06<br>[![[photo.jpg.png\|32x32]]](https://stackoverflow.com/users/4639196/juha-vehnia)<br>[Juha Vehnia](https://stackoverflow.com/users/4639196/juha-vehnia)<br>**19**3 |

 0 

I created a GitHub repo with an script to solve this problem quickly. Just change a couple variables and run it (First, the script creates a backup of your database).

I hope this help you (and others people too).

[How to Reset (Re-Sync) MySQL Master-Slave Replication](https://github.com/curbelo/Re-SyncMysqlMasterSlaveReplication)

|     |     |
| --- | ---: |
| [share](https://stackoverflow.com/a/28816629/4964097)\|[edit](https://stackoverflow.com/posts/28816629/edit) | answered Mar 2 '15 at 18:12<br>[![[zh2SD.jpg\|32x32]]](https://stackoverflow.com/users/961478/mcurbelo)<br>[MCurbelo](https://stackoverflow.com/users/961478/mcurbelo)<br>**3,289**21718 |

|     |     |
| --- | --- |
|     |     |

I see the script always sets the master log position to 1 and the name of the master log file. I don't know enough to be sure if I should be concerned by this or not. Could you explain? I have a position of over 1,000,000 currently. Does this mean it'll try to replay 1mil queries before getting up to speed? Are there not chances of corruption in playing those queries against the existing data? I'm wondering why not in the script when doing a mysql dump use the --master-data=2 option and then pull the file and pos out of the dump to set them? – [flickerfly](https://stackoverflow.com/users/264881/flickerfly) [Mar 1 '16 at 16:43](https://stackoverflow.com/questions/2366018/how-to-re-sync-the-mysql-db-if-master-and-slave-have-different-database-incase-o#comment59131983_28816629)

## Your Answer

- Links

- Images
- Styling/Headers
- Lists
- Blockquotes
- Code
- HTML
- [advanced help »](https://stackoverflow.com/editing-help)

## Not the answer you're looking for? Browse other questions tagged [mysql](https://stackoverflow.com/questions/tagged/mysql) [database](https://stackoverflow.com/questions/tagged/database) [database-replication](https://stackoverflow.com/questions/tagged/database-replication) or [ask your own question](https://stackoverflow.com/questions/ask).
