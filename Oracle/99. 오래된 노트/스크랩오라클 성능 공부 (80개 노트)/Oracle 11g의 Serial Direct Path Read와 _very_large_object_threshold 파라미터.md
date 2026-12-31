---
source: http://ukja.tistory.com/351
---
<div class="joplin-table-wrapper"><table style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;"><tbody><tr><td style="font-family:&quot;Lucida Grande&quot;, Tahoma, Arial, Helvetica, sans-serif;font-size:12px;line-height:1.6em;color:black;"><div style="font-size:12px;"><div><br><h2 style="color:rgb(102, 102, 102);font-size:22px;font-family:Arial, Helvetica, sans-serif;background-color:rgb(255, 255, 255);"><a href="http://ukja.tistory.com/351" style="color:rgb(204, 103, 20);text-decoration:none;">Oracle 11g의 Serial Direct Path Read와 _very_large_object_threshold 파라미터</a></h2><span><a href="http://ukja.tistory.com/category/%EC%98%A4%EB%9D%BC%ED%81%B4/%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85" style="color:rgb(204, 103, 20);text-decoration:none;">오라클/트러블슈팅</a></span> <span>2010.11.02 11:29</span><br><div style="padding:20px 10px 30px;">아래 포스트를 통해서 Oracle 11g의 Serial Direct Path Read를 제어하는 방법을 소개한 바 있습니다.<ul><li><a href="http://ukja.tistory.com/235" style="color:rgb(204, 103, 20);text-decoration:none;">Serial Full Table Scan에 대한 direct path read 비활성화하기 - Oracle 11g</a></li></ul>위글의 핵심은 <b>10949 진단 이벤트</b>를 이용하면 Serial Direct Path Read를 비활성화할 수 있다는 것입니다.<p>최근에 Serial Direct Path Read를 제어하는 또 하나의 히든 파라미터를 알게 되었습니다. 바로 <b>_VERY_LARGE_OBJECT_THRESHOLD</b> 히든 파라미터입니다. 이 값이 "500"이면 세그먼트의 크기가 500MB 이상이면 10949 진단 이벤트에 무관하게 Serial Direct Path Read를 사용하라는 의미입니다. 테스트를 해보면 정확하게는 500MB가 아니고 그 근방의 값인듯 합니다. 어떤 문서에는 80%라고 하는데 좀 더 확인이 필요합니다. 하여간 요점은 <b>지나치게 큰 테이블은 가능한 Serial Direct Path Read를 사용하라</b>는 것입니다. 매우 합리적인 결정으로 보입니다.</p><p>간단한 테스트 사례를 통해 설명해보겠습니다.</p><p><b>1. </b>오라클 버전은 11.2.0.1입니다.</p><pre>SQL&gt; select * from v$version where rownum = 1;

BANNER
--------------------------------------------------------------------------------
Oracle Database 11g Enterprise Edition Release 11.2.0.1.0 - Production
</pre><b>2. </b>_VERY_LARGE_OBJECT_THRESHOLD 파라미터의 값은 500(MB)입니다.<pre>SQL&gt; @para very_large_object
SQL&gt; set echo off
old   9: and i.ksppinm like '%&amp;1%'
new   9: and i.ksppinm like '%very_large_object%'

NAME                           VALUE                IS_DEFAUL SES_MODIFI SYS_MODIFI
------------------------------ -------------------- --------- ---------- ----------
DESCRIPTION
-------------------------------------------------------------------------------------
_very_large_object_threshold   500                  TRUE      true       deferred
upper threshold level of object size for direct reads
</pre><b>3. </b>약 104MB 크기의 테이블 T_VLOT를 만들고, 세션 레벨에서 94MB를 _VERY_LARGE_OBJECT_THRESHOLD 파라미터의 값으로 지정합니다.<pre>SQL&gt; create table t_vlot
  2  as
  3  select
  4  	rpad('x',2000) as c1,
  5  	rpad('x',2000) as c2,
  6  	rpad('x',2000) as c3,
  7  	rpad('x',2000) as c4
  8  from dual
  9  connect by level &lt;= 6500
 10  ;

Table created.

SQL&gt; col tsize new_value tsize
SQL&gt; select trunc(blocks*8*1024/1024/1024) - 10 as tsize
  2  from dba_segments
  3  where owner = user and segment_name = 'T_VLOT'
  4  ;

     TSIZE
----------
        94

SQL&gt; 
SQL&gt; alter session set "_very_large_object_threshold" = &amp;tsize;
old   1: alter session set "_very_large_object_threshold" = &amp;tsize
new   1: alter session set "_very_large_object_threshold" =         94

Session altered.
</pre><b>4. </b>10949 진단 이텐트를 활성화하고 T_VLOT 테이블에 대해 Table Full Scan을 수행합니다. 그리고 10046 진단 이벤트를 통해 대기 이벤트를 관찰합니다.<pre>SQL&gt; -- even when 10949 is enabled
SQL&gt; alter session set events '10949 trace name context forever, level 1';

Session altered.

SQL&gt; alter system flush buffer_cache;

System altered.

SQL&gt; exec tpack.begin_diag_trace(userenv('sid'), 10046, 8);

PL/SQL procedure successfully completed.

SQL&gt; select count(*) from t_vlot;

  COUNT(*)
----------
      6500

SQL&gt; exec tpack.end_diag_trace(userenv('sid'), 10046);

PL/SQL procedure successfully completed.

SQL&gt; select * from table(tpack.get_diag_trace(userenv('sid'), 'TKPROF', 'sys=no'));
</pre><b>5. </b>아래에 그 결과가 있습니다. 10946 이벤트를 활성화했지만 <b>direct path read</b>대기 이벤트가 기록되는 것을 알 수 있습니다. Serial Direct Path Read가 동작한 것입니다.<pre>SQL ID: 1n87ukuyyv5h2
Plan Hash: 2969598161
select count(*)
from
 t_vlot


call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        1      0.00       0.00          1          1          0           0
Execute      1      0.00       0.00          0          0          0           0
Fetch        2      0.09       2.86      13000      13004          0           1
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total        4      0.09       2.86      13001      13005          0           1

Misses in library cache during parse: 1
Optimizer mode: ALL_ROWS
Parsing user id: 97

Rows     Row Source Operation
-------  ---------------------------------------------------
      1  SORT AGGREGATE (cr=13004 pr=13000 pw=0 time=0 us)
   6500   TABLE ACCESS FULL T_VLOT (cr=13004 pr=13000 pw=0 time=60657 us cost=3575 size=0 card=6473)


Elapsed times include waiting on following events:
  Event waited on                             Times   Max. Wait  Total Waited
  ----------------------------------------   Waited  ----------  ------------
  db file sequential read                         1        0.00          0.00
  SQL*Net message to client                       2        0.00          0.00
  direct path read                              412        0.04          2.73
  asynch descriptor resize                        1        0.00          0.00
  SQL*Net message from client                     2        0.00          0.00
</pre>비록 진단 이벤트와 히든 파라미터를 통해 Serial Direct Path Read를 완전히 비활성화할 수 있지만, 이 기능은 기본적으로 <b>좋은</b> 기능입니다. Batch I/O 성능이 뛰어난 대부분의 스토리지에서 좋은 성능을 보여줄 것을 기대할 수 있습니다. 운영 환경에서 여러 팩터를 고려해서 적절히 제어하면 될 것입니다.<div style="padding:35px 0px;position:relative;overflow:hidden;"><div style="float:left;border-radius:1px;border:1px solid rgba(149, 149, 149, 0.25);"><span style="float:left;overflow:hidden;height:30px;padding:0px 13px;line-height:28px;cursor:pointer;"><span style="display:inline-block;overflow:hidden;background:url(&amp;quot;https://t1.daumcdn.net//t1.daumcdn.net/tistory_admin/static/admin/editor/ico_postbtn.png&amp;quot;) no-repeat;vertical-align:top;text-indent:-9999px;width:14px;height:14px;margin-top:8px;background-position:-40px 0px;">sns</span></span><span style="float:left;overflow:hidden;width:1px;height:14px;margin:8px 0px 0px;font-family:AppleSDGothicNeo-Regular, &quot;Malgun Gothic&quot;, &quot;맑은 고딕&quot;, dotum, 돋움, sans-serif;font-size:1px;background:rgba(149, 149, 149, 0.25);"></span><span style="float:left;overflow:hidden;height:30px;padding:0px 13px;line-height:28px;cursor:pointer;"><span style="display:inline-block;overflow:hidden;background:url(&amp;quot;https://t1.daumcdn.net//t1.daumcdn.net/tistory_admin/static/admin/editor/ico_postbtn.png&amp;quot;) no-repeat;vertical-align:top;text-indent:-9999px;width:14px;height:14px;margin-top:8px;background-position:-60px 0px;line-height:30px;">신고</span></span></div><div style="float:right;position:relative;padding-top:8px;"><a href="http://creativecommons.org/licenses/by/4.0/deed.ko" target="_blank" style="color:rgb(204, 103, 20);text-decoration:none;display:block;height:16px;font-size:0px;"><span style="display:block;"><span style="display:inline-block;overflow:hidden;background:url(&amp;quot;https://t1.daumcdn.net//t1.daumcdn.net/tistory_admin/static/admin/editor/ico_postbtn.png&amp;quot;) no-repeat;vertical-align:top;text-indent:-9999px;width:16px;height:16px;margin-left:2px;background-position:0px -20px;">저작자표시</span></span></a></div><span style="display:block;clear:both;"></span></div><div style="text-align:left;padding-top:10px;clear:both;"><div style="border:none;overflow:hidden;width:310px;height:65px;position:relative;"><div style="font-size: 16px; display: inline-block;"><div lang="ko"><div dir="ltr" style="color:rgb(29, 33, 41);user-select:none;unicode-bidi:embed;padding:0px;margin:0px;font-size:11px;direction:ltr;font-family:Helvetica, Arial, sans-serif;text-size-adjust:none;overflow:hidden;line-height:1.28;background:transparent;"><div style="overflow:initial;"><div style="font-family:Tahoma, sans-serif;"><div><table cellspacing="0" cellpadding="0" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;border:0px;border-collapse:collapse;border-spacing:0px;"><tbody><tr><td style="text-align:left;font-size:11px;font-family:Tahoma, sans-serif;padding-right:0px;padding-top:0px;padding-bottom:0px;padding-left:0px;"><table cellspacing="0" cellpadding="0" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;border:0px;border-collapse:collapse;border-spacing:0px;"><tbody><tr><td style="font-size:11px;font-family:Tahoma, sans-serif;text-align:center;vertical-align:top;padding-top:0px;padding-bottom:0px;padding-left:0px;"><div><div style="margin:0px;padding:0px;"></div></div></td><td style="text-align:left;padding-left:4px;font-size:11px;font-family:Tahoma, sans-serif;padding-right:0px;padding-top:0px;padding-bottom:0px;"><div><span><span>5명이 좋아합니다.</span> <span>친구들이 무엇을 좋아하는지 알아보려면 <a href="https://www.facebook.com/campaign/landing.php?campaign_id=137675572948107&amp;partner_id=ukja.tistory.com&amp;placement=like_plugin&amp;extra_1=http%3A%2F%2Fukja.tistory.com%2F351&amp;extra_2=KR" target="_blank" style="color:rgb(54, 88, 153);cursor:pointer;text-decoration:none;">가입하기</a></span></span></div></td></tr></tbody></table></td></tr></tbody></table></div></div></div></div></div></div></div></div><div style="border:1px solid rgb(229, 229, 229);padding:10px 10px 5px;margin:10px 0px;clear:both;border-color:rgb(229, 229, 229);"><h4 style="font-size:12px;margin:0px;border-bottom:1px solid rgb(229, 229, 229);padding:2px 0px 6px;border-color:rgb(229, 229, 229);color:rgb(115, 115, 115);">'<a href="http://ukja.tistory.com/category/%EC%98%A4%EB%9D%BC%ED%81%B4" style="text-decoration:none;color:rgb(115, 115, 115);font-weight:bold;">오라클</a>&nbsp;&gt;&nbsp;<a href="http://ukja.tistory.com/category/%EC%98%A4%EB%9D%BC%ED%81%B4/%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85" style="text-decoration:none;color:rgb(115, 115, 115);font-weight:bold;">트러블슈팅</a>' 카테고리의 다른 글</h4><table style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;table-layout:fixed;border-collapse:collapse;color:rgb(144, 144, 144);width:100%;margin-top:10px;"><tbody style="color:rgb(144, 144, 144);"><tr style="color:rgb(144, 144, 144);"><th style="text-align:left;font-weight:normal;word-break:break-all;overflow:hidden;line-height:1.5;color:rgb(144, 144, 144);padding:0px 0px 4px;font-size:12px;"><a href="http://ukja.tistory.com/351?category=337549" style="font-weight:bold;color:rgb(144, 144, 144);border:none;text-decoration:none;border-bottom:1px solid;border-color:rgb(144, 144, 144);">Oracle 11g의 Serial Direct Path Read와 _very_large_object_threshold 파라미터</a>&nbsp;&nbsp;<span style="text-decoration:none;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:10px;line-height:normal;font-family:Tahoma, sans-serif;color:rgb(144, 144, 144);border:none;">(0)</span></th><td style="font-family:&quot;Lucida Grande&quot;, Tahoma, Arial, Helvetica, sans-serif;line-height:1.6em;font-size:11px;text-align:right;width:80px;color:rgb(144, 144, 144);padding:0px 0px 4px;">2010.11.02</td></tr></tbody></table></div></div><div><span>tags : </span><a href="http://ukja.tistory.com/tag/10949%20event" rel="tag" style="color:rgb(204, 103, 20);text-decoration:none;">10949 event</a>, <a href="http://ukja.tistory.com/tag/Serial%20Direct%20Path%20Read" rel="tag" style="color:rgb(204, 103, 20);text-decoration:none;">Serial Direct Path Read</a>, <a href="http://ukja.tistory.com/tag/_very_large_object_threshold" rel="tag" style="color:rgb(204, 103, 20);text-decoration:none;">_very_large_object_threshold</a></div><div style="background-color:rgb(245, 245, 245);padding:10px;border-top:1px solid rgb(221, 221, 221);border-bottom:1px solid rgb(221, 221, 221);margin-top:10px;"><a href="http://ukja.tistory.com/351#tb" style="color:rgb(204, 103, 20);text-decoration:none;"><span>Trackback <span>0</span></span></a> : <a href="http://ukja.tistory.com/351#rp" style="color:rgb(204, 103, 20);text-decoration:none;"><span>Comment <span>0</span></span></a><div style="display:block;"><div style="margin:0;"><div><div><ol></ol></div><div><h4>Write a comment</h4><p><span>: name</span></p><p><span>: password</span></p><p><span>: homepage </span><span>secret mode</span></p><p></p><p></p></div></div></div></div></div></div></div></td></tr></tbody></table></div>
