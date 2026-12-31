---
source: https://github.com/yoshinorim/mha4mysql-manager/issues/89
---
### Join GitHub today

GitHub is home to over 40 million developers working together to host and review code, manage projects, and build software together.

[Sign up](https://github.com/join?source=prompt-issue-show&source_repo=yoshinorim%2Fmha4mysql-manager)

New issue

# masterha_check_repl occur "There is no alive server. We can't do failover" error #89

 ![[embedded.svg]] Closed
[scuhzq](https://github.com/scuhzq) opened this issue on 28 Dec 2017 · 4 comments

## Comments

[![[14883790.png|40x40]]](https://github.com/scuhzq)

![[embedded 1.svg]]

### **[scuhzq](https://github.com/scuhzq)** commented [on 28 Dec 2017](https://github.com/yoshinorim/mha4mysql-manager/issues/89#issue-284878750)

When I use masterha_check_repl --conf=/usr/local/mha/app.cnf to check master-slave replication status， it occurs an error.
But the ssh and masterha_secondary_check execute success，and I use the user and repl_user configure in app.cnf can success access mysql.

\[error\]\[/usr/local/share/perl5/MHA/ServerManager.pm, ln188\] There is no alive server. We can't do failover
\[error\]\[/usr/local/share/perl5/MHA/MasterMonitor.pm, ln427\] Error happened on checking configurations. at /usr/local/share/perl5/MHA/MasterMonitor.pm line 329
\[error\]\[/usr/local/share/perl5/MHA/MasterMonitor.pm, ln525\] Error happened on monitoring servers.

[![[14883790.png|40x40]]](https://github.com/scuhzq)

![[embedded 2.svg]]

Author This user is the author of this issue.

### **[scuhzq](https://github.com/scuhzq)** commented [on 28 Dec 2017](https://github.com/yoshinorim/mha4mysql-manager/issues/89#issuecomment-354260830)

My mha version is the latest from the source code build.

[![[9590209.png|40x40]]](https://github.com/peng19832)

![[embedded 3.svg]]

### **[peng19832](https://github.com/peng19832)** commented [on 29 Dec 2017](https://github.com/yoshinorim/mha4mysql-manager/issues/89#issuecomment-354385645) •

edited ![[embedded 4.svg]] 

try this
manager:
[![[34427638-823e6ee4-ec7f-11e7-8c7e-712652a0cfba.jpg|647x439]]](https://user-images.githubusercontent.com/9590209/34427638-823e6ee4-ec7f-11e7-8c7e-712652a0cfba.jpg)
[![[34427640-85740664-ec7f-11e7-9be7-369eaae75ed8.jpg|647x184]]](https://user-images.githubusercontent.com/9590209/34427640-85740664-ec7f-11e7-9be7-369eaae75ed8.jpg)

node:
[![[34427644-8f3eff96-ec7f-11e7-8051-bfd51308c75f.jpg|551x280]]](https://user-images.githubusercontent.com/9590209/34427644-8f3eff96-ec7f-11e7-8051-bfd51308c75f.jpg)

[![[14883790.png|40x40]]](https://github.com/scuhzq)

![[embedded 5.svg]]

Author This user is the author of this issue.

### **[scuhzq](https://github.com/scuhzq)** commented [on 1 Jan 2018](https://github.com/yoshinorim/mha4mysql-manager/issues/89#issuecomment-354617678)

thanks for you reply, this works well.

[![[1330700 1.png|40x40]]](https://github.com/grypyrg)

![[embedded 6.svg]]

Collaborator This user has been invited to collaborate on the mha4mysql-manager repository.

### **[grypyrg](https://github.com/grypyrg)** commented [on 18 Jan 2018](https://github.com/yoshinorim/mha4mysql-manager/issues/89#issuecomment-358487708)

Duplicate ofThis issue is a duplicate of #61 [#61](https://github.com/yoshinorim/mha4mysql-manager/issues/61)

![[embedded 7.svg]]
[![[1330700.png|20x20]]](https://github.com/grypyrg) [grypyrg](https://github.com/grypyrg) marked this as a duplicate of [#61](https://github.com/yoshinorim/mha4mysql-manager/issues/61) [on 18 Jan 2018](https://github.com/yoshinorim/mha4mysql-manager/issues/89#event-1429400511)

![[embedded 8.svg]]
[![[1330700.png|20x20]]](https://github.com/grypyrg) [grypyrg](https://github.com/grypyrg) closed this [on 18 Jan 2018](https://github.com/yoshinorim/mha4mysql-manager/issues/89#event-1429400513)

[Sign up for free](https://github.com/join?source=comment-repo) **to join this conversation on GitHub**. Already have an account? [Sign in to comment](https://github.com/login?return_to=https%3A%2F%2Fgithub.com%2Fyoshinorim%2Fmha4mysql-manager%2Fissues%2F89)

Assignees
No one assigned

Labels
None yet

Projects
None yet

Milestone
No milestone

3 participants
 [![[14883790.png|26x26]]](https://github.com/scuhzq)[![[9590209.png|26x26]]](https://github.com/peng19832)[![[1330700 2.png|26x26]]](https://github.com/grypyrg)
