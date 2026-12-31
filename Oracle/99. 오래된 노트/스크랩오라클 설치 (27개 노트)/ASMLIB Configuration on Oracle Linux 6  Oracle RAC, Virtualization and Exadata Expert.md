---
source: http://www.dbaexpert.com/blog/asmlib-configuration-on-oracle-linux-6/
---
[Feb 20](http://www.dbaexpert.com/blog/asmlib-configuration-on-oracle-linux-6/)

# [ASMLIB Configuration on Oracle Linux 6](http://www.dbaexpert.com/blog/asmlib-configuration-on-oracle-linux-6/)

by [ckim](http://www.dbaexpert.com/blog/author/ckim/)
Comments are off for this post

We are assuming that you have already installed kmod-oracleasm and oracleasm-support RPMs with yum:

[?](http://www.dbaexpert.com/blog/asmlib-configuration-on-oracle-linux-6/#)

|     |     |
| :--- | :--- |
| 1<br>2 | `# yum install kmod-oracleasm -y`<br>`# yum install oracleasm-support -y` |

For Red Hat Linux, you can download kmod-oracleasm from their support site. [Check out my previous blog on where to download kmod-oracleasm for Red Hat 6.4 and above](http://www.dbaexpert.com/blog/red-hat6-support-for-asmlib/).

oracleasmlib is not available from the default yum repository. You can pull the oracleasmlib RPM from [Oracle’s ASMLIB page for Oracle Linux 6](http://www.oracle.com/technetwork/server-storage/linux/asmlib/ol6-1709075.html):

[?](http://www.dbaexpert.com/blog/asmlib-configuration-on-oracle-linux-6/#)

|     |     |
| :--- | :--- |
| 1<br>2<br>3 | `[root@rac01 software]# rpm -ihv oracleasmlib-2.0.4-1.el6.x86_64.rpm`<br>`Preparing...                ########################################### [100%]`<br>   `1:oracleasmlib           ########################################### [100%]` |

After we install the RPMs, we need to configure ASMLIB to scan immediately and to re-start on reboot for the Oracle user.

[?](http://www.dbaexpert.com/blog/asmlib-configuration-on-oracle-linux-6/#)

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14 | `[root@rac01 software]# oracleasm configure -i`<br>`Configuring the Oracle ASM library driver.`<br><br>`This will configure the` `on``-boot properties` `of` `the Oracle ASM library`<br>`driver.  The following questions will determine whether the driver` `is`<br>`loaded` `on` `boot` `and` `what permissions it will have.  The` `current` `values`<br>`will be shown` `in` `brackets (``'[]'``).  Hitting <ENTER> without typing an`<br>`answer will keep that` `current` `value.  Ctrl-C will abort.`<br><br>`Default` `user` `to` `own the driver interface []: oracle`<br>`Default` `group` `to` `own the driver interface []: dba`<br>`Start Oracle ASM library driver` `on` `boot (y/n) [n]: y`<br>`Scan` `for` `Oracle ASM disks` `on` `boot (y/n) [y]:`<br>`Writing Oracle ASM library driver configuration: done` |

As the final step in the process, we need to initialize ASMLIB and confirm that it was successfully started:

[?](http://www.dbaexpert.com/blog/asmlib-configuration-on-oracle-linux-6/#)

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9 | `[root@rac01 software]# oracleasm init`<br>`Creating /dev/oracleasm mount point: /dev/oracleasm`<br>`Loading module` `"oracleasm"``: oracleasm`<br>`Configuring` `"oracleasm"` `to` `use device physical block` `size`<br>`Mounting ASMlib driver filesystem: /dev/oracleasm`<br><br>`[root@rac01 software]# oracleasm status`<br>`Checking if ASM` `is` `loaded: yes`<br>`Checking if /dev/oracleasm` `is` `mounted: yes` |

Posted by Charles Kim, Oracle ACE Director

Posted in [ASM](http://www.dbaexpert.com/blog/category/asm/), [Linux](http://www.dbaexpert.com/blog/category/linux/), [RAC](http://www.dbaexpert.com/blog/category/rac/)
Share this post, let the world know

		[Tweet](https://twitter.com/intent/tweet?original_referer=http%3A%2F%2Fwww.dbaexpert.com%2Fblog%2Fasmlib-configuration-on-oracle-linux-6%2F&ref_src=twsrc%5Etfw&text=ASMLIB%20Configuration%20on%20Oracle%20Linux%206&tw_p=tweetbutton&url=http%3A%2F%2Fwww.dbaexpert.com%2Fblog%2Fasmlib-configuration-on-oracle-linux-6%2F)
	
		<https://plus.google.com/share?app=110&url=http%3A%2F%2Fwww.dbaexpert.com%2Fblog%2Fasmlib-configuration-on-oracle-linux-6%2F>
	
		

[**← Prev post**](http://www.dbaexpert.com/blog/noncdb_to_pdb-sample-output/) [**Next post →**](http://www.dbaexpert.com/blog/vmware-clone-to-template-and-provisioning-from-template/)

* * *

Comments are closed
