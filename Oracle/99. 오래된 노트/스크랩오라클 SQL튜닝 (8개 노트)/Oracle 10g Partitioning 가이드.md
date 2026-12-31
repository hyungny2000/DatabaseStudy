---
source: http://scidb.tistory.com/entry/Oracle-10g-Partitioning-%EA%B0%80%EC%9D%B4%EB%93%9C
---
## [Oracle 10g Partitioning 가이드](http://scidb.tistory.com/entry/Oracle-10g-Partitioning-%EA%B0%80%EC%9D%B4%EB%93%9C)

[Oracle/Partition](http://scidb.tistory.com/category/Oracle/Partition) 2009.08.05 21:32

아래는 약 3년전에 고객사 DBA 와 필자의 대화내용 이다.
물론 내용은 오라클 파티션 가이드 이다.
**파티션 가이드? 구글에 있잖아!**

DBA : Oracle 10g 기준으로 파티션 가이드를 하나 만들어 주세요.
필자 : 그런것은 구글에서 "파티션 가이드" 혹은 "Partiton 가이드" 로 검색을 하면 주루룩 하고 나올겁니다.
DBA : 제가 검색을 다 해보았지만 그런 것은 없었습니다.
필자 : 그럴리가요?
DBA : 파티션관련 자료는 많이 있지만 문제는 그 문서들이 파티션의 종류와 특성만을 설명하고 있다는 것입니다.
         파티션의 종류와 특징, 파티션 키의 선정, 인덱스 문제(Local, Global, Prefix ..등등 ) 은 왠만한
         개발자들도 알고 있습니다. 따라서 이런 문서는 개발팀에게 배포할 성격의 것은 아닙니다.
필자 : 그렇다면 하나의 테이블이 있을때 그 테이블을 파티션을 적용할것인지 아닌지 판단하는 로직을 원하시는 건가요?
DBA : 그렇습니다. 파티션을 적용할것인지 말것인지의 로직과 적용한다면 어떤 파티션을 적용할것인지 에 대한
         명쾌한 로드맵 같은것이 있으면 좋겠습니다.

**이상하네? 가이드가 없네?**
그 DBA 의 말이 일리가 있었다. 3년전 구글에서 조회 해보니 파티션 종류별 특성과 설명 뿐이었다. 이것은 놀라운 결과이다. 무수한 프로젝트에서 파티션을 적용해왔을 터
그런데 가이드가 없다니...
**우리가 원하는 것은  "테이블을 어떠한 기준으로 무슨 종류의 파티션을 적용하느냐" 이다.**
문제는 "각테이블을 어떤 기준으로 파티션을 적용하며 파티션의 종류는 무엇으로 할것인가?" 이다.  그런데 최근에 다시 파티션 가이드에 대해 구글에서 조회해본 결과 이런 성격의 자료가  전혀 없다. 물론 영문검색을 하면 오라클 메뉴얼이 나오긴 한다. 오라클 메뉴얼에도 명확한 기준은 없다. 또한 고객들이 원하는 것은 한글로된 문서이다.
**가이드를 작성하는 방법
**일반적으로 가이드라고 하는것은 아래와 같은 조건을 충족 해야한다.

1\. 구체적인 표현으로 작성해야 한다. 모호한 표현은 가이드가 될수 없다. 더욱 모호해질 뿐이기 때문이다.
2\. 판단 기준이 명확해야 한다. 이것은 분기로직이 있으면 더욱 명확해진다.
3\. "10 중 8, 9" 라는 말이 있다. 이말은 예외적인 경우가 아니라면 가이드 대로 하는것이 항상 옳아야 한다는 것이다.
4\. 분량이 작아야 한다. 가이드란 도로의 로드맵(이정표)라고 할수 있다.  가이드가 100~200 페이지 정도 된다면 이정표라고 할수 없을 것이다. 그것은 메뉴얼에 가깝다.

위의 방법대로 Oracle 10g 파티션 가이드를 작성해보면 다음과 같이 한장으로 요약 할수 있다.

![[4a797a5438305.jpeg|700]]
위의 로드맵을 한글로 표현하면 다음과 같다.
![[4a797a6911fb2.jpeg|700]]
이상으로 2장짜리 Oracle 10g 파티션 가이드를 만들어 보았다. 한글로된 가이드를 필자가 작성하였고 그것을 보고 한 지인이 즉석에서 로드맵을 작성한 것 인데 필자가 그 로드맵의 일부분을 알기쉽게 수정한것이다.
아래는 이 가이드를 정리한 pdf 문서이다.
이 문서에는 추가적으로 파티션 적용시의 주의사항 까지 덤으로 있으니 반드시 다운 받아서 읽어 보기 바란다.
물론 문서를 배포시 출처를 밝히는 것은 기본이고 매너의 문제이다.
 [![[Evernote/스크랩오라클 SQL튜닝 (8개 노트)/img/pdf.gif|16x16]] Oracle_10g_Partition_적용_가이드.pdf](http://scidb.tistory.com/attachment/cfile3.uf@12253C264A7975B6587A72.pdf)

Oracle 10g Partition 적용가이드

편집후기 :
가이드를 작성 하고 보니 한가지가 위에서 언급한 가이드를 작성하는 방법1 에 위배된다.  대용량 혹은 소용량 테이블이 그것인데 이 용어는 필자로 서도 어쩔수 없다. 테이블의 용량이 어디서 부터 대용량이고 어디서 부터 소용량인지 구분하는 기준은 존재하지 않기 때문이다.
한가지 화두가 있는데 물리 모델링시에 모델러가 파티셔닝을 해야할까? 아니면 이것을 모델링의 개념이 아닌 튜닝의 개념으로 보아서 튜너 혹은 DBA 가 해야할까? 여러분은 어떻게 생각 하는가?

공감8
sns신고
[저작자표시비영리동일조건](http://creativecommons.org/licenses/by-nc-sa/4.0/deed.ko)

- [[#|카카오스토리]]

- [[#|트위터]]
- [[#|페이스북]]

#### '[Oracle](http://scidb.tistory.com/category/Oracle) > [Partition](http://scidb.tistory.com/category/Oracle/Partition)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [오라클 Upgrade 후에 파티션을 만들 수 없어요](http://scidb.tistory.com/entry/%EC%98%A4%EB%9D%BC%ED%81%B4-Upgrade-%ED%9B%84%EC%97%90-%ED%8C%8C%ED%8B%B0%EC%85%98%EC%9D%84-%EB%A7%8C%EB%93%A4-%EC%88%98-%EC%97%86%EC%96%B4%EC%9A%94?category=255939)  (0) | 2011.03.15 |
| [Oracle 10g Partitioning 가이드](http://scidb.tistory.com/entry/Oracle-10g-Partitioning-%EA%B0%80%EC%9D%B4%EB%93%9C?category=255939)  (12) | 2009.08.05 |

Posted by extremedb
[composite partition](http://scidb.tistory.com/tag/composite%20partition), [hash partition](http://scidb.tistory.com/tag/hash%20partition), [list partition](http://scidb.tistory.com/tag/list%20partition), [Oracle](http://scidb.tistory.com/tag/Oracle), [ORACLE 10g 파티션](http://scidb.tistory.com/tag/ORACLE%2010g%20%ED%8C%8C%ED%8B%B0%EC%85%98), [partition](http://scidb.tistory.com/tag/partition), [PARTITION GUIDE](http://scidb.tistory.com/tag/PARTITION%20GUIDE), [PARTITION 가이드](http://scidb.tistory.com/tag/PARTITION%20%EA%B0%80%EC%9D%B4%EB%93%9C), [Range Partition](http://scidb.tistory.com/tag/Range%20Partition), [오라클](http://scidb.tistory.com/tag/%EC%98%A4%EB%9D%BC%ED%81%B4), [파티션](http://scidb.tistory.com/tag/%ED%8C%8C%ED%8B%B0%EC%85%98), [파티션 가이드](http://scidb.tistory.com/tag/%ED%8C%8C%ED%8B%B0%EC%85%98%20%EA%B0%80%EC%9D%B4%EB%93%9C), [파티션 테이블](http://scidb.tistory.com/tag/%ED%8C%8C%ED%8B%B0%EC%85%98%20%ED%85%8C%EC%9D%B4%EB%B8%94)
[트랙백 9개](http://scidb.tistory.com/entry/Oracle-10g-Partitioning-%EA%B0%80%EC%9D%B4%EB%93%9C#tb), [댓글 12개가 달렸습니다](http://scidb.tistory.com/entry/Oracle-10g-Partitioning-%EA%B0%80%EC%9D%B4%EB%93%9C#rp)

-   **![[favicon.ico|16x16]] ![[index.gif|16x16]] [extremedb](http://scidb.tistory.com/)** 2009.08.06 10:41 [신고](http://scidb.tistory.com/toolbar/popup/abuseReport/?entryId=76&commentId=2482970)    <http://scidb.tistory.com/76#comment2482970>  <http://scidb.tistory.com/entry/Oracle-10g-Partitioning-%EA%B0%80%EC%9D%B4%EB%93%9C#>
	
	ㅎㅎ 제 이름이 그렇게 연결되나요?
	도사라니요 당치도 않습니다.
	그저 오라클을 더많이 알기 위해 노력하는 사람 이지요.
	

-   **![[favicon.ico|16x16]] ![[index.gif|16x16]] [extremedb](http://scidb.tistory.com/)** 2009.08.06 12:54 [신고](http://scidb.tistory.com/toolbar/popup/abuseReport/?entryId=76&commentId=2484589)    <http://scidb.tistory.com/76#comment2484589>  <http://scidb.tistory.com/entry/Oracle-10g-Partitioning-%EA%B0%80%EC%9D%B4%EB%93%9C#>
	
	제 생각도 마찬가지 입니다.
	이유는 데이터의 성격을 제일 잘아는 사람들이 모델러 이기 때문입니다. 파티션을 적용하려면 데이터의 성격을 잘알아야 하지요.
	개발 프로젝트시에 모델러들이 다빠져나가고 나면 새로들어온 튜너나 DBA, 개발자 의 경우 데이터의 성격을 잘알지 못하기 때문에 파티션을 적용하기 어렵죠. 따라서 최소한 모델러들이 물리 ERD 에 반영을 해놓거나 아니면 따로 목록이라도 만들어서 DBA 나 튜너에게 인수인계를 한다면 데이터를 재분석하는일 등은 없어질 것 입니다.
	

-   **![[favicon.ico|16x16]] ![[index.gif|16x16]] [extremedb](http://scidb.tistory.com/)** 2009.09.30 16:41 [신고](http://scidb.tistory.com/toolbar/popup/abuseReport/?entryId=76&commentId=2979372)    <http://scidb.tistory.com/76#comment2979372>  <http://scidb.tistory.com/entry/Oracle-10g-Partitioning-%EA%B0%80%EC%9D%B4%EB%93%9C#>
	
	오랜만입니다.
	잘 지내시죠?
	

-   **![[favicon.ico|16x16]] ![[index.gif|16x16]] [extremedb](http://scidb.tistory.com/)** 2010.01.06 19:20 [신고](http://scidb.tistory.com/toolbar/popup/abuseReport/?entryId=76&commentId=3506874)    <http://scidb.tistory.com/76#comment3506874>  <http://scidb.tistory.com/entry/Oracle-10g-Partitioning-%EA%B0%80%EC%9D%B4%EB%93%9C#>
	
	반갑습니다.
	말씀 하신것 처럼 튜너와 모델러가 같이 작업을 한다면 최적이죠.
	그리고 가이드가 도움이 되었다니 다행입니다.
	새해 복많이 받으세요.
	

-   **![[favicon.ico|16x16]] ![[index.gif|16x16]] [extremedb](http://scidb.tistory.com/)** 2010.07.14 11:12 [신고](http://scidb.tistory.com/toolbar/popup/abuseReport/?entryId=76&commentId=4712315)    <http://scidb.tistory.com/76#comment4712315>  <http://scidb.tistory.com/entry/Oracle-10g-Partitioning-%EA%B0%80%EC%9D%B4%EB%93%9C#>
	
	오랜만 입니다.
	답변을 드리겠습니다.
	1.동일블럭 동시처리는 대량 Transaction에 대한 DML 경합도 해당이 되지만 select 도 해당됩니다. 가령 GC bufffer busy 나 buffer busy wait은 dml 과 select문을 가리지 않고 발생합니다.
	문제는 정량적으로 판단하여 Hash 파티션을 할것인지 말것인지 판단하는 것은 매우 어렵다는 것입니다.
	"GC bufffer busy 나 buffer busy wait등이 초당 몇번 발생하면 hash 파티션을 해야하나?"는 기준은 없다는 것입니다.
	하지만 rough 한 기준은 만들수 있습니다. SQL의 ELAPSTIME 시간 기준으로 1/3(33%)의 시간 이상을 GC bufffer busy 나 buffer busy wait EVENT 때문에 대기하고 있다면 문제가 있다고 보아도 무방합니다. 즉 수행시간중 1/3 이 HOT block 문제로 대기한다면 해결해 주어야 합니다. 물론 실시간 동시처리가 많은 테이블에 한 합니다. 이 정보는 AWR 이나 ADDM 에서 확인가능 합니다.
	2\. 물리모델 단계에서 예상은 할 수 있지만 결론을 내릴수는 없다고 봅니다. 말씀하신 '거래로그'와 같이 대량의 Transaction은 뻔한것 이므로 Hash 파티션을 무조건 하여도 될것 같지만 문제는 Hash 파티션의 갯수를 몇개로 할것이냐 입니다. 4개로 쪼갤 것인지 아니면 8개로 쪼갤것인지? 아니면 265개? .....정확한 것은 테스트를 하여서 Wait Event가 줄어드는 양을 보고 결정하는 수 밖에 없다고 보여집니다. 아쉽네요.
	

		**[replica breitling](http://www.perfectreplicawatch.co.uk/replica-breitling-c-142.html)** 2011.08.06 16:36 [신고](http://scidb.tistory.com/toolbar/popup/abuseReport/?entryId=76&commentId=7462189)      <http://scidb.tistory.com/76#comment7462189>  <http://scidb.tistory.com/entry/Oracle-10g-Partitioning-%EA%B0%80%EC%9D%B4%EB%93%9C#>  <http://scidb.tistory.com/entry/Oracle-10g-Partitioning-%EA%B0%80%EC%9D%B4%EB%93%9C#>
	
	넓은 아량으로 배포까지 해주시니 학습에 많은 도움이 될꺼 같습니다.
	
		**f0081** 2014.05.26 22:04 [신고](http://scidb.tistory.com/toolbar/popup/abuseReport/?entryId=76&commentId=10787682)      <http://scidb.tistory.com/76#comment10787682>  <http://scidb.tistory.com/entry/Oracle-10g-Partitioning-%EA%B0%80%EC%9D%B4%EB%93%9C#>  <http://scidb.tistory.com/entry/Oracle-10g-Partitioning-%EA%B0%80%EC%9D%B4%EB%93%9C#>
	
	얼마전에 검색하다가 우연히 이 사이트를 알게되었는데, 많은 공부가 되고 있습니다. 가려운곳을 정확히 짚어주시니 감사할 따름입니다.
	

Name

Password

Homepage

비밀글
