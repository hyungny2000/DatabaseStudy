---
source: http://dinggur.tistory.com/200
---
## [백업 & 복구 38 - ASM : 기본 관리법 - disk 추가삭제 / disk group 추가삭제 / asmcmd](http://dinggur.tistory.com/200)

[Oracle/Oracle - 백업&복구](http://dinggur.tistory.com/category/Oracle/Oracle%20-%20%EB%B0%B1%EC%97%85%26%EB%B3%B5%EA%B5%AC) 2012.02.28 23:27

※ 참고
\- 프롬프트로 현재 접속 인스턴스 구분하기
SQL> **set sqlprompt "\_connect_identifier> "**
+ASM>

**기본**

ASM인스턴스로 접속하기

$ **export ORACLE_SID=+ASM**
$ sqlplus / as sysdba 

 

\[1\] ASM관리하기
 
 
1\. ASM disk 내용 확인

+ASM>
set line 200
col disk_group for a10
col label for a10
col state for a10
select a.name as disk_group, d.name "Label", a.state
from v$asm_disk d, v$asm_diskgroup a
where d.group_number=a.group_number
order by 2;

 
 
 
2\. ASM 인스턴스에 현재 연결되어 있는 disk group 확인하기.

+ASM>
set line 200
col group_number for 99
col name for a10
col type for a10
col state for a10
select group_number, name, type, state from v$asm_diskgroup;

 
 
 
 
3\. 각 디스크 그룹별 세부 상세 정보 보기

+ASM>
col group_number for 999
col disk_number for 999
col name for a10
col mount_status for a10
col path for a15
select group_number, disk_number, name, mount_status, path, total_mb from v$asm_disk;

 
 
 
 
 
4\. 각 디스크 그룹 별 파일 내역

+ASM>
set line 200
set pagesize 50
col group_number for 99
col file_number for 999
col type for a15
select group_number, file_number, round((bytes/1024/1024),1) MB, redundancy, type from v$asm_file;

 
 
 

  
\[2\] 디스크 추가 & 삭제하기
 
1\. 디스크 추가
 

**◎ 작업순서**
1) 리눅스 종료후 5G 디스크 추가
2) fdisk linux LVM으로 파티셔닝
3) pvcreate
4) vgcreate
5) lvcreate
6) oracleasm createdisk 수행
7) asm 명령으로 디스크 추가

 
1) 리눅스 종료후 5G 디스크 추가
2) fdisk linux LVM으로 파티셔닝
 

# fdisk -l
Disk /dev/sdd: 5368 MB, 5368709120 bytes
255 heads, 63 sectors/track, 652 cylinders
Units = cylinders of 16065 \* 512 = 8225280 bytes
 
Disk /dev/sdd doesn't contain a valid partition table
 
 
\# **fdisk /dev/sdd**
Device contains neither a valid DOS partition table, nor Sun, SGI or OSF disklabel
Building a new DOS disklabel. Changes will remain in memory only,
until you decide to write them. After that, of course, the previous
content won't be recoverable.
 
Warning: invalid flag 0x0000 of partition table 4 will be corrected by w(rite)
 
Command (m for help): **n**
Command action
   e   extended
   p   primary partition (1-4)
**p**

Partition number (1-4): **1**
First cylinder (1-652, default 1): **(엔터)**
Using default value 1
Last cylinder or +size or +sizeM or +sizeK (1-652, default 652): **(엔터)**
Using default value 652
 
Command (m for help): **t**
Selected partition 1
Hex code (type L to list codes): **8e**
Changed system type of partition 1 to 8e (Linux LVM)
 
Command (m for help): **w**
The partition table has been altered!
 
Calling ioctl() to re-read partition table.
Syncing disks.

 
 
3) pvcreate
4) vgcreate
5) lvcreate
 

**\# pvcreate /dev/sdd1**
  Physical volume "/dev/sdd1" successfully created
 
**\# vgcreate asm2 /dev/sdd1**
  Volume group "asm2" successfully created
 
**\# lvcreate -L 2G -n asm3 asm2**
  Logical volume "asm3" created
 
**\# lvcreate -L 2.5G -n asm4 asm2**
  Logical volume "asm4" created

 
 
 
6) oracleasm createdisk 수행
 

**\# /etc/init.d/oracleasm createdisk asm2 /dev/asm2/asm3**
Marking disk "asm2" as an ASM disk:                        \[  OK  \]
 
**\# /etc/init.d/oracleasm createdisk asm3 /dev/asm2/asm4**
Marking disk "asm3" as an ASM disk:                        \[  OK  \]

 
 
 
7) asm 명령으로 디스크 추가
 

$ export ORACLE_SID=+ASM
$ sqlplus / as sysdba;
SQL> set sqlprompt "\_connect_identifier> "

 
 
**① asm disk중 사용 안하는 것 조회**

+ASM>
set line 200
col path for a15
select group_number, mount_status, path, total_mb
from v$asm_disk where mount_status='CLOSED';
 
GROUP_NUMBER MOUNT_STATUS   PATH              TOTAL_MB
\------------ -------------- --------------- ----------
           0 CLOSED         ORCL:ASM3             2560
           0 CLOSED         ORCL:ASM2             2048

 
**② ORCL:ASM2 추가**
 

+ASM> alter diskgroup data add disk 'ORCL:ASM2' rebalance power 5;

 
 
**③ asm disk 상태 조회**
 

+ASM>
select group_number, disk_number, name, mount_status, path, total_mb
from v$asm_disk;
 
GROUP_NUMBER DISK_NUMBER NAME                                                         MOUNT_STATUS   PATH              TOTAL_MB
\------------ ----------- ------------------------------------------------------------ -------------- --------------- ----------
           0           1                                                              CLOSED         ORCL:ASM3             2560
           1           0 ASM1                                                         CACHED         ORCL:ASM1             7161
           2           0 FRA1                                                         CACHED         ORCL:FRA1             3074
           1           1 ASM2                                                         CACHED         ORCL:ASM2             2048

**▶ ORCL:ASM3 사용 안되고 있음**
 
 
**④ ORCL:ASM3 추가하기**
 

+ASM> alter diskgroup data add disk 'ORCL:ASM3' rebalance power 10;

 
 
**⑤ asm disk 상태 조회**
 

+ASM>
select group_number, disk_number, name, mount_status, path, total_mb
from v$asm_disk;
 
GROUP_NUMBER DISK_NUMBER NAME                                                         MOUNT_STATUS   PATH              TOTAL_MB
\------------ ----------- ------------------------------------------------------------ -------------- --------------- ----------
           1           0 ASM1                                                         CACHED         ORCL:ASM1             7161
           2           0 FRA1                                                         CACHED         ORCL:FRA1             3074
           1           1 ASM2                                                         CACHED         ORCL:ASM2             2048
           1           2 ASM3                                                         CACHED         ORCL:ASM3             2560

 
 
 
 
2\. 디스크 삭제하기
 
1) 현재 상태 조회
 

+ASM>
set line 200
col group_name for a10
col disk_name for a10
select b.name as group_name, a.name as disk_name, a.header_status, a.state, a.free_mb
from v$asm_disk a, v$asm_diskgroup b
where a.group_number=b.group_number;
 
 
GROUP_NAME DISK_NAME  HEADER_STATUS            STATE               FREE_MB
\---------- ---------- ------------------------ ---------------- ----------
DATA       ASM1       MEMBER                   NORMAL                 6626
FRA        FRA1       MEMBER                   NORMAL                 2847
DATA       ASM2       MEMBER                   NORMAL                 1892
DATA       ASM3       MEMBER                   NORMAL                 2366

 
 
 
2) 디스크 삭제
 

+ASM> alter diskgroup data drop disk asm3;

 
 
3) 상태 확인하기
 

+ASM>
set line 200
col group_name for a10
col disk_name for a10
select b.name as group_name, a.name as disk_name, a.header_status, a.state, a.free_mb
from v$asm_disk a, v$asm_diskgroup b
where a.group_number=b.group_number; 
GROUP_NAME DISK_NAME  HEADER_STATUS            STATE               FREE_MB
\---------- ---------- ------------------------ ---------------- ----------
DATA       ASM1       MEMBER                   NORMAL                 6477
FRA        FRA1       MEMBER                   NORMAL                 2847
DATA       ASM2       MEMBER                   NORMAL                 1849

**▶ ASM3 삭제 완료**
 
 
 
 
3\. Disk Group 추가 / 삭제
 
1) 디스크 그룹 내역 조회

+ASM> select group_number, name, state from v$asm_diskgroup;
 
GROUP_NUMBER NAME                                                         STATE
\------------ ------------------------------------------------------------ ----------------------
           1 DATA                                                         MOUNTED
           2 FRA                                                          MOUNTED

 
 
2) 디스크 그룹 추가 (이름 : new_asm)
 

+ASM>
col path for a10
select name, path, state
from v$asm_disk;
 
NAME                                                         PATH       STATE
\------------------------------------------------------------ ---------- ----------------
                                                             ORCL:ASM3  NORMAL
ASM1                                                         ORCL:ASM1  NORMAL
FRA1                                                         ORCL:FRA1  NORMAL
ASM2                                                         ORCL:ASM2  NORMAL

  

+ASM>
**create diskgroup new_asm external redundancy
disk 'ORCL:ASM3';**
 
Diskgroup created.

 
 
3) 디스크 그룹 내역 조회

+ASM> select group_number, name, state from v$asm_diskgroup;
 
GROUP_NUMBER NAME                                                         STATE
\------------ ------------------------------------------------------------ ----------------------
           1 DATA                                                         MOUNTED
           2 FRA                                                          MOUNTED
           3 NEW_ASM                                                      MOUNTED

  

+ASM>
col path for a10
select name, path, state
from v$asm_disk; 
 
NAME                                                         PATH       STATE
\------------------------------------------------------------ ---------- ----------------
ASM1                                                         ORCL:ASM1  NORMAL
FRA1                                                         ORCL:FRA1  NORMAL
ASM2                                                         ORCL:ASM2  NORMAL
ASM3                                                         ORCL:ASM3  NORMAL

 
 
 
 

 
\[3\] asmcmd 로 asm 관리하기
**Asmc****md : 유닉스의 명령어와 유사한 명령어들로 구성되어 있는 asm 관리 방법**
 

$ export ORACLE_SID=+ASM
$ **asmcmd**

 

ASMCMD> help
        asmcmd \[-p\] \[command\]
 
        The environment variables ORACLE_HOME and ORACLE_SID determine the
        instance to which the program connects, and ASMCMD establishes a
        bequeath connection to it, in the same manner as a SQLPLUS / AS
        SYSDBA.  The user must be a member of the SYSDBA group.
 
        Specifying the -p option allows the current directory to be displayed
        in the command prompt, like so:
 
        ASMCMD \[+DATAFILE/ORCL/CONTROLFILE\] >
 
        \[command\] specifies one of the following commands, along with its
        parameters.
 
        Type "help \[command\]" to get help on a specific ASMCMD command.
 
        commands:
        --------
        **cd**
        **du**    ← 사용 용량 확인
        **find**  ← 특정 파일 찾기
        **help**
        **ls**
        **lsct**
        **lsdg**  ← disk group 정보 보여주기
        **mkalias**
        **mkdir**
        **pwd**
        **rm**
        **rmalias**
 
※ 그외 11g 부터 지원하는 명령
**cp**  ←  OS와 ASM간 파일 복사 기능. ASM과 ASM간 파일 복사도 가능.
**lsdsk**  ← ASM 디스크 헤더를 읽어서 요약 정보를 보여줌.
**remap**  ← ASM Disk가 장애 났을 때 다른 디스크로 remapping 해주고 기존 장애 디스크를 unusable 로 변경하는 명령어.

 
 
 
이것저것 해보기

ASMCMD> ls
DATA/
FRA/
NEW_ASM/
 
ASMCMD> cd /data
ASMCMD> ls
TESTDB/
 
ASMCMD> cd testdb
ASMCMD> ls
CONTROLFILE/
DATAFILE/
ONLINELOG/
PARAMETERFILE/
TEMPFILE/
spfiletestdb.ora
 
ASMCMD> cd controlfile
ASMCMD> pwd
+data/testdb/controlfile
 
ASMCMD> ls
Current.256.776365293

 
 

ASMCMD> **lsdg**  ← disk group 정보 보여주기
State    Type    Rebal  Unbal  Sector  Block       AU  Total_MB  Free_MB  Req_mir_free_MB  Usable_file_MB  Offline_disks  Name
MOUNTED  EXTERN  N      N         512   4096  1048576      9209     8326                0            8326              0  DATA/
MOUNTED  EXTERN  N      N         512   4096  1048576      3074     2847                0            2847              0  FRA/
MOUNTED  EXTERN  N      N         512   4096  1048576      2560     2510                0            2510              0  NEW_ASM/

 
 

- [[#|카카오스토리]]

- [[#|트위터]]
- [[#|페이스북]]

#### '[Oracle](http://dinggur.tistory.com/category/Oracle) > [Oracle - 백업&복구](http://dinggur.tistory.com/category/Oracle/Oracle%20-%20%EB%B0%B1%EC%97%85%26%EB%B3%B5%EA%B5%AC)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [백업 & 복구 Extra - ASM : pfile과 spfile 의문점](http://dinggur.tistory.com/202)  (4) | 2012.02.29 |
| [백업 & 복구 39 - ASM : 데이터 관리하기 - 테이블스페이스 관리 / 데이터파일 복사or이동](http://dinggur.tistory.com/201)  (0) | 2012.02.28 |
| [백업 & 복구 38 - ASM : 기본 관리법 - disk 추가삭제 / disk group 추가삭제 / asmcmd](http://dinggur.tistory.com/200)  (6) | 2012.02.28 |
| [백업 & 복구 37 - ASM : 개념](http://dinggur.tistory.com/199)  (0) | 2012.02.28 |
| [백업 & 복구 36 : ASM(Automatic Storage Management) - 설치](http://dinggur.tistory.com/197)  (4) | 2012.02.27 |
| [백업 & 복구 32 - RMAN : 복구](http://dinggur.tistory.com/186)  (2) | 2012.02.24 |

Posted by 딩구르
[asm](http://dinggur.tistory.com/tag/asm), [asmcmd](http://dinggur.tistory.com/tag/asmcmd), [LVM](http://dinggur.tistory.com/tag/LVM), [oracle](http://dinggur.tistory.com/tag/oracle), [오라클](http://dinggur.tistory.com/tag/%EC%98%A4%EB%9D%BC%ED%81%B4)
[트랙백 6개](http://dinggur.tistory.com/200#tb), [댓글 6개가 달렸습니다](http://dinggur.tistory.com/200#rp)

### 트랙백 주소 : http://dinggur.tistory.com/trackback/200<http://www.tistory.com/gateway/?trackback=http%3A%2F%2Fdinggur.tistory.com%2Ftrackback%2F200&defaultAdmin=%2Fadmin>

1. #### Subject : [batman game online](http://www.okadds.com/Some_New_Guidelines_On_Swift_Plans_For_Games_Trailers)
	
	Tracked from batman game online 2014.09.10 04:30  <http://dinggur.tistory.com/200#>
	
	아무도없는세계 :: 백업 & 복구 38 - ASM : 기본 관리법 - disk 추가삭제 / disk group 추가삭제 / asmcmd
	

		#### Subject : [freeadds](https://womenseekingmenencounters.wordpress.com/)
	
	Tracked from freeadds 2014.09.20 10:40  <http://dinggur.tistory.com/200#>
	
	아무도없는세계 :: 백업 & 복구 38 - ASM : 기본 관리법 - disk 추가삭제 / disk group 추가삭제 / asmcmd
	
		#### Subject : [linked here](http://prudeinfotech.com/wikipedia/Establishing_Key_Aspects_Of_Tom_Clancys_The_Division_Online)
	
	Tracked from linked here 2014.10.20 22:13  <http://dinggur.tistory.com/200#>
	
	아무도없는세계 :: 백업 & 복구 38 - ASM : 기본 관리법 - disk 추가삭제 / disk group 추가삭제 / asmcmd
	
		#### Subject : [best cheap blender for green smoothies](http://163.152.223.71/?document_srl=233022)
	
	Tracked from best cheap blender for green smoothies 2014.10.20 23:52  <http://dinggur.tistory.com/200#>
	
	아무도없는세계 :: 백업 & 복구 38 - ASM : 기본 관리법 - disk 추가삭제 / disk group 추가삭제 / asmcmd
	
		#### Subject : [this contact form](http://wiki.lawedan.com/index.php5?title=User:ArturoHervey)
	
	Tracked from this contact form 2014.10.22 17:29  <http://dinggur.tistory.com/200#>
	
	아무도없는세계 :: 백업 & 복구 38 - ASM : 기본 관리법 - disk 추가삭제 / disk group 추가삭제 / asmcmd
	
		#### Subject : [games download for mac](http://mnanexus.com/index.php?do=/profile-28703/info/)
	
	Tracked from games download for mac 2014.10.22 22:05  <http://dinggur.tistory.com/200#>
	
	아무도없는세계 :: 백업 & 복구 38 - ASM : 기본 관리법 - disk 추가삭제 / disk group 추가삭제 / asmcmd
	

1.  **![[Evernote/북스터디오라클 관리 실무 (39개 노트)/img/favicon.ico 1.png|16x16]] [딩구르](http://dinggur.tistory.com/)** 2012.02.28 23:47      <http://dinggur.tistory.com/200#comment9420999>  <http://dinggur.tistory.com/200#>  <http://dinggur.tistory.com/200#>
	
	자축! 이거 200번 글 입니다~~
	
	-  **![[Evernote/북스터디오라클 관리 실무 (39개 노트)/img/favicon.ico 1.png|16x16]] [딩구르](http://dinggur.tistory.com/)** 2012.02.29 02:51    <http://dinggur.tistory.com/200#comment9421177>  <http://dinggur.tistory.com/200#>
		
		잔인한데?? ㅋㅋ
		

-  **![[Evernote/북스터디오라클 관리 실무 (39개 노트)/img/favicon.ico 1.png|16x16]] [딩구르](http://dinggur.tistory.com/)** 2012.07.30 13:15    <http://dinggur.tistory.com/200#comment9969983>  <http://dinggur.tistory.com/200#>
	
	참고하겠습니다.
	검토해 보겠습니다.
	감사합니다.
	

		**[moncler chaquetas](http://www.moncleroutletespain.com/)** 2013.01.04 15:51      <http://dinggur.tistory.com/200#comment10569243>  <http://dinggur.tistory.com/200#>  <http://dinggur.tistory.com/200#>
	
	Commenting on the launch of the passenger charter division of the business, http://www.moncleroutletespain.com/ moncler online, chairman, http://www.moncleroutletespain.com/ moncler chaquetas, James Softley, said, , http://www.moncleroutletespain.com/ ﻿moncler?Passenger charter is an area we haven, http://www.moncleroutletespain.com/ http://www.moncleroutletespain.com/?t really marketed hard, http://www.moncleroutletespain.com/ moncler outlet. We have built up a strong reputation for quality and first class service and this translates into our passenger division. It is down to the strength of our air cargo business that we have been able to develop and launch this amazing new service.?The website uses the very latest technology and pushes the boundaries of what is currently possible on the world wide web. The site includes a fully interactive departure lounge that incorporates video technology to allow the characters to speak to the viewer on a one to one basis ? something that no other air charter company is currently doing.For further information on the passenger service or to talk to V-One about their established air cargo division call V-One on 0800 7833777 or visit v1fly, http://www.moncleroutletespain.com/ moncler españa.Related articles:
	http://blindlibrary.tistory.com/51 http://blindlibrary.tistory.com/51
	http://skyfall.tistory.com/16 http://skyfall.tistory.com/16
	

Name

Password

Homepage

비밀글
