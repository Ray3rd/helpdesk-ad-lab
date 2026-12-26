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
![Static IP](screenshots/Network_proof_1.png)

**osTicket prerequisites all passing**
![Prerequisites](screenshots/green_checks_installation.png)

**Apache reachable from the workstation**
![Apache](screenshots/Apache_It_works.png)

**Server locked down: config file read-only, setup folder removed, Apache running**
![Lockdown](screenshots/VirtualBox_helpdesk01_22_12_2026_22_27_36.png)

**Help topics**
![Help topics](screenshots/Help_Topics.png)

**Email domain check turned off for the closed lab network**
![Email setting](screenshots/Verify_Email_Address.png)

### Ticket 001: Forgotten password
![Password reset](screenshots/Domain_Password_Reset_2.png)

### Ticket 002: New hire account
![Ticket created](screenshots/tgreen_ticket_created.png)
![Brian Carter in Finance](screenshots/1st_ticket_bcarter.png)
![Ticket claimed and resolved](screenshots/Assigned_to_Ray_Goodman.png)

### Ticket 003: Account lockout
![Lockout policy](screenshots/lockout_policy.png)
![Locked out message](screenshots/kOrtiz_Lock_Out_Message.png)
![Unlocking in AD](screenshots/KOrtiz_Locked_Out_in_Active_Directory.png)

### Ticket 004: Employee separation
![Disabled and moved](screenshots/Dana_Brooks_Account_Moved.png)

### Ticket 005: Department transfer
![New title and department](screenshots/Marcus_Lee_HR_Coordinator.png)
![Ticket with follow-up note](screenshots/Marcus_Lee_Finance_grouping_correction.png)

### Ticket 006: Deletion with the AD Recycle Bin
![Deleted Objects](screenshots/AD_recycle_bin_Dana_Brooks.png)

### Ticket 007: Finance shared folder
![NTFS permissions](screenshots/Finance_Staff_Group_Added_to_Shared_Folder.png)
![Finance user allowed](screenshots/bcarter_finance-staff_shared_folder_displayed.png)
![HR user denied](screenshots/MLee_in_HR_Denied_Access_from_Finance_Folder.png)

### Ticket 008: Mapped drive through Group Policy
![F drive for bcarter](screenshots/Mapped_Finance_Drive.png)

### Ticket 009: Software deployment
![GPO package](screenshots/7Zip_correct_deployment.png)
![7-Zip installed](screenshots/7Zip_installed.png)

### Ticket 010: DNS troubleshooting
![Troubleshooting commands](screenshots/ping_results.png)
![Fixed](screenshots/DNS_preferred_IP_corrected.png)

### Ticket 011: Slow computer
![High CPU](screenshots/Task_Manager_Slow_PC.png)
![CPU back to normal](screenshots/CPU_Usage_Drops.png)

### Ticket 012: Password reset through osTicket
![Reset in AD](screenshots/award_new_password.png)
![Ticket resolved](screenshots/aWard_Password_ticket_resolve.png)

### Ticket 013: POS receipt printer (simulated)
![Stuck queue](screenshots/print_queue_stuck.png)
![Queue cleared](screenshots/printer_queue_cleared.png)
![Ticket resolved](screenshots/POS_Printer_queue_ticket_resolved.png)

### Ticket 014: Outlook sign-in loop
![Microsoft site data](screenshots/microsoftonline_before.png)
![No outage](screenshots/No_microsoft_outages.png)
![Ticket resolved](screenshots/Microsoft_Sign-In_Loop_Ticket_Resolved.png)

### Ticket 015: Knowledge base article
![FAQ in the user portal](screenshots/Knowledgebases_FAQ.png)
