---
source: https://blog.dbi-services.com/impdp-contentmetadata_only-locks-the-stats/
---
![[Evernote/스크랩오라클 이관 (36개 노트)/img/unknown_filename.jpeg]]

# impdp content=metadata_only locks the stats

By [Franck Pachot](https://blog.dbi-services.com/author/franck-pachot/) September 6, 2017 [Oracle](https://blog.dbi-services.com/category/oracle/) [No Comments](https://blog.dbi-services.com/impdp-contentmetadata_only-locks-the-stats/#comments) .

[__0](https://blog.dbi-services.com/impdp-contentmetadata_only-locks-the-stats/#) [__](https://blog.dbi-services.com/impdp-contentmetadata_only-locks-the-stats/#) [__](https://blog.dbi-services.com/impdp-contentmetadata_only-locks-the-stats/#) [__](https://blog.dbi-services.com/impdp-contentmetadata_only-locks-the-stats/#) [__](https://blog.dbi-services.com/impdp-contentmetadata_only-locks-the-stats/#)

With Oracle you can learn something every day. Today, preparing a migration to 12.2, I found all tables had locked statistics. I learned that it is the expected behavior since 10.2 when importing metadata_only including statistics, to avoid that the automatic job gathering comes and replaces the stats by ‘0 rows’.
It is documented in [DataPump Import Without Data Locks Table Statistics (Doc ID 415081.1)](https://support.oracle.com/epmos/faces/DocContentDisplay?id=415081.1) but as I was really surprised about that (and also frustrated to learn a 10.2 thing when migrating to 12.2) that I wanted to test myself.

I create a table DEMO with statistics:
`SQL> connect sys/oracle@//localhost/pdb1 as sysdba Connected. SQL> create table demo.demo as select * from dual; Table created.   SQL> create index demo.demo on demo.demo(dummy); Index created.   SQL> exec dbms_stats.gather_table_stats('DEMO','DEMO'); PL/SQL procedure successfully completed.   SQL> create or replace directory TMP as '/tmp'; Directory created.   SQL> select count(*) from DEMO.DEMO;   COUNT(*) ---------- 1   SQL> select object_type from dba_objects where owner='DEMO' and object_name='DEMO';   OBJECT_TYPE ----------------------- TABLE INDEX   SQL> select owner,table_name,last_analyzed,stattype_locked,num_rows from dba_tab_statistics where owner='DEMO' and table_name='DEMO';   OWNER TABLE_NAME LAST_ANALYZED STATTYPE_LOCKED NUM_ROWS ---------- -------------------- -------------------- -------------------- ---------- DEMO DEMO 06-SEP-17 1`

I export it:
`Connected to: Oracle Database 12c Enterprise Edition Release 12.2.0.1.0 - 64bit Production Starting "SYS"."SYS_EXPORT_TABLE_01": "sys/********@//localhost/pdb1 AS SYSDBA" tables=DEMO.DEMO directory=TMP Processing object type TABLE_EXPORT/TABLE/TABLE_DATA Processing object type TABLE_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS Processing object type TABLE_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS Processing object type TABLE_EXPORT/TABLE/STATISTICS/MARKER Processing object type TABLE_EXPORT/TABLE/TABLE Processing object type TABLE_EXPORT/TABLE/INDEX/INDEX . . exported "DEMO"."DEMO" 5.054 KB 1 rows Master table "SYS"."SYS_EXPORT_TABLE_01" successfully loaded/unloaded ****************************************************************************** Dump file set for SYS.SYS_EXPORT_TABLE_01 is: /tmp/expdat.dmp Job "SYS"."SYS_EXPORT_TABLE_01" successfully completed at Wed Sep 6 19:14:44 2017 elapsed 0 00:00:09`

And drop it:
`SQL> connect sys/oracle@//localhost/pdb1 as sysdba Connected. SQL> drop table demo.demo; Table dropped.`

Now import metadata only (for example because I want to change NLS semantics before importing the data)
`Import: Release 12.2.0.1.0 - Production on Wed Sep 6 19:21:28 2017   Copyright (c) 1982, 2017, Oracle and/or its affiliates. All rights reserved.   Connected to: Oracle Database 12c Enterprise Edition Release 12.2.0.1.0 - 64bit Production Master table "SYS"."SYS_IMPORT_TABLE_01" successfully loaded/unloaded Starting "SYS"."SYS_IMPORT_TABLE_01": "sys/********@//localhost/pdb1 AS SYSDBA" tables=DEMO.DEMO directory=TMP content=metadata_only exclude=index Processing object type TABLE_EXPORT/TABLE/TABLE Processing object type TABLE_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS Processing object type TABLE_EXPORT/TABLE/STATISTICS/MARKER Job "SYS"."SYS_IMPORT_TABLE_01" successfully completed at Wed Sep 6 19:21:39 2017 elapsed 0 00:00:11`

If I check the statistics:
`SQL> select owner,table_name,last_analyzed,stattype_locked,num_rows from dba_tab_statistics where owner='DEMO' and table_name='DEMO';   OWNER TABLE_NAME LAST_ANALYZED STATTYPE_LOCKED NUM_ROWS ---------- -------------------- -------------------- -------------------- ---------- DEMO DEMO 06-SEP-17 ALL 1`

Stats are locked. I suppose that the idea is that you have the tables with same statistics as production for example, and you can load them with a subset of data but expect the same execution plans as in production. But this is not what I want for a migration.

One possibility is to unlock the stats once you have imported the data.

The other possibility is to import metadata without the statistics:
`Connected to: Oracle Database 12c Enterprise Edition Release 12.2.0.1.0 - 64bit Production Master table "SYS"."SYS_IMPORT_TABLE_01" successfully loaded/unloaded Starting "SYS"."SYS_IMPORT_TABLE_01": "sys/********@//localhost/pdb1 AS SYSDBA" tables=DEMO.DEMO directory=TMP content=metadata_only exclude=index exclude=table_statistics Processing object type TABLE_EXPORT/TABLE/TABLE Job "SYS"."SYS_IMPORT_TABLE_01" successfully completed at Wed Sep 6 21:11:03 2017 elapsed 0 00:00:03`

Then the table statistics are not locked:
`OWNER TABLE_NAME LAST_ANALYZED STATTYPE_LOCKED NUM_ROWS ---------- -------------------- -------------------- -------------------- ---------- DEMO DEMO`

Once you have changed what you want on the tables, you import the data (table_exists_action=truncate) and then you import the remaining: indexes, ref_constraints, triggers.
This is where you can also add include=table_statistics:
`Starting "SYS"."SYS_IMPORT_TABLE_01": "sys/********@//localhost/pdb1 AS SYSDBA" tables=DEMO.DEMO directory=TMP table_exists_action=truncate include=index include=table_statistics Processing object type TABLE_EXPORT/TABLE/INDEX/INDEX Processing object type TABLE_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS Processing object type TABLE_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS Processing object type TABLE_EXPORT/TABLE/STATISTICS/MARKER`

So that you have the statistics from the source, unlocked.
`OWNER TABLE_NAME LAST_ANALYZED STATTYPE_LOCKED NUM_ROWS ---------- -------------------- -------------------- -------------------- ---------- DEMO DEMO 06-SEP-17 1`

<div class="joplin-table-wrapper"><table style="padding:0px;font-size:12px;font-style:inherit;font-variant:inherit;margin-bottom:20px;line-height:25.2px;font-weight:inherit;box-sizing:border-box;vertical-align:baseline;font-family:inherit;outline:0px;width:auto;background-color:rgb(255, 255, 255);border-collapse:collapse;border-spacing:0px;border-top:1px solid rgb(236, 236, 236);text-align:left;z-index:1;margin:0px;background:transparent;position:relative;border:none;"><tbody style="box-sizing:border-box;vertical-align:baseline;font-family:inherit;font-weight:inherit;font-style:inherit;font-size:100%;outline:0px;padding:0px;margin:0px;border:none;"><tr style="font-style:inherit;background-color:rgb(252, 252, 252);vertical-align:baseline;font-family:inherit;font-weight:inherit;box-sizing:border-box;font-size:100%;outline:0px;padding:0px;margin:0px;border:none;"><td style="font-size:13px;border:none;border-top:medium none;position:relative;border-left:medium none;box-sizing:border-box;vertical-align:baseline;font-family:inherit;font-weight:normal;font-style:inherit;padding:0px;outline:0px;margin:0px;text-align:center;border-right:1px solid rgb(236, 236, 236);border-bottom:1px solid rgb(236, 236, 236);color:rgb(103, 103, 103);background:transparent;padding-bottom:10px;left:auto;"><div style="padding:0px;box-sizing:border-box;margin:0px;font-family:inherit;font-style:inherit;font-size:100%;outline:0px;vertical-align:baseline;font-weight:inherit;border:0px;text-align:left;background-image:none;position:relative;z-index:1;"><div style="margin:0px;box-sizing:border-box;border:0px;font-family:inherit;outline:0px;font-size:100%;position:relative;font-style:normal;vertical-align:middle;font-weight:400;display:inline-table;text-align:right;direction:ltr;padding:0px;background:0px 0px;line-height:0;width:auto;"><div style="padding:0px;box-sizing:border-box;margin:0px;font-family:inherit;font-style:inherit;font-size:100%;outline:0px;vertical-align:baseline;font-weight:inherit;border:0px;background-image:none;position:relative;width:auto;float:left;"><ul style="display:inline;box-sizing:border-box;top:auto;font-family:inherit;font-style:inherit;font-size:100%;outline:0px;font-weight:inherit;vertical-align:baseline;width:auto;margin-bottom:30px;margin-left:30px;overflow:visible;padding:0px;text-indent:0px;background:0px 0px;list-style:none;position:relative;height:auto;box-shadow:none;margin:0px;border:0px;float:left;"><li style="display:block;box-sizing:border-box;position:relative;font-family:inherit;font-style:inherit;font-size:100%;outline:0px;font-weight:inherit;vertical-align:baseline;clear:none;border:0px;background:url(img/puce.png) 0px 6px no-repeat transparent;cursor:pointer;padding:0px;min-height:0px;overflow:visible;list-style-type:none;list-style:disc outside;background-position:-60px 0px;margin:2px 4px 0px;width:20px;height:20px;float:left;margin-left:0px;background-image:url(https://rating-widget.com//img.rating-widget.com/widget/s/oxygen.m.png);"><span style="font-family:inherit;font-weight:inherit;font-style:inherit;font-size:100%;list-style:disc outside;list-style-type:none;cursor:pointer;border:0px !important;"></span></li></ul></div><li style="display:block;box-sizing:border-box;position:relative;font-family:inherit;font-style:inherit;font-size:100%;outline:0px;font-weight:inherit;vertical-align:baseline;clear:none;border:0px;background:url(img/puce.png) 0px 6px no-repeat transparent;cursor:pointer;padding:0px;min-height:0px;overflow:visible;list-style-type:none;list-style:disc outside;background-position:-60px 0px;margin:2px 4px 0px;width:20px;height:20px;float:left;margin-left:0px;background-image:url(https://rating-widget.com//img.rating-widget.com/widget/s/oxygen.m.png);"><span style="font-family:inherit;font-weight:inherit;font-style:inherit;font-size:100%;list-style:disc outside;list-style-type:none;cursor:pointer;border:0px !important;"></span></li></div><li style="display:block;box-sizing:border-box;position:relative;font-family:inherit;font-style:inherit;font-size:100%;outline:0px;font-weight:inherit;vertical-align:baseline;clear:none;border:0px;background:url(img/puce.png) 0px 6px no-repeat transparent;cursor:pointer;padding:0px;min-height:0px;overflow:visible;list-style-type:none;list-style:disc outside;background-position:-60px 0px;margin:2px 4px 0px;width:20px;height:20px;float:left;margin-left:0px;background-image:url(https://rating-widget.com//img.rating-widget.com/widget/s/oxygen.m.png);"><span style="font-family:inherit;font-weight:inherit;font-style:inherit;font-size:100%;list-style:disc outside;list-style-type:none;cursor:pointer;border:0px !important;"></span></li></div><li style="display:block;box-sizing:border-box;position:relative;font-family:inherit;font-style:inherit;font-size:100%;outline:0px;font-weight:inherit;vertical-align:baseline;clear:none;border:0px;background:url(img/puce.png) 0px 6px no-repeat transparent;cursor:pointer;padding:0px;min-height:0px;overflow:visible;list-style-type:none;list-style:disc outside;background-position:-60px 0px;margin:2px 4px 0px;width:20px;height:20px;float:left;margin-left:0px;background-image:url(https://rating-widget.com//img.rating-widget.com/widget/s/oxygen.m.png);"><span style="font-family:inherit;font-weight:inherit;font-style:inherit;font-size:100%;list-style:disc outside;list-style-type:none;cursor:pointer;border:0px !important;"></span></li><li style="display:block;box-sizing:border-box;position:relative;font-family:inherit;font-style:inherit;font-size:100%;outline:0px;font-weight:inherit;vertical-align:baseline;clear:none;border:0px;background:url(img/puce.png) 0px 6px no-repeat transparent;cursor:pointer;padding:0px;min-height:0px;overflow:visible;list-style-type:none;list-style:disc outside;background-position:-60px 0px;margin:2px 4px 0px;width:20px;height:20px;float:left;margin-left:0px;background-image:url(https://rating-widget.com//img.rating-widget.com/widget/s/oxygen.m.png);"><span style="font-family:inherit;font-weight:inherit;font-style:inherit;font-size:100%;list-style:disc outside;list-style-type:none;cursor:pointer;border:0px !important;"></span></li><a target="_blank" title="Rating-Widget Report" href="https://rating-widget.com/my-rating-report/star/oxygen/rating-161481292-5/" rel="nofollow" style="text-decoration:none;box-sizing:border-box;transition:color 0.2s linear;font-family:inherit;font-style:inherit;font-size:100%;outline:0px;font-weight:inherit;vertical-align:baseline;background:url(https://secure.rating-widget.com/img/widget/im.png);border:0px;visibility:visible;padding:0px;cursor:pointer;display:block;color:rgb(235, 125, 0);opacity:1;margin:2px 4px 0px;width:16px;height:20px;margin-left:0px;float:left;"></a></td></tr></tbody></table></div>

### Leave a Reply

Name \*
Email \*
Website

Post view(s) : 1,903

#### Categories

- [Application integration & Middleware](https://blog.dbi-services.com/category/application-integration-middleware/)

- [Big Data](https://blog.dbi-services.com/category/big-sata/)
- [Business Intelligence](https://blog.dbi-services.com/category/business-intelligence/)
- [Cloud](https://blog.dbi-services.com/category/cloud/)
- [Database Administration & Monitoring](https://blog.dbi-services.com/category/database-administration-monitoring/)
- [Database management](https://blog.dbi-services.com/category/database-management/)
- [Development & Performance](https://blog.dbi-services.com/category/development-performance/)
- [Entreprise content management](https://blog.dbi-services.com/category/entreprise-content-management/)
- [Hardware & Storage](https://blog.dbi-services.com/category/hardware-storage/)
- [Operation systems](https://blog.dbi-services.com/category/operation-systems/)
- [Oracle](https://blog.dbi-services.com/category/oracle/)
- [Postgres](https://blog.dbi-services.com/category/postgres/)
- [SQL Server](https://blog.dbi-services.com/category/sql-server/)
- [Technology Survey](https://blog.dbi-services.com/category/technology-survey/)
- [Unclassified](https://blog.dbi-services.com/category/non-classe/)

#### Recent articles

- [ADWC – the hidden gem: Zepplin Notebook](https://blog.dbi-services.com/adwc-the-hidden-gem-zepplin-notebook/)

- [SQL Server Security: Are your databases ready for the GDPR?](https://blog.dbi-services.com/sql-server-security-are-your-databases-ready-for-the-gdpr/)
- [ADWC – a Docker container to start/stop Oracle Cloud services](https://blog.dbi-services.com/adwc-a-docker-container-to-startstop-oracle-cloud-services/)
- [Load Balancing with Docker Swarm mode and SQL Server containers](https://blog.dbi-services.com/load-balancing-with-docker-swarm-mode-and-sql-server-containers/)
- [How uid mapping works in Docker containers?](https://blog.dbi-services.com/how-uid-mapping-works-in-docker-containers/)

#### Tag Cloud

[12.2](https://blog.dbi-services.com/tag/12-2/) [AlwaysOn](https://blog.dbi-services.com/tag/alwayson/) [Availability groups](https://blog.dbi-services.com/tag/availability-groups/) [Cloud](https://blog.dbi-services.com/tag/cloud/) [Cluster](https://blog.dbi-services.com/tag/cluster/) [Data Guard](https://blog.dbi-services.com/tag/data-guard/) [database](https://blog.dbi-services.com/tag/database/) [DBA](https://blog.dbi-services.com/tag/dba/) [Docker](https://blog.dbi-services.com/tag/docker/) [Documentum](https://blog.dbi-services.com/tag/documentum/) [enterprisedb](https://blog.dbi-services.com/tag/enterprisedb/) [Exadata](https://blog.dbi-services.com/tag/exadata/) [Execution plan](https://blog.dbi-services.com/tag/execution-plan/) [High availability](https://blog.dbi-services.com/tag/high-availability/) [In-memory](https://blog.dbi-services.com/tag/in-memory/) [Installation](https://blog.dbi-services.com/tag/installation/) [Linux](https://blog.dbi-services.com/tag/linux/) [Linux/UNIX](https://blog.dbi-services.com/tag/linuxunix/) [Microsoft](https://blog.dbi-services.com/tag/microsoft/) [Migration](https://blog.dbi-services.com/tag/migration/) [Monitoring](https://blog.dbi-services.com/tag/monitoring/) [multitenant](https://blog.dbi-services.com/tag/multitenant/) [ODA](https://blog.dbi-services.com/tag/oda/) [Optimizer](https://blog.dbi-services.com/tag/optimizer/) [Oracle](https://blog.dbi-services.com/tag/oracle/) [Oracle 11g](https://blog.dbi-services.com/tag/oracle-11g/) [Oracle 12.2](https://blog.dbi-services.com/tag/oracle-12-2/) [Oracle 12c](https://blog.dbi-services.com/tag/oracle-12c/) [Oracle Enterprise Manager](https://blog.dbi-services.com/tag/oracle-enterprise-manager/) [Oracle Enterprise Manager Cloud 12c](https://blog.dbi-services.com/tag/oracle-enterprise-manager-cloud-12c/) [Oracle OpenWorld](https://blog.dbi-services.com/tag/oracle-openworld/) [Oracle WebLogic](https://blog.dbi-services.com/tag/oracle-weblogic/) [Performance](https://blog.dbi-services.com/tag/performance/) [PostgreSQL](https://blog.dbi-services.com/tag/postgresql/) [PowerShell](https://blog.dbi-services.com/tag/powershell/) [RMAN](https://blog.dbi-services.com/tag/rman/) [Security](https://blog.dbi-services.com/tag/security/) [SQL](https://blog.dbi-services.com/tag/sql/) [SQL Server](https://blog.dbi-services.com/tag/sql-server/) [SQL Server 2008](https://blog.dbi-services.com/tag/sql-server-2008/) [SQL Server 2012](https://blog.dbi-services.com/tag/sql-server-2012/) [SQL Server 2014](https://blog.dbi-services.com/tag/sql-server-2014/) [SQL Server 2016](https://blog.dbi-services.com/tag/sql-server-2016/) [Troubleshooting](https://blog.dbi-services.com/tag/troubleshooting/) [UKOUG](https://blog.dbi-services.com/tag/ukoug/)

#### Blog Roll

- [Florian Haas' blog](http://fghaas.wordpress.com/)

- [Oracle Scratchpad - Jonathan Lewis' blog](http://jonathanlewis.wordpress.com/)
- [The Tom Kyte Blog (](http://tkyte.blogspot.com/)[Ask Tom)](http://tkyte.blogspot.com/)
- [Blog of Adar-Consult](http://www.adar-consult.de/)
- [Alex Gorbachev's blog](http://www.pythian.com/news/author/alex/)
- [Marcus Mönnig's Oracle & Mumbai Blog](http://marcusmonnig.wordpress.com/)
