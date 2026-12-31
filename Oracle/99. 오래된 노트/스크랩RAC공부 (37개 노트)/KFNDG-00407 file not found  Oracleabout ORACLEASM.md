---
source: https://oracleabout.wordpress.com/category/kfndg-00407-file-not-found/
---
#### [Oracleabout](https://oracleabout.wordpress.com/)

ORACLE ABOUT

- [Home](https://oracleabout.wordpress.com/)

- [About](https://oracleabout.wordpress.com/about/)

[Posts](https://oracleabout.wordpress.com/feed/) [Comments](https://oracleabout.wordpress.com/comments/feed/)

- [Uncategorized](https://oracleabout.wordpress.com/category/uncategorized/)

- [ASM](https://oracleabout.wordpress.com/category/asm/)
- [scripts](https://oracleabout.wordpress.com/category/scripts/)
- [DAILY NEED](https://oracleabout.wordpress.com/category/daily-need/)
- [RMAN](https://oracleabout.wordpress.com/category/rman/)
- [RAC](https://oracleabout.wordpress.com/category/rac/)
- [Upgrade](https://oracleabout.wordpress.com/category/upgrade/)
- [GOLDEN GATE](https://oracleabout.wordpress.com/category/golden-gate/)
- [11GR2](https://oracleabout.wordpress.com/category/11gr2-2/)
- [Data Guard](https://oracleabout.wordpress.com/category/data-guard/)

## [Rename Diskgroup.](https://oracleabout.wordpress.com/2012/04/18/rename-diskgroup/)

April 18, 2012 [1 Comment](https://oracleabout.wordpress.com/2012/04/18/rename-diskgroup/#comments)

1) Unmount Diskgroup on All Nodes.

RACG1@:/home/oracle :+ASM1 $asmcmd -p
ASMCMD \[+\] > umount RACG
RACG2@:/home/oracle :+ASM2 $asmcmd -p
ASMCMD \[+\] > umount RACG

2) Check on Diskgroup is not mounted.

RACG1@:/dev/oracleasm/disks :+ASM1 $crsctl stat res -t
\--------------------------------------------------------------------------------
NAME           TARGET  STATE        SERVER                   STATE_DETAILS
\--------------------------------------------------------------------------------
Local Resources
\--------------------------------------------------------------------------------
ora.CRSDG.dg
               ONLINE  ONLINE       racg1
               ONLINE  ONLINE       racg2
ora.LISTENER.lsnr
               ONLINE  ONLINE       racg1
               ONLINE  ONLINE       racg2
ora.RACG.dg
               OFFLINE OFFLINE      racg1
               OFFLINE OFFLINE      racg2
ora.asm
               ONLINE  ONLINE       racg1                    Started
               ONLINE  ONLINE       racg2                    Started
ora.eons
               ONLINE  ONLINE       racg1
               ONLINE  ONLINE       racg2
ora.gsd
               OFFLINE OFFLINE      racg1
               OFFLINE OFFLINE      racg2
ora.net1.network
               ONLINE  ONLINE       racg1
               ONLINE  ONLINE       racg2
ora.ons
               ONLINE  ONLINE       racg1
               ONLINE  ONLINE       racg2
ora.registry.acfs
               ONLINE  ONLINE       racg1
               ONLINE  ONLINE       racg2
\--------------------------------------------------------------------------------
Cluster Resources
\--------------------------------------------------------------------------------
ora.LISTENER_SCAN1.lsnr
      1        ONLINE  ONLINE       racg2
ora.oc4j
      1        OFFLINE OFFLINE
ora.racg1.vip
      1        ONLINE  ONLINE       racg1
ora.racg2.vip
      1        ONLINE  ONLINE       racg2
ora.scan1.vip
      1        ONLINE  ONLINE       racg2

3) Now lets rename Diskgroup from +RACG to +RACD

RACG1@:/dev/oracleasm/disks :+ASM1 $renamedg phase=both dgname=RACG newdgname=RACD verbose=true
NOTE: No asm libraries found in the system
Parsing parameters..
Parameters in effect:
         Old DG name       : RACG
         New DG name          : RACD
         Phases               :
                 Phase 1
                 Phase 2
         Discovery str        : (null)
         Clean              : TRUE
         Raw only           : TRUE
renamedg operation: phase=both dgname=RACG newdgname=RACD verbose=true
Executing phase 1
Discovering the group
Performing discovery with string:
KFNDG-00407: file not found; arguments: \[\]
Terminating kgfd context 0x2ba7587250a0

– it failed with KFNDG-00407: file not found; arguments: \[\]
\-Lets try again , Add asm_diskstring=’/dev/oracleasm/disks/\*’ to command.

RACG1@:/dev/oracleasm/disks :+ASM1 $renamedg phase=both dgname=RACG newdgname=RACD verbose=true asm_diskstring='/dev/oracleasm/disks/\*'
NOTE: No asm libraries found in the system
Parsing parameters..
Parameters in effect:
         Old DG name       : RACG
         New DG name          : RACD
         Phases               :
                 Phase 1
                 Phase 2
         Discovery str        : /dev/oracleasm/disks/\*
         Clean              : TRUE
         Raw only           : TRUE
renamedg operation: phase=both dgname=RACG newdgname=RACD verbose=true asm_diskstring=/dev/oracleasm/disks/\*
Executing phase 1
Discovering the group
Performing discovery with string:/dev/oracleasm/disks/\*
Identified disk UFS:/dev/oracleasm/disks/DISK2 with disk number:0 and timestamp (32969226 -1320570880)
Identified disk UFS:/dev/oracleasm/disks/DISK3 with disk number:1 and timestamp (32969226 -1320570880)
Checking for hearbeat...
Re-discovering the group
Performing discovery with string:/dev/oracleasm/disks/\*
Identified disk UFS:/dev/oracleasm/disks/DISK2 with disk number:0 and timestamp (32969226 -1320570880)
Identified disk UFS:/dev/oracleasm/disks/DISK3 with disk number:1 and timestamp (32969226 -1320570880)
Checking if the diskgroup is mounted
Checking disk number:0
Checking disk number:1
Checking if diskgroup is used by CSS
Generating configuration file..
KFNDG-00305: file not found
Terminating kgfd context 0x2b03e7d4d0a0

\-Again it failed with KFNDG-00305: file not found
\-This time Add confirm=true config=/tmp/renamedg to command.

RACG1@:/dev/oracleasm/disks :+ASM1 $renamedg phase=both dgname=RACG newdgname=RACD confirm=true config=/tmp/renamedg verbose=true asm_diskstring='/dev/oracleasm/disks/\*'
NOTE: No asm libraries found in the system
Parsing parameters..
Parameters in effect:
         Old DG name       : RACG
         New DG name          : RACD
         Phases               :
                 Phase 1
                 Phase 2
         Discovery str        : /dev/oracleasm/disks/\*
         Confirm            : TRUE
         Clean              : TRUE
         Raw only           : TRUE
renamedg operation: phase=both dgname=RACG newdgname=RACD confirm=true config=/tmp/renamedg verbose=true asm_diskstring=/dev/oracleasm/disks/\*
Executing phase 1
Discovering the group
Performing discovery with string:/dev/oracleasm/disks/\*
Identified disk UFS:/dev/oracleasm/disks/DISK2 with disk number:0 and timestamp (32969226 -1320570880)
Identified disk UFS:/dev/oracleasm/disks/DISK3 with disk number:1 and timestamp (32969226 -1320570880)
Checking for hearbeat...
Re-discovering the group
Performing discovery with string:/dev/oracleasm/disks/\*
Identified disk UFS:/dev/oracleasm/disks/DISK2 with disk number:0 and timestamp (32969226 -1320570880)
Identified disk UFS:/dev/oracleasm/disks/DISK3 with disk number:1 and timestamp (32969226 -1320570880)
Checking if the diskgroup is mounted
Checking disk number:0
Checking disk number:1
Checking if diskgroup is used by CSS
Generating configuration file..
Completed phase 1
Executing phase 2
Looking for /dev/oracleasm/disks/DISK2
Modifying the header
Looking for /dev/oracleasm/disks/DISK3
Modifying the header
Completed phase 2
Terminating kgfd context 0x2b2b6ce750a0

And it successfully Renamed.

4) Mount Renamed Diskgroup +RACD on All Nodes.

RACG1@:/home/oracle :+ASM1 $asmcmd mount RACD
RACG2@:/home/oracle :+ASM2 $asmcmd mount RACD

5) Confirm on All Nodes.

RACG1@:/home/oracle :+ASM1 $asmcmd lsdg
State    Type    Rebal  Sector  Block       AU  Total_MB  Free_MB  Req_mir_free_MB  Usable_file_MB  Offline_disks  Voting_files  Name
MOUNTED  EXTERN  N         512   4096  1048576      1019      623                0             623              0             N  CRSDG/
MOUNTED  EXTERN  N         512   4096  1048576      2038     1941                0            1941              0             N  RACD/
RACG2@:/home/oracle :+ASM2 $asmcmd lsdg
State    Type    Rebal  Sector  Block       AU  Total_MB  Free_MB  Req_mir_free_MB  Usable_file_MB  Offline_disks  Voting_files  Name
MOUNTED  EXTERN  N         512   4096  1048576      1019      623                0             623              0             N  CRSDG/
MOUNTED  EXTERN  N         512   4096  1048576      2038     1941                0            1941              0             N  RACD/

![[|1x1]]

### Share this:

- [Share](https://oracleabout.wordpress.com/category/kfndg-00407-file-not-found/#)

[ Like](https://widgets.wp.com/likes/#)
Be the first to like this.

Filed under [ASM](https://oracleabout.wordpress.com/category/asm/), [ASM diskgroup rename.](https://oracleabout.wordpress.com/category/asm-diskgroup-rename/), [KFNDG-00305: file not found](https://oracleabout.wordpress.com/category/kfndg-00305-file-not-found/), [KFNDG-00407: file not found](https://oracleabout.wordpress.com/category/kfndg-00407-file-not-found/), [Rename asm diskgroup](https://oracleabout.wordpress.com/category/rename-asm-diskgroup/), [Rename Diskgroup](https://oracleabout.wordpress.com/category/rename-diskgroup/)

#### About Author

Hi, my name is Jignesh Kankrecha. I'm working on Oracle Technologies as a DBA for last few years and I have created this blog to share the knowledge.

DBA - The one who Serves and Protects ,Which is very Precious ...... DATA.

#### Categories

- [/etc/rc.d/rc.local](https://oracleabout.wordpress.com/category/etcrc-drc-local/) (1)

- [11GR2](https://oracleabout.wordpress.com/category/11gr2-2/) (2)
- [alias](https://oracleabout.wordpress.com/category/alias/) (1)
- [ASM](https://oracleabout.wordpress.com/category/asm/) (8)
- [ASM diskgroup rename.](https://oracleabout.wordpress.com/category/asm-diskgroup-rename/) (1)
- [ASM disks are not visible at Installation](https://oracleabout.wordpress.com/category/asm-disks-are-not-visible-at-installation/) (1)
- [Backup based Duplicate](https://oracleabout.wordpress.com/category/backup-based-duplicate/) (1)
- [clean semaphore](https://oracleabout.wordpress.com/category/clean-semaphore/) (1)
- [clean shared memory](https://oracleabout.wordpress.com/category/clean-shared-memory/) (1)
- [DAILY NEED](https://oracleabout.wordpress.com/category/daily-need/) (5)
- [Data Guard](https://oracleabout.wordpress.com/category/data-guard/) (1)
- [Duplicate from Backup Location](https://oracleabout.wordpress.com/category/duplicate-from-backup-location-2/) (1)
- [Duplicate without connect to Target database.](https://oracleabout.wordpress.com/category/duplicate-without-connect-to-target-database/) (1)
- [enable Arrow key for History commands](https://oracleabout.wordpress.com/category/enable-arrow-key-for-history-commands/) (1)
- [GOLDEN GATE](https://oracleabout.wordpress.com/category/golden-gate/) (3)
- [goldengate migration](https://oracleabout.wordpress.com/category/goldengate-migration/) (1)
- [History command by arrow key](https://oracleabout.wordpress.com/category/history-command-by-arrow-key/) (1)
- [How to kill Semaphore of Oracle Instance](https://oracleabout.wordpress.com/category/how-to-kill-semaphore-of-oracle-instance/) (1)
- [KFNDG-00305: file not found](https://oracleabout.wordpress.com/category/kfndg-00305-file-not-found/) (1)
- [KFNDG-00407: file not found](https://oracleabout.wordpress.com/category/kfndg-00407-file-not-found/) (1)
- [kill shared memory](https://oracleabout.wordpress.com/category/kill-shared-memory/) (1)
- [migration](https://oracleabout.wordpress.com/category/migration/) (1)
- [Migration from 8i 9i 10g to 11g goldengate](https://oracleabout.wordpress.com/category/migration-from-8i-9i-10g-to-11g-goldengate/) (1)
- [Migration using goldengate](https://oracleabout.wordpress.com/category/migration-using-goldengate/) (1)
- [ORA-01081](https://oracleabout.wordpress.com/category/ora-01081/) (1)
- [PRVF-4007](https://oracleabout.wordpress.com/category/prvf-4007/) (1)
- [RAC](https://oracleabout.wordpress.com/category/rac/) (4)
- [remove semaphore on Unix](https://oracleabout.wordpress.com/category/remove-semaphore-on-unix/) (1)
- [remove shared memory](https://oracleabout.wordpress.com/category/remove-shared-memory/) (1)
- [remove shared memory unix](https://oracleabout.wordpress.com/category/remove-shared-memory-unix/) (1)
- [Rename asm diskgroup](https://oracleabout.wordpress.com/category/rename-asm-diskgroup/) (1)
- [Rename Diskgroup](https://oracleabout.wordpress.com/category/rename-diskgroup/) (1)
- [RMAN](https://oracleabout.wordpress.com/category/rman/) (5)
- [scripts](https://oracleabout.wordpress.com/category/scripts/) (7)
- [sshUserSetup.sh](https://oracleabout.wordpress.com/category/sshusersetup-sh/) (1)
- [STANDBY](https://oracleabout.wordpress.com/category/standby-2/) (1)
- [Uncategorized](https://oracleabout.wordpress.com/category/uncategorized/) (9)
- [Upgrade](https://oracleabout.wordpress.com/category/upgrade/) (3)
- [User equivalence](https://oracleabout.wordpress.com/category/user-equivalence/) (1)
- [User equivalence check failed](https://oracleabout.wordpress.com/category/user-equivalence-check-failed/) (1)
- [zero down-time migration](https://oracleabout.wordpress.com/category/zero-down-time-migration/) (1)

#### Follow Blog via Email

Enter your email address to follow this blog and receive notifications of new posts by email.

Join 4 other followers

#### Archives

- [April 2012](https://oracleabout.wordpress.com/2012/04/) (7)

- [March 2012](https://oracleabout.wordpress.com/2012/03/) (4)
- [February 2012](https://oracleabout.wordpress.com/2012/02/) (4)
- [January 2012](https://oracleabout.wordpress.com/2012/01/) (1)
- [December 2011](https://oracleabout.wordpress.com/2011/12/) (1)
- [October 2011](https://oracleabout.wordpress.com/2011/10/) (1)
- [June 2011](https://oracleabout.wordpress.com/2011/06/) (2)
- [April 2011](https://oracleabout.wordpress.com/2011/04/) (2)
- [March 2011](https://oracleabout.wordpress.com/2011/03/) (1)
- [October 2010](https://oracleabout.wordpress.com/2010/10/) (1)
- [September 2010](https://oracleabout.wordpress.com/2010/09/) (2)
- [August 2010](https://oracleabout.wordpress.com/2010/08/) (3)
- [June 2010](https://oracleabout.wordpress.com/2010/06/) (4)
- [May 2010](https://oracleabout.wordpress.com/2010/05/) (4)

Search for:

#### Recent Posts

- [Rename Diskgroup.](https://oracleabout.wordpress.com/2012/04/18/rename-diskgroup/)

- [Zero down-time Migration of Oracle database from 8i to 11g using GoldenGate.](https://oracleabout.wordpress.com/2012/04/17/zero-down-time-migration-of-oracle-database-from-8i-to-11g-using-goldengate/)
- [How to "kill Semaphore of Oracle Instance" / "Remove Shared memory of Oracle Instnace"](https://oracleabout.wordpress.com/2012/04/10/how-to-kill-semaphore-of-oracle-instance-remove-shared-memory-of-oracle-instnace/)
- [11GR2 Grid Infrastructure Processes](https://oracleabout.wordpress.com/2012/04/03/11gr2-grid-infrastructure-processes/)
- [ASM disks are not visible at Installation](https://oracleabout.wordpress.com/2012/04/02/asm-disks-are-not-visible-at-installation/)

-  [![[a3d2149ac479b97ad7038868f2c88c8d 1.png|48x48]] **oracleabout**](https://oracleabout.wordpress.com/author/oracleabout/)

[Create a free website or blog at WordPress.com.](https://wordpress.com/?ref=footer_website)

- [Follow](https://oracleabout.wordpress.com/category/kfndg-00407-file-not-found/)
