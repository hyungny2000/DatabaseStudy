---
source: https://github.com/docker-library/mysql/issues/296
---
# 'INSERT INTO db SELECT \* FROM tmp_db WHERE @had_db_table=0;' · Issue #296 · docker-library/mysql

### Join GitHub today

GitHub is home to over 20 million developers working together to host and review code, manage projects, and build software together.

[Sign up](https://github.com/join?source=prompt-issue-show)

MySQL5.6 Error 'Duplicate entry '%-test-' for key 'PRIMARY'' on query. Default database: 'mysql'. Query: 'INSERT INTO db SELECT \* FROM tmp_db WHERE @had_db_table=0;' #296

Closed

[Hackeruncle](https://github.com/Hackeruncle) opened this Issue on 18 May · 3 comments

## Comments

    mysql> show slave status\G;
    *************************** 1. row ***************************
                   Slave_IO_State: Waiting for master to send event
                      Master_Host: 10.254.30.104
                      Master_User: repl
                      Master_Port: 3306
                    Connect_Retry: 60
                  Master_Log_File: mysqld-bin.000004
              Read_Master_Log_Pos: 120
                   Relay_Log_File: mysqld-relay-bin.000003
                    Relay_Log_Pos: 64342
            Relay_Master_Log_File: mysqld-bin.000001
                 Slave_IO_Running: Yes
                Slave_SQL_Running: No
                  Replicate_Do_DB: 
              Replicate_Ignore_DB: 
               Replicate_Do_Table: 
           Replicate_Ignore_Table: 
          Replicate_Wild_Do_Table: 
      Replicate_Wild_Ignore_Table: 
                       Last_Errno: 1062
                       Last_Error: Error 'Duplicate entry '%-test-' for key 'PRIMARY'' on query. Default database: 'mysql'. Query: 'INSERT INTO db SELECT * FROM tmp_db WHERE @had_db_table=0;'
    

build master/slave images on kubernetes, the slave show above these error.

Add the parameter to my.cnf
slave-skip-errors = 1062

It's closed

[Sign up for free](https://github.com/join?source=comment-repo) **to join this conversation on GitHub**. Already have an account? [Sign in to comment](https://github.com/login?return_to=https%3A%2F%2Fgithub.com%2Fdocker-library%2Fmysql%2Fissues%2F296)
