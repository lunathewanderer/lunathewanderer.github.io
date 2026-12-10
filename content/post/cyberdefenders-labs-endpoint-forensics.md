---
title: "CyberDefenders' Labs: Endpoint Forensics"
description: "「月が綺麗ですね」"
draft: false
date: 2026-11-22T13:12:54.976Z
tags:
  - Endpoint Forensics
categories:
  - Writeup
lastmod: 2026-12-10T08:13:35.223Z
cover: /images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/emilia-scale2-1795443901781-2c6fe3.jpg
banner: /images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/emilia-scale2-1795443901781-2c6fe3.jpg
---

# Disk Forensics (2/12)

## 1. Insider
- **Date**: Nov 20, 2026
- **Category**: Endpoint > Disk Forensics
- **Tools used**: FTK Imager

We are presented with an `.AD1` file. 

**Q1. Which Linux distribution is being used on this machine?**

`/boot` is a directory in the Linux filesystem that contains essential files needed to start the operating system. When you turn on your computer, these files help load the Linux kernel into RAM and begin system initialization.

**Common contents of `/boot`**

| File or directory | Purpose |
|---|---|
| `vmlinuz` | The compressed Linux kernel |
| `initrd.img` or `initramfs.img` | A temporary filesystem containing drivers and tools needed during early startup |
| `grub/` | GRUB bootloader configuration and supporting files |
| `System.map` | A mapping between kernel symbols and their memory addresses |
| `config-*` | Configuration options used when compiling the kernel |
| `efi/` | A common mount point for the EFI System Partition on UEFI systems |

> **GNU GRUB (GRand Unified Bootloader)** is the standard boot loader package from the **GNU Project** used by most Linux distributions to load the operating system kernel into memory after firmware **(BIOS or UEFI)** initialization. It presents a boot menu so you can choose between operating systems or kernel versions, and supports features like disk encryption, network booting, and command-line rescue tools.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1795611223301-da7326.png)

Go to `/boot` and it is visible that the distro used is `kali`.

`Answer: kali`

**Q2. What is the MD5 hash of the Apache access.log file?**

Apache `access.log` is a log file maintained by the Apache HTTP Server that records the HTTP requests received by a web server. Whenever a user visits a webpage, searches for a product, submits a form, or downloads a file, their browser sends HTTP requests to the server. Apache can record information about each of these requests in `access.log`.

Kali Linux is a Debian-based distro. The default path of that file in Debian is `/var/log/apache2/access.log`.

**Apache's Combined Log Format Example**

| Field | Value | Meaning |
|---|---|---|
| Client IP | `192.168.1.100` | IP address of the requesting client |
| Remote identity | `-` | Identity information is unavailable |
| Authenticated user | `-` | No HTTP authentication username recorded |
| Timestamp | `25/Nov/2026:10:30:45 +0700` | Date, time and timezone of the request |
| HTTP method | `GET` | Method used to request a resource |
| Request URI | `/search.php?search=book` | Requested resource and query string |
| HTTP version | `HTTP/1.1` | HTTP protocol version |
| Status code | `200` | Result of the HTTP request |
| Response size | `1450` | Response body size in bytes |
| Referer | `-` | No referring page recorded |
| User-Agent | `Mozilla/5.0` | Client-reported browser or software information |

**`access.log` vs. `error.log`**

| Feature | `access.log` | `error.log` |
|---|---|---|
| Purpose | Records HTTP request activity | Records server errors and diagnostic messages |
| Evidence | IP addresses, URIs, timestamps, status codes | Errors, warnings, configuration problems |
| Forensic value | Reconstructing web activity | Understanding server behavior and failures |

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1795614710125-36abdf.png)

However, the log is an empty file. At first, I thought this could be a mistake, but this is actually intended and pretty much normal (and may suggest that Apache was never run on this system). It turns out that an empty (0-byte) file can have the MD5 hash, which is `d41d8cd98f00b204e9800998ecf8427e`

`Answer: d41d8cd98f00b204e9800998ecf8427e`

**Q3. It is suspected that a credential dumping tool was downloaded. What is the name of the downloaded file?**

Downloads are often stored in the user's default download directory, which is `/root/Downloads`

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1795616222381-ab299d.png)

`Answer: mimikatz_trunk.zip`

**Q4. A super-secret file was created. What is the absolute path to this file?**

`.bash_history` is a hidden file in Linux that stores the history of commands entered by a user through the Bash shell (Bourne Again Shell). When a user executes commands to navigate directories, install software, download files, or modify system configurations, those commands may be recorded in `.bash_history`

| User | Location |
|---|---|
| Current user | `~/.bash_history` |
| Regular user (e.g., alice) | `/home/alice/.bash_history` |
| Root user | `/root/.bash_history` |

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1795616625950-8aaea2.png)

`Answer: /root/Desktop/SuperSecretFile.txt`

**Q5. What program used the file `didyouthinkwedmakeiteasy.jpg` during its execution?**

Keep on checking the bash history

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1795616668782-553e77.png)

`Answer: binwalk`

**Q6. What is the third goal from the checklist Karen created?**

Users often store checklists and notes on their desktop, so `/root/Desktop` should be a good starting point

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1795617457139-bb90bb.png)

`Answer: profit`

**Q7. How many times was Apache run?**

The log files in /var/log/apache2/ will show evidence of Apache's activity. Since the files are empty, it might indicate that Apache was not used.

`Answer: 0`

**Q8. This machine was used to launch an attack on another. Which file contains the evidence for this?**

There is an unusual image in `/root`. The image shows a command prompt with elevated privileges, likely pointing to an attack scenario.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1795618856052-d04af8.png)

`Answer: irZLAohL.jpeg`

**Q9. It is believed that Karen was taunting a fellow computer expert through a bash script within the Documents directory. Who was the expert that Karen was taunting?**

Wandering around, `/root/Documents/myfirsthack/firstscript_fixed` contains the information in the question.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1795621282434-b9e98f.png)

`Answer: Young`

**Q10. A user executed the su command to gain root access multiple times at 11:26. Who was the user?**

To find out who switched to root, we should examine the system's authentication logs. 

> `/var/log/auth.log` is a Debian Linux log file that records authentication and authorization-related activities.

**What does `auth.log` record?**

> - SSH brute-force attempts.
> - Unauthorized successful authentication.
> - Suspicious account creation.
> - Privilege escalation attempts.
> - Suspicious use of `sudo`.
> - Source IP addresses associated with login attempts.
> - Timelines of user sessions.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1795621520589-f868db.png)

In `auth.log`, there are messages around 11:26 about "successful `su` for `postgres` by `root`"

**Sidenote**
> - `daemon.log` records the activity, status, and errors of background services (daemons) that run without direct user interaction.
> - `dpkg.log` records a chronological history of every low-level package action - including installations, upgrades, configurations, and removals (whether triggered via apt, apt-get, dpkg, or GUI software centers).

`Answer: postgres`

**Q11. Based on the bash history, what is the current working directory?**

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1795621446145-38223b.png)

The last `cd` was directed to `/root/Documents/myfirsthack/`

`Answer: /root/Documents/myfirsthack/`

## 2. Silent Breach
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Disk Forensics
- **Tools used**: FTK Imager, SQLite Viewer, Strings, CyberChef

**Q1. What is the MD5 hash of the potentially malicious EXE file the user downloaded?**

Navigate to `/Downloads`, the hotbed for malicious files downloaded from the Internet.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1795705481382-615299.png)

We can see that there is an `IMF-Info.pdf.exe`. Simply right-click and `Export File Hash List` to view its hash.

`Answer: 336A7CF476EBC7548C93507339196ABB`

**Q2. What is the URL from which the file was downloaded?**

> `Zone.Identifier` is a small piece of metadata that Windows and some apps attach to downloaded files. On NTFS, it’s stored in an alternate data stream (ADS), a named stream attached to the file alongside its main contents. Windows calls this origin marker Mark of the Web (MotW). It helps Windows, browsers, and security tools know where a file came from so they can warn you or block risky actions before you open or run it.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796882831971-0c712e.png)

Untoggle the `Downloads` folder and select the malicious executable to view its `Zone.Identifier`

`Answer: http://192.168.16.128:8000/IMF-Info.pdf.exe`

**Q3. What application did the user use to download this file?**

Upon inspecting `/AppData/Local`, it can be seen that the victim apparently use two browser: Google Chrome and Microsoft Edge

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796883258212-47ce66.png)

Let's look up both browser's history.

> Google Chrome stores your browsing history locally in an extensionless file named History (an SQLite database).
>
> **Linux**: `/home/<username>/.config/google-chrome/Default/History`
>
> **Windows**: `C:\Users\<username>\AppData\Local\Google\Chrome\User Data\Default\History`
>
> **macOS**: `/Users/<username>/Library/Application Support/Google/Chrome/Default/History`

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796883746174-586c69.png)

Open the `History` database

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1795688431877-3b1d93.png)

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1795688466630-c5c8fb.png)

There is nothing much suspicious. The victim only downloaded `Teamviewer` on this browser.

> Microsoft Edge's history database is kinda similar to the Google Chrome's, also an extensionless SQLite database file named `History` with a pretty parallel path.
>
> **Linux**: `/home/<username>/.config/microsoft-edge/Default/History`
>
> **Windows**: `C:\Users\<username>\AppData\Local\Microsoft\Edge\User Data\Default\History`
>
> **macOS**: `/Users/<username>/Library/Application Support/Microsoft Edge/Default/History`

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796884378996-a2d15b.png)

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796884420335-452928.png)

Microsoft Edge's history contains the download of the malicious file.

`Answer: Microsoft Edge`

**Q4. By examining Windows Mail artifacts, we found an email address mentioning three IP addresses of servers that are at risk or compromised. What are the IP addresses?**

> The question mentions about Windows Mail artifacts, and has also provided an article about **[Microsoft HxStore.hxd](https://boncaldoforensics.wordpress.com/2018/12/09/microsoft-hxstore-hxd-email-research/)** - a local mail cache file used by New Outlook and the built-in Windows Mail/Windows Communications Apps which contains Windows Mail data (to be detailed: a local cache of email metadata, thread references, message bodies (often full for recent or active messages, and preview-truncated for others), and timestamps.)
> 
> **Windows File Location**: `Users\<user>\Appdata\Local\Packages\microsoft.windowscommunicationsapps_8wekyb3d8bbwe\LocalState\HxStore.hxd`
>
> **Side-note**: The file uses a custom compressed container format, with the header `Nostromoh` and featuring LZ4 payloads rather than a standard ESE database or EML files.

Export the file, and we can view it with HxD Editor. But there is a more convenient catch. Intrinsically, a `.hxd` file or the files you inspect using HxD are fundamentally binary data (or can store binary structures), whose readable text can be extracted via `strings` (and `grep` if need be, speeding up the recon process).

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1795699521295-15d038.png)

`Answer: 145.67.29.88, 212.33.10.112, 192.168.16.128`

**Q5. By examining the malicious executable, we found that it uses an obfuscated PowerShell script to decrypt specific files. What predefined password does the script use for encryption?**

For this question we need to export the malicious executable. A neat way to do this, is to 
- `strings ...pdf.exe > helo.txt`
- `grep -i -C 20 "powershell" helo.txt`
- We then retrieve the obfuscated PowerShell script, but it is reversed.
- Apply "Reverse" and "From Base64" to get the full script.

`Answer: Imf!nfo#2025Sec$`

**Q6. After identifying how the script works, decrypt the files and submit the secret string.**

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796890298522-f05b6a.png)

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1795711014996-5a0f89.png)

`Answer: CyberDefenders{N3v3r_eX3cuTe_F!l3$_dOwnL0ded_fr0m_M@lic10u5_$erV3r}`

## 3. Sysinternals
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Disk and Registry Forensics
- **Tools used**: Registry Explorer, Event Log Explorer, VirusTotal, FTK Imager, Autopsy

## 4. MrGamer
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Disk and User Artifact Forensics
- **Tools used**: CyberChef, DCode, DB Browser for SQLite, Unfurl, Arsenal Image Mounter, Autopsy

## 5. Hacked
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Disk Forensics (Linux)
- **Tools used**: FTK Imager, `last`

## 6. AfricanFalls
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Disk and Browser Forensics
- **Tools used**: FTK Imager, Autopsy

## 7. HireMe
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Disk Forensics
- **Tools used**: FTK Imager, Autopsy, Registry Explorer, LECmd, RegRipper

## 8. Phishy
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Disk and Browser Forensics
- **Tools used**: FTK Imager, Autopsy, Registry Explorer, DB Browser for SQLite, VirusTotal

## 9. Spotlight
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Disk Forensics (macOS)
- **Tools used**: Autopsy, `mac_apt`, SQLite

## 10. CorporateSecrets
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Disk and Event Log Forensics
- **Tools used**: FTK Imager, Registry Explorer, RegRipper, HxD, DB Browser for SQLite, Event Log Explorer

## 11. Hunter
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Disk Forensics
- **Tools used**: FTK Imager, Registry Explorer, RECmd, RegRipper, DCode, DB Browser for SQLite, 010 Editor, Autopsy, Arsenal Image Mounter

## 12. SpottedInTheWild
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Disk and Event Log Forensics
- **Tools used**: Arsenal Image Mounter, SQLite Viewer, Registry Explorer, Event Log Explorer, Strings, CyberChef

# Memory Forensics (1/12)

## 13. RedLine
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Memory Forensics
- **Tools used**: Volatility, Strings

## 14. Ramnit
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Memory Forensics
- **Tools used**: Volatility 3, VirusTotal

## 15. Reveal
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Memory Forensics
- **Tools used**: Volatility 3

## 16. BlackEnergy
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Memory Forensics
- **Tools used**: Volatility

## 17. Seized
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Memory Forensics (Linux)
- **Tools used**: Volatility, CyberChef, `grep`

## 18. MrRobot
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Memory Forensics
- **Tools used**: Volatility 2, Volatility 3

## 19. Brave
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Memory Forensics
- **Tools used**: Volatility 3, HxD

## 20. DumpMe
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Memory Forensics
- **Tools used**: Volatility 2

## 21. NintendoHunt
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Memory Forensics
- **Tools used**: Volatility 2, Volatility 3

## 22. TeamSpy
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Memory Forensics and Document Analysis
- **Tools used**: Volatility 2.6, OfficeMalScanner, VirusTotal

## 23. DeepDive
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Memory Forensics
- **Tools used**: Volatility 2

## 24. BankingTroubles
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Memory Forensics
- **Tools used**: Volatility, Strings

# Log and Browser Artifact (1/3)

## 25. Hammered
- **Date**: Dec 05, 2026
- **Category**: Endpoint > Log Analysis (Linux)
- **Tools used**: `grep`, `awk`, `sed`

**Q1. Which service did the attackers use to gain access to the system?**

> Remind that `auth.log` is a system file that records all security, login, and authorization events on Linux and Unix-like operating systems.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796462987733-d040c6.png)

Apparently, the service that is being used is `ssh`, since there are many authorization attempts via this protocol/service.

`Answer: ssh`

**Q2. What is the operating system version of the targeted system?**

For this question, we can look up in `dmesg` or `kern.log`

| Log file | Main content |
|---|---|
| `/var/log/dmesg` | **What the kernel detected and initialized during startup, primarily capturing hardware detection, driver initialization, and system events generated during the boot process.** Examples include the kernel version, memory detected, disks and USB devices found, drivers loaded, and startup errors. |
| `/var/log/kern.log` | **What the kernel reported while the system was running, including startup, storing messages, errors, warnings, and events generated directly by the Linux kernel.** Examples include USB devices plugged in later, network links going down, disk read errors, and kernel warnings. |

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796487911507-dd0fab.png)

`Answer: 4.2.4-1ubuntu3`

**Q3. What is the name of the compromised account?**

> In `auth.log`, accounts with `uid=0` typically associated with privileged (root, or superuser) accounts, which are holding unrestricted administrative privileges.
>
> Authentication attempts related to those accounts, therefore, are likely to be targeted (this indeed can be seen in the log.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796627835315-597d9b.png)

We can see that there are evidence of a compromised account with `uid=0` by the name `root`. In the image, we can see that it was initially met with a `authentication failure`, but then suceeded with an `Accepted password` right after.

`Answer: root`

**Q4. How many attackers, represented by unique IP addresses, were able to successfully access the system after initial failed attempts?**

For this question we will keep inspecting `auth.log`. What we will do is pretty much straightforward:
- `grep "authentication failure" auth.log` to list failed attempts
- `grep "Accepted password" auth.log` to list to identify how many distinct IP addresses accessed the system
- Count the number of IP addresses that sastify both criteria.

`Answer: 6`

**Q5. Which attacker's IP address successfully logged into the system the most number of times?**

In the same vein with the last question, we gonna `grep "Accepted password for" auth.log | awk '{print $11}' | sort | uniq -c` to count the successful logins of each IP addresses.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796629956383-247fae.png)

And then compare this list with the list in the **Q5**,  in order to find out which IP address *1. belongs to the attacker* and *2. has the most sucessful login*.

`Answer: 219.150.161.20`

**Q6. How many requests were sent to the Apache Server?**

> `var/apache2/www-access.log` records all incoming HTTP requests made to the Apache server

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796631592292-a46d46.png)

Each line is one request, so just count the number of line in the log: `cat www-access.log | wc -l`

`Answer: 365`

**Q7. How many rules have been added to the firewall?**

> `iptables` is a command-line firewall tool for Linux that lets you filter, block, allow, or redirect network traffic using the kernel's Netfilter framework
>
> Firewall activity and changes are often logged in system files like `auth.log`. `grep 'iptables' auth.log` to find entried related to firewall rules.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796640008173-329060.png)

| Timestamp | Command as logged | Function or intended effect |
|---|---|---|
| Apr 15 12:49:09 | `/usr/bin/tee ../templates/proxy/iptables.conf` | Writes input to the firewall configuration template and echoes it to standard output. |
| Apr 15 15:06:13 | `/usr/bin/tee ../templates/proxy/iptables.conf` | Writes to the same template again. |
| Apr 15 15:17:45 | `/usr/bin/tee ../templates/proxy/iptables.conf` | Writes to the same template again. |
| Apr 15 15:18:23 | `/usr/bin/tee ../templates/proxy/iptables.conf` | Writes to the same template again. |
| Apr 24 19:25:37 | `/sbin/iptables -L` | Lists the active IPv4 rules in the default `filter` table. |
| Apr 24 20:03:06 | `/sbin/iptables -A INPUT -p ssh -dport 2424 -j ACCEPT` | Attempts to allow inbound traffic on port **2424**, apparently for SSH. Both `-p ssh` and `-dport` are invalid here. |
| Apr 24 20:03:44 | `/sbin/iptables -A INPUT -p tcp -dport 53 -j ACCEPT` | Attempts to allow inbound **TCP port 53**. `-dport` is missing a dash. |
| Apr 24 20:04:13 | `/sbin/iptables -A INPUT -p udp -dport 53 -j ACCEPT` | Attempts to allow inbound **UDP port 53**. `-dport` is missing a dash. |
| Apr 24 20:06:22 | `/sbin/iptables -A INPUT -p tcp --dport ssh -j ACCEPT` | Requests a rule allowing inbound **TCP port 22** (`ssh`). |
| Apr 24 20:11:00 | `/sbin/iptables -A INPUT -p tcp --dport 53 -j ACCEPT` | Requests a rule allowing inbound **TCP port 53** (DNS). |
| Apr 24 20:11:08 | `/sbin/iptables -A INPUT -p tcp --dport 113 -j ACCEPT` | Requests a rule allowing inbound **TCP port 113** (Ident). |

> **Note:**
>
> - In Linux and Unix-like systems, `TTY=pts` (typically seen in logs) means the command or session is running inside a pseudo-terminal slave - a software-emulated terminal rather than a direct physical console.
> - The difference in the value `TTY=pts/...` identifies different instancs of virtual terminals.
>   - **TTY (Teletypewriter)** represents the terminal device attached to your current session.
>   - **PTS (Pseudo-Terminal Slave)** indicates the session was opened through a software layer, such as an SSH connection, a GUI terminal window (like GNOME Terminal or iTerm), or a terminal multiplexer (like `tmux` or `screen`).
>   - **The number (e.g., pts/0, pts/1)** identifies which specific virtual terminal instance is being used, dynamically assigned under `/dev/pts/` as new windows or remote sessions open.
> 
> - By contrast, seeing `TTY=tty1` (without pts) means the user is logged directly into a local text console on the physical machine itself.

The command & flag `iptables -A` is used to append a rule. The first five commands do not modify the rules. So there are six attempts to add firewall rules, but only three use valid iptables syntax. The commands at `20:03:06`, `20:03:44`, `20:04:13` are invalid, since the correct syntax should be `--dport`.

`Answer: 6` 

**Q8. One of the downloaded files on the target system is a scanning tool. What is the name of the tool?**

> `dpkg.log` may contains low-level package action, namely installations in this case.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796653959559-21010b.png)

> `apt/term.log` also tracks installed packages

`Answer: nmap`

**Q9. When was the last login from the attacker with IP 219.150.161.20?**

`grep "Accepted password" auth.log | grep "219.150.161.20"`

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796656237301-e5bafa.png)

`Answer: 2010-04-19 05:56`

**Q10. The database showed two warning messages. Please provide the most critical and potentially dangerous one.**

> In Debian and Ubuntu system, the `/etc/mysql/debian-start` script runs automatically via systemd whenever the MySQL or MariaDB service starts, routing its standard output and errors to the system's daemon log (`/var/log/daemon.log` or the systemd journal).
>
> And as a consequence, database warnings are often logged in `daemon.log`

`grep "mysql" daemon.log | grep "WARNING"`

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796659619875-657dec.png)

`Answer: mysql.user contains 2 root accounts without password`

**Q11. Multiple accounts were created on the target system. Which account was created on April 26 at 04:43:15?**

We can simply search for the date and time. A more detailed approach is to filter for `useradd`

> The `useradd` command is a low-level Linux utility used to create new user accounts or update default user information.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796660187549-08064b.png)

`Answer: wind3str0y`

**Q12. Few attackers were using a proxy to run their scans. What is the corresponding user-agent used by this proxy?**

The question asks for an **HTTP User-Agent**, so we inspect `apache2/www-access.log`

`/var/log/apache2/access.log` records every incoming request made to the server, and each request, naturally, contains a `User-Agent`

`cat apache2/www-access.log | cut -d ' ' -f 12 | sort | uniq` 

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1796661883728-6d7733.png)

> `pxyscand/2.1` is the only User-Agent pertaining to a proxy scanner, standing for `PXYS - IRC(u) Network ProxyScanner`.

`Answer: pxyscand/2.1`

## 26. KrakenKeylogger
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Windows Artifact and Log Analysis
- **Tools used**: DB Browser for SQLite, LECmd, Timeline Explorer

## 27. Eli
- **Date**: xxx xx, 2026
- **Category**: Endpoint > ChromeOS and Browser Forensics
- **Tools used**: CyberChef, DCode, DB Browser for SQLite, Unfurl, CLEAPP, RLEAPP

# Miscellany (0/6)

## 28. Lockdown
- **Date**: Nov xx, 2026
- **Category**: Endpoint > Network, Memory, and Malware Forensics
- **Tools used**: Wireshark, Volatility

## 29. AzurePot
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Disk, Memory, and Log Forensics (Linux)
- **Tools used**: FTK Imager, `grep`, `awk`

## 30. l337 S4uc3
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Memory and Network Forensics
- **Tools used**: Volatility, Wireshark, NetworkMiner, Brim

## 31. Injector
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Disk and Memory Forensics
- **Tools used**: FTK Imager, Autopsy, Volatility, Registry Explorer, RegRipper

## 32. Ulysses
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Memory and Log Forensics (Linux)
- **Tools used**: Volatility, 010 Editor, Autopsy, FTK Imager

## 33. Szechuan Sauce
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Disk, Memory, Network, and Log Forensics
- **Tools used**: Registry Explorer, Brim, Wireshark, FTK Imager, Volatility 3, Event Log Explorer, VirusTotal

# Mobile Forensics (0/4)

## 34. The Crime
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Mobile Forensics (Android)
- **Tools used**: DB Browser for SQLite, ALEAPP

## 35. LGDroid
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Mobile Forensics (Android)
- **Tools used**: DB Browser for SQLite

## 36. Jailbroken
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Mobile Forensics (iOS)
- **Tools used**: iLEAPP, Autopsy, `mac_apt`, DB Browser for SQLite

## 37. Patrick
- **Date**: xxx xx, 2026
- **Category**: Endpoint > Mobile Forensics (iOS)
- **Tools used**: CyberChef, iLEAPP, DCode, DB Browser for SQLite, Unfurl, `ios_apt`