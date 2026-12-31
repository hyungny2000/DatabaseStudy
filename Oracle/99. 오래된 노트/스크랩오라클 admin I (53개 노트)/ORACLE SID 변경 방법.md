---
source: http://otsteam.tistory.com/284
---
**크리에이티브 커먼즈 라이선스**
[![[Evernote/스크랩오라클 admin I (53개 노트)/img/88x31.png|88]]](http://creativecommons.org/licenses/by-nc/2.0/kr/)
이 저작물은 [크리에이티브 커먼즈 코리아 저작자표시-비영리 2.0 대한민국 라이선스](http://creativecommons.org/licenses/by-nc/2.0/kr/)에 따라 이용하실 수 있습니다.

**ORACLE SID 변경방법**

참조 문서

**How to Rename Database/Change DB_NAME or ORACLE_SID/Instance Name**

**(****문서 ID 15390.1))**

A.     SID 변경

①    Database Shutdown

②    모든 Control, redo, datafiles Backup

③    ORACLE_SID 변경 적용(export ORACLE_SID=NewSID or profile 에 적용)

④    tnsnames.ora file 에도 변경된 SID 적용

![[236965495684781B0DD826.png|499]]

⑤    $ORACLE_HOME/dbs 경로에 있는 parameter file 을 (init<SID>.ora or spfile<SID>) 새로운 SID 에 맞게 변경

⑥    password file 도 새로운 SID 에 맞게 생성

⑦    Startup Database

⑧    추가적으로 Controlfile, Redo, Datafiles 의 경로 변경이 필요한 경우 parameter 변경과 rename 을 통해서 진행

|     |     |
| --- | --- |
| **명령어** | **SQL> shutdown immedaite**<br><br>**$ export ORACLE_SID=TECHDATA**<br><br>**$ vi $ORACLE_HOME/network/admin/tnsnames.ora**<br><br>**$ cp initTECH.ora initTECHDATA.ora**  <br><br>**$ cp spfileTECH.ora spfileTECHDATA.ora**<br><br>**$ passwd file=orapwTECHDATA password=oracle entries=5**<br><br>**SQL> startup** |

<http://otsteam.tistory.com/toolbar/popup/abuseReport/?entryId=284>

- [[#|카카오스토리]]

- [[#|트위터]]
- [[#|페이스북]]

|     |     |
| :---: | :--- |
| 좋아요 | 3명이 좋아합니다. 친구들이 무엇을 좋아하는지 알아보려면 [가입하기](https://www.facebook.com/campaign/landing.php?campaign_id=137675572948107&partner_id=otsteam.tistory.com&placement=like_plugin&extra_1=http%3A%2F%2Fotsteam.tistory.com%2F284&extra_2=KR) |

#### '[Oracle DB Admin](http://otsteam.tistory.com/category/Oracle%20DB%20Admin)' 카테고리의 다른 글

| [오라클 단계별 시작 명령어](http://otsteam.tistory.com/291)  (0) |
| :--- |
| [Datafile 경로 변경 절차(online, offline) File system, ASM](http://otsteam.tistory.com/286)  (0) |
| [ORACLE SID 변경 방법](http://otsteam.tistory.com/284)  (0) |
| [DB Name 변경 방법](http://otsteam.tistory.com/283)  (0) |
| [오라클 자격증 OCP 유효 일자](http://otsteam.tistory.com/229)  (0) |
| [ORACLE DB Enterprise, Standard Edition의 차이(11g 기준)](http://otsteam.tistory.com/227)  (0) |

 [oracle sid](http://otsteam.tistory.com/tag/oracle%20sid), [oracle_sid](http://otsteam.tistory.com/tag/oracle_sid)
