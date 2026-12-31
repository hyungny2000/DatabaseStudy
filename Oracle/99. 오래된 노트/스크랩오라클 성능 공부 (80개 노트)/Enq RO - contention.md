---
source: http://joang.tistory.com/entry/Enq-RO-contention
---
# [무지개를 찾아서](http://joang.tistory.com/)

ㄱ ㅕ ㅇ ㅜ ㄹ ㄴ ㅏ ㄱ ㅣ

- [**Home**](http://joang.tistory.com/)

- [**GuestBook**](http://joang.tistory.com/guestbook)
- [**Admin**](http://joang.tistory.com/admin)
- [**Write**](http://joang.tistory.com/admin/entry/post)

## [Enq: RO - contention](http://joang.tistory.com/entry/Enq-RO-contention)

[아마추어... DB까다롭다](http://joang.tistory.com/category/%EC%95%84%EB%A7%88%EC%B6%94%EC%96%B4...%20DB%EA%B9%8C%EB%8B%A4%EB%A1%AD%EB%8B%A4) 2011.04.20 10:19

11g Exadata V2에서 테이블을 drop하면 "enq ro fast object reuse truncate" 의 대기시간이 상당히 길게 나타난다.
구글을 검색해보니 이 이벤트로 인해 문제 발생이 많이 된 듯 하다.
하지만 패치적용하면 괜찮다고 하는데...
현재 여기 시스템은 패치적용을 잘 하고 있는데도 불구하고, 저 이벤트의 대기 시간이 길게 나타나는걸 보니 패치가 답은 아닌 것 같다.
이 이벤트가 무엇인지 찾아보니, 엑셈위키에 간단하게 설명이 나와 있다.
이벤트에 대한 설명은 아래부터....
\=================================================================================================================================
Truncate와 관련해서 자주 관찰되는 대기현상이 한가지 더 있는데 바로 [enq: RO - fast object reuse](http://wiki.ex-em.com/index.php?title=Enq:_RO_-_fast_object_reuse&action=edit) 이벤트나 **enq: RO - contention** 대기현상이다. Truncate나 Drop과 같이 객체가 사용하는 공간(세그먼트)을 삭제하는 작업은 CKPT 프로세스와 DBWR 프로세스에 의해 실제로 삭제가 이루어질 때까지 기다리게 되는데 그 동안 [enq: RO - fast object reuse](http://wiki.ex-em.com/index.php?title=Enq:_RO_-_fast_object_reuse&action=edit) 이벤트나 **enq: RO - contention** 이벤트를 대기하게 된다. RO 락은 오라클 10g 부터 객체 삭제 시 객체 정보를 삭제 후 재사용하는 작업을 동기화하는데 주로 사용되는 것으로 보이며, 불행히도 구체적이고 공식적으로 설명된 문서를 구하기가 어렵다. RO 락은 기본적으로 경합에 의한 성능저하 현상이 생길 소지는 없지만, 버그에 의한 성능 저하현상이 보고되고 있으므로 필요한 경우 메타링크 등을 통해서 자세한 정보를 찾아보아야 한다.

Wait Parameters

- P1 : Enqueue 정보

- P2 : 2
- P3 : 0

Wait Time
enqueue 대기이벤트와 동일하다. 최대 3초까지 기다린다. 만일 RO 락을 획득하기 못하면 획득할 때까지 대기한다.
\=================================================================================================================================
출처 : [엑셈위키](http://wiki.ex-em.com/index.php/Enq:_RO_-_contention)

<http://joang.tistory.com/toolbar/popup/abuseReport/?entryId=31>

#### '[아마추어... DB까다롭다](http://joang.tistory.com/category/%EC%95%84%EB%A7%88%EC%B6%94%EC%96%B4...%20DB%EA%B9%8C%EB%8B%A4%EB%A1%AD%EB%8B%A4)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [Partition Table의 Index Compress 하기](http://joang.tistory.com/entry/Partition-Table%EC%9D%98-Index-Compress-%ED%95%98%EA%B8%B0)  (0) | 2011.06.01 |
| [PARTITIONED INDEX의 종류 및 IU(INDEX UNUSABLE) 상태 정리](http://joang.tistory.com/entry/PARTITIONED-INDEX%EC%9D%98-%EC%A2%85%EB%A5%98-%EB%B0%8F-IUINDEX-UNUSABLE-%EC%83%81%ED%83%9C-%EC%A0%95%EB%A6%AC)  (0) | 2011.05.23 |
| [Enq: RO - contention](http://joang.tistory.com/entry/Enq-RO-contention)  (1) | 2011.04.20 |
| [Updating tables with Oracle 11g compression](http://joang.tistory.com/entry/Updating-tables-with-Oracle-11g-compression)  (1) | 2011.04.19 |
| [11gR2 new features](http://joang.tistory.com/entry/11gR2-new-features)  (1) | 2011.04.19 |
| [Oracle 11g Architecture with diagram & new features](http://joang.tistory.com/entry/Oracle-11g-Architecture-with-diagram-new-features)  (3) | 2011.04.19 |

Posted by 다솜여우

[enq ro contention](http://joang.tistory.com/tag/enq%20ro%20contention), [ex-am](http://joang.tistory.com/tag/ex-am), [fast object reuse truncate](http://joang.tistory.com/tag/fast%20object%20reuse%20truncate)
[트랙백 (0)](http://joang.tistory.com/31#tb) l [댓글 (1)](http://joang.tistory.com/31#rp)

[◀ 이전페이지](http://joang.tistory.com/32) [1](http://joang.tistory.com/50) ... [13](http://joang.tistory.com/37) [14](http://joang.tistory.com/36) [15](http://joang.tistory.com/35) [16](http://joang.tistory.com/32)  [18](http://joang.tistory.com/30) [19](http://joang.tistory.com/29) [20](http://joang.tistory.com/28) [21](http://joang.tistory.com/27) ... [35](http://joang.tistory.com/1) [다음페이지 ▶](http://joang.tistory.com/30)

![[1928CD514D2348E32BE7EE.jpg|156x245]]
**무지개를 찾아서**
ㄱ ㅕ ㅇ ㅜ ㄹ ㄴ ㅏ ㄱ ㅣ 다솜여우

### 카테고리

![[tab_top.gif|16x22]]
분류 전체보기 (35)
아마추어... 사랑의 삼단변화.. (1)
아마추어... 쉽지 않아서 매.. (1)
아마추어... 쉽지 않은 타인.. (2)
아마추어... DSLR어렵다 (3)
아마추러... 빅데이터 (1)
아마추어... DB까다롭다 (26)

[follow joang77 at http://twitter.com](http://twitter.com/joang77)

### 달력

«   2016/06   »

| 일   | 월   | 화   | 수   | 목   | 금   | 토   |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
|     |     |     | 1   | 2   | 3   | 4   |
| 5   | 6   | 7   | 8   | 9   | 10  | 11  |
| 12  | 13  | 14  | 15  | 16  | 17  | 18  |
| 19  | 20  | 21  | 22  | 23  | 24  | 25  |
| 26  | 27  | 28  | 29  | 30  |     |     |

### 링크

- [Find Rainbow.](http://joang.tistory.com/31http:)

- [take pictures of 구인사.](http://moooe.tistory.com/)
