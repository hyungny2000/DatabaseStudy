---
source: http://energ.tistory.com/entry/Serial-Direct-Scan-%EA%B8%B0%EB%8A%A5-%EC%86%8C%EA%B0%9C
---
## [Serial Direct Scan 기능](http://energ.tistory.com/entry/Serial-Direct-Scan-%EA%B8%B0%EB%8A%A5-%EC%86%8C%EA%B0%9C)

2015.11.25 15:22

serial direct scan은 11g에 소개된 기능으로 대상 테이블을 size로 구분하여 이에 대해
SGA내의 buffer scan (기존 방식)을 사용할지, direct path read 방식으로 수행할 지를 자동으로 결정하는 기능입니다.
즉, Parallel query를 사용하지 않고 serial scan으로 수행되더라도 direct path 방식으로 수행할 수 있습니다.
유의할 부분은 direct path read는 dirty buffer의 checkpoint를 유발하니 OLTP에서는 유의해야 합니다.  

\_serial_direct_read parameter는 segment size와 parameter 설정값에 따라 다르게 동작합니다. 

|     |     |     |     |     |
| --- | --- | --- | --- | --- |
| \_serial_direct_read | Segment size |     |     |     |
| Small | Medium | Large | Very Large |
| TRUE | Direct Path Read | Direct Path Read | Direct Path Read | Direct Path Read |
| FALSE | Buffer Cache Read | Buffer Cache Read | Buffer Cache Read | Buffer Cache Read |
| AUTO | Buffer Cache Read | Object Stat 존재 시 Buffer Cache Read 수행<br>그외 비용 분석후 결정 | 비용 분석 후 결정 | Direct Path Read |

read 방식을 결정하는 segment size는 대상 object의 block 개수와 \_small_table_threshold, \_very_large_object_threshold parameter와 Buffer cache size에 의해 결정됩니다. 

|     |     |
| --- | --- |
| Segment Size | 정의  |
| Small | Segment Block < \_small_table_threshold |
| Medium | \_small_table_threshold < Segment blocks < Buffer cache의 10% 이하 |
| Large | Medium과 Very Large 사이 일 경우 |
| Very Large | Buffer cache \* (\_very_large_object_threshold/100) 보다 큰 경우 |

관련 Parameter 
\_small_table_threshold : lower threshold level of table size for direct reads. 
                            Default value : 20 (Buffer cache의 2%)

\_very_large_object_threshold :upper threshold level of object size for direct reads.
                                 Default Value : 500 (Buffer cache의 5배)

공감1
sns신고

|     |     |
| :---: | :--- |
|     | 친구들이 무엇을 좋아하는지 알아보려면 [가입하기](https://www.facebook.com/campaign/landing.php?campaign_id=137675572948107&partner_id=energ.tistory.com&placement=like_plugin&extra_1=http%3A%2F%2Fenerg.tistory.com%2Fentry%2FSerial-Direct-Scan-%25EA%25B8%25B0%25EB%258A%25A5-%25EC%2586%258C%25EA%25B0%259C&extra_2=KR) |

#### '[Oracle Database](http://energ.tistory.com/category/Oracle%20Database)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [Serial Direct Scan 기능](http://energ.tistory.com/entry/Serial-Direct-Scan-%EA%B8%B0%EB%8A%A5-%EC%86%8C%EA%B0%9C?category=241642)  (0) | 2015.11.25 |
| [Oracle 12.1 이후 부터 RAW device에 대한 direct 사용이 de-support 됩니다.](http://energ.tistory.com/entry/Oracle-121-%EC%9D%B4%ED%9B%84-%EB%B6%80%ED%84%B0-RAW-device%EC%97%90-%EB%8C%80%ED%95%9C-direct-%EC%82%AC%EC%9A%A9%EC%9D%B4-desupport-%EB%90%A9%EB%8B%88%EB%8B%A4?category=241642)  (0) | 2015.11.24 |
| [PQ 수행작업 trace 걸기](http://energ.tistory.com/entry/PQ-%EC%88%98%ED%96%89%EC%9E%91%EC%97%85-trace-%EA%B1%B8%EA%B8%B0?category=241642)  (0) | 2014.11.20 |
| [ORACLE 과거 통계정보 restore 하기.](http://energ.tistory.com/entry/ORACLE-%EA%B3%BC%EA%B1%B0-%ED%86%B5%EA%B3%84%EC%A0%95%EB%B3%B4-restore-%ED%95%98%EA%B8%B0?category=241642)  (0) | 2014.11.06 |
| [ASM은 dd 명령 지원안함](http://energ.tistory.com/entry/ASM%EC%9D%80-dd?category=241642)  (0) | 2013.12.12 |
| [Oracle 11g의 새로운 diag tool, The SQL Test Case Builder](http://energ.tistory.com/entry/The-SQL-Test-Case-Builder?category=241642)  (0) | 2013.11.14 |

NAME
PASSWORD
HOMEPAGE

SECRET

 [2](http://energ.tistory.com/entry/Oracle-121-%EC%9D%B4%ED%9B%84-%EB%B6%80%ED%84%B0-RAW-device%EC%97%90-%EB%8C%80%ED%95%9C-direct-%EC%82%AC%EC%9A%A9%EC%9D%B4-desupport-%EB%90%A9%EB%8B%88%EB%8B%A4)[3](http://energ.tistory.com/entry/DataPump%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EA%B0%84%EB%8B%A8%ED%95%9C-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-Sample)[4](http://energ.tistory.com/entry/SQL-Developer-41%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%B4-Excel-data%EB%A5%BC-Oracle-database%EB%A1%9C-%EB%84%A3%EA%B8%B0)[5](http://energ.tistory.com/entry/SQL-Developer-41%EC%9D%98-instance-monitoring-%EA%B8%B0%EB%8A%A5)[244](http://energ.tistory.com/entry/LMT-Tablespace-%EB%A7%8C%EB%93%A4%EB%95%8C-uniform-%EC%93%B0%EC%84%B8%EC%9A%94-%EC%95%84%EB%8B%88%EB%A9%B4-system-managed-%EB%B0%A9%EC%8B%9D) [NEXT](http://energ.tistory.com/entry/Oracle-121-%EC%9D%B4%ED%9B%84-%EB%B6%80%ED%84%B0-RAW-device%EC%97%90-%EB%8C%80%ED%95%9C-direct-%EC%82%AC%EC%9A%A9%EC%9D%B4-desupport-%EB%90%A9%EB%8B%88%EB%8B%A4)

#### [+ Recent posts](http://energ.tistory.com/category)

- [Serial Direct Scan 기능](http://energ.tistory.com/entry/Serial-Direct-Scan-%EA%B8%B0%EB%8A%A5-%EC%86%8C%EA%B0%9C)

- [Oracle 12.1 이후 부터 RAW de..](http://energ.tistory.com/entry/Oracle-121-%EC%9D%B4%ED%9B%84-%EB%B6%80%ED%84%B0-RAW-device%EC%97%90-%EB%8C%80%ED%95%9C-direct-%EC%82%AC%EC%9A%A9%EC%9D%B4-desupport-%EB%90%A9%EB%8B%88%EB%8B%A4)
- [DataPump를 이용한 간단한 마..](http://energ.tistory.com/entry/DataPump%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EA%B0%84%EB%8B%A8%ED%95%9C-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-Sample)
- [SQL Developer 4.1을 이용해 E..](http://energ.tistory.com/entry/SQL-Developer-41%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%B4-Excel-data%EB%A5%BC-Oracle-database%EB%A1%9C-%EB%84%A3%EA%B8%B0)

Powered by [Tistory](http://www.tistory.com/), Designed by [wallel](http://wallel.com/)
[Rss Feed](http://energ.tistory.com/rss) and [Twitter](https://www.twitter.com/), [Facebook](https://www.facebook.com/), [Youtube](https://www.youtube.com/), [Google+](https://plus.google.com/)
