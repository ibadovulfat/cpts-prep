# CPTS Exam Preparation

## Official requirement

To be eligible for the CPTS exam, the Penetration Tester job-role path must be completed 100%. The path has 28 modules and 495 sections. Every module ends with a skills assessment.

## If your fundamentals are weak

If your basics are weak, I think you should start with TryHackMe. It is the better place to learn fundamentals. HTB is hard for learning fundamentals from zero.

The order I would use:

1. Complete the TryHackMe Active Directory paths.
2. Complete Wreath.
3. Complete HoloLive.
4. Move to the CPTS path and the labs.

Wreath is a network pivoting room. HoloLive is a hard network lab with pivoting and privilege escalation. Both build the network and AD fundamentals you need before the CPTS path.

## CPTS Preparation track

The official CPTS Preparation track contains 16 machines. All 16 machines must be solved before the exam.

| # | Machine | Difficulty | OS |
|---|---|---|---|
| 1 | Fluffy | Easy | Windows |
| 2 | Jeeves | Medium | Windows |
| 3 | Trick | Easy | Linux |
| 4 | Postman | Easy | Linux |
| 5 | Pov | Medium | Windows |
| 6 | TombWatcher | Medium | Windows |
| 7 | Media | Medium | Windows |
| 8 | VulnCicada | Medium | Windows |
| 9 | StreamIO | Medium | Windows |
| 10 | Voleur | Medium | Windows |
| 11 | Administrator | Medium | Windows |
| 12 | Authority | Medium | Windows |
| 13 | Craft | Medium | Linux |
| 14 | Redelegate | Hard | Windows |
| 15 | Snoopy | Hard | Linux |
| 16 | Ghost | Insane | Windows |

**Summary:** Easy 3, Medium 10, Hard 2, Insane 1.

The CPTS Preparation track is additional practice. The official exam requirement is the 100% path completion.

## Pro Labs

In my opinion, before the CPTS exam, we should reach Hacker rank on HTB Labs. After that, if we solve these four Pro Labs, we should not have difficulty in the exam.

The four labs are Mythical, Puppet, Dante, and Offshore. Mythical and Puppet are free mini Pro Labs and require Hacker rank. Dante and Offshore are included in the HTB PRO subscription.

Mythical and Puppet are great. I included them because I solved them myself. They are free, so they give you experience without paying.

You can also work on the Zephyr Pro Lab. It is included in HTB PRO and is more focused on Active Directory.

**Note:** The real exam is structured like a Pro Lab. That is why I recommend doing Pro Labs.

HTB PRO costs $49 per month or $490 per year. It includes full VIP+ access and 10 flagship Pro Labs. The CPTS exam voucher is separate.

| Lab | Access | Difficulty | Machines | Flags | CPE | Focus |
|---|---|---|---|---|---|---|
| Mythical | Free, Hacker rank | Hard | 3 | 3 | - | Assume breach, Mythic C2, AD, ADCS, MSSQL, trust |
| Puppet | Free, Hacker rank | Intermediate | 3 | 4 | - | Assume breach, Sliver C2, AD, DevOps/Puppet |
| Dante | HTB PRO | Beginner | 16 | 27 | 40 | Enumeration, buffer overflow, Metasploit, lateral, privesc, web |
| Offshore | HTB PRO | Intermediate | 18 | 34 | 40 | AD, multi-domain/forest, IIS, MSSQL, pivoting, evasion |

### The labs

Mythical is an assume-breach lab. You start with a running Mythic C2 beacon. It covers AD, ADCS, MSSQL, trust relationships, lateral movement, local privilege escalation, and C2 operations.

Puppet is an assume-breach lab. You start with a running Sliver C2 beacon. It covers AD, DevOps and Puppet infrastructure, lateral movement, local privilege escalation, and C2 operations.

Dante is the beginner Pro Lab. It covers enumeration, Windows and Linux buffer overflows, Metasploit, exploit development, lateral movement, local privilege escalation, and web attacks.

Offshore is an intermediate AD lab. It simulates a corporate network with multiple domains and forests, IIS, MSSQL, web applications, pivoting, and evasion.

### Plan

1. Reach Hacker rank on HTB Labs. This requires more than 20% ownership of active content.
2. Complete the free mini Pro Labs: Mythical and Puppet.
3. Buy HTB PRO for one month ($49) and complete Dante and Offshore.

Pro Labs are extra practice. The official exam requirement is the 100% path completion.

## Web skills: PortSwigger Web Security Academy

We do black-box pentesting, so the web comes first. In the CPTS exam, Active Directory is a priority, but the key skill is web pentesting.

I completed 100% of the PortSwigger Web Security Academy. All 279 labs solved across Apprentice (64/64), Practitioner (175/175), and Expert (40/40) levels, achieving Expert rank. Global rank #10.

You do not need to go that far. If you solve the PortSwigger labs that match the web pentesting part of the CPTS path, it will help you a lot.

## Sources

- [HTB CPTS Preparation track](https://roadmap.hackthebox.com/changelog/htb-certified-penetration-testing-specialist-cpts-preparation-track)
- [HTB PRO plan](https://www.hackthebox.com/blog/htb-pro-plan-announcement)
- [HTB PRO is live](https://roadmap.hackthebox.com/changelog/htb-pro-is-officially-live)
- [HTB Labs subscriptions](https://help.hackthebox.com/en/articles/7257535-htb-labs-subscriptions)
- [How to Play Pro Labs](https://help.hackthebox.com/en/articles/5185470-how-to-play-pro-labs)
- [HTB Labs ranks](https://help.hackthebox.com/en/articles/5185158-introduction-to-htb-labs)
- [Dante](https://www.hackthebox.com/business/professional-labs/beginner)
- [Offshore](https://www.hackthebox.com/business/professional-labs/intermediate)
- [Mythical](https://www.hackthebox.com/business/professional-labs/hard)
- [Puppet](https://www.hackthebox.com/business/professional-labs/intermediate)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [TryHackMe Active Directory path](https://tryhackme.com/path/outline/activedirectory)
- [TryHackMe Wreath](https://tryhackme.com/room/wreath)
- [TryHackMe HoloLive](https://tryhackme.com/room/hololive)

---

**Note:** I have the EC-Council CCT, CEH, CEH Practical, CEH Master, and WAHS Professional certifications. I also completed CPENT Prep before I took the CPTS exam. My point is simple: take at least one international certification exam before you attempt CPTS. If you go straight into CPTS, you will fail.
