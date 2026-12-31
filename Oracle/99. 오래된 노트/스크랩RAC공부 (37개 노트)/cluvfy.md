Performing pre-checks for cluster services setup
Checking node reachability...
Node reachability check passed from node "racsrc01"
Checking user equivalence...
User equivalence check passed for user "oracle"
Checking node connectivity...
Checking hosts config file...
Verification of the hosts config file successful
Node connectivity passed for subnet "192.168.18.0" with node(s) racsrc02,racsrc01
TCP connectivity check passed for subnet "192.168.18.0"
Node connectivity passed for subnet "192.168.0.0" with node(s) racsrc02,racsrc01
TCP connectivity check passed for subnet "192.168.0.0"
Node connectivity passed for subnet "192.168.3.0" with node(s) racsrc02,racsrc01
TCP connectivity check passed for subnet "192.168.3.0"
Interfaces found on subnet "192.168.18.0" that are likely candidates for VIP are:
racsrc02 eth0:192.168.18.141
racsrc01 eth0:192.168.18.140
Interfaces found on subnet "192.168.0.0" that are likely candidates for a private interconnect are:
racsrc02 eth1:192.168.0.132
racsrc01 eth1:192.168.0.131
Interfaces found on subnet "192.168.3.0" that are likely candidates for a private interconnect are:
racsrc02 eth2:192.168.3.132
racsrc01 eth2:192.168.3.131
Checking subnet mask consistency...
Subnet mask consistency check passed for subnet "192.168.18.0".
Subnet mask consistency check passed for subnet "192.168.0.0".
Subnet mask consistency check passed for subnet "192.168.3.0".
Subnet mask consistency check passed.
Node connectivity check passed
Checking multicast communication...
Checking subnet "192.168.18.0" for multicast communication with multicast group "230.0.1.0"...
Check of subnet "192.168.18.0" for multicast communication with multicast group "230.0.1.0" passed.
Checking subnet "192.168.0.0" for multicast communication with multicast group "230.0.1.0"...
Check of subnet "192.168.0.0" for multicast communication with multicast group "230.0.1.0" passed.
Checking subnet "192.168.3.0" for multicast communication with multicast group "230.0.1.0"...
Check of subnet "192.168.3.0" for multicast communication with multicast group "230.0.1.0" passed.
Check of multicast communication passed.
Checking ASMLib configuration.
Check for ASMLib configuration passed.
Total memory check passed
Available memory check passed
Swap space check passed
Free disk space check passed for "racsrc02:/tmp"
Free disk space check passed for "racsrc01:/tmp"
Check for multiple users with UID value 54321 passed
User existence check passed for "oracle"
Group existence check passed for "oinstall"
Group existence check passed for "dba"
Membership check for user "oracle" in group "oinstall" \[as Primary\] passed
Membership check for user "oracle" in group "dba" passed
Run level check passed
Hard limits check passed for "maximum open file descriptors"
Soft limits check passed for "maximum open file descriptors"
Hard limits check passed for "maximum user processes"
Soft limits check passed for "maximum user processes"
System architecture check passed
Kernel version check passed
Kernel parameter check passed for "semmsl"
Kernel parameter check passed for "semmns"
Kernel parameter check passed for "semopm"
Kernel parameter check passed for "semmni"
Kernel parameter check passed for "shmmax"
Kernel parameter check passed for "shmmni"
Kernel parameter check passed for "shmall"
Kernel parameter check passed for "file-max"
Kernel parameter check passed for "ip_local_port_range"
Kernel parameter check passed for "rmem_default"
Kernel parameter check passed for "rmem_max"
Kernel parameter check passed for "wmem_default"
Kernel parameter check passed for "wmem_max"
Kernel parameter check passed for "aio-max-nr"
Package existence check passed for "binutils"
Package existence check passed for "compat-libcap1"
Package existence check passed for "compat-libstdc++-33(x86_64)"
Package existence check passed for "libgcc(x86_64)"
Package existence check passed for "libstdc++(x86_64)"
Package existence check passed for "libstdc++-devel(x86_64)"
Package existence check passed for "sysstat"
Package existence check passed for "gcc"
Package existence check passed for "gcc-c++"
Package existence check passed for "ksh"
Package existence check passed for "make"
Package existence check passed for "glibc(x86_64)"
Package existence check passed for "glibc-devel(x86_64)"
Package existence check passed for "libaio(x86_64)"
Package existence check passed for "libaio-devel(x86_64)"
Check for multiple users with UID value 0 passed
Current group ID check passed
Starting check for consistency of primary group of root user
Check for consistency of root user's primary group passed
Starting Clock synchronization checks using Network Time Protocol(NTP)...
NTP Configuration file check started...
No NTP Daemons or Services were found to be running
Clock synchronization check using Network Time Protocol(NTP) passed
Core file name pattern consistency check passed.
User "oracle" is not part of "root" group. Check passed
Default user file creation mask check passed
Checking consistency of file "/etc/resolv.conf" across nodes
WARNING:
PRVF-5640 : Both search and domain entries are present in file "/etc/resolv.conf" on the following nodes: racsrc02,racsrc01
domain entry in file "/etc/resolv.conf" is consistent across nodes
All nodes have one domain entry defined in file "/etc/resolv.conf"
Checking all nodes to make sure that domain is "localdomain" as found on node "racsrc02"
All nodes of the cluster have same value for 'domain'
search entry in file "/etc/resolv.conf" is consistent across nodes
All nodes have one search entry defined in file "/etc/resolv.conf"
PRVF-5636 : The DNS response time for an unreachable node exceeded "15000" ms on following nodes: racsrc02,racsrc01
File "/etc/resolv.conf" is not consistent across nodes
Time zone consistency check passed

Pre-check for cluster services setup was unsuccessful on all the nodes.
