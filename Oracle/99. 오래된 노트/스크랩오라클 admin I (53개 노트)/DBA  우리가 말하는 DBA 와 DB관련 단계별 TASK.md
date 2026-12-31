---
source: http://estenpark.tistory.com/309
---
## \[ DBA \] 우리가 말하는 DBA 와 DB관련 단계별 TASK 본문

**[DA/DB 전문가](http://estenpark.tistory.com/category/DA/DB%20%EC%A0%84%EB%AC%B8%EA%B0%80)**

### \[ DBA \] 우리가 말하는 DBA 와 DB관련 단계별 TASK

EstenPark 2011.11.23 13:15

**\[ DBA 정의 \]** 

1\. DBA(Database Administrator)의 정의
   - 데이터베이스 시스템이 원활하게 기능을 수행할 수 있도록 데이터베이스 구성 및
     관리 운영 전반에 대한 책임을 가지고 직무를 수행하는 자

2\. DBA의 필요성
   가. 데이터 자원에 대한 중재 기능을 수행하기 위해 출현
       1) 자원이 공유되는 경우,자원 사용에 대한 사용자 간 갈등은 필연적으로 발생
       2) 데이터 아이템의 명칭과 그 정의
          - 같은 소속부서 아이템을 어떤 사용자는 부서번호(Dept number)로 명명하고
            다른 사용자는 팀번호(Team number)로 명명
       3) 데이터에 대한 서로 다른 접근 방식을 주장
          - 한쪽에서는 해당 부품들의 기능적 분류에 따라 접근할 것을 주장하고
          - 다른 한쪽에서는 공급자별 분류에 따를 것을 주장
          - 데이터에 대한 여러 가지의 접근 경로가 수립 a시스템의 전반적 성능이 저하
       4) 조직간 정보시스템을 사용하는 경우 범 조직적 기준이 개발되고 이행되어야 함
   나. 중재 기능을 수행하기 위해 요구되는 전문가적 지식과 경험
       1) 관리적,정책적인 사항
          - DB 사용자들과 효율적 의사소통을 하는데 필요
          - 외부 스키마 및 개념 스키마를 정의하는 기본적인 책임
       2) 데이터베이스의 기술적 부분
          - DB 상세설계, DB의 효율적 사용을 위한 기술적 지원
          - 내부 스키마를 정의하는 기본적인 책임

3\. 데이터베이스 관리자(DBA)의 주요 역할(책임)
   1) DBMS설계와 조작의 책임
      - 데이터베이스의 구성요소 결정
      - 스키마를 정의
      - 저장구조와 액세스 방법
      - 보안 및 권한부여 정책
      - 데이터의 유효성 검사방법을 수립
      - 백업, 회복 절차를 정함
      - 무결성을 유지하기위한 대책 수립
      - 시스템의 성능향상
      - 새로운 요구사항에 대응한 DB 재구성
      - 데이터 사전의 조직, 액세스, 유지관리
   2) 행정적 책임
     - 데이터의 표현이나 문서화 표준 설정, 시행
     - 사용자의 요구와 불평 해결
   3) 시스템 감독 및 분석 책임
     - 시스템 성능 모니터링
     - 각종 통계를 종합 분석

4\. 데이터베이스 관리자(DBA)의 자격요건
   가. Application의 이해
       - Application을 Tuning하기 위해서는 프로그램의 기본적인 처리 Routine이해 능력
   나. 시스템 구성 상태 이해
       - Load balancing기능을 수행 하기 위해서는 시스템 구성상태를 명확하게 이해
       - 시스템이 제공하는 파일시스템의 구조를 이해
   다. 업무팀과의 인화능력(협상능력)
       - 업무처리시 발생할 수 있는 오해와 마찰을 방지하고 해결 할 수 있는 능력

**\[출처\]** [DBA - Database Administrator](http://blog.naver.com/itisksc/30046153148)|**작성자** [smileDBA](http://blog.naver.com/itisksc)

**\[ 각 항목별 프로그램 \]**

벤더 지원 DBA가 아닌, DBMS를 활용하는 DBA의 필요 SKILL 위주로 나열해 보았습니다.

자기가 추구하는 DBA가 어떤 DBA냐에 따라 각 항목별로 조금씩 다른 선택을 해야 할 거라 생각됩니다.

1\. Multi-DBMS(설치, 아키텍처, 특징, 기능, 성능, 이중화, 설계, 구축)
   - 외산 : Oracle, DB2, Sybase, MySql, MS-SQL Server 등
   - 국산 : Cubrid, Altibase, Tibero 등
   - MMDBMS, DRDBMS

2\. 데이터모델링 도구(ERD 작성 및 검토, 데이터 품질/표준)
   - ERWin
   - SA
   - PowerDesigner
   - DA# 등

3\. 성능관리 도구(DBMS 튜닝 및 SQL 튜닝)
   - DBMS 자체 제공 Utility
   - MaxGage(엑셈)
   - Stable(DBWine)
   - Orange
   - Toad 등

4\. 서버장비 구성(개발/테스트/운영 환경 구성)
   - 이중화 구성(Single, H/A, RAC, Active/Standby 개념, Replication, SnapShot, DB Link 등)
   - 필요 Cluster S/W(HP ServiceGuard, IBM HACMP, SUN Cluster 등)
   - 필요 H/W, N/W 장비
   - 필요 디스크 구성(Volume Manager, RAID, Raw Device, File system)

5\. DB 보안 솔루션(접근제어 및 컬럼암호화)
   - Chakra(웨어밸리)
   - DBSafer(피엔피씨큐어)
   - dGriffin(Sinsiway)
   - DB-i(소만사)
   - MiddleMan
   - XecureDB
   - 디아모 등

6\. 백업 솔루션(백업 및 복구 정책)
   - Veritas NetBackup
   - EMC Legato Networker
   - HP Data Protector
   - BackupXcelator
   - Backup Galaxy
   - IBM TSM 등

7\. 프로젝트 수행 방법론(수행 TASK, 산출물)
   - 정보공학
   - PPC
   - OO/CBD
   - Agile
   - 소속 회사의 방법론 등

8. 넓게 이해해고 있어야 할 것들
   - DR
   - DW
   - ERP
   - CRM
   - DATA Mining
   - CDC
   - ETT/ETL
   - OLTP/OLAP
   - EAI
   - WAS(JDBC) 등 Middle Ware
   - 엑셀 Macro(산출물) 등 

**\[SI 프로젝트의 DBA의 단계별 TASK\]**

규모에 따라 DBA가 데이터모델러, 데이터전환까지 담당하는 경우가 많습니다.

각 단계별로 다음과 같은 TASK들을 수행합니다.

1\. 분석단계

   - 요구분석                   (DBA,데이터모델러)
   - 현황분석                   (DBA,데이터모델러)
   - 명명규칙 정의              (DBA)
   - 용어사전 정의              (데이터모델러)
   - 도메인정의                 (데이터모델러)
   - 논리 ERD(정규화)           (데이터모델러)
   - 코드정의                   (데이터모델러)
   - 데이터모델링 가이드 작성   (데이터모델러,DBA)
   - 설계자 데이터모델링 교육   (데이터모델러)

2\. 설계단계

   - 물리ERD(반정규화)              (데이터모델러,데이터모델관리 도구)
   - 파라미터 설계                  (DBA)
   - 사용자/보안 설계               (DBA)
   - 데이터파일 설계                (DBA)
   - 테이블스페이스 설계            (DBA)
   - ROLE 정의(Privilege설계)       (DBA)
   - VIEW, 트리거 설계              (DBA)
   - Function, Procedure설계        (DBA)
   - 인덱스 설계                    (DBA)
   - 테이블크기 분석                (DBA)
   - 디스크 볼륨 구성(H/W)          (H/W,DBA)
   - 내/외부 인터페이스 설계        (응용,DBA)
   - SQL 개발 가이드 작성           (DBA)
   - 개발자 SQL 교육                (DBA)

3\. 구축단계

   - ERD 검토 및 변경관리          (데이터모델러,데이터모델관리 도구)
   - DB 스키마 변경관리            (DBA)
   - DB SCRIPT 변경관리            (DBA)
   - DB 장애처리                   (DBA,벤더엔지니어)
   - 산물출 변경관리

4\. 시험단계

   - 시험 데이터 설치 및 전환      (응용,DBA)
   - SQL 성능분석 및 DBMS 튜닝     (DBA,성능관리 도구)
   - ERD 검토 및 변경관리          (데이터모델러,데이터모델관리 도구)
   - DB 스키마 변경관리            (DBA)
   - DB SCRIPT 변경관리            (DBA)
   - DB 장애처리                   (DBA,벤더엔지니어)
   - 산물출 변경관리

5\. 전개단계
   - DBMS 설치                     (DBA,벤더엔지니어)
   - 환경설정 및 DB 스키마 생성    (DBA)
   - DB 장애처리                   (DBA,벤더엔지니어)
   - SQL 성능분석 및 DBMS 튜닝     (DBA,성능관리 도구)
   - 초기 데이터 설치 및 전환      (응용,DBA)
   - 운영자 지침서 작성            (DBA)
   - 운영자 교육                   (DBA, 외부교육)

 6. 운영단계
   - ERD 검토 및 변경관리          (모델러,데이터모델관리 도구)
   - DB 스키마 변경관리            (DBA)
   - DB SCRIPT 변경관리            (DBA)
   - DB 장애처리                   (DBA,벤더엔지니어)
   - SQL 성능분석 및 튜닝          (DBA,성능관리 도구)
   - DB 백업 및 복구               (DBA,백업관리 도구)   - 산물출 변경관리
출처 :
<http://blog.naver.com/itisksc/30046153148><http://web.oracleclub.com/article/24932>

<http://creativecommons.org/licenses/by/4.0/deed.ko>
<http://estenpark.tistory.com/toolbar/popup/abuseReport/?entryId=309>

#### '[DA](http://estenpark.tistory.com/category/DA) > [DB 전문가](http://estenpark.tistory.com/category/DA/DB%20%EC%A0%84%EB%AC%B8%EA%B0%80)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [DBA 우리가 말하는 DBA 와 DB관련 단계별 TASK](http://estenpark.tistory.com/309)  (2) | 2011.11.23 |
| [Oracle DBA를 준비하며 4편 - 오라클 DBA 면접 시 필요한 개념 문서입니다.](http://estenpark.tistory.com/306)  (56) | 2011.04.20 |
| [IT 국내 DB 관련 회사 목록입니다.](http://estenpark.tistory.com/301)  (4) | 2011.03.29 |
| [Oracle DBA를 준비하며 3편](http://estenpark.tistory.com/281)  (0) | 2011.01.02 |
| [Oracle DBA를 준비하며 2편](http://estenpark.tistory.com/267)  (0) | 2010.12.06 |
| [Oracle DBA를 준비하며 1편](http://estenpark.tistory.com/231)  (0) | 2010.07.07 |

Tag
[dba](http://estenpark.tistory.com/tag/dba), [DBMS](http://estenpark.tistory.com/tag/DBMS), [oracle](http://estenpark.tistory.com/tag/oracle)

**공유하기 링크**

- [페이스북](http://estenpark.tistory.com/309#none)

- [카카오스토리](http://estenpark.tistory.com/309#none)
- [트위터](http://estenpark.tistory.com/309#none)

**'DA/DB 전문가' Related Articles**

- [Oracle DBA를 준비하며 4편 - 오라클 DBA 면접 시 필요한 개념 문서입니다. 2011.04.20](http://estenpark.tistory.com/306)

- [IT 국내 DB 관련 회사 목록입니다. 2011.03.29](http://estenpark.tistory.com/301)
- [Oracle DBA를 준비하며 3편 2011.01.02](http://estenpark.tistory.com/281)
- [Oracle DBA를 준비하며 2편 2010.12.06](http://estenpark.tistory.com/267)
[more](http://estenpark.tistory.com/category/DA/DB%20%EC%A0%84%EB%AC%B8%EA%B0%80)
**2 Comments**

-  ![[profile_default_01.png|48x48]]2016.06.17 10:44 비밀댓글입니다

-  ![[257CA74A58A6991411EF87.png|48x48]] ![[Evernote/스크랩오라클 admin I (53개 노트)/img/favicon.ico.png|16x16]] [EstenPark](http://estenpark.tistory.com/) 2016.06.17 10:46 [신고](http://estenpark.tistory.com/toolbar/popup/abuseReport/?entryId=309&commentId=12498229) 네. 도움이 되셨다니 다행입니다. 고맙습니다.

댓글쓰기 폼
이름 비밀번호
Secret
내용

[Prev](http://estenpark.tistory.com/310) [1](http://estenpark.tistory.com/368)  [40](http://estenpark.tistory.com/315) [41](http://estenpark.tistory.com/312) [42](http://estenpark.tistory.com/311) [43](http://estenpark.tistory.com/310)  [45](http://estenpark.tistory.com/306) [46](http://estenpark.tistory.com/305) [47](http://estenpark.tistory.com/304) [48](http://estenpark.tistory.com/303)  [138](http://estenpark.tistory.com/2) [Next](http://estenpark.tistory.com/306)

**1-1 본 문서는 무한 공유 하겠습니다. 퍼가실 때 출처만 남겨 주시기 바랍니다.
**
1\. Oracle 기본(데이터베이스) 6
1.1. 데이터베이스란? 6
1.2. DBMS의 언어 6
1.3. RDBMS 란? 7
2\. 오라클 SQL 8
2.1. 오라클 데이터 타입의 종류를 설명 하세요. 8
2.2. 오라클 일반 함수에 대해서 설명 하세요. 8
2.3. 오라클 그룹 함수에 대해서 설명 하세요. 9
2.4. 집합 연산자에 대해서 설명 하세요. 10
2.5. 조인에 대해서 설명 하세요. 10
2.6. 조인(JOIN)의 종류에 대해서 설명 하세요. 10
2.7. SUB QUERY에 대해서 설명 하세요. 11
2.8. 오라클 데이터 무결성 제약조건에 대해서 설명 하세요. 11
3\. 오라클 설치 관련 12
3.1. 싱글 설치 해보셨나요? 설치부터 패치까지 설명 하세요. 12
3.2. 오라클에서 Patch set, PSU, CPU 의 차이점은 무엇인가요? 12
3.3. 싱글 설치 완료 후 해야 되는 작업은 무엇이 있습니까? 12
3.4. 오라클 업그레이드 작업은 해보셨나요? 어떻게 하는지 설명 하세요? 12
3.5. OLTP, OLAP 차이점은 무엇인가요? 13
3.6. 커널 매개변수를 변경하는 파일은? 13
3.7. RAC 설치해보셨나요? 그럼 설치하는 방법을 설명 하세요? 13
3.8. Oracle에서 RAW DEVICE를 사용하는 이유는? 14
3.9. 오라클에서 ASM에 대해서 설명 하세요.? 15
3.10. ASM과 파일시스템의 차이점 15
3.11. Opatch 사용 방법은? 15
3.12. 오라클 버전의 차이점(9i, 10g, 11g) 16
3.13. RAC 캐시퓨전이란? 16
3.14. RAC 에서 OCR, Voting disk에 대해서 설명 하세요. 16
3.15. RAC IP관련하여 자세히 설명하시오? 17
4\. 오라클 ADMIN 관련 18
4.1. 오라클 구조에 대해서 설명 하세요. 18
4.2. PGA의 구성요소 및 각 구성요소의 특징을 설명하세요. 18
4.3. SGA, Instance, Database의 차이점은 무엇인가요? 18
4.4. SGA의 정의와 구성요소를 설명 하시기 바랍니다. 18
4.5. Shared Pool에 대해서 설명 하시기 바랍니다. 18
4.6. LRU 알고리즘 19
4.7. ASMM이란 ? 19
4.8. Data Buffer Cache 대해서 설명 하세요. 19
4.9. Redo Log Buffer에 대해서 설명 하세요. 20
4.10. 오라클 Background Process의 종류를 말하세요. 20
4.11. 오라클 Background Process의 각각의 역할을 설명 하세요. 20
4.12. 오라클 시작과 종료에 대해서 절차적으로 설명 하세요 21
4.13. UNDO Retention은 무엇입니까? 22
4.14. Redo와 Undo의 차이점 22
4.15. Index 사용이유? 22
4.16. Index의 종류와 그 기능 22
4.17. Index SPLIT 대한 정의 및 발생원인, 대해 설명 하세요 23
4.18. FRA 란 24
4.19. ADDM이란? 24
4.20. Oracle 리오그(Reorganization) 작업은? 24
4.21. Select 의 문장이 실행되는 과정? 25
4.22. Update(DML)의 문장이 실행되는 과정 25
4.23. Commit 실행 되는 과정 25
4.24. 오라클의 커서는 무엇인가? 26
4.25. 오라클 트리거란? 26
4.26. 오라클 동의어(Synonym)란? 26
4.27. 오라클 시퀀스(Sequence)란? 26
4.28. 익스텐트 관리 방법의 2가지를 설명하세요. 27
4.29. 세그먼트 공간 관리 방법의 2가지를 설명하세요. 27
4.30. 정렬 절차에 대해서 설명하세요.? 27
4.31. 래치((Latch)와 락(Lock) 28
4.32. Incremental Checkpoint와 Normal Checkpoint의 차이점? 28
5\. 오라클 백업과 복구 30
5.1. Archive log 모드와 No Archive log 차이점 30
5.2. Archive Hang 원인과 해결 방법은? 30
5.3. Oracle 닫힌 백업(cold backup), 열린 백업(hot backup)은 무엇인가요? 31
5.4. 데이터 파일 복구 31
5.5. 그 외 복구 방법은 “실전 오라클 백업과 복구 35
5.6. Export/Import 란 35
5.7. Clone DB 만드는 과정을 설명하세요? 36
5.8. Flashback란? 36
5.9. Recovery Manger 36
6\. 기타 38
7\. 도와주신 분들 39

**![[1622E03B4DAC46AB332C46.jpg|568]]

1-1 OCR 이란?** 

- OCR은 RAC를 구성하는 정보를 저장하는 저장소라는 것이 있습니다. 이러한 OCR정보는 RAC 환경에서 매우 중요한 관리 항목으로 주기적인 백업을 받아 두어야 합니다. 기본적으로 OCR 백업은 4시간 마다 자동으로 백업이 이루어 지며, 비상 상황을 대비하여 3벌의 백업을 자동으로 유지 관리 합니다.
- OCR file은 root 소유로 되며 Oracle Cluster Repository의 약자로 말그대로 Cluster의 정보를 담고 있습니다.
	

**1-2 OCR 수동 백업/복구 절차** 

- ocrconfig -backuploc <Directory>          // 백업 시작
- ocrconfig -showbackup                        // 백업 현황 조회
- ocrconfig -restore <FILE>                     // 복구(모든 NODE 중지 후 한 NODE씩 작업 진행)
- ocrconfig -export                                 // export
- ocrconfig -import                                 // import

**1-3 CLUSTER를 중단시키고 OCR 정보를 Import 하는 방법** 

- CLUSTER상의 모든 Node를 Shutdown 한 후 Node  한대만을 single-usermode로 올립니다.
- ocrconfig -import 명령을 사용하여 import를 수행 합니다.
- CLUSTER상의 모든 Node를 Multi-usermode로 구동시킵니다. 

**1-4 CLUSTER를 중단시키지 않고 OCR 정보를 Import 하는 방법** 

- 모든 Node의 initab 파일을 다른 이름으로 COPY 해놓은 후 모든 NODE 상의 initab entries를 Update 하고 CRS 관련 entry를 제거합니다.
- 모든 Node에서 /etc/init.d/init.crsstop 명령을 사용하여 CRS를 중지 시킵니다.
- CLUSTER상의 한 Node에서 ocrconfig -import 명령을 사용하여 OCR export를 수행합니다.
- 모든 Node에서 originalinitab file을 복원 합니다.
- 모든 Node에서 /etc/init.d/init.crsstart명령으로 CRS START
- /etc/initq 명령을 실행 합니다.

 
**작성자 : 박상수
작성일자 : 2011.04.17
작업환경 : VMware7 \[ Solaris 10, Oracle Database 10g r2 patchset 4 \]
**
**1\. SELECT 문장의 실행 과정**
**1-1 SELECT \* FROM** 

- Parse -> Bind -> Execute -> Fetch
- User Process는 사용자가 실행한 SQL을 가지고 DB 서버에 접속하여 리스너를 통해서 Server Process에게 쿼리를 전달 합니다. 이후 Server Process는 각 단계별로 작업을 시작 합니다. 우선 Shared Pool에서 구문분석, 문법검사, 권한검사, 커서공유, 실행계획을 진행 합니다. 이러한 단계를 오라클에서는 Parse라고 합니다. Bind는 값을 치환하여 변수 값을 적용 하며 만약 바인드 처리를 하지 않았다면 바로 실행 단계로 넘어 갑니다. Execute는 Database Buffer Cache에서 데이터파일에 필요한 블록을 적재하거나 만약 데이터가 Database Buffer Cache에 있다면 재사용 하게 됩니다. 최종적으로 Fetch는 필요한 데이터만 골라서 User Process에서 전달합니다.
	

 

**2. UPDATE 문장의 실행 과정**
**1-1 UPDATE DEPT SET name='sang' WHERE deptno='1234'** 

- Parse -> Bind -> Execute
- User Process는 사용자가 실행한 SQL을 가지고 DB 서버에 접속하여 리스너를 통해서 Server Process에게 쿼리를 전달 합니다. 이후 Server Process는 각 단계별로 작업을 시작 합니다. 우선 Shared Pool에서 구문분석, 문법검사, 권한검사, 커서공유, 실행계획을 진행 합니다. 이러한 단계를 오라클에서는 Parse라고 합니다. Bind는 값을 치환하여 변수 값을 적용 하며 만약 바인드 처리를 하지 않았다면 바로 실행 단계로 넘어 갑니다. Execute 단계는 아래에서 설명 하겠습니다.
- Select 문장과 달리 fetch 단계가 없고 Execute 단계에서 종료가 됩니다. 하지만 Execute 단계는 Select 문장과 조금 다르게 동작 합니다. 사용자가 update 쿼리를 실행하며 서버 프로세스가 우선 가장 먼저 사용 가능한 undo segment부터 확보하게 됩니다. 변경을 된 내용을 리두 로그 버퍼에 기록하고 이전 데이터를 undo segment에 기록 합니다. 마지막으로 DB Buffer Cache에 변경된 내용을 기록 하게 됩니다.
	

**3. COMMIT의 실행 과정**
**1-1 Commit** 

- 보통 commit를 수행하면 데이터 파일로 저장한다고 생각 하는 분들이 많지만 정확한 표현은 커밋을 수행하면 리두 로그 버퍼에 존재하는 변경에 대한 로그를 리두 로그 파일에 기록하게 됩니다. 이는 빠른 커밋의 아키텍처와 지연 쓰기에 의해 실제 데이터 버퍼 캐쉬에 존재하는 변경된 데이터를 디스크에 저장하지는 않습니다.
	

<http://creativecommons.org/licenses/by/4.0/deed.ko>
<http://estenpark.tistory.com/toolbar/popup/abuseReport/?entryId=304>

#### '[DA](http://estenpark.tistory.com/category/DA) > [Admin](http://estenpark.tistory.com/category/DA/Admin)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [AdminOracle 오라클 시작과 종료(shutdown, no mount, mount, open)](http://estenpark.tistory.com/343)  (0) | 2016.02.29 |
| [AdminOracle tnsnames.ora Setup](http://estenpark.tistory.com/335)  (1) | 2015.02.17 |
| [AdminOracle SELECT, UPDATE, COMMIT 실행되는 과정](http://estenpark.tistory.com/304)  (0) | 2011.04.17 |
| [AdminOracle Archive log mode와 No Archive log mode 개념과 설정 방법](http://estenpark.tistory.com/295)  (0) | 2011.02.10 |
| [AdminOracle 오라클 파라미터 파일 정리(spfile, pfile)](http://estenpark.tistory.com/294)  (2) | 2011.01.26 |
| [AdminOracle Archive log / No Archive log](http://estenpark.tistory.com/292)  (0) | 2011.01.12 |

**1\. SQL Trace 기능 활성화** 

**1-1 SQL Trace란?**

SQL Trace는 실행되는 SQL문의 실행통계를 세션별로 모아서 Trace 파일을 만듭니다.

SQL Trace는 세션과 인스턴스 레벨에서 SQL 문장들을 분석 할 수 있습니다.

SQL Trace에 의해 생성된 파일의 확장자는 .trc 입니다.

.trc 파일은 직접 읽기 불편하고, TKPROF 유틸리티를 이용하면 쉽게 분석 할 수 있습니다.

인스턴스 레벨로 Trace를 수행시키면 전체적인 수행능력이 20~30% 정도 감소하므로, 될 수 있으면 세션 레벨로 Trace 파일을 생성해야 합니다.

**1-2 SQL Trace 기능**

SQL> set echo off

모든 SQL 수행에 대한 Trace 파일을 생성

    - 인스턴스 레벨 추적(많은 부하 발생)

    - 세션 레벨 추적

구문 분석, 실행 및 인출 단계에 대한 크기 및 시간 통계 정보

시스템의 전체적인 분석에 필요

관련 초기화 피일

    - USER_DUMP_DEST  : Trace 파일이 생성되는 디렉토리를 지정

    - TIMED_STATISTICS = true : RDBMS가 추가적인 CPU 시간, 실행 시간 등을 모을 수 있게 하며, 이 시간 통계는 SQL 악성 여부를 판단하는 중요한 요소가 됩니다. ALTER SESSION SET TIMED_STATISTICS=ture 또는 PFILE인 init\[SID\].ora파일에 설정 할 수 있습니다.

    - SQL_TRACE : Trace의 수행여부, ALTER SESSION SET sql_trace=TRUE 또는 init.ora 파일에 설정

    - MAX_DUMP_FILE_SIZE : 트레이스 파일의 최대 크기(단위: OS 블럭 수)

**1-3 SQL Trace 기능 활성화**

\-- 다른 유저에 권한 부여
SQL> GRANT ALTER SESSION TO SCOTT;
Grant succeeded.
-- SESSION LEVEL로 실행 방법
SQL> ALTER SESSION SET SQL_TRACE = TRUE;
또는 SQL> EXECUTE DBMS_SYSTEM.SET_SQL_TRACE_IN_SESSION(TRUE)
또는 SQL> EXECUTE DBMS_SYSTEM.SET_SQL_TRACE_IN_SESSION(session_id, serial_id, TRUE)
Session altered.
-- SESSION LEVEL로 종료 방법
SQL> ALTER SESSION SET SQL_TRACE = FALSE;
Session altered.
-- 10046 TRACE EVENT를 이용하는 방법 
SQL> ALTER SESSION SET EVENTS '10046 trace name context forever, level 12';
Session altered.

-- PFILE를 이용한 인스턴스 LEVEL로 실행 하는 방법
\[2011-04-05 18:46:32\]-\[oracle@estenpark:/massdb/app/oracle/product/10g/db_1/dbs\]
$ grep SQL_TRACE initMASSDB.ora 
SQL_TRACE=TRUE

**1-4 TKPROF(trace 파일 출력) 란?**

TKPROF는 SQL Trace를 통해 생성된 Trace 파일을 분석이 가능한 형식으로 전환하여 출력 해준다.

\* 문법

TKPROF tracefile outputfile \[SORT=nmber\] \[PRINT=number\] \[EXPLAIN=username/password\]

    - tracefile : SQL Trace의해 생성된 통계정보를 가진 유저 덤프 파일명

    - outputfile : TKPROF가 읽기 가능한 텍스트 파일로 생성 할 파일명

    - sort : 지정된 Option(EXECUP, FCHDSK, PRSCPU)에 ASC 순으로 SQL 문을 정렬

      ex) SORT=EXECPU -> 가장 나쁜 Excute CPU 값을 가진 통계 값을 가장 먼저 출력

    - print : 지정된 수의 SQL문에 대해서만 TRACE 결과를 출력

    - explain : SQL문의 EXCUTION PLAN(실행계획)을 수립하고 저장

**1-5 TKPROF 통계 정보 설명**

| 로우/컬럼 | 설 명 |
| :---: | --- |
| Parse | SQL문이 파싱되는 단계에 대한 통계. 새로 파싱을 했거나 Shared SQL Pool에서 찾아 온 것도 같이 포함 된다. |
| Execute | SQL문의 실행 단계에 대한 통계. Update, Insert, Delete 문장들은 여기에 수행한 결과만 나온다. |
| Fetch | SQL문이 실행되면서 페치된 통계 |
| count | SQL문이 파싱/실행/페치가 수행된 횟수 |
| cpu | parse, execute, fetch가 실제로 사용한 CPU시간 |
| elapsed | 작업의 시작에서 종료시까지 실제 소요된 시간 |
| disk | 디스크에서 읽혀진 데이터 블럭의 수 |
| query | 메모리내에서 변경되지 않은 블럭을 읽거나 다른 세션에 의해 변경되었으나 아직 커밋되지 않아 복사해 둔 스냅샷 블럭을 읽은 블럭 수. SELECT문에서는 대부분 여기에 해당하며 Update, Insert, Delete 작업시에는 소량만 발생 합니다. |
| current | 현 세선에서 작업한 내용을 커밋하지 않아 오로지 자신에게만 유효한 블럭(Dirty Block)을 액세스한 블럭 수. 주로 Update, Insert, Delete 작업시 많이 발생 한다 |
| rows | SQL문을 수행한 결과에 의해 최종적으로 액세스된 로우의 수 |

**2\. SQL Trace & TKPROF 사용 방법**
**
2-1 SQL Trace 설정 및 실행**
SQL> GRANT ALTER SESSION TO SCOTT;
Grant succeeded.
SQL> conn scott/oracle
Connected.
SQL> ALTER SESSION SET SQL_TRACE = TRUE;
Session altered.

SQL> conn / as sysdba
Connected.
SQL> R
  1  SELECT s.sid, p.pid, p.spid, s.username, s.machine
  2  FROM v$process p, v$session s
  3\* WHERE p.addr=s.paddr
       SID        PID SPID         USERNAME   MACHINE
---------- ---------- ------------ ---------- ----------
       170          2 862                     estenpark
       169          3 864                     estenpark
       168          4 866                     estenpark
       167          5 868                     estenpark
       166          6 870                     estenpark
       165          7 872                     estenpark
       164          8 874                     estenpark
       163          9 876                     estenpark
       162         10 878                     estenpark
       161         11 880                     estenpark
       160         12 882                     estenpark
       SID        PID SPID         USERNAME   MACHINE
---------- ---------- ------------ ---------- ----------
       159         15 945          SCOTT      estenpark
       157         16 890                     estenpark
       156         17 892                     estenpark
       155         18 1095         SYS        estenpark
       152         19 896                     estenpark
       158         20 904                     estenpark
       143         21 1094                    estenpark
       145         22 906                     estenpark
       146         25 1012                    estenpark
20 rows selected.

SQL> show parameter USER_DUMP_DEST  
NAME                                 TYPE        VALUE
------------------------------------ ----------- ------------------------------
user_dump_dest                       string      /massdb/app/oracle/admin/MASSDB/udump

SQL> conn scott/oracle
Connected.

SQL> select \* from dept;
    DEPTNO DNAME          LOC
---------- -------------- -------------
        10 ACCOUNTING     NEW YORK
        20 RESEARCH       DALLAS
        30 SALES          CHICAGO
        40 OPERATIONS     BOSTON

SQL> SELECT \* FROM DEPT;
    DEPTNO DNAME          LOC
---------- -------------- -------------
        10 ACCOUNTING     NEW YORK
        20 RESEARCH       DALLAS
        30 SALES          CHICAGO
        40 OPERATIONS     BOSTON

**2-2 TKPROF 실행**
\[2011-04-05 20:38:33\]-\[oracle@estenpark:/massdb/app/oracle/admin/MASSDB/udump\]
$ ls -al \*945\*
-rw-r-----   1 oracle   oinstall    1287 Apr  5 18:43 massdb_ora_945.trc

\[2011-04-05 20:38:40\]-\[oracle@estenpark:/massdb/app/oracle/admin/MASSDB/udump\]
$ tkprof massdb_ora_945.trc storm2.txt

TKPROF: Release 10.2.0.2.0 - Production on Tue Apr 5 20:39:23 2011
Copyright (c) 1982, 2005, Oracle.  All rights reserved.
\[2011-04-05 20:41:08\]-\[oracle@estenpark:/massdb/app/oracle/admin/MASSDB/udump\]
$ cat storm2.txt 

TKPROF: Release 10.2.0.2.0 - Production on Tue Apr 5 20:46:30 2011
Copyright (c) 1982, 2005, Oracle.  All rights reserved.
Trace file: massdb_ora_945.trc
Sort options: default

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
count    = number of times OCI procedure was executed
cpu      = cpu time in seconds executing 
elapsed  = elapsed time in seconds executing
disk     = number of physical reads of buffers from disk
query    = number of buffers gotten for consistent read
current  = number of buffers gotten in current mode (usually for update)
rows     = number of rows processed by the fetch or execute call
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

ALTER SESSION SET SQL_TRACE = TRUE

call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        0      0.00       0.00          0          0          0           0
Execute      1      0.00       0.00          0          0          0           0
Fetch        0      0.00       0.00          0          0          0           0
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total        1      0.00       0.00          0          0          0           0

Misses in library cache during parse: 0
Misses in library cache during execute: 1
Optimizer mode: ALL_ROWS
Parsing user id: 54  
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

select \* 
from
 dept

call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        1      0.00       0.00          0          0          0           0
Execute      1      0.00       0.00          0          0          0           0
Fetch        2      0.00       0.00          0          8          0           4
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total        4      0.00       0.00          0          8          0           4

Misses in library cache during parse: 1
Optimizer mode: ALL_ROWS
Parsing user id: 54  

Rows     Row Source Operation
-------  ---------------------------------------------------
      4  TABLE ACCESS FULL DEPT (cr=8 pr=0 pw=0 time=160 us)
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

SELECT \* 
FROM
 DEPT

call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        1      0.01       0.00          0          0          0           0
Execute      1      0.00       0.00          0          0          0           0
Fetch        2      0.00       0.00          0          8          0           4
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total        4      0.01       0.00          0          8          0           4

Misses in library cache during parse: 1
Optimizer mode: ALL_ROWS
Parsing user id: 54  

Rows     Row Source Operation
-------  ---------------------------------------------------
      4  TABLE ACCESS FULL DEPT (cr=8 pr=0 pw=0 time=42 us)
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

OVERALL TOTALS FOR ALL NON-RECURSIVE STATEMENTS

call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        2      0.01       0.00          0          0          0           0
Execute      3      0.00       0.00          0          0          0           0
Fetch        4      0.00       0.00          0         16          0           8
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total        9      0.01       0.00          0         16          0           8

Misses in library cache during parse: 2
Misses in library cache during execute: 1


OVERALL TOTALS FOR ALL RECURSIVE STATEMENTS

call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        0      0.00       0.00          0          0          0           0
Execute      0      0.00       0.00          0          0          0           0
Fetch        0      0.00       0.00          0          0          0           0
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total        0      0.00       0.00          0          0          0           0

Misses in library cache during parse: 0

    3  user  SQL statements in session.
    0  internal SQL statements in session.
    3  SQL statements in session.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Trace file: massdb_ora_1158.trc
Trace file compatibility: 10.01.00
Sort options: default

       1  session in tracefile.
       3  user  SQL statements in trace file.
       0  internal SQL statements in trace file.
       3  SQL statements in trace file.
       3  unique SQL statements in trace file.
      43  lines in trace file.
      21  elapsed seconds in trace file.

<http://creativecommons.org/licenses/by/4.0/deed.ko>
<http://estenpark.tistory.com/toolbar/popup/abuseReport/?entryId=303>

#### '[DA](http://estenpark.tistory.com/category/DA) > [Tunning](http://estenpark.tistory.com/category/DA/Tunning)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Oracle Not Null 제약 조건에 따른 인덱스 실행 계획](http://estenpark.tistory.com/342)  (0) | 2015.12.23 |
| [Oracle Blocking Lock 발생과 해결 방법](http://estenpark.tistory.com/341)  (0) | 2015.12.03 |
| [Oracle 데이터베이스 Call 최소화 원리](http://estenpark.tistory.com/340)  (0) | 2015.12.02 |
| [Oracle Oracle Cardinality(오라클 카디날리티)](http://estenpark.tistory.com/339)  (0) | 2015.12.02 |
| [Oracle SQL 실행 계획 확인 방법 2편 (SQL Trace, TKPROF)](http://estenpark.tistory.com/303)  (0) | 2011.03.31 |
| [Oracle SQL 실행 계획 확인 방법 1편 (Autotrace)](http://estenpark.tistory.com/302)  (0) | 2011.03.31 |

사용자들이 SQL 문의 액세스 경로를 확인하고 튜닝을 할 수 있도록 SQL 문을 분석하고 해석하여 실행 계획을 수립한 후 실행 계획을 테이블(PLAN_TABLE)에 저장하도록 해주는 명령어 입니다.

**1-2 PLUSTRACE 권한 생성**
SQL> conn / as sysdba
Connected.
SQL> @?/sqlplus/admin/plustrce.sql
SQL> 
SQL> drop role plustrace;
Role dropped.
SQL> create role plustrace;
Role created.
SQL> 
SQL> grant select on v\_$sesstat to plustrace;
Grant succeeded.
SQL> grant select on v\_$statname to plustrace;
Grant succeeded.
SQL> grant select on v\_$mystat to plustrace;
Grant succeeded.
SQL> grant plustrace to dba with admin option;
Grant succeeded.
SQL> 
SQL> set echo off

**1-3 해당 사용자에게 PLUSTRACE 권한 부여**
SQL> grant PLUSTRACE to scott;
Grant succeeded.

**1-4 해당 사용자로 로그인 후 PLAN Table 생성**
SQL> conn scott/oracle
Connected.
SQL> @?/rdbms/admin/utlxplan.sql
Table created.

**2\. SQL\*Plus Autotrace 사용 방법**
2-1 Autotrace Mode 설정
SQL> show user;
USER is "SCOTT"
SQL> set autotrace on
SQL> set autotrace traceonly
SQL> set autotrace traceonly explain
SQL> set autotrace traceonly statistics

**2-2 EXPLAIN PLAN SQL 실행**
SQL> conn scott/oracle
Connected.
SQL> select dname from dept;
DNAME
--------------
ACCOUNTING
RESEARCH
SALES
OPERATIONS

Execution Plan
----------------------------------------------------------
Plan hash value: 3383998547
--------------------------------------------------------------------------
| Id  | Operation         | Name | Rows  | Bytes | Cost (%CPU)| Time     |
--------------------------------------------------------------------------
|   0 | SELECT STATEMENT  |      |     4 |    40 |     3   (0)| 00:00:01 |
|   1 |  TABLE ACCESS FULL| DEPT |     4 |    40 |     3   (0)| 00:00:01 |
--------------------------------------------------------------------------
Statistics
----------------------------------------------------------
         68  recursive calls
          0  db block gets
         22  consistent gets
          8  physical reads
          0  redo size
        488  bytes sent via SQL\*Net to client
        385  bytes received via SQL\*Net from client
          2  SQL\*Net roundtrips to/from client
          0  sorts (memory)
          0  sorts (disk)
          4  rows processed

**2-3 Autotrace Mode 해제**
SQL> set autotrace off;

SQL 튜닝을 하게 되면 기본적을 가장 많이 사용 하는 방법 입니다. 다음은 SQL Trace의 기능에 대해서 설명 하도록 하겠습니다.

(주)엔코아컨설팅       대표이사 : 이화식 <http://www.en-core.com/>: <http://www.en-core.com/>
(주)비투엔컨설팅       대표이사 : 조광원 <http://www.b2en.com/>: <http://www.b2en.com/>
(주)데이타헤븐          대표이사 : 류세현 : <http://www.dataheaven.co.kr/>
(주)위즈베이스          대표이사 : 박태욱/전한태 : <http://www.wizbase.co.kr/>
(주)코바아이티          대표이사 : 윤인덕 <http://www.kova.co.kr/>: <http://www.kova.co.kr/> (주)비아이씨엔에스    대표이사 : 박주성  : <http://www.bicns.com/>
엑시엄                      대표이사 : 권순용  : [잡코리아_기업정보](http://www.jobkorea.co.kr/List_GI/GI_Info_Read.asp?C_ID=axiomdb)

**1. 내용**

\[1-1 장애 내용\] DBA는 2월 1일에 전체 백업(Cold Backup)을 정상적으로 수행 하였습니다. 이후 추가 업무로 인해 테이블 스페이스를 생성(TEST)한 후 Scott 유저가 est_tb 테이블을 생성하고 중요한 데이터를 입력 한 후 정상적으로 DROP 시킵니다. DBA는 이런 사실을 모르고 TEST 테이블 스페이스의 데이터 파일인 test01.dbf 파일을 삭제 해버렸습니다.
1\. 전체 백업
2\. 테이블 스페이스 생성(scott계정의 est_tb 테이블의 TEST 테이블 스페이스)
3\. 중요한 데이터 입력
4\. commit (commit 시점 시간 확인)
5\. drop table 명령어 수행
6\. 로그 스위치 발생
7\. 정상 종료
8\. 복구 하기
\* 사용 할 SQL
 [![[unknown.gif|16x16]] control.sql](http://estenpark.tistory.com/attachment/cfile9.uf@1869595A4D81C54A28C62A.sql) [![[unknown.gif|16x16]] dbscn.sql](http://estenpark.tistory.com/attachment/cfile5.uf@1167E05A4D81C54A263880.sql) [![[unknown.gif|16x16]] df.sql](http://estenpark.tistory.com/attachment/cfile27.uf@207BB05A4D81C54A089CD6.sql) [![[unknown.gif|16x16]] redo.sql](http://estenpark.tistory.com/attachment/cfile7.uf@176EC85A4D81C54A22440A.sql)

**2. 장애 만들기**

\[2-1 전체 백업\] 작업을 시작하기 전에 전체 백업을 받습니다. OS 명령어를 이용해서 백업 하면 됩니다.
**\[2011-03-17 14:44:15\]-\[oracle@estenpark:/estenparkdb/backup\]
$ file \*
**control01.ctl:  data
control02.ctl:  data
control03.ctl:  data
example01.dbf:  data
redo01.log:     data
redo02.log:     data
redo03.log:     data
scott_temp01.dbf:       data
sysaux01.dbf:   data
system01.dbf:   data
temp01.dbf:     data
undotbs01.dbf:  data
users01.dbf:    data
\[2-2 테이블 스페이스 생성 및 제거\] TEST 테이블 스페이스를 생성 후 OS 명령어를 이용하여 삭제를 합니다.
\[설명\] 복구에 있어서 가장 중요한 부분입니다. 아카이브 로그 모드인지 확인 합니다.
**SQL> archive log list**
Database log mode              Archive Mode
Automatic archival             Enabled
Archive destination            /export/home/oracle/backup/arch2
Oldest online log sequence     17
Next log sequence to archive   19
Current log sequence           19
\[설명\] 현재 테이블 스페이스와 데이터 파일의 정보를 확인 합니다. 
  1  SELECT  a.ts#, b.name,a.name "file_name"
  2  FROM v$datafile a, v$tablespace b
  3\* WHERE a.ts#=b.ts#
SQL> /
       TS# NAME     file_name
\---------- -------- --------------------------------------------------
         0 SYSTEM   /estenparkdb/app/oracle/oradata/estenparkdb/system01.dbf
         1 UNDOTBS1 /estenparkdb/app/oracle/oradata/estenparkdb/undotbs01.dbf
         2 SYSAUX   /estenparkdb/app/oracle/oradata/estenparkdb/sysaux01.dbf
         4 USERS    /estenparkdb/app/oracle/oradata/estenparkdb/users01.dbf
         6 EXAMPLE  /estenparkdb/app/oracle/oradata/estenparkdb/example01.dbf
\[설명\] TEMP 테이블 스페이스 생성
**SQL> create tablespace test**
  2  datafile '/estenparkdb/app/oracle/oradata/estenparkdb/test01.dbf' size 10m;
\[설명\] TEMP 테이블 스페이스 추가된 내역을 확인 합니다. 
  1  SELECT a.ts#, b.name,a.name "file_name"
  2  FROM v$datafile a, v$tablespace b
  3\* WHERE a.ts#=b.ts#
**SQL> /**       TS# NAME     file_name
\---------- -------- --------------------------------------------------
         0 SYSTEM   /estenparkdb/app/oracle/oradata/estenparkdb/system01.dbf
         1 UNDOTBS1 /estenparkdb/app/oracle/oradata/estenparkdb/undotbs01.dbf
         2 SYSAUX   /estenparkdb/app/oracle/oradata/estenparkdb/sysaux01.dbf
         4 USERS    /estenparkdb/app/oracle/oradata/estenparkdb/users01.dbf
         6 EXAMPLE  /estenparkdb/app/oracle/oradata/estenparkdb/example01.dbf
         9 TEST     /estenparkdb/app/oracle/oradata/estenparkdb/test01.dbf
\[설명\] TEMP 테이블 스페이스의 데이터 파일을 제거 합니다.(OS 명령어를 이용)
**SQL> !rm -rf  /estenparkdb/app/oracle/oradata/estenparkdb/test01.dbf**
**SQL> !ls -al  /estenparkdb/app/oracle/oradata/estenparkdb/test01.dbf**
/estenparkdb/app/oracle/oradata/estenparkdb/test01.dbf: No such file or directory
\[2-2 테이블 스페이스 생성 및 제거\] est_tb 테이블을 생성 후 중요한 데이터를 입력 합니다. 이 후 TABLE DROP 한 후에 정상 종료를 합니다.
\[설명\] TEMP 테이블 스페이스 공간을 사용 할 수 있게 테이블을 만들어 줍니다.
**SQL> create table scott.est_tb(no number(2)) tablespace test;**
Table created.
\[설명\] SCOTT 계정의 est_tb 테이블에 데이터를 입력 합니다.
**SQL> insert into scott.est_tb values(1);**
1 row created.
**SQL> insert into scott.est_tb values(2);**
1 row created.
\[설명\] commit을 수행한 후 REDO BUFFER에 있는 데이터를 LGWR 프로세스를 통해서 REDO LOG FILE에 내려쓰게 합니다.
**SQL> commit;**
Commit complete.
\[설명\] 중요한 부분입니다. 원래는 이렇게 시간을 볼 수 없고 로그 마이너나 플래시 백을 이용해서 DROP된 시점을 잡는 것이 바랍직 합니다. 만약 테이블 스페이스가 DROP된 것이라면 alert\[SID\].log 파일을 확인 한 후 처리 해도 됩니다.(alert\[SID\].log 파일에는 DROP TABLE의 정보는 남지 않습니다.)
**SQL> @time**
SP2-0310: unable to open file "time.sql"
**SQL> select to_char(sysdate, 'YYYY-MM-DD:HH24:MI:SS') from dual;**
TO_CHAR(SYSDATE,'YY
\-------------------
2011-03-17:15:07:33
\[설명\] 테이블을 삭제 합니다.
**SQL> drop table scott.est_tb ;**
Table dropped.
\[설명\]  현재는 아카이브 로그 모드이므로 데이터를 아카이브 파일로 내려쓰게 하기 위해서 입니다. 참고로 여기에서 리두 로그의 시퀀스 번호를 보는 것도 바랍직합니다.
**SQL> alter system switch logfile;**
System altered.
**SQL> /**
System altered.
**SQL> /**
System altered.
**SQL> /**
System altered.
**SQL> /**
System altered.
\[설명\] 정상 종료를 했기 때문에 Normal Checkpoint가 발생 됩니다.  Normal Checkpoint와 Incremental Checkpoint가 있는데 이 중에서 정상 종료가 될 경우에는 Normal Checkpoint가 발생 되게 되며 작동 원리는 리두 로그 버퍼에 있는 내용을 LGWR 백 그라운드 프로세스가 리두 로그 파일로 내려 쓰고, 데이터 버퍼 캐시의 모든 변경 된 블록을 DBWR 백 그라운드 프로세스가 데이터 파일로 내려 쓰고, CKPT 백 그라운드 프로세스는 컨트롤 파일의 체크포인트 포지션을 리두 로그 파일의 가장 마지막 부분에 갱신하고 SCN(System Change Number), LSN(Log Sequence Number)을 컨트롤 파일 및 데이터 파일 헤더에 기록 합니다. **SQL> shutdown immediate;**
Database closed.
Database dismounted.
ORACLE instance shut down.

**3. 장애 복구 하기** 

\[3-1 복구 절차\] 백업된 데이터 파일을 복원 하고 현재 사용하고 있는 리두 로그 파일과 컨트롤 파일을 사용 하여 복구를 시작 합니다.
\[설명\] 현재 사용하고 있던 데이터 파일을 모두 제거 합니다. (TEMP 파일은 제거 하지 않아도 됩니다.)
**\[2011-03-17 16:14:58\]-\[oracle@estenpark:/estenparkdb/app/oracle/oradata/estenparkdb\]
$ rm -rf \*.dbf**
rm: remove example01.dbf (yes/no)? y
rm: remove scott_temp01.dbf (yes/no)? y
rm: remove sysaux01.dbf (yes/no)? y
rm: remove system01.dbf (yes/no)? y
rm: remove undotbs01.dbf (yes/no)? y
rm: remove users01.dbf (yes/no)? y
\[설명\] 전체 백업 되어있었던 데이터 파일을 현재 사용하고 있는 경로로 복사 합니다.**\[2011-03-17 16:28:09\]-\[oracle@estenpark:/estenparkdb/backup\]
$ cp \*.dbf /estenparkdb/app/oracle/oradata/estenparkdb**
\[설명\] 마운트 단계에서 작업을 시작 합니다.
**SQL> startup mount;**
\[설명\] 상태를 확인 해본 결과 RECOVER로 변경 된 것을 볼 수 있습니다.
**SQL> @df**     FILE#        TS# NAME     file_name                                          STATUS  CHECKPOINT_CHANGE#
\---------- ---------- -------- -------------------------------------------------- ------- ------------------
         1          0 SYSTEM   /estenparkdb/app/oracle/oradata/estenparkdb/system01.dbf     SYSTEM              665432
         2          1 UNDOTBS1 /estenparkdb/app/oracle/oradata/estenparkdb/undotbs01.dbf    ONLINE              665432
         3          2 SYSAUX   /estenparkdb/app/oracle/oradata/estenparkdb/sysaux01.dbf     ONLINE              665432
         4          4 USERS    /estenparkdb/app/oracle/oradata/estenparkdb/users01.dbf      ONLINE              665432
         5          6 EXAMPLE  /estenparkdb/app/oracle/oradata/estenparkdb/example01.dbf    ONLINE              665432
         6          9 TEST     /estenparkdb/app/oracle/oradata/estenparkdb/test01.dbf       RECOVER             664491\[설명\] 리두 로그의 상태를 확인 합니다.
**SQL> @redo**GROUP# SEQUENCE#         MB MEMBER                                             STATUS
\------ --------- ---------- -------------------------------------------------- --------
     1        17         50 /estenparkdb/app/oracle/oradata/estenparkdb/redo01.log       INACTIVE
     2        18         50 /estenparkdb/app/oracle/oradata/estenparkdb/redo02.log       INACTIVE
     3        19         50 /estenparkdb/app/oracle/oradata/estenparkdb/redo03.log       CURRENT
\[설명\] 컨트롤 파일 덤프 파일 확인 합니다.
**SQL> oradebug setmypid**
Statement processed.
**SQL> oradebug dump controlf 3;**
Statement processed.
**SQL> @session**       SID        PID SPID         USERNAME   MACHINE    TERMINAL   PROGRAM
\---------- ---------- ------------ ---------- ---------- ---------- ------------------------------
       170          2 908                     estenpark   UNKNOWN    [oracle@estenpark](http://estenpark.tistory.com/309mailto:oracle@estenpark) (PMON)
       169          3 910                     estenpark   UNKNOWN    [oracle@estenpark](http://estenpark.tistory.com/309mailto:oracle@estenpark) (PSP0)
       168          4 912                     estenpark   UNKNOWN    [oracle@estenpark](http://estenpark.tistory.com/309mailto:oracle@estenpark) (MMAN)
       167          5 914                     estenpark   UNKNOWN    [oracle@estenpark](http://estenpark.tistory.com/309mailto:oracle@estenpark) (DBW0)
       166          6 916                     estenpark   UNKNOWN    [oracle@estenpark](http://estenpark.tistory.com/309mailto:oracle@estenpark) (LGWR)
       165          7 918                     estenpark   UNKNOWN    [oracle@estenpark](http://estenpark.tistory.com/309mailto:oracle@estenpark) (CKPT)
       164          8 920                     estenpark   UNKNOWN    [oracle@estenpark](http://estenpark.tistory.com/309mailto:oracle@estenpark) (SMON)
       163          9 922                     estenpark   UNKNOWN    [oracle@estenpark](http://estenpark.tistory.com/309mailto:oracle@estenpark) (RECO)
       162         10 924                     estenpark   UNKNOWN    [oracle@estenpark](http://estenpark.tistory.com/309mailto:oracle@estenpark) (CJQ0)
       161         11 926                     estenpark   UNKNOWN    [oracle@estenpark](http://estenpark.tistory.com/309mailto:oracle@estenpark) (MMON)
       160         12 928                     estenpark   UNKNOWN    [oracle@estenpark](http://estenpark.tistory.com/309mailto:oracle@estenpark) (MMNL)       SID        PID SPID         USERNAME   MACHINE    TERMINAL   PROGRAM
\---------- ---------- ------------ ---------- ---------- ---------- ------------------------------
       159         15 934          SYS        estenpark   pts/7      [sqlplus@estenpark](http://estenpark.tistory.com/309mailto:sqlplus@estenpark) (TNS V1-V3)12 rows selected.
\[설명\] 세션의 SPID의 번호를 확인하여 udump에서 찾아보고 vi편집기로 확인 합니다.
\[2011-03-17 16:37:28\]-\[oracle@estenpark:/estenparkdb/app/oracle/admin/estenparkdb/udump\]
**$ vi estenparkdb_ora_934.trc**
\[설명\] 현재 test.dbf 파일이 없기 때문에 관련 파일을 offline 한 후 생성합니다. 모두 정상적으로 진행 된다면 관련 파일을 online 합니다.  전/후의 차이점이 무엇인지 파악 하시기 바랍니다.
**SQL> alter database datafile '/estenparkdb/app/oracle/oradata/estenparkdb/test01.dbf' offline drop;
**Database altered.
\[설명\] 삭제 된 파일을 신규로 만들어 줍니다. 이렇게 되면 데이터 파일은 빈 파일이고 컨트롤 파일에 의해서 인식 할 수 있게 하는 것입니다. 여기 까지는 664491  checkpoint_change의 변화가 없는 것을 알 수 있습니다.
**SQL> alter database create datafile '/estenparkdb/app/oracle/oradata/estenparkdb/test01.dbf' as '/estenparkdb/app/oracle/oradata/estenparkdb/test01.dbf';
**Database altered.
\[설명\] RECOVER을 하기 위해서 데이터 파일을 온라인 시키겠습니다. 역시 checkpoint_change는 변화가 없습니다.
**SQL> alter database datafile '/estenparkdb/app/oracle/oradata/estenparkdb/test01.dbf' online;
**Database altered.
\[설명\] online 해도 아무런 변화가 없다고 생각 할 수 있지만 실제로 BYTES/1024/1024를 확인 해보면 기존에 생성 했던 10M가 나오는 것을 확인 할 수 있습니다.(중요)
**SQL> @df**
     FILE#        TS# NAME     file_name                                                  MB STATUS  CHECKPOINT_CHANGE#
\---------- ---------- -------- -------------------------------------------------- ---------- ------- ------------------
         1          0 SYSTEM   /estenparkdb/app/oracle/oradata/estenparkdb/system01.dbf            480 SYSTEM              665432
         2          1 UNDOTBS1 /estenparkdb/app/oracle/oradata/estenparkdb/undotbs01.dbf            35 ONLINE              665432
         3          2 SYSAUX   /estenparkdb/app/oracle/oradata/estenparkdb/sysaux01.dbf            250 ONLINE              665432
         4          4 USERS    /estenparkdb/app/oracle/oradata/estenparkdb/users01.dbf           11.25 ONLINE              665432
         5          6 EXAMPLE  /estenparkdb/app/oracle/oradata/estenparkdb/example01.dbf           100 ONLINE              665432
         6          9 TEST     /estenparkdb/app/oracle/oradata/estenparkdb/test01.dbf               10 RECOVER             664491
\[설명\] 위에서 하는 작업은 아래 작업 시간기반 복구 작업을 하기 위한 설정이라고 하면 지금 부터는 복구를 시작 하겠습니다.
**SQL> recover database until time '2011-03-17:15:07:33';**
ORA-00279: change 653615 generated at 03/15/2011 17:21:03 needed for thread 1
ORA-00289: suggestion : /export/home/oracle/backup/arch2/1_12_740434176.arc
ORA-00280: change 653615 for thread 1 is in sequence #12
Specify log: {<RET>=suggested | filename | AUTO | CANCEL}
auto               <===== auto 입력,  의미는 아카이브 로그 파일을 모두 적용
ORA-00279: change 656556 generated at 03/15/2011 23:39:28 needed for thread 1
ORA-00289: suggestion : /export/home/oracle/backup/arch2/1_13_740434176.arc
ORA-00280: change 656556 for thread 1 is in sequence #13
ORA-00278: log file '/export/home/oracle/backup/arch2/1_12_740434176.arc' no longer needed for this recovery
Log applied.
Media recovery complete.
\[설명\] 데이터베이스를 OPEN 합니다. 여기에서 중요한 부분은 RESETLOGS로 올려야 한다는 것입니다.
만약 alert database open 으로 수행하였다면 정상적으로 OPEN이 되지 않습니다.
이유는 데이터 파일과 컨트롤 파일, 리두 로그 파일의 Checkpoint SCN 정보가 서로 동일하지 않습니다.
그래서 RESETLOGS 옵션을 이용하게 되면 아래와 같은 작업을 합니다.
 - LSN(Log Sequence Number) 정보가 0으로 초기화(단 CURRENT는 1 )
  - 이전에 사용하던 리두로그 및 아카이브 로그는 사용 불가능 합니다.
 - 데이터 파일의 Checkpoint SCN 정보는 open 시점의 scn으로 업데이트 됩니다.
 - 딕셔너리 데이터 파일의 정보와 컨트롤 파일의 정보를 비교하여 컨트롤 파일에 없을 경우 MISSINGXXXXXX와 같이 파일명이 만들어 집니다.
**SQL> alter database open resetlogs;**
\[설명\] resletlogs 옵션을 사용하면서 어떠한 작업을 하는지 alert\[SID\].log에서 확인 해보겠습니다.

더보기

\[설명\] resletlogs 옵션으로 DB를 OPEN 한 정보를 모두 확인 해보겠습니다.
**SQL> @df**
   FILE#        TS# NAME     file_name                                                  MB STATUS  CHECKPOINT_CHANGE#
\---------- ---------- -------- -------------------------------------------------- ---------- ------- ------------------
         1          0 SYSTEM   /estenparkdb/app/oracle/oradata/estenparkdb/system01.dbf            480 SYSTEM              664849
         2          1 UNDOTBS1 /estenparkdb/app/oracle/oradata/estenparkdb/undotbs01.dbf            35 ONLINE              664849
         3          2 SYSAUX   /estenparkdb/app/oracle/oradata/estenparkdb/sysaux01.dbf            250 ONLINE              664849
         4          4 USERS    /estenparkdb/app/oracle/oradata/estenparkdb/users01.dbf           11.25 ONLINE              664849
         5          6 EXAMPLE  /estenparkdb/app/oracle/oradata/estenparkdb/example01.dbf           100 ONLINE              664849
         6          9 TEST     /estenparkdb/app/oracle/oradata/estenparkdb/test01.dbf               10 ONLINE              664849
6 rows selected.
**SQL> @redo**
GROUP# SEQUENCE#         MB MEMBER                                             STATUS
\------ --------- ---------- -------------------------------------------------- --------
     1         0         50 /estenparkdb/app/oracle/oradata/estenparkdb/redo01.log       UNUSED
     2         0         50 /estenparkdb/app/oracle/oradata/estenparkdb/redo02.log       UNUSED
     3         1         50 /estenparkdb/app/oracle/oradata/estenparkdb/redo03.log       CURRENT
\[설명\] 정상적으로 복구 되었지만 DROP TABLE 되기 이전으로 모두 돌아와야 하므로 est_tb 테이블의 값을 확인 해보겠습니다. 아래와 같이 정상적으로 데이터가 남아 있다면 성공 하신 겁니다.
**SQL> select \* from scott.est_tb;**
        NO
\----------
         1
         2

**4. 마치며** 

\[4-1 마치며\] 본 문서에서 나오는 장애는 정확히 말하면 장애라고 할 수 없는 부분입니다. drop table est_tb 명령어는 정상적으로 테이블을 삭제 하겠다는 의미이기 때문에 장애로 보기는 힘들지만 정말 중요한 데이터가 있다고 한다면 반드시 복구해야 하는 사항 입니다.
사례1) 테이블 스페이스만 삭제 되었을 경우(백업 파일 없음)
OPEN 상태에서 삭제된 테이블스페이스는 OFFLINE 또는 RECOVER이 될 것입니다.
 - OFFLINE 해결 방법
  \* 다행이라고 할수는 없지만 복구 방법이 쉬워 집니다. 테이블스페이스를 신규로 생성하고 recover를 이용하여 tablespace 기준으로 복구를 진행 합니다.
  \* [SYS@testdb](http://estenpark.tistory.com/309mailto:SYS@testdb)\> alter database create datafile '/home/oracle/oradata/testdb/test.dbf' as '/home/oracle/oradata/testdb/test.dbf';
  \* recover tablespace test;     (auto 쓰고 엔터)
  
 - RECOVER 해결 방법
  \* 기본적으로 offline으로 변경하는 "alter tablespace test offline"는 offline 모드로 변경할 수 없다고 에러가 발생 됩니다.
  recover datafile를 이용하게 되면 가장 컨트롤파일의 가장 최근의 Checkpoint SCN을 사용하기 이전 데이터를 복구 할 수 없을 수 있습니다.
  리두 로그 파일이나 아카이브 파일에서 복구를 해야 한다면 반드시 "alter database datafile 'filename' offline drop"명령어를 수행 하시기 바랍니다. 이후 작업은 OFFLINE와 동일 합니다.
  \* [SYS@testdb](http://estenpark.tistory.com/309mailto:SYS@testdb)\> alter database datafile '/home/oracle/oradata/testdb/test.dbf' offline drop;
    또는 [SYS@testdb](http://estenpark.tistory.com/309mailto:SYS@testdb)\>  recover datafile '/home/oracle/oradata/testdb/test.dbf'
  \* [SYS@testdb](http://estenpark.tistory.com/309mailto:SYS@testdb)\> alter database create datafile '/home/oracle/oradata/testdb/test.dbf' as '/home/oracle/oradata/testdb/test.dbf';
  \* [SYS@testdb](http://estenpark.tistory.com/309mailto:SYS@testdb)\> recover tablespace test;        (auto 쓰고 엔터)   <-- 이 부분에서 recover datafile 했다면 생략
  \* [SYS@testdb](http://estenpark.tistory.com/309mailto:SYS@testdb)\> alter tablespace test online;테이블스페이스가 삭제되고 삭제된 테이블스페이스를 est_tb 테이블에서 사용하여 데이터를 삽입 합니다. 정상적으로 커밋을 수행 하였습니다. 현재 상태라면 데이터파일로 내려쓰지 않았고 리두 로그 파일에서 보관하고 있습니다. 여기에서 정상적으로 테이블을 삭제 하고 로그 스위치가 발생되면서 기존에 데이터는 아카이브 로그 파일로 2차 보관작업을 하게 됩니다.
삭제된 est_tb 테이블을 복원하는 작업인데 여러가지 생각을 많이해야 할 수도 있습니다.
그래서 복구를 하기위한 방법으로 컨트롤 파일의 Checkpoint SCN(데이터파일의 정보가 들어있음)과 온라인 데이터파일의 해더의 Checkpoint SCN 정보를 다르게 하기 위해서 백업했던 데이터만 현재 운영중인 디스크로 복원 하는 것입니다.
recover datafile를 사용하지 않고 alter database datafile를 이용해서 오프라인 -> 신규 test 테이블스페이스 생성 -> 온라인 절차를 이용하는 이유는 위에서 설명한 사례1을 생각해보면 recover datafile 할 경우 가장 최근의 checkpoint로 변경 되기 때문에 별도의 복구 작업은 하지 않고 데이터베이스를 오픈하게 됩니다.(drop table est_tb) 명령어는 다시 말하지만 정상적인 처리입니다.
이러한 어이없는 복구를 하지 않기 위해서 데이터파일(test)의 정보를 다르게 구성하는 것입니다.
시간 기반으로 시점을 되돌린 다면 아주 고맙게도 리두 로그 파일과 아카이브 로그 파일을 정상적으로 찾아서 복구를 시도 합니다.
(중요) 복구(recover) ->  컨트롤 파일
                        데이터 파일
                              -> 같을 경우에는 이상한 복구를 수행 합니다.
                                    -> 다를 경우
                                    리두 로그 파일에서 복구를 수행하고 없을 경우에는 아카이브 파일에서 복구를 수행합니다.
recover가 수행될 수 있는 경우의 수
 - 컨트롤 파일 <> 데이터 파일
 - 컨트롤 파일, 리두 로그 파일 <> 데이터 파일
 - 컨트롤 파일 <> 리두 로그 파일

<http://creativecommons.org/licenses/by/4.0/deed.ko>
<http://estenpark.tistory.com/toolbar/popup/abuseReport/?entryId=300>

#### '[DA](http://estenpark.tistory.com/category/DA) > [Backup & Recovery](http://estenpark.tistory.com/category/DA/Backup%20%26%20Recovery)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Oracle - B&R Data File 장애 복구 #1 Drop Table 삭제건 시간 기반으로 복구 하기](http://estenpark.tistory.com/300)  (2) | 2011.03.15 |
| [Oracle - B&R Log Miner 사용 방법과 원리 이해](http://estenpark.tistory.com/296)  (0) | 2011.02.18 |

본 문서는 무한 공유를 하도록 하겠습니다. 퍼가실때 출처만 남겨주시기 바랍니다.

**1\. 시스템 구성    5
1.1. 개요    5
1.1.1. 정의    5
1.1.2. 목적    5
1.1.3. 환경    5
2\. 준비 사항    6
2.1. 필수 설치 도구    6
2.2. RAC 구성을 위한 준비    6
3\. Virtual Machine Setup    8
3.1. RHEL5 가상 머신 설정    8
3.2. RHEL5 가상 머신 Ethernet 추가    16
3.3. RHEL5 가상 머신 디스크 추가    19
3.4. RHEL5 가상 머신 공유 디스크 설정    25
4\. Installing Enterprise Linux    26
4.1. VMware Tools 설치    45
5\. RAC 데이터베이스 환경설정(NODE 1)    46
5.1. 사용하지 않는 서비스 중단    46
5.2. Run Level 변경    46
5.3. 네트워크 설정 변경(Network Configuration)    47
5.4. /etc/hosts 파일 설정    49
5.5. /etc/sysctl.conf 파일 설정    50
5.6. /etc/security/limits.conf 파일 설정    51
5.7. /etc/pam.d/login 파일 설정    51
5.8. /etc/profile 파일 설정    52
5.9. /etc/modprobe.conf 파일 설정    52
5.10. /etc/rc.local 파일 설정    53
5.11. NTP Service 파일 설정    53
5.12. RPM Package 확인    54
5.13. Oracle User, Group 생성 및 설정    55
5.14. Root, Oracle 계정 .bash_profile 파일 설정    57
5.15. Shared Storage 파티션 생성    58
5.16. ASMLib 설치 및 환경 설정    60
5.17. Rebooting    62
6\. RAC 데이터베이스 환경설정(NODE 2)    63
6.1. NODE 2(rac2) 생성    63
7\. Oracle GRID(11.2.0.1) 설치    69
7.1. Oracle Grid 파일 복사 및 압축 해제    69
7.2. Oracle Grid 설치    70
8\. Oracle Database S/W 설치    89
8.1. Oracle Database S/W 설치    89
9\. Run ASMCA to create diskgroup    97
9.1. ASMCA(ASM Configuration Assistant)    97
10\. Database 생성    100
10.1. DBCA    100
11\. RAC Fail-Over Test    109
11.1. RAC 구조 및 서비스 등록    109
11.2. Instance / System Fail-Over Test    111
11.3. Listener Fail-Over Test    113
11.4. Process Fail-Over Test    114
11.5. Network Fail-Over Test    115
11.6. Dead-Lock Test    116
11.7. Transparent Application Fail-Over Test    116
12\. \[부록\]명령어 정리    117
13\. 참고 자료    120**
