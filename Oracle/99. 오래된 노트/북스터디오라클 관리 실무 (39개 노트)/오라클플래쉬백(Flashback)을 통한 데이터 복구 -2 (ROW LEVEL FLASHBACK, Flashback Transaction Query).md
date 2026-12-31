---
source: http://runtoyourdream.tistory.com/152
---
 이번글에서 알아볼 **Transaction Query**는 우리가 이미 행한 트랜잭션에 대해서 Undo 데이터를 통한 Undo SQL 문장을 보여줍니다.
이 트랜잭션 쿼리를 이용하기 위해서는 우선 사용할 계정에 대해서 '**select any transaction**' 권한이 존재해야 합니다. 
권한을 확인후 진행합니다. 없다면 다음과 같이 부여합시다.
 관리자 권한으로 접속후 다음을 입력합니다.
SQL> **GRANT** SELECT ANY TRANSACTION **TO** hr;

권한 관련 글을 다음 링크를 참고하시면 되겠습니다.
[권한 설정 관련 글 확인하기](http://runtoyourdream.tistory.com/138) 

* * *

우선 상황을 만들기 위해서 다음과 같이 업데이트를 여러번 해줍니다. 

\[실행화면\]

![[152C82374E46530543B0C5.jpg|226]]

\[실행화면\]

![[162C82374E46530544F4CF.jpg|231]]

\[실행화면\]

![[172C82374E46530545840A.jpg|231]]

\[실행화면\]

![[182C82374E46530546B1B3.jpg|231]]

* * *

 같은 로우(ROW)에 대해서 여러번 업데이트를 진행하고 commit작업을 해줬습니다.
그렇다면 Version Query 를 통해 scn 을 조회해 보겠습니다.
\[실행화면\]

![[192C82374E46530547FFC9.jpg|568]]

![[112C82374E46530648B950.jpg|529]]
 살펴보니 맽 밑으로부터 작업이 되었군요. scn값 1264877부터 1264966까지 Tranaction Query로 Undo 데이터를 조회해보겠습니다.

* * *

 FLASHBACK_TRANSACTION_QUERY는 뷰이기 때문에 FROM에 위치합니다.
마지막 UNDO_SQL에는 데이터를 되돌릴 수 있는 SQL 문이 저장되어 있습니다.
그래도 써주게 되면 한단계씩 복구가 가능합니다.

\[실행화면\]

![[121780334E4654BD2727AB.jpg|568]]

![[122C82374E46530649CA23.jpg|668]]

UNDO_SQL을 보시게 되면 ROWID가 표시되는데 ROWID로 통해서 해당 로우에 직접 접근(Access) 합니다.

﻿**도움 되셨다면 밑의 추천(손가락 표시)과 댓글 부탁드립니다.**
 
<http://creativecommons.org/licenses/by-nc-nd/4.0/deed.ko>

- [[#|카카오스토리]]

- [[#|트위터]]
- [[#|페이스북]]

|     |     |
| :---: | :--- |
| 좋아요 | 친구들이 무엇을 좋아하는지 알아보려면 [가입하기](https://www.facebook.com/campaign/landing.php?campaign_id=137675572948107&partner_id=runtoyourdream.tistory.com&placement=like_plugin&extra_1=http%3A%2F%2Fruntoyourdream.tistory.com%2F152&extra_2=KR) |

**크리에이티브 커먼즈 라이선스**
<http://creativecommons.org/licenses/by-nc-nd/2.0/kr/>
이 저작물은 [크리에이티브 커먼즈 코리아 저작자표시-비영리-변경금지 2.0 대한민국 라이선스](http://creativecommons.org/licenses/by-nc-nd/2.0/kr/)에 따라 이용하실 수 있습니다.

#### '[데이터베이스](http://runtoyourdream.tistory.com/category/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4) > [오라클](http://runtoyourdream.tistory.com/category/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4/%EC%98%A4%EB%9D%BC%ED%81%B4)' 카테고리의 다른 글

| [오라클플래쉬백(Flashback)을 통한 데이터 복구 -4 (TABLE LEVEL FLASHBACK, 휴지통(RECYCLE BIN))](http://runtoyourdream.tistory.com/154)  (0) |
| :--- |
| [오라클플래쉬백(Flashback)을 통한 데이터 복구 -3 (TABLE LEVEL FLASHBACK, Flashback Transaction Query)](http://runtoyourdream.tistory.com/153)  (3) |
| [오라클플래쉬백(Flashback)을 통한 데이터 복구 -2 (ROW LEVEL FLASHBACK, Flashback Transaction Query)](http://runtoyourdream.tistory.com/152)  (0) |
| [오라클플래쉬백(Flashback)을 통한 데이터 복구 -1 (ROW LEVEL FLASHBACK, Flashback Verision Query)](http://runtoyourdream.tistory.com/151)  (0) |
| [오라클 아카이브 로그 모드(Archive log mode)로 전환하기](http://runtoyourdream.tistory.com/149)  (0) |
| [오라클 오라클의 기동상태(시작과 종료)](http://runtoyourdream.tistory.com/141)  (0) |

[**더욱 새로워진 라이브리를 만나보세요!**](https://livere.com/notice?idx=45)

<http://www.livere.com/>

이름 패스워드 웹사이트

.

비밀글쓰기

**0**/250자 .
.
.
