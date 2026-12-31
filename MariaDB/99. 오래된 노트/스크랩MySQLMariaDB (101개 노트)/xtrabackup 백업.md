\-- 일반 백업

innobackupex \\
\--defaults-file="/etc/my.cnf" \\
\--host="127.0.0.1" \\
\--user="root" \\
\--password="maria" \\
\--port=3306 \\
\--backup /backup/

\--스트리밍 백업

innobackupex \\
\--defaults-file="/etc/my.cnf" \\
\--host="127.0.0.1" \\
\--user="root" \\
\--password="aA@5167aA@" \\
\--port=3306 \\
\--stream=xbstream \\
/backup/ \\
| ssh mysql@192.168.0.18 \\
"cat - > /backup/mstest/20171204.xbs" -- 192.168.0.18 서버에 20171204.xbs 파일로서 생성
