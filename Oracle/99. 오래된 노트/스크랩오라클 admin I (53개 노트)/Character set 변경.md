---
source: http://ldcc.tistory.com/entry/Character-set-%EB%B3%80%EA%B2%BD
---
## [Character set 변경](http://ldcc.tistory.com/entry/Character-set-%EB%B3%80%EA%B2%BD)

2016.07.08 13:18

nls_characterset 확인

select \* from nls_database_parameters

where parameter='nls_characterset' or parameter='nls_language'

nls_characterset 변경

sqlplus '/as sysdba'

(db 종료 상태에서)

startup mount

alter system enable restricted session;

alter system set job_queue_processes=0;

alter system set aq_tm_processes=0;

alter database open;

(아래처럼 변경한다. character set 은 ko16mswin949 도 사용가능 하다.)

alter database character set ko16ksc5601;

(혹시 superset 이 틀리다는 오류가 나면 아래처럼 강제로 수정)

alter database character set internal_use ko16ksc5601;

(종료)

shutdown immediate;

startup

<http://ldcc.tistory.com/toolbar/popup/abuseReport/?entryId=151>

#### '[IT](http://ldcc.tistory.com/category/IT) > [Oracle](http://ldcc.tistory.com/category/IT/Oracle)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [Character set 변경](http://ldcc.tistory.com/entry/Character-set-%EB%B3%80%EA%B2%BD)  (0) | 2016.07.08 |
| [view recompile](http://ldcc.tistory.com/entry/view-recompile)  (0) | 2012.11.20 |
| [oracle monitoring](http://ldcc.tistory.com/entry/oracle-monitoring)  (1) | 2012.02.14 |
| [Grant 받은 권한을 조회하는 Query](http://ldcc.tistory.com/entry/Grant-%EB%B0%9B%EC%9D%80-%EA%B6%8C%ED%95%9C%EC%9D%84-%EC%A1%B0%ED%9A%8C%ED%95%98%EB%8A%94-Query)  (0) | 2012.01.13 |
| [오라클 홈디렉토리 변경](http://ldcc.tistory.com/entry/%EC%98%A4%EB%9D%BC%ED%81%B4-%ED%99%88%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC-%EB%B3%80%EA%B2%BD)  (0) | 2009.07.06 |
| [오라클 통계정보](http://ldcc.tistory.com/entry/%EC%98%A4%EB%9D%BC%ED%81%B4-%ED%86%B5%EA%B3%84%EC%A0%95%EB%B3%B4)  (0) | 2009.06.26 |

NAME
PASSWORD
HOMEPAGE

SECRET

 [2](http://ldcc.tistory.com/entry/view-recompile)[3](http://ldcc.tistory.com/entry/oracle-monitoring)[4](http://ldcc.tistory.com/entry/Grant-%EB%B0%9B%EC%9D%80-%EA%B6%8C%ED%95%9C%EC%9D%84-%EC%A1%B0%ED%9A%8C%ED%95%98%EB%8A%94-Query)[5](http://ldcc.tistory.com/entry/awr)[60](http://ldcc.tistory.com/entry/Oracle-DB-dictionary) [NEXT](http://ldcc.tistory.com/entry/view-recompile)

#### [+ Recent posts](http://ldcc.tistory.com/category)

-  [![[Evernote/스크랩오라클 admin I (53개 노트)/img/21CD3B3359776ED70FC045.png|218x210]] 부동산 투자 수익률, 거래 중..](http://ldcc.tistory.com/entry/%EB%B6%80%EB%8F%99%EC%82%B0-%ED%88%AC%EC%9E%90-%EC%88%98%EC%9D%B5%EB%A5%A0-%EA%B1%B0%EB%9E%98-%EC%A4%91-%EB%93%B1%EA%B8%B0-%EB%B3%80%EA%B2%BD-%EC%9E%84%EB%8C%80-%EA%B3%84%EC%95%BD-%EA%B4%80%EB%A6%AC-%EB%93%B1-%ED%95%9C%EB%B0%A9%EC%97%90-%ED%98%B8%EA%B0%B1%EB%85%B8%EB%85%B8)

-  [![[Evernote/스크랩오라클 admin I (53개 노트)/img/21040E335975D59C04531F.png|218x150]] 공무원연금 재직기간산정 및..](http://ldcc.tistory.com/entry/%EA%B3%B5%EB%AC%B4%EC%9B%90%EC%97%B0%EA%B8%88-%EC%9E%AC%EC%A7%81%EA%B8%B0%EA%B0%84%EC%82%B0%EC%A0%95-%EB%B0%8F-%EA%B8%B0%EC%97%AC%EA%B8%88-%EA%B8%B0%EC%A4%80-%EB%B0%8F-%ED%8F%89%EA%B7%A0%EC%86%8C%EB%93%9D%EC%9B%94%EC%95%A1-%EA%B3%84%EC%82%B0%EB%B2%95)
-  [![[Evernote/스크랩오라클 admin I (53개 노트)/img/261EEA335975CD8F256582.png|218x170]] 델(DELL) 해외 직구 제품 국내..](http://ldcc.tistory.com/entry/%EB%8D%B8DELL-%ED%95%B4%EC%99%B8-%EC%A7%81%EA%B5%AC-%EC%A0%9C%ED%92%88-%EA%B5%AD%EB%82%B4%EB%A1%9C-%EC%9B%8C%EB%9F%B0%ED%8B%B0-%EC%9D%B4%EC%A0%84-%EB%B0%A9%EB%B2%95)
-  [![[Evernote/스크랩오라클 admin I (53개 노트)/img/21AB0233597496F9075A7F.png|218x182]] 버스 도착시간 위치 실시간 확..](http://ldcc.tistory.com/entry/%EB%B2%84%EC%8A%A4-%EB%8F%84%EC%B0%A9%EC%8B%9C%EA%B0%84-%EC%9C%84%EC%B9%98-%EC%8B%A4%EC%8B%9C%EA%B0%84-%ED%99%95%EC%9D%B8-%EB%B0%A9%EB%B2%95-%EB%8B%A4%EC%9D%8C)

Powered by [Tistory](http://www.tistory.com/), Designed by [wallel](http://wallel.com/)
[Rss Feed](http://ldcc.tistory.com/rss) and [Twitter](https://www.twitter.com/), [Facebook](https://www.facebook.com/), [Youtube](https://www.youtube.com/), [Google+](https://plus.google.com/)
