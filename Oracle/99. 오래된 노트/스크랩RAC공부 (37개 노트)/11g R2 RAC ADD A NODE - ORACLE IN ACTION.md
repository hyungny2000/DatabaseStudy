---
source: http://oracleinaction.com/add-node/
---
11g R2 RAC: ADD A NODE

[November 10, 2012](http://oracleinaction.com/add-node/)[11g R2 RAC](http://oracleinaction.com/category/11g-r2-rac/), [Uncategorized](http://oracleinaction.com/category/uncategorized/)

11g R2 RAC has extremely simplified the process of adding a node to the cluster as compared to 10g RAC or 11g R1 RAC.  To know the  procedure to add a node in 10g RAC or 11g R1 RAC pls visit click [here](http://ashishdba.blogspot.in/2012/10/node-addition-in-10g.html).
Now, after the introduction of SCAN and GPNP, we need to follow very simple steps.
**Current scenario:**
I have two nodes in the cluster presently.
**Host names :**
\- host01.example.com

\- host02.example.com
**Node to be added :** 
\- host03.example.com
**Procedure:**
————————————
 **Prepare the machine for third node**
————————————
 — Set kernel parameters
 — Install required rpm’s
 — Create users/groups
  **— configure oracleasm**
root@host03#oracleasm configure -i
                       oracleasm exit
                       oracleasm init
                       oracleasm scandisks
                       oracleasm listdisks
              all asm disks will be listed
**– Configure ssh connectivity for grid user among all 3 nodes –**
   –  On  node3 as grid user
\[grid@host03 .ssh\]$ssh-keygen -t rsa

                             ssh-keygen -t dsa

                             cd /home/grid/.ssh
                              cat \*.pub > host03

                             scp host03 host01:/home/grid/.ssh/
\[grid@host03 .ssh\] $ssh host01 
                           **– Enter password**
 \[grid@host01 ~\]$cd /home/grid/.ssh

                          cat host03 >> authorized_keys

                         scp authorized_keys host02:/home/grid/.ssh/
                         scp authorized_keys host03:/home/grid/.ssh/
**– Test ssh connectivity on all 3 nodes as grid user –**
– run following  on all 3 nodes twice as grid user–
echo ssh host01 hostname >> a.sh
echo ssh host02 hostname >> a.sh
echo ssh host03 hostname >> a.sh
echo ssh host01-priv hostname >> a.sh
echo ssh host02-priv hostname >> a.sh
echo ssh host03-priv hostname  >> a.sh

chmod +x a.sh

./a.sh
**– Run cluster verify to check that host03 can be added as node –**
grid host01# cluvfy stage -pre crsinst -n host03 -verbose
**– if time synchronization problem, restart ntpd service on each node**
– Error grid is not a member of dba group – ignore
grid@host01 ~\]$. oraenv –+ASM1
\[grid@host01 ~\]$ cd /u01/app/11.2.0/grid/oui/bin
**– Add node** 
\[grid@host01 bin\]$./addNode.sh -silent “CLUSTER_NEW_NODES={host03}” “CLUSTER_NEW_VIRTUAL_HOSTNAMES={host03-vip}”
**– Execute oraInstroot.sh and root.sh on node3  as root –**
\[root@host03\]#/u01/app/oraInventory/oraInstroot.sh
                         /u01/app/11.2.0/grid/root.sh
**– check from host01 that node has been added –**
host01 grid > crsctl stat res -t
**– Start any resources if they are not up already –**
host01 grid > crsctl start resource <resource name>

After you have added a node, in case you want to clone database home on that node, please click [here](http://oracleinaction.com/clone-db-home/).

**References**:
<http://www.idevelopment.info/data/Oracle/DBA_tips/Oracle11gRAC/CLUSTER_22.shtml>
—————————————————————————-

**Related links:**  
[Home](http://oracleinaction.com/)
[11gR2 RAC Index](http://oracleinaction.com/11gr2rac/)
[11g R2 RAC: Add Back Deleted Node](http://oracleinaction.com/add-back-deleted-node/)
[11g R2 RAC: Clone Database Home](http://oracleinaction.com/clone-db-home/)
[11g R2 RAC: Convert Non RAC Database To RAC Database Using Rconfig](http://oracleinaction.com/rconfig/) 
[11g R2 RAC : Delete A Node](http://oracleinaction.com/delete-node/)
[Add Instance Manually](http://oracleinaction.com/add-instance-manual/) 

———————–

### Share this:

- [LinkedIn](http://oracleinaction.com/add-node/?share=linkedin&nb=1)

- [Facebook](http://oracleinaction.com/add-node/?share=facebook&nb=1)
- [Google](http://oracleinaction.com/add-node/?share=google-plus-1&nb=1)
- [Twitter](http://oracleinaction.com/add-node/?share=twitter&nb=1)
- [StumbleUpon](http://oracleinaction.com/add-node/?share=stumbleupon&nb=1)
- [Email](http://oracleinaction.com/add-node/?share=email&nb=1)
- [Print](http://oracleinaction.com/add-node/#print)

### Like this:

[ Like](http://widgets.wp.com/likes/#)
Be the first to like this.

### _Related_

[11g R2 RAC : DELETE A NODE](http://oracleinaction.com/delete-node/)November 10, 2012In "11g R2 RAC"

[11g R2 RAC: CONVERT NON RAC DATABASE TO RAC DATABASE USING RCONFIG](http://oracleinaction.com/rconfig/)December 28, 2012In "11g R2 RAC"

[ADD INSTANCE MANUALLY](http://oracleinaction.com/add-instance-manual/)February 27, 2013In "11g R2 RAC"

# Post navigation

[← 11g R2 RAC: CLONE DATABASE HOME](http://oracleinaction.com/clone-db-home/) [11g R2 RAC : DELETE A NODE →](http://oracleinaction.com/delete-node/)

## 10 thoughts on “11g R2 RAC: ADD A NODE”

1. **Emir**
	[July 21, 2013 at 11:11 pm](http://oracleinaction.com/add-node/#comment-242)
	
	Its really nice
	
	[Reply](http://oracleinaction.com/add-node/?replytocom=242#respond)
	
2. **ajeetdba**
	[May 4, 2014 at 8:40 am](http://oracleinaction.com/add-node/#comment-793)
	
	bro i have running ./addnode.sh script on oracle user connect to grid user \[oracle@rac3\]$cd $GRID_HOME/oui/bin then run script ./addnode .sh but its takes 10 and more why its take 10hrs or more time
	
	[Reply](http://oracleinaction.com/add-node/?replytocom=793#respond)
	
3. **ajeetdba**
	[May 4, 2014 at 8:41 am](http://oracleinaction.com/add-node/#comment-794)
	
	sorry its connect to grid_home not grid user
	
	[Reply](http://oracleinaction.com/add-node/?replytocom=794#respond)
	1. **[Anju Garg](http://oracleinaction.com/)**
		[May 12, 2015 at 10:52 pm](http://oracleinaction.com/add-node/#comment-4502)
		
		Hi Gyanendra
		
		You are correct. We need to update DNS / /etc/hosts with the new hostname. In my set up I was using DNS in which entry for host03 was already there.
		
		Regards
		Anju Garg
		
		[Reply](http://oracleinaction.com/add-node/?replytocom=4502#respond)
		

		**Eric**
	[October 13, 2015 at 2:15 pm](http://oracleinaction.com/add-node/#comment-5782)
	
	awesome article keep it up:) we need more articles like this ,
	
	[Reply](http://oracleinaction.com/add-node/?replytocom=5782#respond)
	1. **[Anju Garg](http://oracleinaction.com/)**
		[January 4, 2016 at 8:18 am](http://oracleinaction.com/add-node/#comment-6025)
		
		Pls refer to following post:
		<http://oracleinaction.com/prvf-5636/>
		
		Hope it helps
		
		Anju
		
		[Reply](http://oracleinaction.com/add-node/?replytocom=6025#respond)
		

1. **[Anju Garg](http://oracleinaction.com/)**
	[June 26, 2016 at 11:25 am](http://oracleinaction.com/add-node/#comment-7388)
	
	Hi Basheer,
	
	addnode.sh is available in both grid home and database home. It copies binaries for the respective home to the new node and also installs the same.
	
	regards
	Anju
	
	[Reply](http://oracleinaction.com/add-node/?replytocom=7388#respond)
	

### Your comments and suggestions are welcome!
