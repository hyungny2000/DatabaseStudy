---
source: http://love482.com.ne.kr/oracle/HWM.html
---
# SQL Tuning에 필요한 Data Dictionary 와 Analyze명령

  **HWM(High Water Mark)**

|     |     |
| --- | --- |
| ☞ HWM(High Water Mark) 란? |     |
| ![[Evernote/북스터디오라클 관리 실무 (39개 노트)/img/unknown_filename.jpeg\|188x196]] | HWM이란 저장공간을 갖는 세그먼트 영역에서 사용한 적이 있는 block과 사용한 적이 없는 block의 경계점 |

▶ HWM은 증가하기만 한다.
▶ Truncate명령을 사용하면 header block위치로 돌아오게 된다.(0 으로 Set)
▶ DELETE명령을 사용하면 HWM은 변화가 없다.
▶ 5block씩 증가(초기 5block이 될 때까지는 1block씩 증가한다.)
▶ Table의 Full Scan량과 동일하다.
▶ USER_TABLES.AVG_SPACE의 기준이 된다.

|     |
| --- |
| ☞ 관련 Data Dictionary |
| ▶ USER_TABLES.BLOCKS<br>    HWM과 같은 값으로 단위는 block이다.<br>▶ USER_TABLES.EMPTY_BLOCKS<br>    할당된 블록중에서 HWM위에 미사용으로 남아있는 공간의 블록수.<br>▶USER_TABLES.AVG_SPACE<br>   한 블록당 평균 FREE SPACE SIZE.<br>   단위는 BYTE단위이다.<br>   Header Block을 제외한 HWM안에 있는 블록들에 대해서 평균을 구하므로 오차가 있을 가능성이 많다.<br>▶테이블 사이즈 계산<br>   테이블 사이즈 = (blocks + empty_block + 1)<br>       사용블럭 + 비어있는 블록 + segment head block |

<div class="joplin-table-wrapper"><table><tbody><tr><td><p>☞ TUNING 가이드</p></td></tr><tr><td><dl><dd>▶ 위에서 계산된 테이블사이즈가 세그먼트의 크기와 다르면 Analyze를 다시 해 주어야 한다.</dd><dd>&nbsp;&nbsp;&nbsp;&nbsp;여기서 USER_SEGMENTS.BLOCKS 이다.</dd><dd>▶ Empty_blocks가 Blocks에 비해 너무 크면 <a href="http://love482.com.ne.kr/oracle/segments.html" target="_blank">INITIAL_EXTENT</a>나 <a href="http://love482.com.ne.kr/oracle/segments.html" target="_blank">NEXT_EXTENT</a>를 줄여야 한다.</dd><dd>▶ 입력된 데이터의 건수에 비해 HWM가 너무 높다면 세그먼트의 재생성을 고려해야 한다.</dd><dd>&nbsp;&nbsp;&nbsp;&nbsp;이유는 실제 데이터의 건수는 작은데 비해 FULL SCAN시에 HWM까지 검색해 DISK I/O가 많아져 부하가 증가하게 된다.</dd><dd>▶ USER_TABLES.AVG_SPACE가 너무 크면 테이블을 재생성해야 함.</dd><dd>&nbsp;&nbsp;&nbsp;- PCT_USED와 PCT_FREE의 중간 이상</dd><dd><table><tbody><tr><td><ul><li>&nbsp;[db_block_size * (100 - <a href="http://love482.com.ne.kr/oracle/segments.html" target="_blank">PCT_USED</a> + <a href="http://love482.com.ne.kr/oracle/segments.html" target="_blank">PCT_FREE)</a> / 200 ]</li></ul></td></tr></tbody></table></dd></dl></td></tr></tbody></table></div>
