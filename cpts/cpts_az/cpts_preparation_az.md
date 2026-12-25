# CPTS imtahanına hazırlıq

## Rəsmi tələb

CPTS imtahanına girmək üçün Penetration Tester job-role path 100% bitməlidir. Path 28 modul və 495 section-dan ibarətdir. Hər modulun sonunda skills assessment var.

## Biliyiniz zəifsə

Biliyiniz zəifsə, məncə TryHackMe ilə başlamaq lazımdır. Fundamental bilikləri öyrənmək üçün orası daha yaxşıdır. HTB sıfırdan fundamental öyrənmək üçün çətindir.

Məncə sıra belədir:

1. TryHackMe-də Active Directory yollarını tamamla.
2. Wreath-ı bitir.
3. HoloLive-ı bitir.
4. Sonra CPTS path-inə və lablarına keç.

Wreath network pivoting room-dur. HoloLive pivoting və privilege escalation olan çətin bir network labıdır. İkisi də CPTS path-indən əvvəl lazım olan network və AD əsaslarını qurmağa kömək edir.

## CPTS Preparation track

Rəsmi CPTS Preparation track 16 maşından ibarətdir. İmtahandan əvvəl 16 maşının hamısı həll edilməlidir.

| # | Maşın | Çətinlik | OS |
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

**Xülasə:** Easy 3, Medium 10, Hard 2, Insane 1.

CPTS Preparation track əlavə məşqdir. Rəsmi imtahan tələbi path-in 100% bitməsidir.

## Pro Labs

Məncə, CPTS imtahanına girməzdən əvvəl HTB Labs-da Hacker rank-a çatmalıyıq. Ondan sonra bu 4 Pro Lab-ı həll etsək, imtahanda çətinlik çəkmərik.

Bu 4 lab Mythical, Puppet, Dante və Offshore-dur. Mythical ilə Puppet pulsuz mini Pro Lab-lardır və Hacker rank tələb edir. Dante ilə Offshore isə HTB PRO abunəliyinə daxildir.

Mythical və Puppet əladır. Onları ona görə salmışam ki, özüm həll etmişəm. Pulsuzdurlar, ona görə də ödəniş etmədən təcrübə qazandırırlar.

Zephyr Pro Lab-ı da işləyə bilərsiniz. O, HTB PRO-ya daxildir və daha çox Active Directory-yə fokuslanır.

**Qeyd:** Real imtahan Pro Lab strukturuna uyğundur. Ona görə sizə Pro Labs işləməyi məsləhət görürəm.

HTB PRO ayda $49 və ya ildə $490-dır. İçində tam VIP+ və 10 flagship Pro Lab var. CPTS exam voucher-i ayrıdır.

| Lab | Giriş | Çətinlik | Maşın | Flag | CPE | Fokus |
|---|---|---|---|---|---|---|
| Mythical | Pulsuz, Hacker rank | Hard | 3 | 3 | - | Assume breach, Mythic C2, AD, ADCS, MSSQL, trust |
| Puppet | Pulsuz, Hacker rank | Intermediate | 3 | 4 | - | Assume breach, Sliver C2, AD, DevOps/Puppet |
| Dante | HTB PRO | Beginner | 16 | 27 | 40 | Enumeration, buffer overflow, Metasploit, lateral, privesc, web |
| Offshore | HTB PRO | Intermediate | 18 | 34 | 40 | AD, multi-domain/forest, IIS, MSSQL, pivoting, evasion |

### Lablar

Mythical assume-breach labıdır. İçəridə artıq işləyən Mythic C2 beacon var. AD, ADCS, MSSQL, trust relationships, lateral movement, local privilege escalation və C2 əməliyyatlarını əhatə edir.

Puppet assume-breach labıdır. İçəridə artıq işləyən Sliver C2 beacon var. AD, DevOps və Puppet infrastrukturu, lateral movement, local privilege escalation və C2 əməliyyatlarını əhatə edir.

Dante beginner Pro Lab-dır. Enumeration, Windows və Linux buffer overflows, Metasploit, exploit development, lateral movement, local privilege escalation və web hücumlarını əhatə edir.

Offshore intermediate AD labıdır. Çoxsaylı domen və forest, IIS, MSSQL, web tətbiqləri, pivoting və evasion olan korporativ şəbəkəni simulyasiya edir.

### Plan

1. HTB Labs-da Hacker rank-a çat. Bunun üçün aktiv content-in 20%-dən çoxuna sahib olmaq lazımdır.
2. Pulsuz mini Pro Lab-ları bitir: Mythical və Puppet.
3. HTB PRO-nu 1 ay al ($49) və Dante ilə Offshore-u bitir.

Pro Labs əlavə məşqdir. Rəsmi imtahan tələbi path-in 100% bitməsidir.

## Web bacarıqları: PortSwigger Web Security Academy

Biz black-box pentest edirik, ona görə də qarşımıza ilk növbədə web çıxır. CPTS imtahanında Active Directory prioritet olsa da, əsas açar web pentest bacarıqlarıdır.

Mən PortSwigger Web Security Academy-ni 100% tamamlamışam. Bütün 279 labı həll etmişəm: Apprentice (64/64), Practitioner (175/175), Expert (40/40). Expert rankına çatmışam. Qlobal reytinqdə 10-cu yerdəyəm.

Sizə bu qədər lazım deyil. CPTS path-indəki web pentest hissəsinə uyğun PortSwigger lablarını həll etsəniz, sizə böyük köməyi olacaq.

## Mənbələr

- [HTB CPTS Preparation track](https://roadmap.hackthebox.com/changelog/htb-certified-penetration-testing-specialist-cpts-preparation-track)
- [HTB PRO planı](https://www.hackthebox.com/blog/htb-pro-plan-announcement)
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

**Qeyd:** Mən EC-Council CCT, CEH, CEH Practical, CEH Master və WAHS Professional sertifikatlarını almışam. CPENT Prep-i də bitirmişəm, sonra CPTS-ə girmişəm. Demək istədiyim sadədir: ən azı əvvəlcədən bir beynəlxalq sertifikasiya imtahanına gir, təcrübən olsun. Birbaşa CPTS-ə girsən, kəsiləcəksən.
