---
source: http://runtoyourdream.tistory.com/149
---
## 티스토리 뷰

**[데이터베이스/오라클](http://runtoyourdream.tistory.com/category/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4/%EC%98%A4%EB%9D%BC%ED%81%B4)**

### [오라클 아카이브 로그 모드(Archive log mode)로 전환하기](http://runtoyourdream.tistory.com/149)

우린대학생 2011.08.11 17:05

 이제 슬슬 백업관련해서 복습을 해봅니다. SQL을 그럭저럭 마쳐가지고.
 아카이브에 대해서는 알고 계시리라 생각하고 이번글을 적습니다.
 데이터베이스가 구성이 되면 디폴트로 노아카이브 모드로 구성이 되는데요,
노아카이브 모드란 아카이브 로그 파일을 생성하지 않는 시스템 모드 입니다. 리두 로그 파일을 따로 기록하지 않습니다.
 반면에, 리두로그 스위치가 일어날때 아카이버(Achiver)-ARCH 백그라운드 프로세스-가
디스크나 정해진 경로에 따로 리두 로그 파일을 기록하는데요, 이를 아카이브 모드라 합니다.
 아카이브 모드를 사용하기 위해서는 파라미터(Parameter) 파일에 관련 파라미터를 설정해주어야 하는데요.
 
 우선 다음을 데이터 베이스가 오픈된 상태에서 다음을 적용시켜줍니다.
아카이브 로그 파일이 생성될때, 파일이름을 설정하는 겁니다.
\[실행화면\]

![[1951774C4E439415064943.jpg|562]]

 여기서 %s 는 로그의 시퀀스 번호를 말하구요, %t 는 인스턴스 번호, %r 리셋로그 아이디를 뜻합니다. 
 일단 동적파일(spfile)로 시스템을 구성하기때문에 ALTER SYSTEM SET 명령어를 사용해서,
마운트 도중에 아카이브 로그 모드를 구성하겠습니다.
 일단 파라미터 파일을 적용시키기 위해서 데이터베이스를을 종료합니다.

그리고 나서 다음 명령어로 마운트 시킵니다.

SQL> **startup mount;**

 \[실행화면\]
![[117878364E4387C91A0AEB.jpg|356]]
 마운트 단계에서 다음 명령어를 통해서 아카이브 로그 상태를 확인합니다.
SQL> **archive log list;**

\[실행화면\]

![[127878364E4387C91B5C29.jpg|463]]
 확인해본 결과, 노아카이브 모드라고 명시되어있고 기본 경로로는 **USE_DB_RECOVERY_FILE_DEST** 가 가리키는 곳을 지정하고 있네요.
USE_DB_RECOVERY_FILE_DEST 이 지정된 위치는 $ROACLE_BASE/flash_recovery_area 인데, 이곳에는 다른 파일도 저장이 되므로,
미리 폴더를 따로 지정해서 저장하는 것이 좋습니다.
 archive log file 이 저장될 공간을 지정할때는 다음과 같이 합니다.
\[실행화면\]
![[137878364E4387C91C35F4.jpg|626]]

참고로 위와 같이 해도 되고 vi편집기를 통해서 수정을 해줘도 되겠습니다.(리눅스)
그렇게 할시에는 파라미터 파일이 정적파일(pfile)이어야 합니다.
위의 **log_archive_dest_n** 옵션은 아카이브 로그 파일이 저장될 위치를 지정하는 파라미터입니다.
 다음 명령어를 통해서 아카이브 모드로 실질적으로 변환합니다.

SQL> **alter database archivelog;** 

\[실행화면\]

![[147878364E4387C91DE33C.jpg|257]]

이상없이 바뀌없다면 다시 재차 상태를 확인합니다.
\[실행화면\]

![[137878364E4387CA1E15E5.jpg|455]]

 아카이브로 바뀌신것을 볼 수 있나요? 
그러고 나서 데이터 베이스를 오픈 하시면 되겠습니다.

﻿**도움 되셨다면 밑의 추천(손가락 표시)과 댓글 부탁드립니다.**
 
<http://creativecommons.org/licenses/by-nc-nd/4.0/deed.ko>

- [[#|카카오스토리]]

- [[#|트위터]]
- [[#|페이스북]]

|     |     |
| :---: | :--- |
| 좋아요 | 한 명이 좋아합니다. 친구들이 무엇을 좋아하는지 알아보려면 [가입하기](https://www.facebook.com/campaign/landing.php?campaign_id=137675572948107&partner_id=runtoyourdream.tistory.com&placement=like_plugin&extra_1=http%3A%2F%2Fruntoyourdream.tistory.com%2F149&extra_2=KR) |

**크리에이티브 커먼즈 라이선스**
<http://creativecommons.org/licenses/by-nc-nd/2.0/kr/>
이 저작물은 [크리에이티브 커먼즈 코리아 저작자표시-비영리-변경금지 2.0 대한민국 라이선스](http://creativecommons.org/licenses/by-nc-nd/2.0/kr/)에 따라 이용하실 수 있습니다.

#### '[데이터베이스](http://runtoyourdream.tistory.com/category/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4) > [오라클](http://runtoyourdream.tistory.com/category/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4/%EC%98%A4%EB%9D%BC%ED%81%B4)' 카테고리의 다른 글

| [오라클플래쉬백(Flashback)을 통한 데이터 복구 -2 (ROW LEVEL FLASHBACK, Flashback Transaction Query)](http://runtoyourdream.tistory.com/152)  (0) |
| :--- |
| [오라클플래쉬백(Flashback)을 통한 데이터 복구 -1 (ROW LEVEL FLASHBACK, Flashback Verision Query)](http://runtoyourdream.tistory.com/151)  (0) |
| [오라클 아카이브 로그 모드(Archive log mode)로 전환하기](http://runtoyourdream.tistory.com/149)  (0) |
| [오라클 오라클의 기동상태(시작과 종료)](http://runtoyourdream.tistory.com/141)  (0) |
| [SQL 객체(Object) 권한 부여/삭제](http://runtoyourdream.tistory.com/139)  (0) |
| [SQL 계정 생성 및 시스템 권한 부여/삭제](http://runtoyourdream.tistory.com/138)  (0) |

[**더욱 새로워진 라이브리를 만나보세요!**](https://livere.com/notice?idx=45)

<http://www.livere.com/>

이름 패스워드 웹사이트

.

비밀글쓰기

**0**/250자 .
.
.

**공유하기 링크**

- [페이스북](http://runtoyourdream.tistory.com/149#none)

- [카카오스토리](http://runtoyourdream.tistory.com/149#none)
- [트위터](http://runtoyourdream.tistory.com/149#none)

TAG
[Archive](http://runtoyourdream.tistory.com/tag/Archive), [Archive log mode](http://runtoyourdream.tistory.com/tag/Archive%20log%20mode), [Database](http://runtoyourdream.tistory.com/tag/Database), [db](http://runtoyourdream.tistory.com/tag/db), [NoArchive Log Mode](http://runtoyourdream.tistory.com/tag/NoArchive%20Log%20Mode), [oracle](http://runtoyourdream.tistory.com/tag/oracle), [Parameter](http://runtoyourdream.tistory.com/tag/Parameter), [노아카이브](http://runtoyourdream.tistory.com/tag/%EB%85%B8%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C), [노아카이브 로그 모드](http://runtoyourdream.tistory.com/tag/%EB%85%B8%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C%20%EB%A1%9C%EA%B7%B8%20%EB%AA%A8%EB%93%9C), [데이터베이스](http://runtoyourdream.tistory.com/tag/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4), [설정](http://runtoyourdream.tistory.com/tag/%EC%84%A4%EC%A0%95), [아카이브](http://runtoyourdream.tistory.com/tag/%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C), [아카이브 로그](http://runtoyourdream.tistory.com/tag/%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C%20%EB%A1%9C%EA%B7%B8), [아카이브 로그 모드](http://runtoyourdream.tistory.com/tag/%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C%20%EB%A1%9C%EA%B7%B8%20%EB%AA%A8%EB%93%9C), [오라클](http://runtoyourdream.tistory.com/tag/%EC%98%A4%EB%9D%BC%ED%81%B4), [파라메터](http://runtoyourdream.tistory.com/tag/%ED%8C%8C%EB%9D%BC%EB%A9%94%ED%84%B0), [파라미터](http://runtoyourdream.tistory.com/tag/%ED%8C%8C%EB%9D%BC%EB%AF%B8%ED%84%B0)

**댓글**

댓글쓰기 폼

비밀글
