# VulnHub Labs

VulnHub is a collection of free, intentionally vulnerable virtual machines. You download them and run them locally with VirtualBox or VMware. They are not hosted labs like HTB. They are good for practicing the basics: enumeration, web attacks, and Linux and Windows privilege escalation.

For CPTS, VulnHub is a supplement, not the main path. The exam is heavy on Active Directory. VulnHub has only a few AD labs. Use the CPTS path and the Pro Labs for AD, and use VulnHub for fundamentals.

## Why use VulnHub

- It is free.
- It runs locally and offline. You have full control.
- It is good for boot2root practice and note-taking.
- It is good for web and privilege escalation.
- You can snapshot, reset, and break things without affecting anyone else.
- Many machines are old and cover classic techniques.
- It is not a replacement for the CPTS path.

## Recommended standalone machines

This is the "Top 10" list from a CPTS-focused VulnHub list.

| # | Machine | OS | Focus |
|---|---|---|---|
| 1 | Basic Pentesting: 1 | Linux | Enumeration, weak credentials, privilege escalation |
| 2 | Kioptrix #1 | Linux | Old services, SMB, web, privilege escalation |
| 3 | Kioptrix #2 | Linux | Web, enumeration, privilege escalation |
| 4 | DC: 1 | Linux | Drupal, web, privilege escalation |
| 5 | DC: 2 | Linux | Web, CMS, privilege escalation |
| 6 | LazySysAdmin | Linux | WordPress, privilege escalation |
| 7 | FristiLeaks | Linux | Web, privilege escalation |
| 8 | Stapler | Linux | Multi-service, enumeration, privilege escalation |
| 9 | VulnOS: 2 | Linux | Web, privilege escalation |
| 10 | DC: 5 | Linux | Web, privilege escalation |

## AD labs

These are the VulnHub labs that are useful for Active Directory practice.

| Lab | Focus |
|---|---|
| HackLAB: VulnAD | AD enumeration, Kerberos, SMB, privilege escalation |
| BadBlood | A purposely misconfigured AD domain |
| Active Directory 101 | AD basics |
| MicroVuln | AD enumeration and SMB exploitation |
| Razorback | AD enumeration and Kerberos exploitation |

Shenron is sometimes listed as an AD lab, but it is a Joomla web machine. It is good for web practice, not for AD.

## Suggested order

1. Basic Pentesting: 1
2. Kioptrix #1
3. Kioptrix #2
4. DC: 1
5. DC: 2
6. LazySysAdmin
7. FristiLeaks
8. Stapler
9. VulnOS: 2
10. DC: 5
11. HackLAB: VulnAD
12. BadBlood
13. Active Directory 101
14. MicroVuln
15. Razorback

## How to practice

- Run the VM on a host-only or isolated network.
- Take a snapshot before you exploit anything.
- Take notes: target IP, open ports, services, credentials, findings, evidence, and the attack chain.
- Write a mini report after each machine. This is the best practice for the CPTS report.
- Timebox each machine. Two to four hours is enough. If you are stuck, take a hint and move on.
- Map each machine to the CPTS modules you are practicing.
- Do not expose vulnerable VMs to the internet.

## Mapping to CPTS modules

- Enumeration: Network Enumeration with Nmap, Footprinting.
- Web: Information Gathering, Web Proxies, Ffuf, SQL Injection, SQLMap, XSS, File Inclusion, File Upload, Command Injection, Web Attacks, Attacking Common Applications.
- Privilege escalation: Linux Privilege Escalation, Windows Privilege Escalation.
- AD: HackLAB: VulnAD, BadBlood, Active Directory 101, MicroVuln, Razorback.
- Reporting: Documentation and Reporting.

## Cheatsheets

Three repositories from IgniteTechnologies are useful as checklists:

- [Linux Privilege Escalation](https://github.com/Ignitetechnologies/Linux-Privilege-Escalation) - Linux privilege escalation techniques: sudo, SUID, capabilities, LXD, Docker, cron, NFS, wildcard, LD_PRELOAD, PATH, Python library hijacking, Polkit, PwnKit, DirtyPipe.
- [Privilege Escalation](https://github.com/Ignitetechnologies/Privilege-Escalation) - a general privilege escalation cheatsheet. It covers sudo, SUID, kernel exploits, PATH, enumeration, MySQL, cron, wildcard injection, capabilities, writable files, Docker, NFS, Redis, LXD, Exim, and Apache2. It also maps techniques to VulnHub machines.
- [Web Application Cheatsheet](https://github.com/Ignitetechnologies/Web-Application-Cheatsheet) - web application techniques by CMS: Drupal, Jenkins, Joomla, WebMin, WordPress, and more.

Use them as checklists, not walkthroughs. Do not read the cheatsheet before you enumerate. Use it to check what you may have missed.

## Limitations

- VulnHub is weak for AD. The CPTS exam is AD-heavy.
- Many machines are old. Setup can take time.
- It is not a scoring or ranking platform. There is no exam-like network.
- It is not a substitute for the CPTS path.
- Some machines need an old VirtualBox or VMware version. Check the VM format before you download.
- Do not rely on VulnHub for AD. Use HTB for AD.

## Sources

- [VulnHub](https://www.vulnhub.com/)
- [Kartik Yadav CPTS VulnHub list](https://github.com/KartikkYadav/CPTS/tree/main/CPTS_Vulnhub_Machines_To_Do)
- [SecByte: Free Labs for CPTS](https://learn.secbyte.org/blog/free-labs-for-cpts)
- [SecByte: Best Free Active Directory Labs](https://learn.secbyte.org/blog/best-free-active-directory-labs-tj18)
- [N1NJ10 Offsec Practice Labs](https://github.com/N1NJ10/Offsec-Practice-Labs)
- [IgniteTechnologies: Linux Privilege Escalation](https://github.com/Ignitetechnologies/Linux-Privilege-Escalation)
- [IgniteTechnologies: Privilege Escalation](https://github.com/Ignitetechnologies/Privilege-Escalation)
- [IgniteTechnologies: Web Application Cheatsheet](https://github.com/Ignitetechnologies/Web-Application-Cheatsheet)
