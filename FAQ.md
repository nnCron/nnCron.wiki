# nnCron FAQ (Frequently Asked Questions with Answers)

1. [How to run nnCron in Windows Vista, 7, 8, 10?](#1-how-to-run-nncron-in-windows-vista-7-8-10)
2. [I like nnCron (nnCron LITE, nnBackup) very much. How can I help the developers?](#2-i-like-nncron-nncron-lite-nnbackup-very-much-how-can-i-help-the-developers)
3. [How can I subscribe to nnCron maillist?](#3-how-can-i-subscribe-to-nncron-maillist)
4. [What should I use, nnCron stable releases or nnCron beta versions?](#4-what-should-i-use-nncron-stable-releases-or-nncron-beta-versions)
5. [A particular nnCron task doesn't work on my PC! What do I need to do?](#5-a-particular-nncron-task-doesnt-work-on-my-pc-what-do-i-need-to-do)
6. [How to submit a bug-report?](#6-how-to-submit-a-bug-report)
7. [There are errors in my log file and 'nncron.out'? What do they means?](#7-there-are-errors-in-my-log-file-and-nncronout-what-do-they-means)
8. [There are numerical error codes in log file, 'nncron.out' and Forth console. Is it possible to display them in verbose mode?](#8-there-are-numerical-error-codes-in-log-file-nncronout-and-forth-console-is-it-possible-to-display-them-in-verbose-mode)
9. [My PC was not on when a task was scheduled to run. How are "missed tasks" handled? Is it possible to run the task next time the PC is turned on?](#9-my-pc-was-not-on-when-a-task-was-scheduled-to-run-how-are-missed-tasks-handled-is-it-possible-to-run-the-task-next-time-the-pc-is-turned-on)
10. [Why can't I start an application from a network drive? Why applications which were started from nnCron cannot see network drives?](#10-why-cant-i-start-an-application-from-a-network-drive-why-applications-which-were-started-from-nncron-cannot-see-network-drives)
11. [Some applications (Miranda, for example) are leaving their's icon in system tray when closed from nnCron. How can I get rid of this icon?](#11-some-applications-miranda-for-example-are-leaving-theirs-icon-in-system-tray-when-closed-from-nncron-how-can-i-get-rid-of-this-icon)
12. [Why nnCron is attempting to use the Internet and acts as a server (listening the port 2002)?](#12-why-nncron-is-attempting-to-use-the-internet-and-acts-as-a-server-listening-the-port-2002)
13. [I need to launch specific program every 10 seconds. How can I achieve this using nnCron?](#13-i-need-to-launch-specific-program-every-10-seconds-how-can-i-achieve-this-using-nncron)
14. [My antivirus program reports that there are viruses/troyan horses in nnCron/nnCron LITE/nnBackup distributives! WTF?!!..](#14-my-antivirus-program-reports-that-there-are-virusestroyan-horses-in-nncronnncron-litennbackup-distributives-wtf)
15. [What is the meaning of life?](#15-what-is-the-meaning-of-life)

---

### 1. How to run nnCron in Windows Vista, 7, 8, 10?
Run as application, not as service. In this Windows version services runs in separate session and can't work with user session. nnCron can work as service in this windows versions, but some functions will not work or will work not as you expected. 

### 2. I like nnCron (nnCron LITE, nnBackup) very much. How can I help the developers?
There are several ways you can help us:
* register your copy of nnCron/nnBackup
* spread a word about our programs: tell your friends about them,   write a nnCron/nnCron LITE/nnBackup review in your favourite computer magazine, newsgroup, software related www-conference, blog
* help us to fix typos and translation errors in English nnCron, nnCron LITE or nnBackup documentation
* etc

Please, don't hesitate to contact us with your suggestions. :) 

Your help is greately appreciated!

### 3. How can I subscribe to nnCron maillist?
It's easy: to subscribe to the list, send an e-mail message to nncron-subscribe@nncron.ru

### 4. What should I use, nnCron stable releases or nnCron beta versions?
nnCron beta versions are generally pretty stable and they can be reasonably expected to work well. We make beta versions available for public access after extensive testing. So we suggest that you use latest beta versions.   However, if you are still afraid of beta versions instability, you can use release builds. 

### 5. A particular nnCron task doesn't work on my PC! What do I need to do?
First, make sure there are no syntax errors in this task, check for errors nnCron log files and 'nncron.out' file (if this file exists). After that, make sure that you aren't using an outdated nnCron build: nnCron is in active development, and bugs are fixed very fast. There are good chances that your problem may be already solved in one of the latest nnCron builds. Bear in mind that new features found in recent nnCron builds may not be present in outdated nnCron versions. (It is a good idea to check new features by reading 'history.txt' just after updating to a newer version). If all the above does not helps and the problem still persists, create issue on github. (See also: "How to submit a bug-report?")

### 6. How to submit a bug-report?
Follow these steps if you have identified a bug in nnCron:
* verify that the bug exists in the most recent nnCron build (available from our web-site)
* describe the problem and explain what we need to do to recreate it
* include in your report any related messages from nnCron log file and 'nncron.out' file (if this file exists)
* specify nnCron version/build number and the operating system you are using. This info is available in 'About' dialog window (right-click on nnCron icon in system tray)
* it would be a good idea to include excerpts of the task source code that produces the problem in your bug-report
* Create issue in official nncron repository

### 7. There are errors in my log file and 'nncron.out'? What do they means?
* Loading error: nncron.ini:39
    - syntax error (mistype) detected when loading 'nncron.ini' configuration file. The error is located on line 39. Only first 38 lines of 'nncron.ini' were parsed.
* CRONTAB LOADING. Stack has garbage (8)
    - you have 'left behind' a value on the stack. When defining a task, you have used a word that put a value on a stack, and this value was not removed from the stack after usage. There are other errors, that are related to incorrect stack usage: 'stack error', 'stack was destroyed'.
* CLASSIC-TASK-#-1: WARNING: D:\NNCRON\test.tab line:679 pos:8. Invalid time specification. Possible range is [0-59].
    - when parsing your crontab, there was a syntax error in _classic_ mode. Time specification in cron format was expected, but there are illegal symbols instead. If you are receiving this error when working in _extended_ mode, that means, that there are illegal symbols _between_ the tasks.
* \<task_name\>: Internal error. Error # -1073741819
    - serious error: improper Forth words usage or program malfunction.
* RegisterHotKey ERROR # 1409: \<task_name\>
    - the system can't register a hotkey: most likely non-ASCII symbols were used when defining hotkey.
* \<name\> isn't unique
    - identical name was given to several variables (tasks, constants, arrays, Forth words etc.). In general, this results in nonoperable code.

### 8. There are numerical error codes in log file, 'nncron.out' and Forth console. Is it possible to display them in verbose mode?
You can display error codes in console window in verbose form by downloading http://www.nncron.ru/download/spf_err.rar (~24k) and extracting the file 'spf.err' to a nnCron home directory. You can find the meaning of a numerical error in log file and 'nncron.out' by searching 'spf.err' (look them up by error number).

### 9. My PC was not on when a task was scheduled to run. How are "missed tasks" handled? Is it possible to run the task next time the PC is turned on?
Yes, just use the task option 'RunMissed', which is available since nnCron 1.89 beta 8. Take a look at nnCron documentation ('Working with nnCron - Tasks - Missed Tasks Handling') for more details.

### 10. Why can't I start an application from a network drive? Why applications which were started from nnCron cannot see network drives?
It is because under Windows NT/2000/XP, nnCron is started as a system service run by SYSTEM (this is a built-in user account). And the user SYSTEM doesn't have enough rights to access network drives.
There are several ways to solve this problem:
* to authorize the task 
* to use task option 'AsLoggedUser' to run applications as the logged-on user 
* to run nnCron service as a particular user who has access to network drives 
* to start nnCron not as a system service but as a regular application (see the description of command line key '-ns') 

### 11. Some applications (Miranda, for example) are leaving their's icon in system tray when closed from nnCron. How can I get rid of this icon?
There is a special word to 'refresh' system tray and to remove all the lost icons: **TRAY-REFRESH** (available since nnCron 1.89b6). There is an example of removing Miranda's icon from the tray immediately after killing its process: 

    #( test_miranda
    NoActive
    Action:
        KILL: "miranda32.exe"
        TRAY-REFRESH
    )#

### 12. Why nnCron is attempting to use the Internet and acts as a server (listening the port 2002)?
Nothing wrong with this. Port 2002 is used by nnCron Console Server - a very useful tool for interactive local and remote nnCron administration. This behaviour is safe and fully customizable. You can read more about Console Server in nnCron documentation (Working with nnCron - Tools - Console - Remote Console).

### 13. I need to launch specific program every 10 seconds. How can I achieve this using nnCron?
You can start the task every minute, and define a loop inside this task with corresponding iteration number and pause between each iteration. There is an example of a task, that will launch a program every 10 seconds:
    
    #( test_10sec
    Action:
        \ defining the loop:
        \ 6 iterations with 10 seconds pause between each iteration
        6 0 DO
            START-APP: your_app.exe
            PAUSE: 10000
        LOOP
    )#

To launch a program, say, every 15 seconds you need to modify aforementioned example like this:
    
    #( test_15sec
    Action:
        \ defining the loop:
        \ 4 iterations with 15 seconds pause between each iteration
        4 0 DO
            START-APP: your_app.exe
            PAUSE: 15000
        LOOP
    )#

### 14. My antivirus program reports that there are viruses/troyan horses in nnCron/nnCron LITE/nnBackup distributives! WTF?!!..
Please, don't worry - there are _no_ viruses/troyan horses in our programs. This is just an unfamous antivirus program 'false alarm'. Just an example: it seems the NOD32 antivirus program thinks that there is a virus in _every_ program, which is written in Forth (SP-Forth) programming language. I'm pretty sure it's a good idea to send a link to our program to the developers of your antivirus program reporting such a false alarm and asking to fix it.
   
### 15. What is the meaning of life?
42!
