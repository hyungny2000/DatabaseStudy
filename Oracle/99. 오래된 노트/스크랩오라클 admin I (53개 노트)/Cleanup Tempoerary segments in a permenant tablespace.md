---
source: https://openlsw.wordpress.com/tag/temporary/
---
# [DROP_SEGMENTS](https://openlsw.wordpress.com/2013/03/04/drop_segments/)

CTAS 작업이 중단 되면, 생성 중이던 TEMPORARY SEGMENT 는 삭제 된다.
그런데 ORA-1555 등의 오류와 함께 비정상 중단 될 경우 TEMPORARY SEGMENT 가 삭제되지 않는 경우가 있다.
이때 아래와 같이 해당 테이블스페이스의 TS# + 1 값을 인자로 제공 하여 DROP_SEGMENTS 이벤트를 통해 TEMPORARY SEGMENT 를 삭제할 수 있다.

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19 | SQL> SELECT OWNER, SEGMENT_NAME, SEGMENT_TYPE, TABLESPACE_NAME FROM DBA_SEGMENTS WHERE SEGMENT_TYPE = 'TEMPORARY';<br><br>OWNER      SEGMENT_NAME  SEGMENT_TYPE  TABLESPACE_NAME<br>\---------- ------------- ------------- ---------------<br>SYSTEM     997.1976835   TEMPORARY     USERS<br><br>SQL> SELECT TS# FROM V$TABLESPACE WHERE NAME \= 'USERS';<br><br>       TS#<br>\----------<br>        79<br><br>SQL> ALTER SESSION SET EVENTS 'IMMEDIATE TRACE NAME DROP_SEGMENTS LEVEL 80';<br><br>Session altered.<br><br>SQL> SELECT OWNER, SEGMENT_NAME, SEGMENT_TYPE, TABLESPACE_NAME FROM DBA_SEGMENTS WHERE SEGMENT_TYPE = 'TEMPORARY';<br><br>no rows selected |

참고 : <http://oracleappstechnology.blogspot.kr/2008/05/force-cleanup-of-temporary-segments.html>
