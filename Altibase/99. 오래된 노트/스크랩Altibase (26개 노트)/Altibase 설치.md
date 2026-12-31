\[root@altidb02 ~\]# echo 2147483648 > /proc/sys/kernel/shmmax
\[root@altidb02 ~\]# echo 4096 > /proc/sys/kernel/shmmni
\[root@altidb02 ~\]# echo 200 32000 512 5029 > /proc/sys/kernel/sem
\[root@altidb02 ~\]# echo 30 > /p roc/sys/vm/swappiness
\[root@altidb02 ~\]# su - altibase
\[altibase@altidb02 ~\]$ ls
altibase-HDB-server-6.5.1.1.2-LINUX-X86-64bit-release.run
\[altibase@altidb02 ~\]$ ./altibase-HDB-server-6.5.1.1.2-LINUX-X86-64bit-release.run
\----------------------------------------------------------------------------
Welcome to the ALTIBASE HDB Server 6.5.1.1.2 setup wizard.

\----------------------------------------------------------------------------
Installation Directory

Please specify the installation directory for ALTIBASE HDB Server 6.5.1.1.2

Installation directory \[/home/altibase/altibase-HDB-server-6.5.1\]:

Please select the installation type.

Installation type

\[1\] Full installation: full package install
\[2\] Patch: patch package install
Please choose an option \[1\] : 1

\----------------------------------------------------------------------------
Pre-Installation Requirements for ALTIBASE HDB

It is first necessary to set your system environment to ensure that ALTIBASE HDB
will run properly. Before installing ALTIBASE HDB, the kernel parameter values
must be set using the root user account. The kernel parameter values may be
modified after installation; however, they must be set prior to starting
ALTIBASE HDB.

Please refer to the installation manual and pre_install.sh script file.
(pre_install.sh: '$Altibase_install_dir'/install/pre_install.sh)

\================ LINUX ================
\[ How to modify kernel parameter values \]

echo 512 32000 512 512 > /proc/sys/kernel/sem
echo 872415232 > /proc/sys/kernel/shmall

\# shmall
If it is desired to use ALTIBASE HDB in shared memory mode, the value of
'shmall' must be set. This value determines the maximum size of an Altibase
database.

Press \[Enter\] to continue :
These values must be set in order for ALTIBASE HDB to operate properly.
They must be set such that they are suitable for the system configuration.

\=====================================

Press \[Enter\] to continue :

\----------------------------------------------------------------------------
ALTIBASE HDB Property Settings
Step 1: Basic Database Operation Properties

Database name \[mydb\]: altidb02

ALTIBASE HDB connection port number (1024-65535)      \[20300\]:

Maximum size of memory database

\- MIN value: 16M (K = kB, M = MB, G = GB) \[2G\]:

Buffer area size for caching disk-based database pages

\- MIN value: 1M (K = kB, M = MB, G = GB) \[128M\]:

Do you want to create a database after the installation process is complete?

\[1\] YES
\[2\] NO
Please choose an option \[1\] : 1

\----------------------------------------------------------------------------
ALTIBASE HDB Property Settings
Step 2: Database Creation Properties

Initial database size
\- 4M-2G (K = kB,M = MB,G = GB) \[10M\]:

Database archive logging mode

\[1\] No archivelog
\[2\] Archivelog
Please choose an option \[1\] : 1

Database character set

\[1\] UTF-8
\[2\] MS949
\[3\] US7ASCII
\[4\] KO16KSC5601
\[5\] BIG5
\[6\] GB231280
\[7\] MS936
\[8\] SHIFT-JIS
\[9\] EUC-JP
\[10\] MS932
Please choose an option \[1\] : 2

National character set

\[1\] UTF-8
\[2\] UTF-16
Please choose an option \[1\] : 1

\----------------------------------------------------------------------------
ALTIBASE HDB Property Settings
Step 3: Set Database Directories

Default disk database directory \[/home/altibase/altibase-HDB-server-6.5.1/dbs\]:

Memory database directory \[/home/altibase/altibase-HDB-server-6.5.1/dbs\]:

Archive log directory \[/home/altibase/altibase-HDB-server-6.5.1/arch_logs\]:

Transaction log directory \[/home/altibase/altibase-HDB-server-6.5.1/logs\]:

\[Log Anchor file directories \]
ALTIBASE HDB maintains three sets of log anchor files. These files contain
important information
about the database. By default, they are located in the "logs" folder.
The location can be changed here or by modifying the contents of the ALTIBASE
HDB properties file,
which is named "altibase.properties".

Directory 1. \[/home/altibase/altibase-HDB-server-6.5.1/logs\]:

Directory 2. \[/home/altibase/altibase-HDB-server-6.5.1/logs\]:

Directory 3. \[/home/altibase/altibase-HDB-server-6.5.1/logs\]:

\----------------------------------------------------------------------------
Property Review

Please check your property settings.

To change these properties after installation is complete,
please modify the following file:
  /home/altibase/altibase-HDB-server-6.5.1/conf/altibase.properties.

1\. ALTIBASE HDB Property Settings:
    Step 1: Basic Database Operation Properties

    1) Database name:
         \[altidb02\]

    2) ALTIBASE HDB connection port number (1024-65535):
         \[20300\]

    3) Maximum size of memory database:
         \[2G\]

    4) Buffer area size for caching disk-based database pages:
         \[128M\]

2\. ALTIBASE HDB Property Settings:
Press \[Enter\] to continue :
    Step 2: Database Creation Properties

    1) Initial database size
         \[10M\]

    2) Database archive logging mode
         \[noarchivelog\]

    3) Database character set
         \[MS949\]

    4) National character set
         \[UTF8\]

3\. ALTIBASE HDB Property Settings:
    Step 3: Set Database Directories

    The database will not operate properly if any of these directories are
removed.

    1) Disk database directory:
         \[/home/altibase/altibase-HDB-server-6.5.1/dbs\]

Press \[Enter\] to continue :
    2) Memory database directory:
         \[/home/altibase/altibase-HDB-server-6.5.1/dbs\]

    3) Archive log directory:
         \[/home/altibase/altibase-HDB-server-6.5.1/arch_logs\]

    4) Transaction log directory:
         \[/home/altibase/altibase-HDB-server-6.5.1/logs\]

    5) Log Anchor file directories:
         Directory 1:
         \[/home/altibase/altibase-HDB-server-6.5.1/logs\]

         Directory 2:
         \[/home/altibase/altibase-HDB-server-6.5.1/logs\]

         Directory 3:
         \[/home/altibase/altibase-HDB-server-6.5.1/logs\]

Press \[Enter\] to continue :

\----------------------------------------------------------------------------
Setup is now ready to install ALTIBASE HDB Server 6.5.1.1.2.

Do you want to continue? \[Y/n\]: Y

\----------------------------------------------------------------------------
Please wait until the setup wizard finishes installing ALTIBASE HDB Server
6.5.1.1.2.

 Installing
 0% \_\_\_\_\_\_\_\_\_\_\_\_\_\_ 50% \_\_\_\_\_\_\_\_\_\_\_\_\_\_ 100%
 #########################################

\----------------------------------------------------------------------------
ALTIBASE HDB License

If a license has not been issued or if it has expired,
ALTIBASE HDB services will not start.

If this is the case, Please visit   http://support.altibase.com

Choose an option for ALTIBASE HDB license registration.

\[1\] I will input a license key.
\[2\] I will select a license file.
\[3\] I want to register an ALTIBASE HDB license later.
Please choose an option \[1\] : 3

Info: After you have obtained an ALTIBASE HDB license,
please move the license file to
/home/altibase/altibase-HDB-server-6.5.1/conf/

Press \[Enter\] to continue :
\----------------------------------------------------------------------------
ALTIBASE HDB Quick Setting Guide

\[  Installation complete  \]
Please refer to the file listed below to verify the ALTIBASE HDB version.
    /home/altibase/altibase-HDB-server-6.5.1/APatch/patchinfo

\[ Quick Guide to Making Settings in ALTIBASE HDB \]

1\. Set kernel variables using the root user account.
    run the '/home/altibase/altibase-HDB-server-6.5.1/install/pre_install.sh'
file
    - This script helps you make kernel parameter settings.

\================ LINUX ================
\[ How to modify kernel parameter values \]

echo 512 32000 512 512 > /proc/sys/kernel/sem
echo 872415232 > /proc/sys/kernel/shmall

\# shmall
If it is desired to use ALTIBASE HDB in shared memory mode, the value of
'shmall' must be set. This value determines the maximum size of an Altibase
Press \[Enter\] to continue :
database.

These values must be set in order for ALTIBASE HDB to operate properly.
They must be set such that they are suitable for the system configuration.

\=====================================

2\. Provide a license.
    Please rename and locate the license file as shown below.
    /home/altibase/altibase-HDB-server-6.5.1/conf/license

    If no license file has been issued or if the license file has expired,
    ALTIBASE HDB services will not start.
    In this case, please visit http://support.altibase.com

3\. Configure user environment variables (using the user account with which
ALTIBASE HDB was installed).
    Run the '/home/altibase/altibase-HDB-server-6.5.1/install/post_install.sh'
file
Press \[Enter\] to continue :
    under the account with which ALTIBASE HDB was installed.

    This script performs necessary post-installation configuration.

    1) Create the ALTIBASE HDB user environment file and apply it to the user
profile.
         (/home/altibase/altibase-HDB-server-6.5.1/conf/altibase_user.env)
    2) Create a database.

         If you selected 'YES' in response to the question about whether to
create
         a database after installation, at "ALTIBASE HDB Property setting step
1",
         a database will be automatically created.

         If you selected 'NO' in response to this question,
         you need to create a database manually.

         shell> server create \[DB Character Set\] \[National Character Set\]

4\. Start up and shut down the server
    shell> server start
Press \[Enter\] to continue :
    shell> server stop

5\. Connect to the database using iSQL
    shell> isql -s 127.0.0.1 -u SYS -p MANAGER

Press \[Enter\] to continue :

\----------------------------------------------------------------------------
Setup has finished installing the ALTIBASE HDB Server 6.5.1.1.2 on your host.

Info: \[Linux Env.\]
        Target : /home/altibase/altibase-HDB-server-6.5.1/conf/altibase_user.env

        created  ----------------------- Altibase environment setup file.
        added    ----------------------- ALTIBASE_HOME
        added    ----------------------- PATH
        added    ----------------------- LD_LIBRARY_PATH
        added    ----------------------- CLASSPATH

        export ----------------------- 'altibase_user.env'
        into '/home/altibase/.bash_profile'

\==============================================
Please perform \[re-login\]
or \[source /home/altibase/.bash_profile\]
or \[. /home/altibase/.bash_profile\]
\==============================================
Press \[Enter\] to continue :
\[altibase@altidb02 ~\]$
