---
source: file:///#CJABIEHA
---
0) ocr상태 체크 (root계정에서 실행)

\[root@racsrc01 ~\]# /u01/app/11.2.0/grid/bin/ocrcheck
Status of Oracle Cluster Registry is as follows :
     Version                  :          3
     Total space (kbytes)     :     262120
     Used space (kbytes)      :       3028
     Available space (kbytes) :     259092
     ID                       :  922482572
     Device/File Name         :      +DATA
                                    Device/File integrity check succeeded

                                    Device/File not configured

                                    Device/File not configured

                                    Device/File not configured

                                    Device/File not configured

     Cluster registry integrity check succeeded

     Logical corruption check succeeded

Cluster node 체크

\[root@racsrc01 bin\]# /u01/app/11.2.0/grid/bin/olsnodes
racsrc01
racsrc02
racsrc03
\[root@racsrc01 bin\]# /u01/app/11.2.0/grid/bin/olsnodes -a
Usage: olsnodes \[ \[-n\] \[-i\] \[-s\] \[-t\] \[<node> | -l \[-p\]\] | \[-c\] \] \[-g\] \[-v\]
    where
        -n print node number with the node name
        -p print private interconnect address for the local node
        -i print virtual IP address with the node name
        <node> print information for the specified node
        -l print information for the local node
        -s print node status - active or inactive
        -t print node type - pinned or unpinned
        -g turn on logging
        -v Run in debug mode; use at direction of Oracle Support only.
        -c print clusterware name

1) OCR 정보 ASM으로 MIGRATION
\- 11gR2 이전 버전의 경우 OCR이 ASM이 아닌 다른 곳에 위치할 수 있다. ASM으로 이전할 수 있다.
\- ASM Compatibility가 11.2.0.0. 이상이어야 한다. (rsctl query crs activeversion)
\- OCR이 위치할 DISKGROUP을 ASMCA, ASMCMD를 통해 생성해야 한다.
\- ROOT계정으로 접속하여 ASM DISKGROUP에 OCR을 붙인다.
   # ocrconfig -add +_new_disk_group_
\- 기존 경로의 OCR을 삭제한다. 역시 ROOT계정으로 수행한다.
   # ocrconfig -delete _old_storage_location_

2) OCR 정보를 ASM에서 다른 FILESYSTEM으로 이전.
\- ASM Compatibility가 11.2.0.0. 이상이어야 한다. (rsctl query crs activeversion)  
\- 공유스토리지에 저장해야 한다. 최소 280MB 이상의 여유공간 필요
\- ROOT계정으로 접속하여 공유 스토리지 경로에 OCR을 붙인다.
  # ocrconfig -add _file_location_
\- ROOT 계정으로 접속하여 기존의 ASM 경로를 삭제한다.
  # ocrconfig -delete +_asm_disk_group_

2) OCR 경로 추가, 대체, 삭제
\- 경로 추가
  # ocrconfig -add +_asm_disk_group_ | _file_name_

\- 대체
  현재 OCR 경로가 유효한지 체크한다. (root 계정)
  $GRID_HOME/bin/ocrcheck (11gR2)

  아래와 같이 경로를 수정한다. ROOT 유저로 수행해야 한다.
  # ocrconfig -replace _current_OCR_location_ -replacement _new_OCR_location_
  만일 경로가 오직 하나밖에 없다면. 경로 추가를 먼저 하고 나중 경로를 삭제한다.
  # ocrconfig -add _new_OCR_location_
  # ocrconfig -delete _current_OCR_location_

\- 삭제
  삭제될 경로 외에 최소한 활성화된 경로 하나 이상 있어야 한다.
  # ocrconfig -delete +_ASM_disk_group_ | _file_name_

예시)

\[oracle@racsrc01 bin\]$ $ORACLE_HOME/bin/ocrcheck
Status of Oracle Cluster Registry is as follows :
     Version                  :          3
     Total space (kbytes)     :     262120
     Used space (kbytes)      :       3028
     Available space (kbytes) :     259092
     ID                       :  922482572
     Device/File Name         :      +DATA
                                    Device/File integrity check succeeded

                                    Device/File not configured

                                    Device/File not configured

                                    Device/File not configured

                                    Device/File not configured

     Cluster registry integrity check succeeded

     Logical corruption check bypassed due to non-privileged user

\[oracle@racsrc01 bin\]$ echo $ORACLE_HOME
/u01/app/11.2.0/grid
\[oracle@racsrc01 bin\]$ su -
Password:
\[root@racsrc01 ~\]# /u01/app/11.2.0/grid/bin/ocrconfig -replace '+DATA' -replacement '+OCRV'
PROT-28: Cannot delete or replace the only configured Oracle Cluster Registry location
\[root@racsrc01 ~\]# /u01/app/11.2.0/grid/bin/ocrconfig -add +OCRV
\[root@racsrc01 ~\]# exit
logout
\[oracle@racsrc01 bin\]$ $ORACLE_HOME/bin/ocrcheck
Status of Oracle Cluster Registry is as follows :
     Version                  :          3
     Total space (kbytes)     :     262120
     Used space (kbytes)      :       3028
     Available space (kbytes) :     259092
     ID                       :  922482572
     Device/File Name         :      +DATA
                                    Device/File integrity check succeeded
     Device/File Name         :      +OCRV
                                    Device/File integrity check succeeded

                                    Device/File not configured

                                    Device/File not configured

                                    Device/File not configured

     Cluster registry integrity check succeeded

     Logical corruption check bypassed due to non-privileged user

\[oracle@racsrc01 bin\]$ su -
Password:
\[root@racsrc01 ~\]# /u01/app/11.2.0/grid/bin/ocrconfig -delete +DATA
\[root@racsrc01 ~\]# exit
logout
\[oracle@racsrc01 bin\]$ $ORACLE_HOME/bin/ocrcheck
Status of Oracle Cluster Registry is as follows :
     Version                  :          3
     Total space (kbytes)     :     262120
     Used space (kbytes)      :       3028
     Available space (kbytes) :     259092
     ID                       :  922482572
     Device/File Name         :      +OCRV
                                    Device/File integrity check succeeded

                                    Device/File not configured

                                    Device/File not configured

                                    Device/File not configured

                                    Device/File not configured

     Cluster registry integrity check succeeded

     Logical corruption check bypassed due to non-privileged user  

3) OCR 백업

수동백업
\[root@racsrc01 oracle\]# /u01/app/11.2.0/grid/bin/ocrconfig -manualbackup

racsrc02     2017/07/24 19:38:52     /u01/app/11.2.0/grid/cdata/racsrc/backup_20170724_193852.ocr

백업파일 보기(Root 계정 또는 grid계정)
ocrconfig -showbackup

예시)

\[oracle@racsrc01 bin\]$ ocrconfig -showbackup
PROT-24: Auto backups for the Oracle Cluster Registry are not available

racsrc02     2017/07/24 19:38:52     /u01/app/11.2.0/grid/cdata/racsrc/backup_20170724_193852.ocr

백업파일의 정합성 체크 (Root 계정)
ocrdump -backupfile _backup_file_name_

예시)

\[root@racsrc02 ~\]# /u01/app/11.2.0/grid/bin/ocrdump -backupfile /u01/app/11.2.0/grid/cdata/racsrc/backup_20170724_193852.ocr
\[root@racsrc02 ~\]# /u01/app/11.2.0/grid/bin/ocrdump -backupfile /u01/app/11.2.0/grid/cdata/racsrc/backup_20170724_193852.ocr
PROT-303: Dump file already exists \[OCRDUMPFILE\]

OCR백업경로 수정
ocrconfig -backuploc _new_backup_location_

예시)

\[root@racsrc01 ~\]# /u01/app/11.2.0/grid/bin/ocrconfig -backuploc /home/oracle <- 1번 노드 OCR 백업 경로를 ORACLE의 홈 디렉토리로 전환
\[root@racsrc01 ~\]# ls /home/oracle
23615403  Desktop    Downloads  initracsrc.ora  nohup.out       p13390677_112040_Linux-x86-64_1of7.zip  p13390677_112040_Linux-x86-64_3of7.zip  p6880880_112000_Linux-x86-64.zip  Pictures  Templates
database  Documents  grid       Music           oradiag_oracle  p13390677_112040_Linux-x86-64_2of7.zip  p23615403_112040_Linux-x86-64.zip       PatchSearch.xml                   Public    Videos
\[root@racsrc01 ~\]# /u01/app/11.2.0/grid/bin/ocrconfig -manualbackup

racsrc01     2017/07/24 22:01:40     /home/oracle/backup_20170724_220140.ocr <- 1번 노드의 ORACLE 홈 디렉토리에 백업파일 생성됨

racsrc02     2017/07/24 19:38:52     /u01/app/11.2.0/grid/cdata/racsrc/backup_20170724_193852.ocr
\[root@racsrc01 ~\]#
\[root@racsrc01 ~\]# ls /home/oracle
23615403                    Desktop    grid            nohup.out                               p13390677_112040_Linux-x86-64_2of7.zip  p6880880_112000_Linux-x86-64.zip  Public
backup_20170724_220140.ocr  Documents  initracsrc.ora  oradiag_oracle                          p13390677_112040_Linux-x86-64_3of7.zip  PatchSearch.xml                   Templates
database                    Downloads  Music           p13390677_112040_Linux-x86-64_1of7.zip  p23615403_112040_Linux-x86-64.zip       Pictures                          Videos

4) OCR 복구  
\- Cluster Node 체크
  olsnodes

\- Stop CRS as root user
  crsctl stop crs (로컬 노드 crs stop)
  crsctl stop cluster -all (모든 노드 crs stop)

\- Restore OCR Backup File
  ocrconfig -restore _file_name_

\- Start CRS in EX-mode as root
  crsctl start crs -excl -nocrs

-   nocrs : crsd와 OCR이 다른 Clusterware Stack과 같이 뜨지 못하게 함
-   excl : Exclusive mode로 기동, 다른 서비스의 접근을 막고 OCR점검하는 듯함

\- crsd가 떠 있는지 확인하고, 만약 떠 있다면 root로 아래 명령을 실행하여 죽임
  crsctl stop resource ora.crsd -init

\- ocrcheck 하여 OCR의 문제가 있는지를 진단하기.

\- crsctl stop crs

\- crsctl start cluster -all 또는 crsctl start crs로 기동하기

5) OCR 문제 진단

6) OCR EXPORT/IMPORT로 OCR 관리하기

7) OLR (Oracle Local Registry)

8) OCR Upgrade/Downgrade

* * *

9) Voting Disk 추가 제거 이관

\- Voting disk 경로 확인

\[oracle@racsrc01 bin\]$ crsctl query css votedisk
##  STATE    File Universal Id                File Name Disk group
\--  -----    -----------------                --------- ---------
 1. ONLINE   9c43e4ad19414f42bff2ad6dd77d986a (/dev/oracleasm/disks/ASMDISK01) \[DATA\]
 2. ONLINE   1de06d3a30354facbf0a8d735a80fec1 (/dev/oracleasm/disks/ASMDISK02) \[DATA\]
 3. ONLINE   a2095112b7504f1fbf54dec6e93dc5d5 (/dev/oracleasm/disks/ASMDISK03) \[DATA\]

\- Voting Disk 이관
 crsctl replace votedisk '+OCRV'

예시)
\[oracle@racsrc01 bin\]$ crsctl query css votedisk
##  STATE    File Universal Id                File Name Disk group
\--  -----    -----------------                --------- ---------
 1. ONLINE   9c43e4ad19414f42bff2ad6dd77d986a (/dev/oracleasm/disks/ASMDISK01) \[DATA\]
 2. ONLINE   1de06d3a30354facbf0a8d735a80fec1 (/dev/oracleasm/disks/ASMDISK02) \[DATA\]
 3. ONLINE   a2095112b7504f1fbf54dec6e93dc5d5 (/dev/oracleasm/disks/ASMDISK03) \[DATA\]
Located 3 voting disk(s).
\[oracle@racsrc01 bin\]$  crsctl replace votedisk '+OCRV'
Successful addition of voting disk 74b74021f9264fbabf2126e69e0b4d76.
Successful deletion of voting disk 9c43e4ad19414f42bff2ad6dd77d986a.
Successful deletion of voting disk 1de06d3a30354facbf0a8d735a80fec1.
Successful deletion of voting disk a2095112b7504f1fbf54dec6e93dc5d5.
Successfully replaced voting disk group with +OCRV.
CRS-4266: Voting file(s) successfully replaced

\[oracle@racsrc01 bin\]$ crsctl query css votedisk
##  STATE    File Universal Id                File Name Disk group
\--  -----    -----------------                --------- ---------
 1. ONLINE   74b74021f9264fbabf2126e69e0b4d76 (/dev/oracleasm/disks/OCRV) \[OCRV\]
Located 1 voting disk(s).

10) VOTING DISK 손실로 인하여 CRS를 올리지 못할 때  (ROOT 권한)
\- crsctl을 exclude mode로 기동
crsctl start crs -excl
\- VOTING DISK 를 REPLACE
  crsctl replace votedisk _path_to_voting_disk_

11) Voting Disk 백업
\- 11gR2 이후로 Voting Disk는 OCR에 자동으로 백업되기 때문에 수동 백업이 필요없다.
