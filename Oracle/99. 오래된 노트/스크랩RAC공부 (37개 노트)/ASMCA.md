---
source: http://raghuvalusa.blogspot.com/2014/03/asmca.html
---
## Thursday, March 6, 2014

### ASMCA

ASMCA stands for – Automatic Storage Management Configuration Assistant.

In Oracle 11gR2, ASMCA is used to create and configure ASM instance

Prior to 11gR2, DBCA is used to create and configure ASM instance.

As typical with all of oracle’s wizard, CA(configuration assistance is a Wizard), so has provided below wizards for different activities

ASMCA - Automatic Storage Management Configuration Assistant

DBCA – Database Configuration Assistant

NetCA – Network Configuration Assistant

EMCA – Enterprise Manager Configuration Assistant

\- In RAC environment, for installing and configuring Grid Infrastructure(GI) Architecture we ASMCA is used.

\- Installing and configuring Grid Infrastructure does a variety of things like

> \-It installs the GI software
> 
> \-Installs the cluster software
> 
> \-Creates ASM Instance
> 
> \-Creates a default disk group to contain RAC specific disks (eg: Voting Disk & OCR Disks)

\- After Installing the GI software, we will install DB software(just the software, without creating the DB)

\- So before creating the DB (using DBCA), we usually use ASMCA to create the ASM disk groups to be used by Database.

\- After the disk groups are created using ASM disk groups, Database is created using DBCA and point the disk groups created by ASMCA

To launch the asmca, one should be in ASM instance as below.

\[oracle@rac1 ~\]$ asmca
bash: asmca: command not found
\[oracle@rac1 ~\]$ . oraenv
ORACLE_SID = \[oracle\] ? MyDB
The Oracle base has been set to /u01/app/oracle
\[oracle@rac1 ~\]$ asmca
bash: asmca: command not found

\[oracle@rac1 ~\]$ ps -ef | grep smon
oracle    2954     1  0 Mar03 ?        00:00:13 asm_smon\_+ASM1
root      2993     1  2 Mar03 ?        02:01:42 /u01/app/12.1.0/grid/bin/osysmond.bin
oracle    3371     1  0 Mar03 ?        00:00:09 mdb_smon\_-MGMTDB
oracle    3755     1  0 Mar03 ?        00:00:20 ora_smon_MyDB1
oracle    4007  3486  0 08:35 pts/1    00:00:00 grep smon
\[oracle@rac1 ~\]$ . oraenv
ORACLE_SID = \[oracle\] ? +ASM1
The Oracle base has been set to /u01/app/oracle
\[oracle@rac1 ~\]$ asmca

[![[image_thumb-255B3-255D.png|616x395]]](http://lh5.ggpht.com/-OrXt6YhCKV0/UxxfVhCiLRI/AAAAAAAACA0/4Jh5Dyg-eb4/s1600-h/image%25255B5%25255D.png)

[![[image_thumb-255B6-255D.png|618x391]]](http://lh4.ggpht.com/-8EmCDwL8mG4/UxxfdCI3rhI/AAAAAAAACBE/3PmenG6yrKI/image%25255B10%25255D.png?imgmax=800)

To create a new disk group click on the Create button, in my current environment, there are no disks to add to the DiskGroups

[![[image-255B6-255D_thumb-255B3-255D.png|623x426]]](http://lh6.ggpht.com/-5PjhBK0hIL4/Uxxfh0UOVuI/AAAAAAAACBU/YYW50OD06Bo/s1600-h/image%25255B6%25255D%25255B4%25255D.png)

High Redundancy – Should have at least 3 disks in diskgroups

Normal Redundancy – Should have at least 2 disks in diskgroups

External Redundacy – Should have at least 1 disk in the diskgroup

\[oracle@rac1 ~\]$ crsctl stat res -t
\--------------------------------------------------------------------------------
Name           Target  State        Server                   State details      
\--------------------------------------------------------------------------------
Local Resources
\--------------------------------------------------------------------------------
ora.DATA.dg  <====================   Data DiskGroup(dg) which was listed in asmca
               ONLINE  ONLINE       rac1                     STABLE
               ONLINE  ONLINE       rac2                     STABLE
ora.LISTENER.lsnr
               ONLINE  ONLINE       rac1                     STABLE
               ONLINE  ONLINE       rac2                     STABLE
ora.asm
               ONLINE  ONLINE       rac1                     Started,STABLE
               ONLINE  ONLINE       rac2                     Started,STABLE
ora.net1.network
               ONLINE  ONLINE       rac1                     STABLE
               ONLINE  ONLINE       rac2                     STABLE
ora.ons
               ONLINE  ONLINE       rac1                     STABLE
               ONLINE  ONLINE       rac2                     STABLE
\--------------------------------------------------------------------------------
Cluster Resources
\--------------------------------------------------------------------------------
ora.LISTENER_SCAN1.lsnr
      1        ONLINE  ONLINE       rac2                     STABLE
ora.LISTENER_SCAN2.lsnr
      1        ONLINE  ONLINE       rac1                     STABLE
ora.LISTENER_SCAN3.lsnr
      1        ONLINE  ONLINE       rac1                     STABLE
ora.MGMTLSNR
      1        ONLINE  ONLINE       rac1                     169.254.90.64 192.16
                                                             8.10.1,STABLE
ora.cvu
      1        ONLINE  ONLINE       rac1                     STABLE
ora.mgmtdb
      1        ONLINE  ONLINE       rac1                     Open,STABLE
ora.mydb.db
      1        ONLINE  ONLINE       rac1                     Open,STABLE
      2        ONLINE  ONLINE       rac2                     Open,STABLE
ora.oc4j
      1        ONLINE  ONLINE       rac1                     STABLE
ora.rac1.vip
      1        ONLINE  ONLINE       rac1                     STABLE
ora.rac2.vip
      1        ONLINE  ONLINE       rac2                     STABLE
ora.scan1.vip
      1        ONLINE  ONLINE       rac2                     STABLE
ora.scan2.vip
      1        ONLINE  ONLINE       rac1                     STABLE
ora.scan3.vip
      1        ONLINE  ONLINE       rac1                     STABLE
\--------------------------------------------------------------------------------

Posted by [Raghu Valusa](https://www.blogger.com/profile/10052183951232182468) at [8:16 PM](http://raghuvalusa.blogspot.kr/2014/03/asmca.html)
[Email This](https://www.blogger.com/share-post.g?blogID=1865228260341369206&postID=862121938345324958&target=email)[BlogThis!](https://www.blogger.com/share-post.g?blogID=1865228260341369206&postID=862121938345324958&target=blog)[Share to Twitter](https://www.blogger.com/share-post.g?blogID=1865228260341369206&postID=862121938345324958&target=twitter)[Share to Facebook](https://www.blogger.com/share-post.g?blogID=1865228260341369206&postID=862121938345324958&target=facebook)[Share to Pinterest](https://www.blogger.com/share-post.g?blogID=1865228260341369206&postID=862121938345324958&target=pinterest)

Recommend this on Google

#### 2 comments:

1. Anonymous[December 18, 2014 at 5:24 AM](http://raghuvalusa.blogspot.com/2014/03/asmca.html?showComment=1418909040067#c8233461972555187348)
	
	Hi Raghu,
	We have a Oracle 11g RAC clustered environment present on our production servers with Windows Server 2008 R2 OS.
	However, since 15th Dec, 2014, the ora.asm service is displaying the status as OCR not started. On further analysis for the problem, I found that one of the disk in diskgroup is missing and has been formatted to NTFS format.
	Now, we need to remove the diskgroup from ASM, reformat back to RAW format ans then add it back again to ASM diskgroups.
	But to my surprise, when I'm trying to launch asmca to check for the diskgroup status, it's not launching the configuration assistant.
	Could you please provide some insight about this problem and how to resolve it ?
	Thanks in advance :)
	~Ayush Mathur
	
	[[#|Reply]]
	
2. akim[March 23, 2016 at 11:31 AM](http://raghuvalusa.blogspot.com/2014/03/asmca.html?showComment=1458757867021#c92111485503944691)
	
	Thank you very much for your answer. Very grateful, my journey has been mind blowing but interesting.
	
	[[#|Reply]]
	

**Comment as:**

[Sign out](https://raghuvalusa.blogspot.com/logout?d=https://www.blogger.com/logout-redirect.g?blogID%3D1865228260341369206%26postID%3D862121938345324958)

Notify me

[[#|Load more...]]

<https://www.blogger.com/comment-iframe.g?blogID=1865228260341369206&postID=862121938345324958&blogspotRpcToken=8278286>
