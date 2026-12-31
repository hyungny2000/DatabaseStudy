---
source: http://gent.tistory.com/42
---
## [오라클/SQL](http://gent.tistory.com/category/%EC%98%A4%EB%9D%BC%ED%81%B4/SQL)

### [Oracle|오라클 피봇(Pivot)을 이용하여 행(Row)을 열(Column)로 바꾸기](http://gent.tistory.com/42)

2014.12.26 14:58

**오라클 11g**부터 pivot 기능을 제공합니다. 

기존 이하버전에서는 decode를 이용하여 로우를 컬럼으로 변경하는 작업을 하였습니다. 

pivot 기능을 이용하면 decode의 복잡하고 비직관적인 코드를 조금 더 직관적으로 작성할 수 있습니다.

아쉬운 접은 pivot 기능을 사용하더라도 **pivot****을 할 컬럼을 미리 정의를 해 놓아야** 한다는 점이다.

상황에 맞게 pivot를 사용할지 decode를 사용할지 결정해서 사용하면 될꺼 같습니다.

**아래는 예저는 Pivot을 이용하여 2014년1월부터 12월까지 월별 요일건수 산출하는 쿼리입니다.**

![[24775D35549CEAD7219A0F.png|569]]

**\[PIVOT을 이용한 예제\]**

_\--가상테이블(2014년 모든일자)_

WITH **TEMP_TABLE** AS (

SELECT (TO_DATE('20140101','YYYYMMDD') + LEVEL-1) DTE

   FROM DUAL

    CONNECT BY LEVEL-1 <= TO_DATE('20141231','YYYYMMDD') - TO_DATE('20140101','YYYYMMDD')

)

_\--월별 요일건수 (PIVOT 이용)_

SELECT \*

   FROM (

  SELECT to_char(DTE,'MM') || '월' MON

              , decode(to_char(DTE,'D'),'1','일','2','월','3','화','4','수','5','목','6','금','7','토') WEEK

              , DTE

     FROM **TEMP_TABLE**

              )

PIVOT

(

COUNT(DTE)

FOR WEEK IN ('일','월','화','수','목','금','토')

)

    ORDER BY MON

![[2109A83D549CEB5E317B48.png|670]]

**\[DECODE를 이용한 쿼리\]**

_\--가상테이블(2014년 모든일자)_

WITH **TEMP_TABLE** AS (

SELECT (TO_DATE('20140101','YYYYMMDD') + LEVEL-1) DTE

FROM DUAL

 CONNECT BY LEVEL-1 <= TO_DATE('20141231','YYYYMMDD') - TO_DATE('20140101','YYYYMMDD')

)

   _--__월별 요일건수 (DECODE 이용)_

   SELECT to_char(DTE,'MM') || '월' MON

, sum(decode(to_char(DTE,'D'),'1',1,0)) "일"

, sum(decode(to_char(DTE,'D'),'2',1,0)) "월"

, sum(decode(to_char(DTE,'D'),'3',1,0)) "화"

, sum(decode(to_char(DTE,'D'),'4',1,0)) "수"

, sum(decode(to_char(DTE,'D'),'5',1,0)) "목"

, sum(decode(to_char(DTE,'D'),'6',1,0)) "금"

, sum(decode(to_char(DTE,'D'),'7',1,0)) "토"

      FROM **TEMP_TABLE**

   GROUP BY to_char(DTE,'MM')

    ORDER BY MON

![[22447444549CEC5B02F910.png|670]]

[공감6 공감하기](http://gent.tistory.com/like/?uid=784847_42&sc=401%2CblogId_784847&url=http%3A%2F%2Fgent.tistory.com%2F42&published=1419573538#none) [베스트공감 >](http://like.daum.net/best/daily)

<http://creativecommons.org/licenses/by/4.0/deed.ko>
<http://gent.tistory.com/toolbar/popup/abuseReport/?entryId=42>

#### '[오라클](http://gent.tistory.com/category/%EC%98%A4%EB%9D%BC%ED%81%B4) > [SQL](http://gent.tistory.com/category/%EC%98%A4%EB%9D%BC%ED%81%B4/SQL)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [Oracle\|오라클 ROLLUP 합계, 소계 구하기 (GROUP BY)](http://gent.tistory.com/57)  (0) | 2015.03.22 |
| [Oracle\|오라클 여러개(다중) LIKE 검색 방법 (REGEXP_LIKE 함수)](http://gent.tistory.com/51)  (0) | 2015.01.16 |
| [Oracle\|오라클 숫자를 문자로 변환 시 소수점 처리 (TO_CHAR, FM)](http://gent.tistory.com/49)  (0) | 2015.01.14 |
| [Oracle\|오라클 PL/SQL에서 자바(Java) 클래스(Class), 함수 실행 방법](http://gent.tistory.com/47)  (2) | 2015.01.09 |
| [Oracle\|오라클 숫자 체크 방법 (IS_NUMBER, IS_NUMERIC)](http://gent.tistory.com/46)  (0) | 2015.01.07 |
| [Oracle\|오라클 피봇(Pivot)을 이용하여 행(Row)을 열(Column)로 바꾸기](http://gent.tistory.com/42)  (0) | 2014.12.26 |
| [Oracle\|오라클 동적쿼리(Dynamic SQL) 사용법 (텍스트 쿼리)](http://gent.tistory.com/39)  (0) | 2014.12.18 |
| [Oracle\|오라클 INSTR 문자열의 뒤(마지막)에서 부터 문자 찾기 (right to left, last)](http://gent.tistory.com/22)  (0) | 2014.11.17 |
| [Oracle\|오라클 IN 파라미터(parameter)에 값(value)을 여러개(muti) 동적 할당하기](http://gent.tistory.com/16)  (0) | 2014.10.30 |
| [Oracle\|오라클 여러 행(ROW)을 하나의 컬럼(COLUMN)으로 합치기 (WM_CONCAT)](http://gent.tistory.com/15)  (3) | 2014.10.30 |
| [Oracle\|오라클 실수로 지운 데이터 복구 쿼리 (TIMESTAMP)](http://gent.tistory.com/14)  (4) | 2014.10.29 |

_tag :_ <http://gent.tistory.com/42>[Oracle](http://gent.tistory.com/tag/Oracle), [Pivot](http://gent.tistory.com/tag/Pivot), [query](http://gent.tistory.com/tag/query), [SQL](http://gent.tistory.com/tag/SQL), [바꾸기](http://gent.tistory.com/tag/%EB%B0%94%EA%BE%B8%EA%B8%B0), [열](http://gent.tistory.com/tag/%EC%97%B4), [오라클](http://gent.tistory.com/tag/%EC%98%A4%EB%9D%BC%ED%81%B4), [컬럼](http://gent.tistory.com/tag/%EC%BB%AC%EB%9F%BC), [쿼리](http://gent.tistory.com/tag/%EC%BF%BC%EB%A6%AC), [피버스케이팅](http://gent.tistory.com/tag/%ED%94%BC%EB%B2%84%EC%8A%A4%EC%BC%80%EC%9D%B4%ED%8C%85), [피봇](http://gent.tistory.com/tag/%ED%94%BC%EB%B4%87)

[댓글 0개](http://gent.tistory.com/42#) [트랙백 0건](http://gent.tistory.com/42#)
