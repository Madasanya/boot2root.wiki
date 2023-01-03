Welcome to the boot2root wiki!

**vulnerability walkthrough**

https://www.infosecarticles.com/sumo-1-vulnhub-walkthrough/

writeup:

The VM doesn't display its IP, but since my VM runs with the bridged adapter for the network, I can check from the admin page of my router.

Now checking the ports on the VM.

```console
henne@DESKTOP-41RB20U:~$ nmap -p- -sV -O 192.168.178.62
TCP/IP fingerprinting (for OS scan) requires root privileges.
QUITTING!
henne@DESKTOP-41RB20U:~$ nmap -p- -sV 192.168.178.62
Starting Nmap 7.80 ( https://nmap.org ) at 2023-01-02 19:05 CET
Nmap scan report for 192.168.178.62
Host is up (0.0096s latency).
Not shown: 65529 closed ports
PORT    STATE SERVICE    VERSION
21/tcp  open  ftp        vsftpd 2.0.8 or later
22/tcp  open  ssh        OpenSSH 5.9p1 Debian 5ubuntu1.7 (Ubuntu Linux; protocol 2.0)
80/tcp  open  http       Apache httpd 2.2.22 ((Ubuntu))
143/tcp open  imap       Dovecot imapd
443/tcp open  ssl/http   Apache httpd 2.2.22
993/tcp open  ssl/imaps?
Service Info: Host: 127.0.1.1; OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 34.50 seconds
```

As port 80 is open, we can check what's on there from the browser.

![hackme](https://user-images.githubusercontent.com/70098821/210267928-67787d32-6dfa-48d1-b30a-306c96909146.JPG)

trying to run a gobuster scan on the website at 80: https://www.kali.org/tools/gobuster/

guide for gobuster: https://null-byte.wonderhowto.com/how-to/scan-websites-for-interesting-directories-files-with-gobuster-0197226/

using this wordlist: https://github.com/danielmiessler/SecLists/blob/master/Discovery/Web-Content/common.txt

responsecodes from http: https://null-byte.wonderhowto.com/forum/http-request-request-methods-and-http-response-codes-0179947/



***

Forum:

![image](https://user-images.githubusercontent.com/64751701/210414565-3ea4c656-b96b-4ef5-956b-0e5772c7c7d3.png)

-> Possible to log in with that user and post on the forum 

![image](https://user-images.githubusercontent.com/64751701/210415424-e5008133-a2af-45ce-a958-51218c2eccb7.png)
