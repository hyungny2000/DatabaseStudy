---
source: https://serverfault.com/questions/649402/mysqldump-running-extremly-slow
---
# mysqldump running extremly slow

I posted this in stackoverflow but it rightly got moved (apologies about duplication!)

I'm testing a new set of db servers on dell m820s running esx5.5 with debian wheezy using ext4 as a VM on each server. Each server has 4 x 400gb SSD in a raid 10 config (the vm's a re stored on the local raid 10 disks)

Our total db size for the main db is 47953 MB (innodb engine).

We use a mysqldump script to backup on the current physical servers (lower spec using debian lenny and ext3 and using LVM) on the same db this dump took about 15 mins to a local nfs store.

Heres the mysqldump part of the backup script for your viewing:

    mysqldump --opt --triggers --events --routines
    

On the new servers the same backup takes about 45 minutes to the same nfs store (both servers yield the same results also writing locally)

We've tried the following to speed up the process (none improved dump speeds):

    mysqldump --quick and --single-transction
    

reduced innodb_log_file_size (this was one of the variables which differed so i thought this might be the caused)

We've asked our hosting company to check RAID and disk consistency just as precuation and i'm still waiting results of this.

Heres the cnf of the current/new servers:

Current:

    [mysqld]
    federated
    innodb_buffer_pool_size=40G
    innodb_log_file_size=256M
    innodb_log_buffer_size=6M
    innodb_flush_log_at_trx_commit=2
    innodb_flush_method=O_DIRECT
    innodb_file_per_table
    transaction-isolation=READ-COMMITTED
    max_connections=1000
    log-bin=mysql.bin
    binlog-format=MIXED
    server-id=1
    default-storage-engine=InnoDB
    thread_cache_size=24
    tmp_table_size=128M
    max_heap_table_size=128M
    long_query_time=3
    expire_logs_days=5
    net_read_timeout=5000
    net_write_timeout=5000
    max_allowed_packet=3G
    group_concat_max_len=32M
    binlog_cache_size=1M
    table_open_cache=2048
    table_definition_cache=1024
    join_buffer_size=1M
    innodb_lock_wait_timeout=700
    skip-name-resolve
    query_cache_size=256M
    bind_address=0.0.0.0
    

New

    [mysqld]
    socket=/tmp/mysql.sock
    pid-file=/tmp/mysqld.pid
    basedir=/usr/local/mysql
    datadir=/usr/local/mysql/data
    innodb_buffer_pool_size=216G
    innodb_io_capacity=200
    innodb_log_file_size=256M
    innodb_log_buffer_size=12M
    innodb_flush_log_at_trx_commit=2
    innodb_flush_method=O_DIRECT
    innodb_file_per_table
    transaction-isolation=READ-COMMITTED
    max_connections=2000
    log-bin=mysql.bin
    binlog-format=MIXED
    server-id=1
    default-storage-engine=InnoDB
    thread_cache_size=48
    tmp_table_size=384M
    max_heap_table_size=384M
    long_query_time=3
    expire_logs_days=5
    net_read_timeout=5000
    net_write_timeout=5000
    max_allowed_packet=3G
    group_concat_max_len=32M
    binlog_cache_size=1M
    table_open_cache=4728
    open_files_limit=9456
    table_definition_cache=1024
    join_buffer_size=1M
    innodb_lock_wait_timeout=700
    skip-name-resolve
    query_cache_size=128M
    bind_address=0.0.0.0
    

Now i have an idea that it might be down to ext4 FS and setting the barrier=0 in /etc/fstab may help this (but this has its caveats).

I also wonder if my buffer pool may be waaaaay to high for the datasize (i've gone with the defacto standard of 70-80% of available ram for buffer pool size).

Any advise on this would be greatly appreciated as i'm a little stumped on this one!

EDIT

Forgot to mention we use mysql 5.5.21 on both servers

Measure
Measure
