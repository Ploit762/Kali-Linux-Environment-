# Gathering Information Before Attacking

First thing I learned when it came to hacking or pen testing is the more information you have, sometimes the easier it can be to hack a system or carry out testing. Here are some kali commands that I used with in labs that helped me find what I needed to complete them and get the information I needed on the target. 
#

* `ps aux` - This stands for "process status", this command list every running process on the system, who started the process, and how many resources its using. Usually if a process looks interesting enough to look into, you will be able to spot it here.

* `htop` - This is the "top" command, and its called "top" command because it shows all of the top processes that is consuming system resources.

* `lsof` - This stands for "list open files". In Linux, everything is treated like a file, including devices and network connections. This command helps with showing what files and resources are currently open by running processes.

* `netstat -an | grep LISTEN` - "netstat" stands for Network Statistics, this command displays the ports that are currently listening for incoming connections. This gives you quick look at what services are exposed on the system.
#

Every running process, every open port, and every other detail can give the information you need to carry out testing and attacks. The more you understand a system, the best way you can know what to carry out in the next steps and make that move effective.

