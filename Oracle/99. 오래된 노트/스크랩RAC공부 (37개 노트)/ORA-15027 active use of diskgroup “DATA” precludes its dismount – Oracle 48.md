---
source: http://blog.oracle48.nl/wordpress/ora-15027-active-use-of-diskgroup-data-precludes-its-dismount/
---
# ORA-15027: active use of diskgroup “DATA” precludes its dismount

  By [Ian Hoogeboom](http://blog.oracle48.nl/wordpress/author/ian_hoogeboom/) | [1 December 2010](http://blog.oracle48.nl/wordpress/ora-15027-active-use-of-diskgroup-data-precludes-its-dismount/) | [Oracle](http://blog.oracle48.nl/wordpress/category/oracle/)

When you want to delete an ASM diskgroup, you might encounter the following error:
**ORA-15027: active use of diskgroup “DATA” precludes its dismount**

## Getting rid of ASM diskgroup

So, I was doing some tests with Oracle ASM, but somehow I could not remove my ASM disk group.

SQL> drop diskgroup data including contents;
drop diskgroup data including contents
\*
ERROR at line 1:
ORA-15039: diskgroup not dropped
ORA-15027: active use of diskgroup "DATA" precludes its dismount

Strange, I just created this, but I could not delete it. No database was using it!?

SQL> select \* from v$asm_client;
no rows selected

## Forcing

WARNING: ALL DATA WILL BE LOST! MAKE SURE YOU HAVE BACKUPS!

Luckally one is able to force this all…

SQL> alter diskgroup data dismount force;
SQL> drop diskgroup data force including contents;
Diskgroup dropped.

Gone!

### _Related posts_

<http://blog.oracle48.nl/wordpress/the-extended-or-streched-oracle-rac-cluster-part-2-examples/>

#### [The extended or streched Oracle (RAC) cluster - part 2 (examples)](http://blog.oracle48.nl/wordpress/the-extended-or-streched-oracle-rac-cluster-part-2-examples/)

for part 1, click here... In this blog post I will describe a few cases with extended (distance) Oracle clusters using examples with different storage, controller, failgroup configurations and where you have data blocks you left when failure happens. Configuration Storage and disks Lets assume you have the following storage unit and…

<http://blog.oracle48.nl/wordpress/the-extended-or-streched-oracle-rac-cluster-part-1/>

#### [The extended or streched Oracle (RAC) cluster - part 1](http://blog.oracle48.nl/wordpress/the-extended-or-streched-oracle-rac-cluster-part-1/)

You need to be aware when you are creating an extended cluster and make sure mirrored blocks will be written to a disks on different storage locations. This can be achieved by using failgroups, but use them wisely. There is no wizard helping you and you need to do design…

<http://blog.oracle48.nl/wordpress/disable-oracle-active-data-guard/>

#### [Disable Oracle Active Data Guard](http://blog.oracle48.nl/wordpress/disable-oracle-active-data-guard/)

There is an option to disable Active Data Guard so one can use this to prevent accidentally opening the standby database in Read Only mode.

Tagged [ASM](http://blog.oracle48.nl/wordpress/tag/asm/), [Oracle](http://blog.oracle48.nl/wordpress/tag/oracle/). Bookmark the [permalink](http://blog.oracle48.nl/wordpress/ora-15027-active-use-of-diskgroup-data-precludes-its-dismount/).
