---
source: http://blog.naver.com/etwas0227/60021083919
---
<div class="joplin-table-wrapper"><table style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;"><tbody><tr><td style="background:none;text-align:left;"><div><div style="font-family:;font-size:12px;color:rgb(51, 51, 51);overflow-x:auto;text-align:justify;line-height:1.5;word-wrap:break-word;"><font size="6">mysqladmin</font><hr size="5" style="display:block;"><font size="4"><pre>  1) 데이터베이스의 creating
  2) 데이터베이스의 dropping
  3) grant tables의 reload
  4) flushing tables to disk
  5) reopening log file
  6) 서버의 version, process, status에 관한 정보

【사용법】
  % <font color="blue">mysqladmin [options] command [command-option] command ...</font>

<b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin_create_db.html" style="text-decoration:none;word-wrap:break-word;">create db_name</a></b> 새 데이터베이스를 만듦,
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><td style="word-break:break-all;">쉘 프롬프트</td><td style="word-break:break-all;"># <b>mysqladmin create db_name</b></td></tr><tr><td style="word-break:break-all;">mysql&gt;프롬프트</td><td style="word-break:break-all;">mysql&gt; <b>create database db_name;</b></td></tr><tr></tr></tbody></table>

<b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin_drop_db.html" style="text-decoration:none;word-wrap:break-word;">drop db_name</a></b> 기존의 데이터베이스와 그 내부의 모든 테이블을 삭제
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><td style="word-break:break-all;">쉘 프롬프트</td><td style="word-break:break-all;"># <b>mysqladmin drop db_name</b></td></tr><tr><td style="word-break:break-all;">mysql&gt;프롬프트</td><td style="word-break:break-all;">mysql&gt; <b>drop database db_name;</b></td></tr><tr></tr></tbody></table>

<b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin_extended_status.html" style="text-decoration:none;word-wrap:break-word;">extended-status</a></b> 서버로부터 확장된 상태 메시지를 받음
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><td style="word-break:break-all;">쉘 프롬프트</td><td style="word-break:break-all;"># <b>mysqladmin extended-status</b></td></tr><tr><td style="word-break:break-all;">mysql&gt;프롬프트</td><td style="word-break:break-all;">mysql&gt; <b>show status;</b></td></tr><tr></tr></tbody></table>

<b>flush-hosts</b> 호스트의 캐시를 flush함(refresh의 일부임)
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><td style="word-break:break-all;">쉘 프롬프트</td><td style="word-break:break-all;"># <b>mysqladmin flush-hosts</b></td></tr><tr><td style="word-break:break-all;">mysql&gt;프롬프트</td><td style="word-break:break-all;">mysql&gt; <b>flush hosts;</b></td></tr><tr></tr></tbody></table>

<b>flush-logs</b> 모든 logs를 flush함(refresh의 일부임)
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><td style="word-break:break-all;">쉘 프롬프트</td><td style="word-break:break-all;"># <b>mysqladmin flush-logs</b></td></tr><tr><td style="word-break:break-all;">mysql&gt;프롬프트</td><td style="word-break:break-all;">mysql&gt; <b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/flush_logs.html" style="text-decoration:none;word-wrap:break-word;">flush logs;</a></b></td></tr><tr></tr></tbody></table>

<b>flush-tables</b> 모든 테이블을 flush함(refresh의 일부임)
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><td style="word-break:break-all;">쉘 프롬프트</td><td style="word-break:break-all;"># <b>mysqladmin flush-tables</b></td></tr><tr><td style="word-break:break-all;">mysql&gt;프롬프트</td><td style="word-break:break-all;">mysql&gt; <b>flush tables;</b></td></tr><tr></tr></tbody></table>

<b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin_flush_privileges.html" style="text-decoration:none;word-wrap:break-word;">flush-privileges</a></b> grant 테이블을 reload함(reload와 같음)
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><td rowspan="2" style="word-break:break-all;">쉘 프롬프트</td><td style="word-break:break-all;"># <b>mysqladmin flush-privileges</b></td></tr><tr><td style="word-break:break-all;"># <b>mysqladmin reload</b></td></tr><tr><td style="word-break:break-all;">mysql&gt;프롬프트</td><td style="word-break:break-all;">mysql&gt; <b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/flush_privileges.html" style="text-decoration:none;word-wrap:break-word;">flush privileges;</a></b></td></tr><tr></tr></tbody></table>

<b>flush-status</b> 상태변수를 초기화함(refresh의 일부임)
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><td style="word-break:break-all;">쉘 프롬프트</td><td style="word-break:break-all;"># <b>mysqladmin flush-status</b></td></tr><tr><td style="word-break:break-all;">mysql&gt;프롬프트</td><td style="word-break:break-all;">mysql&gt; <b>flush status;</b></td></tr><tr></tr></tbody></table>

<b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin_kill.html" style="text-decoration:none;word-wrap:break-word;">kill id,id,...</a></b> Mysql 스레드를 kill함
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><td style="word-break:break-all;">쉘 프롬프트</td><td style="word-break:break-all;"># <b>mysqladmin kill id</b></td></tr><tr><td style="word-break:break-all;">mysql&gt;프롬프트</td><td style="word-break:break-all;">mysql&gt; <b>kill '스레드번호';</b></td></tr><tr></tr></tbody></table>

<b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin_password.html" style="text-decoration:none;word-wrap:break-word;">password</a></b> 비밀번호를 새로 설정함
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><td style="word-break:break-all;">쉘 프롬프트</td><td style="word-break:break-all;"># <b>mysqladmin 사용자 password new_password</b></td></tr><tr><td style="word-break:break-all;">mysql&gt;프롬프트</td><td style="word-break:break-all;">mysql&gt; <b>set password=password(new_password);</b></td></tr><tr></tr></tbody></table>

<b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin_ping.html" style="text-decoration:none;word-wrap:break-word;">ping</a></b> mysqld가 동작중인지 체크함

<b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin_processlist.html" style="text-decoration:none;word-wrap:break-word;">processlist</a></b> 서버에 작동중인 스레드 목록을 보여줌
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><td style="word-break:break-all;">쉘 프롬프트</td><td style="word-break:break-all;"># <b>mysqladmin processlist</b></td></tr><tr><td style="word-break:break-all;">mysql&gt;프롬프트</td><td style="word-break:break-all;">mysql&gt; <b>show processlist;</b></td></tr><tr></tr></tbody></table>

<b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin_reload.html" style="text-decoration:none;word-wrap:break-word;">reload</a></b> Grant 테이블을 다시 reload함
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><td rowspan="2" style="word-break:break-all;">쉘 프롬프트</td><td style="word-break:break-all;"># <b>mysqladmin reload</b></td></tr><tr><td style="word-break:break-all;"># <b>mysqladmin flush-privileges</b></td></tr><tr><td style="word-break:break-all;">mysql&gt;프롬프트</td><td style="word-break:break-all;">mysql&gt; <b>flush privileges;</b></td></tr><tr></tr></tbody></table>

<b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin_refresh.html" style="text-decoration:none;word-wrap:break-word;">refresh</a></b> 작업중인 모든 테이블을 flush하고 닫은 후 다시 log files를 연다

<b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin_shutdown.html" style="text-decoration:none;word-wrap:break-word;">shutdown</a></b> 서버를 다운시킴
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><td rowspan="2" style="word-break:break-all;">쉘 프롬프트</td><td style="word-break:break-all;"># <b>mysqladmin shutdown</b></td></tr><tr><td style="word-break:break-all;"># <b>mysql.sever stop</b></td></tr><tr></tr></tbody></table>

<b>slave-start</b> slave replication 스레드를 시작함

<b>slave-stop</b> slave replication 스레드를 정지함

<b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin_status.html" style="text-decoration:none;word-wrap:break-word;">status</a></b> 서버의 간단한 상태 메시지를 봄

<b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin_variables.html" style="text-decoration:none;word-wrap:break-word;">variables</a></b> 사용가능한 변수를 보여줌
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><td style="word-break:break-all;">쉘 프롬프트</td><td style="word-break:break-all;"># <b>mysqladmin variables</b></td></tr><tr><td style="word-break:break-all;">mysql&gt;프롬프트</td><td style="word-break:break-all;">mysql&gt; <b>show variables;</b></td></tr><tr></tr></tbody></table>

<b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin_version.html" style="text-decoration:none;word-wrap:break-word;">version</a></b> 서버의 버전을 알아봄
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><td rowspan="2" style="word-break:break-all;">쉘 프롬프트</td><td style="word-break:break-all;"># <b>mysqladmin version</b></td></tr><tr><td style="word-break:break-all;"># <b>mysqladmin --version</b></td></tr><tr><td style="word-break:break-all;">mysql&gt;프롬프트</td><td style="word-break:break-all;">mysql&gt; <b>select version();</b></td></tr><tr></tr></tbody></table>

【예제】 ☜ 인식가능한 단축어를 사용해도 됨
% <b>mysqladmin proc stat</b>
+------+-------+-----------+----+---------+------+-------+------------------+
| Id   | User  | Host      | db | Command | Time | State | Info             |
+------+-------+-----------+----+---------+------+-------+------------------+
| 1573 | jijoe | localhost |    | Query   | 0    |       | show processlist |
+------+-------+-----------+----+---------+------+-------+------------------+
Uptime: 585293  Threads: 1  Questions: 178697  Slow queries: 0  Opens: 541  Flush tables: 1  Open tables: 57  Queries per second avg: 0.305

% 

% <b><a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/help/mysqladmin_help.html" style="text-decoration:none;word-wrap:break-word;">mysqladmin --help</a></b>

<a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/grant_tables.html" style="text-decoration:none;word-wrap:break-word;">grant tables</a>에 주어지는 권한에 따른 mysqladmin에서 수행 할 수 있는 허용되는 명령어
<table bgcolor="gold" border="1" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;text-align:left;border-collapse:separate;background-color:gold;"><tbody><tr><th>privilege</th><th>Commands permitted to privilege holders</th></tr><tr><td style="word-break:break-all;">RELOAD</td><td style="word-break:break-all;">reload, refresh, flush-privileges, flush-hosts, flush-logs, flush-tables</td></tr><tr><td style="word-break:break-all;">SHUTDOWN</td><td style="word-break:break-all;">shutdown</td></tr><tr><td style="word-break:break-all;">PROCESS</td><td style="word-break:break-all;">processlist</td></tr><tr><td style="word-break:break-all;">SUPER</td><td style="word-break:break-all;">kill</td></tr><tr></tr></tbody></table>

</pre><pre>&nbsp;</pre><pre>&nbsp;</pre><pre>출처: <a target="_blank" href="http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin.html" style="text-decoration:none;word-wrap:break-word;">http://radiocom.kunsan.ac.kr/lecture/mysql/mysqladmin.html</a></pre><pre>&nbsp;</pre></font></div></div></td></tr></tbody></table></div>
