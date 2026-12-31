---
source: https://support.plesk.com/hc/en-us/articles/115004823073-Unable-to-copy-a-database-in-Plesk-mysqldump-Error-2013-Lost-connection-to-MySQL-server-during-query-when-dumping-table-
---
# Unable to copy a database in Plesk: mysqldump: Error 2013: Lost connection to MySQL server during query when dumping table

![[Evernote/스크랩MySQLMariaDB (101개 노트)/img/unknown_filename.jpeg|40x40]]
[Yulia Plokhotnikova](https://support.plesk.com/hc/en-us/profiles/7267276369-Yulia-Plokhotnikova)
Updated 13 days ago

[Follow](https://support.plesk.com/hc/en-us/articles/115004823073-Unable-to-copy-a-database-in-Plesk-mysqldump-Error-2013-Lost-connection-to-MySQL-server-during-query-when-dumping-table-/subscription)

## **Applicable to:**

- **Plesk 12.0 for Linux**

## Symptoms

		Unable to copy database in **Plesk > Domains > Databases,** the process just hangs without any result
	

		The following error can be found in `/var/log/plesk/panel.log`:
	
	ERR \[panel\] Unable to dump source database: mysqldump: Error 2013: Lost connection to MySQL server during query when dumping table
	

## Cause

MySQL limits are not enough for cloning

## Resolution

1. Connect to the server via [SSH.](https://support.plesk.com/hc/en-us/articles/115000172834-How-to-connect-to-a-Plesk-server-using-SSH-RDP)
	

		Open mysql configuration file `/etc/my.cnf` or `/etc/mysql/my.cnf` in any text editor. For example:
	
	\# vi /etc/my.cnf
	
		Add the following lines in it and save the file:
	
	innodb_buffer_pool_size=100M
	max_allowed_packet=1024M
	net_read_timeout=3600
	net_write_timeout=3600
	
		Restart `mysql` service:
	
	\# service mysqld restart
	

- [Facebook](https://www.facebook.com/share.php?title=Unable+to+copy+a+database+in+Plesk%3A+mysqldump%3A+Error+2013%3A+Lost+connection+to+MySQL+server+during+query+when+dumping+table+&u=https%3A%2F%2Fsupport.plesk.com%2Fhc%2Fen-us%2Farticles%2F115004823073-Unable-to-copy-a-database-in-Plesk-mysqldump-Error-2013-Lost-connection-to-MySQL-server-during-query-when-dumping-table-)

- [Twitter](https://twitter.com/share?lang=en&text=Unable+to+copy+a+database+in+Plesk%3A+mysqldump%3A+Error+2013%3A+Lost+connection+to+MySQL+server+during+query+when+dumping...&url=https%3A%2F%2Fsupport.plesk.com%2Fhc%2Fen-us%2Farticles%2F115004823073-Unable-to-copy-a-database-in-Plesk-mysqldump-Error-2013-Lost-connection-to-MySQL-server-during-query-when-dumping-table-)
- [LinkedIn](https://www.linkedin.com/shareArticle?mini=true&source=Plesk+Support&title=Unable+to+copy+a+database+in+Plesk%3A+mysqldump%3A+Error+2013%3A+Lost+connection+to+MySQL+server+during+query+when+dumping+table+&url=https%3A%2F%2Fsupport.plesk.com%2Fhc%2Fen-us%2Farticles%2F115004823073-Unable-to-copy-a-database-in-Plesk-mysqldump-Error-2013-Lost-connection-to-MySQL-server-during-query-when-dumping-table-)
- [Google+](https://plus.google.com/share?hl=en-us&url=https%3A%2F%2Fsupport.plesk.com%2Fhc%2Fen-us%2Farticles%2F115004823073-Unable-to-copy-a-database-in-Plesk-mysqldump-Error-2013-Lost-connection-to-MySQL-server-during-query-when-dumping-table-)
Was this article helpful?
[✓Yes](https://support.plesk.com/hc/en-us/articles/115004823073-Unable-to-copy-a-database-in-Plesk-mysqldump-Error-2013-Lost-connection-to-MySQL-server-during-query-when-dumping-table-#) [✕No](https://support.plesk.com/hc/en-us/articles/115004823073-Unable-to-copy-a-database-in-Plesk-mysqldump-Error-2013-Lost-connection-to-MySQL-server-during-query-when-dumping-table-#)
3 out of 5 found this helpful
[Return to top⬆](https://support.plesk.com/hc/en-us/articles/115004823073-Unable-to-copy-a-database-in-Plesk-mysqldump-Error-2013-Lost-connection-to-MySQL-server-during-query-when-dumping-table-#article-container)

### Comments

0 comments

Please [sign in](https://support.plesk.com/hc/en-us/signin?return_to=https%3A%2F%2Fsupport.plesk.com%2Fhc%2Fen-us%2Farticles%2F115004823073-Unable-to-copy-a-database-in-Plesk-mysqldump-Error-2013-Lost-connection-to-MySQL-server-during-query-when-dumping-table-) to leave a comment.

Have more questions? [Submit a request](https://support.plesk.com/hc/en-us/requests/new)
