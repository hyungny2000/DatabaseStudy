---
source: http://www.exemwiki.com/?p=3209
---
검색내용
[기술자료 >](http://www.exemwiki.com/?cat=3) V$SQL BIND CAPTURE

<div class="joplin-table-wrapper"><table summary="목차" style="padding:0px;font-size:100%;font-style:inherit;font-variant:inherit;border:0px;margin:0px 0px 1.5em;outline:0px;font-weight:inherit;vertical-align:baseline;width:100%;border-collapse:separate;border-spacing:0px;margin-bottom:20px;font-family:NanumBarunGothic;"><tbody style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;"><tr style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;"><td style="font-size:100%;font-style:inherit;margin:0px;outline:0px;vertical-align:baseline;font-weight:normal;text-align:left;border:1px solid rgb(238, 238, 238);padding:10px;font-family:NanumBarunGothic;"><div style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;"><h2 style="vertical-align:baseline;border:0px;font-style:inherit;margin:0px;outline:0px;padding:0px;clear:both;font-size:20px;line-height:28px;margin-bottom:10px;margin-top:40px;font-family:NanumBarunGothic;">목차</h2></div><ul style="border:0px;font-size:100%;font-style:inherit;margin:0px 0px 1.5em 3em;outline:0px;padding:0px;vertical-align:baseline;list-style:disc;margin-bottom:20px;font-family:NanumBarunGothic;"><ul style="padding:0px;border:0px;font-style:inherit;margin:0px 0px 1.5em 3em;outline:0px;font-size:100%;vertical-align:baseline;list-style:disc;margin-left:1.5em;margin-bottom:20px;font-family:NanumBarunGothic;"><li style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;"><a href="http://www.exemwiki.com/?p=3209#.EA.B0.9C.EC.9A.94" style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;color:rgb(17, 123, 184);text-decoration:none;font-family:NanumBarunGothic;"><span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">1.1</span> <span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">개요</span></a></li><li style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;"><a href="http://www.exemwiki.com/?p=3209#.EC.A7.80.EC.9B.90" style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;color:rgb(17, 123, 184);text-decoration:none;font-family:NanumBarunGothic;"><span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">1.2</span> <span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">지원</span></a></li><li style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;"><a href="http://www.exemwiki.com/?p=3209#.EC.BB.AC.EB.9F.BC" style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;color:rgb(17, 123, 184);text-decoration:none;font-family:NanumBarunGothic;"><span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">1.3</span> <span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">컬럼</span></a></li></ul><ul style="padding:0px;border:0px;font-style:inherit;margin:0px 0px 1.5em 3em;outline:0px;font-size:100%;vertical-align:baseline;list-style:disc;margin-left:1.5em;margin-bottom:20px;font-family:NanumBarunGothic;"><li style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;"><a href="http://www.exemwiki.com/?p=3209#Bind_Capture.EA.B0.80_.EC.9D.B4.EB.A3.A8.EC.96.B4.EC.A7.80.EB.8A.94_.EC.8B.9C.EC.A0.90" style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;color:rgb(17, 123, 184);text-decoration:none;font-family:NanumBarunGothic;"><span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">2.1</span> <span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">Bind Capture가 이루어지는 시점</span></a></li><li style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;"><a href="http://www.exemwiki.com/?p=3209#Bind_.EA.B0.92_.EC.95.8C.EC.95.84.EB.82.B4.EA.B8.B0" style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;color:rgb(17, 123, 184);text-decoration:none;font-family:NanumBarunGothic;"><span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">2.2</span> <span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">Bind 값 알아내기</span></a></li><li style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;"><a href="http://www.exemwiki.com/?p=3209#Bind_.EA.B0.92.EC.9D.98_.EC.9D.B4.EB.A0.A5" style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;color:rgb(17, 123, 184);text-decoration:none;font-family:NanumBarunGothic;"><span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">2.3</span> <span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">Bind 값의 이력</span></a></li></ul><li style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;"><a href="http://www.exemwiki.com/?p=3209#.EC.98.88.EC.A0.9C" style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;color:rgb(17, 123, 184);text-decoration:none;font-family:NanumBarunGothic;"><span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">3</span> <span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">예제</span></a></li><li style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;"><a href="http://www.exemwiki.com/?p=3209#.EA.B4.80.EB.A0.A8_.EC.A0.95.EB.B3.B4" style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;color:rgb(17, 123, 184);text-decoration:none;font-family:NanumBarunGothic;"><span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">4</span> <span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">관련 정보</span></a></li><li style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;"><a href="http://www.exemwiki.com/?p=3209#.EC.99.B8.EB.B6.80_.EC.B0.B8.EC.A1.B0" style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;color:rgb(17, 123, 184);text-decoration:none;font-family:NanumBarunGothic;"><span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">5</span> <span style="border:0px;font-size:100%;font-style:inherit;margin:0px;outline:0px;padding:0px;vertical-align:baseline;font-family:NanumBarunGothic;">외부 참조</span></a></li></ul></td></tr></tbody></table></div>

## 기본 정보

### 개요

**V$SQL_BIND_CAPTURE** 뷰는 SQL 커서에서 **Bind Variable**이 사용된 경우 해당 **Bind Variable**의 이름과 유형, 값 등을 캡쳐한 정보를 제공한다.

### 지원

10g 이상

### 컬럼

|     |     |     |
| :--- | :--- | :--- |
| **이름** | **유형** | **설명** |
| **ADDRESS** | 8)  | **Parent Cursor**의 Address |
| **HASH_VALUE** | NUMBER | **Parent Cursor**의 Hash Value. |
| **SQL_ID** | VARCHAR2(13) | Unique SQL ID. **V$SQL**의 SQL_ID 컬럼과 조인 가능하다. |
| **CHILD_ADDRESS** | 8)  | **Child Cursor**의 Address |
| **CHILD_NUMBER** | NUMBER | **Child Cursor**의 번호. |
| **NAME** | VARCHAR2(30) | **Bind Variable**의 이름. 예: :name |
| **POSITION** | NUMBER | SQL 문장에서 **Bind Variable**의 위치. 1부터 시작한다. |
| **DUP_POSITION** | NUMBER | **Bind Variable**의 이름이 중복되는 경우 최초 **Bind Variable**의 위치를 가리킨다. |
| **DATATYPE** | NUMBER | **Bind Variable**의 데이터 유형. 오라클 내부적으로 사용되는 숫자값이다. |
| **DATATYPE_STRING** | VARCHAR2(15) | **Bind Variable**의 데이터 유형에 대한 인식 가능한 이름. 예:NUMBER, VARCHAR2 |
| **CHARACTER_SID** | NUMBER | National character set identifier |
| **PRECISION** | NUMBER | Precision (for numeric binds) |
| **SCALE** | NUMBER | Scale (for numeric binds) |
| **MAX_LENGTH** | NUMBER | 최대 Bind 길이 |
| **WAS_CAPTURED** | VARCHAR2(3) | Bind 값에 대한 Capture가 이루어졌는지의 여부 (YES) 또는 (NO) |
| **LAST_CAPTURED** | DATE | Bind 값에 대한 Capture가 이루어진 가장 최근 시간 |
| **VALUE_STRING** | VARCHAR2(4000) | Bind 값에 대한 String 표현 |
| **VALUE_ANYDATA** | ANYDATA | Bind 값에 대한 Sys.AnyData에 의한 표현 |

## 참고 사항

### Bind Capture가 이루어지는 시점

Oracle은 다음과 같은 시점에 Bind Capture를 수행한다.

- SQL 문장이 **Hard Parse**되는 시점에 **Bind Variable**이 사용되고 Bind 값이 부여된 경우

- Bind Capture가 이루어진 이후, Bind 값이 변경된 경우. 단, 오라클의 성능상의 오버헤드를 최소화기 위해 15분 이상의 간격을 두고 Capture를 수행한다. 즉, Bind Capture된 값이 항상 최신의 값을 나타내는 것이 아니라는 것에 주의해야 한다.

### Bind 값 알아내기

Oracle 10g 이전에는 특정 SQL 문장에서 사용 중인 Bind 값을 알아내고자 할 때는 **Processstate Dump**를 수행하거나 **SQL Trace**, 혹은 **Audit**를 수행했어야 했다. 하지만, **V$SQL_BIND_CAPTURE** 뷰를 사용하면 간단한 조회만으로 Bind 값을 알아낼 수 있게 되었다. 각 툴이 제공하는 값의 종류는 다음과 같이 정리할 수 있다.

- **Processstate Dump**: 특정 Session(Process)가 “현재” 수행 중인 SQL 문장에서 사용되는 Bind 값의 목록

- **SQL Trace**: 특정 Session이나 System 전체가 수행한 모든 SQL 문장에서 사용된 Bind 값
- **V$SQL_BIND_CAPTURE**: SQL 문장별로 최근에 사용된 Bind 값
- **Audit**: 특정 테이블 또는 전체 오브젝트에 대한 Select/Insert/Update/Delete에 대한 SQL 문장과 Bind 값

### Bind 값의 이력

**V$SQL_BIND_CAPTURE** 뷰의 History 버전인 **DBA_HIST_SQLBIND** 뷰를 통해 과거 특정 시점에 특정 SQL 문장에서 사용된 Bind 값을 확인할 수 있다.

## 예제

SQL> CREATE TABLE bind_test(id INT);
SQL> var x number;
SQL> EXEC :x := 1;
SQL> select \* from bind_test where id = :x';

SQL> SELECT name, position, was_captured, 
	to_char(last_captured,'yyyy/mm/dd hh24:mi:ss'), value_string
   FROM v$sql_bind_capture
   WHERE sql_id = (SELECT sql_id FROM v$sql WHERE sql_text =
   ('select \* from bind_test where id = :x')
   
NAME	POSITION	WAS_CAPTURED	LAST_CAPTURED		VALUE_STRING
----	--------	----------	--------------		------------
:X	1		YES		2007/10/13 00:16:19	1

## 관련 정보

1. **\_OPTIM_PEEK_USER_BINDS** 파라미터

- **V$SQL_BIND_DATA** 뷰
- **V$SQL_BIND_METADATA** 뷰
- **DBA_HIST_SQLBIND**

## 외부 참조

1. <http://download.oracle.com/docs/cd/B19306_01/server.102/b14237/dynviews_2114.htm>

[![[unknown_filename 13.png]]](http://www.addtoany.com/add_to/facebook?linkurl=http%3A%2F%2Fwww.exemwiki.com%2F%3Fp%3D3209&linkname=V%24SQL%20BIND%20CAPTURE)[![[unknown_filename 14.png]]](http://www.addtoany.com/add_to/twitter?linkurl=http%3A%2F%2Fwww.exemwiki.com%2F%3Fp%3D3209&linkname=V%24SQL%20BIND%20CAPTURE)[Share](https://www.addtoany.com/share_save)

# Post navigation

﻿

![[footer 1.png|130x42]]
![[Evernote/스크랩오라클 성능 공부 (80개 노트)/img/unknown_filename 3.jpeg|257x90]]    
  [개인정보취급방침](http://exem-academy.com/?page_id=2266) | [법적고지](http://exem-academy.com/?page_id=2336) | [찾아오시는길](http://exem-academy.com/?page_id=2081)
  서울시 강서구 양천로 583, A동 1308호 (염창동, 우림블루나인 비즈니스센터) | 대표이사: 조종암
  사업자등록번호: 107-88-27157 | Copyrightⓒ 2017 EXEM All Rights Reserved.

[![[blog 1.png|29x30]]](http://www.ex-em.com/) [![[블로그-1 1.png|29x30]]](http://exem.tistory.com/) [![[유투브 1.png|29x30]]](http://www.youtube.com/channel/UC5wKR_-A0eL_Pn_EMzoauJg) [![[페이스북 1.png|29x30]]](http://www.facebook.com/yourmaxgauge?fref=ts)
