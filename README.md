# Help Desk & Active Directory Home Lab

A working IT help desk I built at home to practice real end-user support. It runs a ticketing system, a Windows domain, and a Windows 10 workstation, and I worked 15 tickets through it from the user's request to a documented fix.

## What's in the lab

| Machine | Role | IP |
|---|---|---|
| ADDC01 | Windows Server 2022 domain controller, DNS, file shares (domain: mydfir.local) | 192.168.10.7 |
| HelpDesk01 | Ubuntu Server 24.04 running osTicket (Apache, MariaDB, PHP 8.3) | 192.168.10.20 |
| TARGET-PC | Windows 10 workstation joined to the domain | 192.168.10.100 |

All three run in VirtualBox on an isolated NAT network (192.168.10.0/24).

**Active Directory layout**
- Lab Users OU with IT, Finance, HR, Store Operations, Disabled Users, and Groups
- Security groups: Finance-Staff, HR-Staff
- Lab Computers OU for workstations, so Group Policy can target them

## Building the help desk server

1. Installed Ubuntu Server 24.04 with a static IP and DNS pointed at the domain controller.
2. Installed the LAMP stack (Apache, MariaDB, PHP 8.3 with the extensions osTicket needs).
3. Secured MariaDB and created a dedicated `osticket` database user with access to only its own database (least privilege).
4. Installed osTicket v1.18.4, then locked it down: made the config file read-only and deleted the setup folder.
5. Set up help topics that match common support requests: password reset and lockout, new user accounts, hardware, software, network, POS systems, and Microsoft 365.

## Tickets

| # | Ticket | What I did | Skills |
|---|---|---|---|
| 001 | Forgotten password | Reset the password in ADUC with "must change at next logon" | AD accounts |
| 002 | New hire account | Created the user in the Finance OU; replied without putting the password in the ticket | Create accounts |
| 003 | Account lockout | Set a domain lockout policy (5 attempts, 15 minutes) in the Default Domain Policy, verified the caller's identity, unlocked the account | Group Policy, AD |
| 004 | Employee separation | Disabled the account, moved it to Disabled Users, and noted the date and ticket number | Disable accounts |
| 005 | Department transfer | Moved the user to HR, updated title and department, swapped security groups | Modify accounts, groups |
| 006 | Delete a departed user | Enabled the AD Recycle Bin, deleted the account, confirmed it can be restored | Delete accounts |
| 007 | Finance shared folder | Shared the folder, disabled inheritance, and gave NTFS Modify to Finance-Staff only. Tested allowed and denied users | NTFS permissions |
| 008 | Mapped drive | Group Policy Preferences mapped the Finance share as F: for the Finance OU only | Group Policy |
| 009 | Software install (7-Zip) | Deployed the .msi through Group Policy Software Installation to the Lab Computers OU | Software deployment |
| 010 | Can't reach company resources | Ping by IP worked, ping by name failed, nslookup showed the wrong DNS server. Pointed DNS back to the DC and flushed the cache | DNS troubleshooting |
| 011 | Slow computer | Task Manager showed two runaway processes eating CPU. Confirmed with the user, then ended them | Performance troubleshooting |
| 012 | Forgotten password (full ticket) | Verified identity, reset the password, gave the temporary password by phone only | Security practices |
| 013 | POS receipt printer (simulated) | Cleared a jammed print queue; documented the Print Spooler restart and physical checks | POS, printing |
| 014 | Outlook sign-in loop | InPrivate test, cleared Microsoft sign-in data, checked Credential Manager and the Microsoft 365 status page | Microsoft 365 |
| 015 | Knowledge base article | Published a public FAQ on lockouts and password resets in osTicket | User training |

## Problems I ran into and fixed

- **osTicket rejected `.local` email addresses.** It checks email domains against public DNS, and mydfir.local only exists in the lab. Turned off "Verify email address domain."
- **The server couldn't reach Ubuntu's mirrors during install.** The domain controller (the DNS server) was off. Lesson: the DC starts first and shuts down last.
- **The whole domain was 3 hours off.** The DC had no time source, and every machine syncs from it. Pointed it at time.windows.com with `w32tm` and resynced. Clocks matter because Kerberos logins fail past a 5-minute difference.
- **A transferred user could still open the Finance folder.** Testing in Ticket 007 showed his group removal from Ticket 005 never saved. Fixed it and added a note to the original ticket.
- **Windows Server evaluation was about to expire.** Reset it with `slmgr /rearm`.

## Practices I followed

- Verify identity before any password reset or unlock
- Never put passwords in a ticket
- Disable first, delete later, after the retention period
- Give access to groups, not individual users
- Test both sides of an access change: the person who should get in and the person who shouldn't
- Document every ticket: who, what, cause, and fix

## Screenshots

### Lab and server build

**The VMs in VirtualBox**
![VMs](screenshots/VMs.png)

**HelpDesk01 with its static IP**
![Static IP](screenshots/Network%20proof%201.png)

**osTicket prerequisites all passing**
![Prerequisites](screenshots/green%20checks%20installation.png)

**Apache reachable from the workstation**
![Apache](screenshots/Apache%20It%20works%21.png)

**Server locked down: config file read-only, setup folder removed, Apache running**
![Lockdown](screenshots/VirtualBox_helpdesk01_22_12_2026_22_27_36.png)

**Help topics**
![Help topics](screenshots/Help%20Topics.png)

**Email domain check turned off for the closed lab network**
![Email setting](screenshots/Verify%20Email%20Address.png)

### Ticket 001: Forgotten password
![Password reset](screenshots/Domain%20Password%20Reset%202.png)

### Ticket 002: New hire account
![Ticket created](screenshots/tgreen%20ticket%20created.png)
![Brian Carter in Finance](screenshots/1st%20ticket%20bcarter.png)
![Ticket claimed and resolved](screenshots/Assigned%20to%20Ray%20Goodman.png)

### Ticket 003: Account lockout
![Lockout policy](screenshots/lockout%20policy.png)
![Locked out message](screenshots/kOrtiz%20Lock%20Out%20Message.png)
![Unlocking in AD](screenshots/KOrtiz%20Locked%20Out%20in%20Active%20Directory.png)

### Ticket 004: Employee separation
![Disabled and moved](screenshots/Dana%20Brooks%20Account%20Moved.png)

### Ticket 005: Department transfer
![New title and department](screenshots/Marcus%20Lee%20HR%20Coordinator.png)
![Ticket with follow-up note](screenshots/Marcus%20Lee%20Finance%20grouping%20correction.png)

### Ticket 006: Deletion with the AD Recycle Bin
![Deleted Objects](screenshots/AD%20recycle%20bin%20Dana%20Brooks.png)

### Ticket 007: Finance shared folder
![NTFS permissions](screenshots/Finance%20Staff%20Group%20Added%20to%20Shared%20Folder.png)
![Finance user allowed](screenshots/bcarter%20finance-staff%20shared%20folder%20displayed.png)
![HR user denied](screenshots/MLee%20in%20HR%20Denied%20Access%20from%20Finance%20Folder.png)

### Ticket 008: Mapped drive through Group Policy
![F drive for bcarter](screenshots/Mapped%20Finance%20Drive.png)

### Ticket 009: Software deployment
![GPO package](screenshots/7Zip%20correct%20deployment.png)
![7-Zip installed](screenshots/7Zip%20installed.png)

### Ticket 010: DNS troubleshooting
![Troubleshooting commands](screenshots/ping%20results.png)
![Fixed](screenshots/DNS%20preferred%20IP%20corrected.png)

### Ticket 011: Slow computer
![High CPU](screenshots/Task%20Manager%20Slow%20PC.png)
![CPU back to normal](screenshots/CPU%20Usage%20Drops.png)

### Ticket 012: Password reset through osTicket
![Reset in AD](screenshots/award%20new%20password.png)
![Ticket resolved](screenshots/aWard%20Password%20ticket%20resolve.png)

### Ticket 013: POS receipt printer (simulated)
![Stuck queue](screenshots/print%20queue%20stuck.png)
![Queue cleared](screenshots/printer%20queue%20cleared.png)
![Ticket resolved](screenshots/POS%20Printer%20queue%20ticket%20resolved.png)

### Ticket 014: Outlook sign-in loop
![Microsoft site data](screenshots/microsoftonline%20before.png)
![No outage](screenshots/No%20microsoft%20outages.png)
![Ticket resolved](screenshots/Microsoft%20Sign-In%20Loop%20Ticket%20Resolved.png)

### Ticket 015: Knowledge base article
![FAQ in the user portal](screenshots/Knowledgebases%20FAQ.png)
