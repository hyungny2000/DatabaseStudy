---
source: https://gist.github.com/gaerae/6219678
---
[Create a gist now](https://gist.github.com/)

Instantly share code, notes, and snippets.

- [Star You must be signed in to star a gist](https://gist.github.com/login?return_to=https%3A%2F%2Fgist.github.com%2Fgaerae%2F6219678) [7](https://gist.github.com/gaerae/6219678/stargazers)

- [Fork You must be signed in to fork a gist](https://gist.github.com/login?return_to=https%3A%2F%2Fgist.github.com%2Fgaerae%2F6219678) [2](https://gist.github.com/gaerae/6219678/forks)

# ![[1012045.png|26x26]] [gaerae](https://gist.github.com/gaerae)/**[MySQL table into CSV file 1.sql](https://gist.github.com/gaerae/6219678)**
Created 4 years ago

[Save gaerae/6219678 to your computer and use it in GitHub Desktop.](https://desktop.github.com/)
[Download ZIP](https://gist.github.com/gaerae/6219678/archive/b77f1dbd8ff3184aaec14a5910d3af4f134e2e6a.zip)

[Code](https://gist.github.com/gaerae/6219678) [Revisions 1](https://gist.github.com/gaerae/6219678/revisions) [Stars 7](https://gist.github.com/gaerae/6219678/stargazers) [Forks 2](https://gist.github.com/gaerae/6219678/forks)

MySQL Table의 데이터를 CSV 형태로 내보내기 방법에는 여러가지가 있습니다. 어떤 방법으로만 해야된다가 아닌 상황에 맞게 사용하는게 좋을 거 같습니다. 4 가지 예시입니다.

[Raw](https://gist.github.com/gaerae/6219678/raw/b77f1dbd8ff3184aaec14a5910d3af4f134e2e6a/MySQL%2520table%2520into%2520CSV%2520file%25201.sql)
[**MySQL table into CSV file 1.sql** Permalink](https://gist.github.com/gaerae/6219678#file-mysql-table-into-csv-file-1-sql)

|     |     |
| ---: | --- |
| 1   | SELECT \* FROM my_table |
| 2   | INTO OUTFILE 'my_table.csv' |
| 3   | CHARACTER SET euckr |
| 4   | FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"' |
| 5   | ESCAPED BY '\\\\' |
| 6   | LINES TERMINATED BY '\\n' |

[Raw](https://gist.github.com/gaerae/6219678/raw/b77f1dbd8ff3184aaec14a5910d3af4f134e2e6a/MySQL%2520table%2520into%2520CSV%2520file%25202.sql)
[**MySQL table into CSV file 2.sql** Permalink](https://gist.github.com/gaerae/6219678#file-mysql-table-into-csv-file-2-sql)

|     |     |
| ---: | --- |
| 1   | SELECT \* FROM ( |
| 2   | (   |
| 3   | SELECT |
| 4   | '필드1' AS 'filed_1', |
| 5   | '필드2' AS 'filed_2' |
| 6   | ) UNION ( |
| 7   | SELECT |
| 8   | filed_1, |
| 9   | filed_2 |
| 10  | FROM my_table |
| 11  | )   |
| 12  | ) AS mysql_query |
| 13  | INTO OUTFILE 'my_table.csv' |
| 14  | CHARACTER SET euckr |
| 15  | FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"' |
| 16  | ESCAPED BY '\\\\' |
| 17  | LINES TERMINATED BY '\\n' |

[Raw](https://gist.github.com/gaerae/6219678/raw/b77f1dbd8ff3184aaec14a5910d3af4f134e2e6a/MySQL%2520table%2520into%2520CSV%2520file%25203.sh)
[**MySQL table into CSV file 3.sh** Permalink](https://gist.github.com/gaerae/6219678#file-mysql-table-into-csv-file-3-sh)

|     |     |
| ---: | --- |
| 1   | mysql my_db -e "SELECT \* FROM my_table" \| sed 's/\\t/","/g;s/^/"/;s/$/"/;' &gt; my_table.csv |

[Raw](https://gist.github.com/gaerae/6219678/raw/b77f1dbd8ff3184aaec14a5910d3af4f134e2e6a/MySQL%2520table%2520into%2520CSV%2520file%25204.sh)
[**MySQL table into CSV file 4.sh** Permalink](https://gist.github.com/gaerae/6219678#file-mysql-table-into-csv-file-4-sh)

|     |     |
| ---: | --- |
| 1   | #!/bin/bash |
| 2   |     |
| 3   | db=YOUR_DB |
| 4   | user=YOUR_USER |
| 5   | pass=YOUR_PASS |
| 6   |     |
| 7   | for table in $(mysql -u$user -p$pass $db -Be "SHOW tables" \| sed 1d); do |
| 8   | echo "exporting $table.." |
| 9   | mysql -u$user -p$pass $db -e "SELECT \* FROM $table" \| sed 's/\\t/","/g;s/^/"/;s/$/"/;' &gt; $table.csv |
| 10  | done |

[Sign up for free](https://gist.github.com/join?source=comment-gist) **to join this conversation on GitHub**. Already have an account? [Sign in to comment](https://gist.github.com/login?return_to=https%3A%2F%2Fgist.github.com%2Fgaerae%2F6219678)

[Create a gist now](https://gist.github.com/)

Instantly share code, notes, and snippets.

- [Star You must be signed in to star a gist](https://gist.github.com/login?return_to=https%3A%2F%2Fgist.github.com%2Fgaerae%2F6219678) [7](https://gist.github.com/gaerae/6219678/stargazers)

- [Fork You must be signed in to fork a gist](https://gist.github.com/login?return_to=https%3A%2F%2Fgist.github.com%2Fgaerae%2F6219678) [2](https://gist.github.com/gaerae/6219678/forks)

# ![[1012045.png|26x26]] [gaerae](https://gist.github.com/gaerae)/**[MySQL table into CSV file 1.sql](https://gist.github.com/gaerae/6219678)**
Created 4 years ago

[Save gaerae/6219678 to your computer and use it in GitHub Desktop.](https://desktop.github.com/)
[Download ZIP](https://gist.github.com/gaerae/6219678/archive/b77f1dbd8ff3184aaec14a5910d3af4f134e2e6a.zip)

[Code](https://gist.github.com/gaerae/6219678) [Revisions 1](https://gist.github.com/gaerae/6219678/revisions) [Stars 7](https://gist.github.com/gaerae/6219678/stargazers) [Forks 2](https://gist.github.com/gaerae/6219678/forks)

MySQL Table의 데이터를 CSV 형태로 내보내기 방법에는 여러가지가 있습니다. 어떤 방법으로만 해야된다가 아닌 상황에 맞게 사용하는게 좋을 거 같습니다. 4 가지 예시입니다.

[Raw](https://gist.github.com/gaerae/6219678/raw/b77f1dbd8ff3184aaec14a5910d3af4f134e2e6a/MySQL%2520table%2520into%2520CSV%2520file%25201.sql)
[**MySQL table into CSV file 1.sql** Permalink](https://gist.github.com/gaerae/6219678#file-mysql-table-into-csv-file-1-sql)

|     |     |
| ---: | --- |
| 1   | SELECT \* FROM my_table |
| 2   | INTO OUTFILE 'my_table.csv' |
| 3   | CHARACTER SET euckr |
| 4   | FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"' |
| 5   | ESCAPED BY '\\\\' |
| 6   | LINES TERMINATED BY '\\n' |

[Raw](https://gist.github.com/gaerae/6219678/raw/b77f1dbd8ff3184aaec14a5910d3af4f134e2e6a/MySQL%2520table%2520into%2520CSV%2520file%25202.sql)
[**MySQL table into CSV file 2.sql** Permalink](https://gist.github.com/gaerae/6219678#file-mysql-table-into-csv-file-2-sql)

|     |     |
| ---: | --- |
| 1   | SELECT \* FROM ( |
| 2   | (   |
| 3   | SELECT |
| 4   | '필드1' AS 'filed_1', |
| 5   | '필드2' AS 'filed_2' |
| 6   | ) UNION ( |
| 7   | SELECT |
| 8   | filed_1, |
| 9   | filed_2 |
| 10  | FROM my_table |
| 11  | )   |
| 12  | ) AS mysql_query |
| 13  | INTO OUTFILE 'my_table.csv' |
| 14  | CHARACTER SET euckr |
| 15  | FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"' |
| 16  | ESCAPED BY '\\\\' |
| 17  | LINES TERMINATED BY '\\n' |

[Raw](https://gist.github.com/gaerae/6219678/raw/b77f1dbd8ff3184aaec14a5910d3af4f134e2e6a/MySQL%2520table%2520into%2520CSV%2520file%25203.sh)
[**MySQL table into CSV file 3.sh** Permalink](https://gist.github.com/gaerae/6219678#file-mysql-table-into-csv-file-3-sh)

|     |     |
| ---: | --- |
| 1   | mysql my_db -e "SELECT \* FROM my_table" \| sed 's/\\t/","/g;s/^/"/;s/$/"/;' &gt; my_table.csv |

[Raw](https://gist.github.com/gaerae/6219678/raw/b77f1dbd8ff3184aaec14a5910d3af4f134e2e6a/MySQL%2520table%2520into%2520CSV%2520file%25204.sh)
[**MySQL table into CSV file 4.sh** Permalink](https://gist.github.com/gaerae/6219678#file-mysql-table-into-csv-file-4-sh)

|     |     |
| ---: | --- |
| 1   | #!/bin/bash |
| 2   |     |
| 3   | db=YOUR_DB |
| 4   | user=YOUR_USER |
| 5   | pass=YOUR_PASS |
| 6   |     |
| 7   | for table in $(mysql -u$user -p$pass $db -Be "SHOW tables" \| sed 1d); do |
| 8   | echo "exporting $table.." |
| 9   | mysql -u$user -p$pass $db -e "SELECT \* FROM $table" \| sed 's/\\t/","/g;s/^/"/;s/$/"/;' &gt; $table.csv |
| 10  | done |

[Sign up for free](https://gist.github.com/join?source=comment-gist) **to join this conversation on GitHub**. Already have an account? [Sign in to comment](https://gist.github.com/login?return_to=https%3A%2F%2Fgist.github.com%2Fgaerae%2F6219678)
