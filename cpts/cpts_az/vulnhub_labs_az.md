# VulnHub labları

VulnHub pulsuz, qəsdən zəiflədilmiş virtual maşınlar toplusudur. Onları yükləyib VirtualBox və ya VMware ilə lokal işlədirsən. HTB kimi host edilmiş lab deyil. Enumeration, web hücumları və Linux/Windows privilege escalation əsasları üçün yaxşıdır.

CPTS üçün VulnHub əlavə məşqdir, əsas yol deyil. İmtahan Active Directory yönümlüdür. VulnHub-da AD labları azdır. AD üçün CPTS path və Pro Labs istifadə et, VulnHub-u əsaslar üçün saxla.

## VulnHub niyə lazımdır

- Pulsuzdur.
- Lokal və offline işləyir. Tam nəzarət səndədir.
- Boot2root məşqi və not yazmaq üçün yaxşıdır.
- Web və privilege escalation üçün yaxşıdır.
- Snapshot götürüb reset edə və rahat sındıra bilərsən.
- Bir çox maşın köhnədir və klassik texnikaları əhatə edir.
- CPTS path-i əvəz etmir.

## Tövsiyə olunan standalone maşınlar

Bu, CPTS üçün “Top 10” siyahısıdır.

| # | Maşın | OS | Fokus |
|---|---|---|---|
| 1 | Basic Pentesting: 1 | Linux | Enumeration, zəif etimad məlumatları, privilege escalation |
| 2 | Kioptrix #1 | Linux | Köhnə servislər, SMB, web, privilege escalation |
| 3 | Kioptrix #2 | Linux | Web, enumeration, privilege escalation |
| 4 | DC: 1 | Linux | Drupal, web, privilege escalation |
| 5 | DC: 2 | Linux | Web, CMS, privilege escalation |
| 6 | LazySysAdmin | Linux | WordPress, privilege escalation |
| 7 | FristiLeaks | Linux | Web, privilege escalation |
| 8 | Stapler | Linux | Çoxservisli, enumeration, privilege escalation |
| 9 | VulnOS: 2 | Linux | Web, privilege escalation |
| 10 | DC: 5 | Linux | Web, privilege escalation |

## AD labları

VulnHub-da Active Directory məşqi üçün faydalı olan lablar bunlardır.

| Lab | Fokus |
|---|---|
| HackLAB: VulnAD | AD enumeration, Kerberos, SMB, privilege escalation |
| BadBlood | Qəsdən səhv konfiqurasiya edilmiş AD domain |
| Active Directory 101 | AD əsasları |
| MicroVuln | AD enumeration və SMB exploitation |
| Razorback | AD enumeration və Kerberos exploitation |

Shenron bəzən AD labı kimi göstərilir, amma o, Joomla web maşınıdır. Web məşqi üçün yaxşıdır, AD üçün yox.

## Tövsiyə olunan sıra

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

## Necə məşq etməli

- VM-i host-only və ya izolyasiya olunmuş şəbəkədə işlət.
- Exploit etməzdən əvvəl snapshot götür.
- Not saxla: hədəf IP, açıq portlar, servislər, etimad məlumatları, tapıntılar, sübutlar və hücum zənciri.
- Hər maşından sonra qısa hesabat yaz. Bu, CPTS hesabatı üçün ən yaxşı məşqdir.
- Hər maşına vaxt məhdudiyyəti qoy. İki-dörd saat kifayətdir. İlişsən, hint götür və davam et.
- Hər maşını məşq etdiyin CPTS modulları ilə əlaqələndir.
- Zəif VM-ləri internetə açma.

## CPTS modulları ilə əlaqə

- Enumeration: Network Enumeration with Nmap, Footprinting.
- Web: Information Gathering, Web Proxies, Ffuf, SQL Injection, SQLMap, XSS, File Inclusion, File Upload, Command Injection, Web Attacks, Attacking Common Applications.
- Privilege escalation: Linux Privilege Escalation, Windows Privilege Escalation.
- AD: HackLAB: VulnAD, BadBlood, Active Directory 101, MicroVuln, Razorback.
- Reporting: Documentation and Reporting.

## Cheatsheet-lər

IgniteTechnologies-in üç reposu checklist kimi faydalıdır:

- [Linux Privilege Escalation](https://github.com/Ignitetechnologies/Linux-Privilege-Escalation) - Linux privilege escalation texnikaları: sudo, SUID, capabilities, LXD, Docker, cron, NFS, wildcard, LD_PRELOAD, PATH, Python library hijacking, Polkit, PwnKit, DirtyPipe.
- [Privilege Escalation](https://github.com/Ignitetechnologies/Privilege-Escalation) - ümumi privilege escalation cheatsheet-i. Sudo, SUID, kernel exploit-lər, PATH, enumeration, MySQL, cron, wildcard injection, capabilities, yazıla bilən fayllar, Docker, NFS, Redis, LXD, Exim və Apache2 əhatə olunur. Texnikaları VulnHub maşınları ilə də əlaqələndirir.
- [Web Application Cheatsheet](https://github.com/Ignitetechnologies/Web-Application-Cheatsheet) - CMS üzrə web application texnikaları: Drupal, Jenkins, Joomla, WebMin, WordPress və s.

Onları walkthrough kimi yox, checklist kimi işlət. Enumeration etməzdən əvvəl cheatsheet oxuma. Onu nəyi buraxa biləcəyini yoxlamaq üçün istifadə et.

## Məhdudiyyətlər

- VulnHub AD üçün zəifdir. CPTS imtahanı AD yönümlüdür.
- Bir çox maşın köhnədir. Quraşdırma vaxt ala bilər.
- Bu, bal və reytinq platforması deyil. İmtahana bənzər şəbəkə yoxdur.
- CPTS path-i əvəz etmir.
- Bəzi maşınlar köhnə VirtualBox və ya VMware tələb edir. Yükləməzdən əvvəl VM formatını yoxla.
- AD üçün VulnHub-a güvənmə. AD üçün HTB istifadə et.

## Mənbələr

- [VulnHub](https://www.vulnhub.com/)
- [Kartik Yadav CPTS VulnHub list](https://github.com/KartikkYadav/CPTS/tree/main/CPTS_Vulnhub_Machines_To_Do)
- [SecByte: Free Labs for CPTS](https://learn.secbyte.org/blog/free-labs-for-cpts)
- [SecByte: Best Free Active Directory Labs](https://learn.secbyte.org/blog/best-free-active-directory-labs-tj18)
- [N1NJ10 Offsec Practice Labs](https://github.com/N1NJ10/Offsec-Practice-Labs)
- [IgniteTechnologies: Linux Privilege Escalation](https://github.com/Ignitetechnologies/Linux-Privilege-Escalation)
- [IgniteTechnologies: Privilege Escalation](https://github.com/Ignitetechnologies/Privilege-Escalation)
- [IgniteTechnologies: Web Application Cheatsheet](https://github.com/Ignitetechnologies/Web-Application-Cheatsheet)
