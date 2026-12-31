---
source: https://stackoverflow.com/questions/40219063/permission-denied-after-visudo-nopasswd-set-for-port-command
---
\-3

I am trying to prevent bash to ask for `sudo` permission to run the `port command` (OSX packet manager) adding it to `visudo`. I basically tried to follow this [SO thread](https://stackoverflow.com/questions/8474830/visudo-nopasswd-not-working) but I still get an error

``manfredo@cave05:~$ port selfupdate --->  Updating MacPorts base sources using rsync Error: Error synchronizing MacPorts sources: command execution failed Please run `port -v selfupdate' for details. Error: /opt/local/bin/port: port selfupdate failed: Error synchronizing MacPorts sources: command execution failed``

The same `selfupdate` command runs smoothly if I `sudo` it.

My `visudo` has the following lines

`# User privilege specification   root     ALL=(ALL) ALL   %admin   ALL=(ALL) ALL   %admin ALL=(ALL) NOPASSWD: /opt/local/bin/port`

and I also tried susbtituitng the last line with

`<user_name> ALL=(ALL) NOPASSWD: /opt/local/bin/port`

What am I missing? Also can someone explain the syntax of the last line of the `visudo` file.

[linux](https://stackoverflow.com/questions/tagged/linux) [bash](https://stackoverflow.com/questions/tagged/bash) [sudo](https://stackoverflow.com/questions/tagged/sudo) [macports](https://stackoverflow.com/questions/tagged/macports) [visudo](https://stackoverflow.com/questions/tagged/visudo)

[share](https://stackoverflow.com/q/40219063)|[improve this question](https://stackoverflow.com/posts/40219063/edit)

[edited May 23 '17 at 12:19](https://stackoverflow.com/posts/40219063/revisions)
[![[a007be5a61f6aa8f3e85ae2fc18dd66e.png|32x32]]](https://stackoverflow.com/users/-1/community)
[Community](https://stackoverflow.com/users/-1/community)**♦**
**1**1

asked Oct 24 '16 at 12:57
[![[6f8383141523d10d4af79c217a3fa21a.png|32x32]]](https://stackoverflow.com/users/1537990/manfredo)
[Manfredo](https://stackoverflow.com/users/1537990/manfredo)
**574**1528

		You simply don't execute the `port` command with `sudo`. What do you expect? It looks like you don't understand what `sudo` is doing. – [hek2mgl](https://stackoverflow.com/users/171318/hek2mgl) [Oct 24 '16 at 13:03](https://stackoverflow.com/questions/40219063/permission-denied-after-visudo-nopasswd-set-for-port-command#comment67701552_40219063) ![[embedded 9.svg]]
	

		Well that's exactly what I want to do. To run a command that needs `sudo` without having to type `sudo` in front of it. It seems quite clear to me. Also calm down, your tone is irritating. – [Manfredo](https://stackoverflow.com/users/1537990/manfredo) [Oct 24 '16 at 13:06](https://stackoverflow.com/questions/40219063/permission-denied-after-visudo-nopasswd-set-for-port-command#comment67701665_40219063)
	
		Two downvotes and as usual no comment. Reading on the -1 arrow I read "not show any research effort, unclear or not useful" I don't know for the latter but the I researched my question and tried to write it as clear as possible. – [Manfredo](https://stackoverflow.com/users/1537990/manfredo) [Oct 24 '16 at 13:08](https://stackoverflow.com/questions/40219063/permission-denied-after-visudo-nopasswd-set-for-port-command#comment67701762_40219063)
	
		I'm sorry, I was just saying that you don't understand `sudo`, or how to call programs from the commandline - which is obviously the case. And I've asked you what you expect, because that is hard to get for somebody who reads your question. If you want to run `port` always with `sudo` without typing the `sudo` command explicitly, you can create a bash alias, like this `alias port='sudo port'` – [hek2mgl](https://stackoverflow.com/users/171318/hek2mgl) [Oct 24 '16 at 13:14](https://stackoverflow.com/questions/40219063/permission-denied-after-visudo-nopasswd-set-for-port-command#comment67701992_40219063)
	
		No it is not hard to get, and no it is not obviously the case. I often use `sudo` and often run programs from the command line. Does this mean I understand perfectly all about `sudo` and command line, surely not. Does it mean I don't understand them? Neither. But is your tone still irritating? Surely yes. If I alias `port` with `sudo port` I will still be asked for my password when I run the `port` command. What I want is to be able to run a certain command which usually requires `sudo` without the `sudo` in front of the command. – [Manfredo](https://stackoverflow.com/users/1537990/manfredo) [Oct 24 '16 at 13:23](https://stackoverflow.com/questions/40219063/permission-denied-after-visudo-nopasswd-set-for-port-command#comment67702329_40219063)
	

[show **2** more comments](https://stackoverflow.com/questions/40219063/permission-denied-after-visudo-nopasswd-set-for-port-command#)

## 1 Answer

[active](https://stackoverflow.com/questions/40219063/permission-denied-after-visudo-nopasswd-set-for-port-command?answertab=active#tab-top) [oldest](https://stackoverflow.com/questions/40219063/permission-denied-after-visudo-nopasswd-set-for-port-command?answertab=oldest#tab-top) [votes](https://stackoverflow.com/questions/40219063/permission-denied-after-visudo-nopasswd-set-for-port-command?answertab=votes#tab-top)

1
![[embedded 10.svg]]

You actually want to achieve two things:

### 1\. Making it possible to run `sudo port` without the need to enter a password.

You already solved that by adding the following line to `/etc/sudoers`:

`%admin ALL=(ALL) NOPASSWD: /opt/local/bin/port`

### 2\. Making it possible to run `sudo port` without the need to explicitely type `sudo`

This can be done by an shell alias. Since the question is tagged `bash` I assume your shell is bash. In that case modify your `.bashrc` and add the following line:

`alias port='sudo port'`

Start a new shell and it should work.

[share](https://stackoverflow.com/a/40221619)|[improve this answer](https://stackoverflow.com/posts/40221619/edit)

answered Oct 24 '16 at 15:03
[![[ePRKy.jpg|32x32]]](https://stackoverflow.com/users/171318/hek2mgl)
[hek2mgl](https://stackoverflow.com/users/171318/hek2mgl)
**109k**13151175

## Your Answer

### Sign up or [log in](https://stackoverflow.com/users/login?ssrc=question_page&returnurl=https%3a%2f%2fstackoverflow.com%2fquestions%2f40219063%2fpermission-denied-after-visudo-nopasswd-set-for-port-command%23new-answer)

![[embedded 11.svg]] Sign up using Google
![[embedded 12.svg]] Sign up using Facebook
![[embedded 13.svg]] Sign up using Email and Password

### Post as a guest

Name

Email

Required, but never shown

By clicking "Post Your Answer", you agree to our [terms of service](https://stackoverflow.com/legal/terms-of-service/public), [privacy policy](https://stackoverflow.com/legal/privacy-policy) and [cookie policy](https://stackoverflow.com/legal/cookie-policy)

## Not the answer you're looking for? Browse other questions tagged [linux](https://stackoverflow.com/questions/tagged/linux) [bash](https://stackoverflow.com/questions/tagged/bash) [sudo](https://stackoverflow.com/questions/tagged/sudo) [macports](https://stackoverflow.com/questions/tagged/macports) [visudo](https://stackoverflow.com/questions/tagged/visudo) or [ask your own question](https://stackoverflow.com/questions/ask).
