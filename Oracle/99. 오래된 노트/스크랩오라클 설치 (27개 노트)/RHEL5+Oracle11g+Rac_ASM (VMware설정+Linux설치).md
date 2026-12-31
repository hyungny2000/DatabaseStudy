---
source: http://goalker.tistory.com/55
---
(이 메뉴얼은 ASM을 RHEL5에서 설치하지만 OEL5에서도 같은 방식으로 설치 가능 기호에 맞게 설치하면 됨)

**1. VMware 생성 (Node_1)**

**새로운 Virtual Machine을 생성하자** 

![[272472435420CDAD04A4DD.png|530]]

**Custom**

![[222235435420CDAE087A27.png|440]]

![[27788E435420CDAE36956B.png|443]]

![[271745435420CDAF16CEB7.png|441]]

**Linux선택하고 Version은 Red Hat Enterprise Linux 5로**

**OEL5 버전으로 설치할 사람은 Oracle Enterprise Linux로** 

![[251C7F435420CDAF0F4697.png|441]]

**Virtual machine 이름은 rac1로 지정해주고 경로는 알아서 지정** 

![[252018435420CDAF0BC8F7.png|441]]

![[23195F435420CDB0130870.png|440]]

**메모리는 1024정도 주도록 한다**

![[221D8C435420CDB00DEDA3.png|440]]

**네트워크는 NAT방식으로**

![[271E65435420CDB00CCF33.png|441]]

![[231A54415420CDB135835B.png|443]]

![[2341AF415420CDB1050C43.png|442]]

![[231AFF415420CDB135A588.png|441]]

**디스크 크기는 30GB 지정 Single file로**

![[221E59415420CDB2319E72.png|440]]

**디스크 파일 이름을 rac1로 주고 next**

![[263E45415420CDB30A95E3.png|441]]

![[213D75415420CDB30A503E.png|442]]

**2\. VMware 설정**

**설정을 위해 Edit virtual machine settings**

![[2112BB3F5420CF6E0D0BF7.png|530]]

**Floppy, USB Controller, Sound Card, Printer등 불필요한 장치 제거** 

**장치 제거후 네트워크 카드 추가를 위해 ADD클릭**

![[2744C3415420CFDA0A87B4.png|530]]

**하드웨어 타입에서 Network Adapter 클릭해서 Next**

![[2626F2415420CDB428AE04.png|443]]

**Network 접속방식은 Host-only 선택후 Next**

![[2344C4415420CDB4010D66.png|441]]

**네트워크 카드 추가확인후 디스크 추가를위해 다시 ADD 클릭**

![[261BA5415420CDB435050F.png|530]]

**하드웨어 타입에서 Hard Disk선택해서 Next**

![[274299415420CDB5046EF0.png|441]]

![[2418E6415420CDB537AE6A.png|440]]

**노드와 연결하기위해 디스크 모드에서 Independent에서 Persistent 선택**

![[2425B1415420CDB52B02FF.png|440]]

**디스크 크기 1G로 할당하고 "Allocate all disk space now" 옵션과**

**"Store virtual disk as a single file" 옵션 선택후 Next**

![[215503465420CDB637E57A.png|442]]

**저장될 위치와 파일명은 storage디렉토리를 생성해서 ocr_vote01.vmdk로 지정**

![[245CC5465420CDB62B6361.png|442]]

**디스크 연결 위치 지정을 위해 새로 생성한 Disk선택 후 \[Advanced\] 버튼 클릭**

![[25535B465420CDB736F17B.png|530]]

**디스크 위치는 “SCSI 1:0“ 로 지정**

![[25549C465420CDB737E9E4.png|317]]

**위와 같은 방식으로 디스크를 총 6개 생성해준다.**

**ocr_vote01  -    1G    - SCSI 1:0** 

**ocr_vote02  -    1G    - SCSI 1:1**

**ocr_vote03  -    1G    - SCSI 1:2**

**asm01    -    5G    - SCSI 1:3**

**asm02    -    5G    - SCSI 1:4**

**asm03    -    5G    - SCSI 1:5**

**셋팅을 끝내고 "rac1" 저장 디렉토리로 와서 rac1.vmx파일을 메모장으로 편집**

![[275CCE465420CDB72B7E69.png|530]]

**disk.locking = "FALSE"
**

**diskLib.dataCacheMaxSize = "0"
scsi1.sharedBus = "virtual"**

**scsi1:0.deviceType = "disk"**

**scsi1:1.deviceType = "disk"**

**scsi1:2.deviceType = "disk"**

**scsi1:3.deviceType = "disk"**

**scsi1:4.deviceType = "disk"**

**scsi1:5.deviceType = "disk"**

**정보 추가**

![[2125E2435420CDB801918B.png|530]]

**cd를 삽입하고 실행**

![[2458F8465420CDB82EF81A.png|530]]

**3\. Linux 설치**

**Enter**

![[242536435420CDB903DCEE.png|530]]

**Skip**

![[272313435420CDB906A294.png|530]]

**Next**

![[237380435420CDB93BD51B.png|530]]

**설치중 사용할 언어는 English 선택후 Next**

![[2121C6435420CDBA081489.png|530]]

**키보드 타입은 U.S.English 선택후 Next**

![[2522EF435420CDBA076E31.png|530]]

**파티션 초기화 해야 하므로 sda~sdg 모두 Yes![[2238F1425420CDBB304DBC.png|504]]**

**파티션레이아웃 직접설정을 위해 Create custom layout선택후 Next**

![[215276425420CDBC0FF900.png|530]]

**New버튼 눌러서 파티션 할당**

**/         ----5000**

**/boot   -----100**

**/var     ----1000**

**swap   ----2000 (가상머신 메모리의 1.5~2배)**

**/home -----1000**

**/app   ----나머지**

![[212E73425420CDBD353338.png|530]]

**sda만 파티션 할당해준다**

![[260FC0455420D25316A341.png|515]]

**Next**

![[255001425420CDBE12195E.png|530]]

**부팅시 사용가능하도록 하기위해 Active on Boot 다 체크해주고 Hostname에 rac1 지정**

![[215275425420CDBE0E0274.png|530]]

**설치지역 Asia/Seoul선택후 Next**

![[2250B1425420CDBF11CAC2.png|530]]

**root비밀번호 설정후 Next**

![[2150BE425420CDBF11B0D8.png|530]]

**설치소프트웨어 서정을 위해 Customize now 선택후 Next** 

![[2771E3455420CDC028D005.png|530]]

**이부분에서 RHEL5와 OEL5가 다른 부분이다.**

**OEL5에서는 Base System의 System tools에서 추가 패키지 설치가 있지만**

**RHEL5 부분에서는 설치가 없기에 따로 추가설치 해줘야 하기 때문이다.**

**Desktop Environments
\- GNOME Desktop Environment**

![[236757455420CDC1322657.png|530]]

**Applications
\- Editors
\- Graphical Internet**

**\- Text-based Internet**

![[260FA0455420CDC1015394.png|530]]

**Development
\- 모두 선택**

![[2308CD455420CDC20A675E.png|530]]

**Servers
\- Server Configuration Tools**

![[27073A455420CDC20D88C6.png|530]]

**Base System
\- Administration Tools
\- Base**

**\- Dialup Networking Support
\- Java
\- Legacy Software Support
\- System Tools (+ sysstat)
\- X Window System**

**System Tools 선택후 Optional packages클릭**

![[22621E455420CDC3382DE7.png|530]]

**Rhel5 버전에서는 sysstat-7.0.2.-3.el5.l386만 체크**

**OEL5 버전 설치시에는**

**ocfs2-2.6-18-238.el5-1.4.8-2.el5.l686
ocfs2-tools-1.6.3-2.el5.l386
ocfs2console-1.6.3-2.el5.l386
oracleasm-2.6.18-238.el5-2.0.5-1.el5.l686
oracleasm-2.6.18-238.el5PAE-2.0.5-1.el5.l686
oracleasm-2.6.18-238.el5debug-2.0.5-1.el5.l686
oracleasm-2.6.18-238.el5xen-2.0.5-1.el5.l686
oracleasm-support-2.1.4-1.el5.l386**

**체크**

![[270E4B455420CDC303D5AC.png|530]]

**Languages
\- Korean Support 추가 후 \[Next\]**

![[272570435420CDD503C860.png|530]]

**Next**

![[21223F435420CDD609FA4E.png|530]]

**설치중**

![[267FC1435420CDD62D8E4E.png|530]]

**Reboot**

![[252235435420CDD60934D6.png|530]]

**OS 추가 설정화면, \[Forward\] 버튼을 클릭하여 계속 진행**

![[2719FA435420D55934145A.png|530]]

**라이센스 화면, “Yes, I agree...” 선택 후 \[Forward\] 클릭**

![[272BE9435420D5591C1F54.png|530]]

**방화벽 설정화면, “Disable”을 선택하여 방화벽 사용안함 설정 후 \[Forward\]**

![[261E79435420D55A2ECB73.png|530]]

**SELinux 또한 “Disable”을 선택하여 사용안함 설정 후 \[Forward\]**

![[222A72435420D55A1E2D0C.png|530]]

**Kdump 또한 사용 안하기 위해 “Enable kdump” 체크 해제 확인 후 \[Forward\]**

![[2225E2435420D55B23C41D.png|530]]

**서버에서 사용할 현재 날짜와 시간 설정 확인 후 \[Forward\]**

![[272018435420D55B2D47C1.png|530]]

**소프트웨어 업데이트 나중에 하기위해 No 해주고 \[Forward\]**

![[271A61435420D55C345C6D.png|530]]

**설치 안해도 괜찮으니까 No thanks**

![[211E97435420D55C2E800C.png|522]]

**\[Forward\] 클릭**

![[247FC1465420D55C236649.png|530]]

**사용자 생성 화면, 공란으로 남긴 후 \[Forward\] 클릭**

![[2506A6465420D55D1ABC8D.png|530]]

**\[Continue\]를 눌러 계속 진행**

![[220A07465420D55D156468.png|421]]

**사운드카드는 제거하였으므로 별다른 설정 없이 \[Forward\] 클릭**

![[22053F465420D55E1C976B.png|530]]

**추가 설치 없이 \[Finish\]→\[OK\]를 클릭하면 서버가 리부팅 됨**

![[271987465420D55E02CA37.png|530]]

공감
sns신고
[저작자표시](http://creativecommons.org/licenses/by/4.0/deed.ko)

#### '[RAC 설치](http://goalker.tistory.com/category/RAC%20%EC%84%A4%EC%B9%98) > [RHEL5+11g+RAC_ASM](http://goalker.tistory.com/category/RAC%20%EC%84%A4%EC%B9%98/RHEL5+11g+RAC_ASM)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [RHEL5+Oracle11g+Rac_ASM (DB생성)](http://goalker.tistory.com/59?category=563483)  (2) | 2014.09.23 |
| [RHEL5+Oracle11g+Rac_ASM (DB엔진설치+ASM구성)](http://goalker.tistory.com/58?category=563483)  (1) | 2014.09.23 |
| [RHEL5+Oracle11g+Rac_ASM (GRID설치)](http://goalker.tistory.com/57?category=563483)  (1) | 2014.09.23 |
| [RHEL5+Oracle11g+Rac_ASM (Node1_Node2 설정)](http://goalker.tistory.com/56?category=563483)  (0) | 2014.09.23 |
| [RHEL5+Oracle11g+Rac_ASM (VMware설정+Linux설치)](http://goalker.tistory.com/55?category=563483)  (0) | 2014.09.23 |
