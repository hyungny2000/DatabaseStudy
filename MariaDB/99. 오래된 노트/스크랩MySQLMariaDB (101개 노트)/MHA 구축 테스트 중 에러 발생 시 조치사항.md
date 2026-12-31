mysql> masterha_check_repl --conf=/etc/app1.cnf 실행 중 아래와 같은 에러 발생시

g_info=/home/DB/relay-log.info  --relay_dir=/home/DB/  --slave_pass=xxx
Sun Nov 26 19:22:14 2017 - \[info\]   Connecting to mysql@192.168.0.21(maria2:22)..
  Checking slave recovery environment settings..
    Opening /home/DB/relay-log.info ... ok.
    Relay log found at /home/DB, up to mysql-relay-bin.000011
    Temporary relay log file is /home/DB/mysql-relay-bin.000011
    Testing mysql connection and privileges..sh: mysql: command not found
mysql command failed with rc 127:0!
at /usr/local/bin/apply_diff_relay_logs line 375.
    main::check() called at /usr/local/bin/apply_diff_relay_logs line 497
    eval {...} called at /usr/local/bin/apply_diff_relay_logs line 475
    main::main() called at /usr/local/bin/apply_diff_relay_logs line 120
Sun Nov 26 19:22:15 2017 - \[error\]\[/usr/local/share/perl5/MHA/MasterMonitor.pm, ln208\] Slaves settings check failed!
Sun Nov 26 19:22:15 2017 - \[error\]\[/usr/local/share/perl5/MHA/MasterMonitor.pm, ln416\] Slave configuration failed.
Sun Nov 26 19:22:15 2017 - \[error\]\[/usr/local/share/perl5/MHA/MasterMonitor.pm, ln427\] Error happened on checking configurations.  at /usr/local/bin/masterha_check_repl line 48.
Sun Nov 26 19:22:15 2017 - \[error\]\[/usr/local/share/perl5/MHA/MasterMonitor.pm, ln525\] Error happened on monitoring servers.
Sun Nov 26 19:22:15 2017 - \[info\] Got exit code 1 (Not master dead).

원인 : db노드의 /usr/bin에서 실행파일을 찾지 못했기 때문.
조치 : root 계정에서 아래와 같이 원래 실행파일을 바라보는 소프트링크를 /usr/bin에 생성한다.

ln -s /usr/local/mariadb/bin/mytop                      /usr/bin/mytop
ln -s /usr/local/mariadb/bin/mysql_zap                  /usr/bin/mysql_zap
ln -s /usr/local/mariadb/bin/mysql_setpermission        /usr/bin/mysql_setpermission
ln -s /usr/local/mariadb/bin/mysql_secure_installation  /usr/bin/mysql_secure_installation
ln -s /usr/local/mariadb/bin/mysqlhotcopy               /usr/bin/mysqlhotcopy
ln -s /usr/local/mariadb/bin/mysql_fix_extensions       /usr/bin/mysql_fix_extensions
ln -s /usr/local/mariadb/bin/mysql_find_rows            /usr/bin/mysql_find_rows
ln -s /usr/local/mariadb/bin/mysqldumpslow              /usr/bin/mysqldumpslow
ln -s /usr/local/mariadb/bin/mysqld_safe                /usr/bin/mysqld_safe
ln -s /usr/local/mariadb/bin/mysqld_multi               /usr/bin/mysqld_multi
ln -s /usr/local/mariadb/bin/mysql_convert_table_format /usr/bin/mysql_convert_table_format
ln -s /usr/local/mariadb/bin/mysql_config               /usr/bin/mysql_config
ln -s /usr/local/mariadb/bin/mysqlbug                   /usr/bin/mysqlbug
ln -s /usr/local/mariadb/bin/mysqlaccess                /usr/bin/mysqlaccess
ln -s /usr/local/mariadb/bin/msql2mysql                 /usr/bin/msql2mysql
ln -s /usr/local/mariadb/bin/aria_ftdump                /usr/bin/aria_ftdump
ln -s /usr/local/mariadb/bin/aria_dump_log              /usr/bin/aria_dump_log
ln -s /usr/local/mariadb/bin/aria_chk                   /usr/bin/aria_chk
ln -s /usr/local/mariadb/bin/aria_pack                  /usr/bin/aria_pack
ln -s /usr/local/mariadb/bin/aria_read_log              /usr/bin/aria_read_log
ln -s /usr/local/mariadb/bin/myisam_ftdump              /usr/bin/myisam_ftdump
ln -s /usr/local/mariadb/bin/myisamchk                  /usr/bin/myisamchk
ln -s /usr/local/mariadb/bin/myisampack                 /usr/bin/myisampack
ln -s /usr/local/mariadb/bin/myisamlog                  /usr/bin/myisamlog
ln -s /usr/local/mariadb/bin/mysql_plugin               /usr/bin/mysql_plugin
ln -s /usr/local/mariadb/bin/mysql                      /usr/bin/mysql
ln -s /usr/local/mariadb/bin/mysql_upgrade              /usr/bin/mysql_upgrade
ln -s /usr/local/mariadb/bin/mysqladmin                 /usr/bin/mysqladmin
ln -s /usr/local/mariadb/bin/mysqlcheck                 /usr/bin/mysqlcheck
ln -s /usr/local/mariadb/bin/mysqlbinlog                /usr/bin/mysqlbinlog
ln -s /usr/local/mariadb/bin/mysqldump                  /usr/bin/mysqldump
ln -s /usr/local/mariadb/bin/mysqlshow                  /usr/bin/mysqlshow
ln -s /usr/local/mariadb/bin/mysqlimport                /usr/bin/mysqlimport
ln -s /usr/local/mariadb/bin/mysqlslap                  /usr/bin/mysqlslap
ln -s /usr/local/mariadb/bin/mysqltest                  /usr/bin/mysqltest
ln -s /usr/local/mariadb/bin/innochecksum               /usr/bin/innochecksum
ln -s /usr/local/mariadb/bin/perror                     /usr/bin/perror
ln -s /usr/local/mariadb/bin/mysql_waitpid              /usr/bin/mysql_waitpid
ln -s /usr/local/mariadb/bin/mysqld_safe_helper         /usr/bin/mysqld_safe_helper
ln -s /usr/local/mariadb/bin/my_print_defaults          /usr/bin/my_print_defaults
ln -s /usr/local/mariadb/bin/resolve_stack_dump         /usr/bin/resolve_stack_dump
ln -s /usr/local/mariadb/bin/resolveip                  /usr/bin/resolveip
ln -s /usr/local/mariadb/bin/replace                    /usr/bin/replace
ln -s /usr/local/mariadb/bin/mysql_tzinfo_to_sql        /usr/bin/mysql_tzinfo_to_sql
ln -s /usr/local/mariadb/bin/mysql_client_test          /usr/bin/mysql_client_test
ln -s /usr/local/mariadb/bin/mysqld                     /usr/bin/mysqld
