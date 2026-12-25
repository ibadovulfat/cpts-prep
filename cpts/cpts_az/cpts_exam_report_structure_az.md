# CPTS Hesabatına Hazırlıq

**Struktur, sübutlar və hesabatı yoxlamadan keçirən vərdişlər.**

Bu, HTB Certified Penetration Testing Specialist (CPTS) imtahan hesabatı üçün işçi bələdçidir. Yoxlamadan keçmiş təkrar hesabat və imtahanla gələn iki rəy məktubu əsasında hazırlanıb.

> Qısa versiya: flag-lər sistemə girə bildiyinizi sübut edir. Hesabat işi bacardığınızı sübut edir. İkisi də lazımdır.

## Bunu necə istifadə etməli

- İmtahandan əvvəl strukturu oxuyun ki, işləyərkən hansı sübutları toplayacağınızı biləsiniz.
- İmtahan zamanı hər finding səhifəsini terminal hələ ekranda ikən yazın.
- Təqdim etməzdən əvvəl sonda yerləşən yoxlama siyahısından keçin.
- İngiliscə versiya: [cpts_exam_report_structure.md](../cpts_en/cpts_exam_report_structure.md).

Hesabat ingilis dilində yazılır. Müştəri sizin işinizlə, hər beş dəqiqədən bir zəng etmədən hərəkət edə bilməlidir.

Hesabatı laboratoriya bağlanana qədər yazmasanız, sonra onu ekran görüntülərindən və yaddaşdan yenidən qurmalı olacaqsınız. Kiçik detallar məhz o vaxt itir, halbuki hesabatı inandırıcı edən elə həmin detallardır.

## Yoxlamadan keçən doğru hesabat belə olsun

- Nömrəli şəkillər, hər biri izahlı başlıqla
- Markdown kod bloklarında əmrlər, prompt və çıxışla birlikdə
- Finding-lər hər şiddət qrupu daxilində CVSS balına görə sıralanıb
- Üçüncü şəxs, keçmiş zaman, "I" və "we" yoxdur
- Hər finding ayrı səhifədə, öz cədvəli ilə
- Zəifləməyən hostlar əlavədə sənədləşdirilib
- Şiddət şkalası, kəşf, hostlar, istifadəçilər, təmizləmə, flag-lər, metodologiya, xronologiya, alətlər, hücum zənciri, ATT&CK və CVE xəritəsini əhatə edən əlavə

Məsələ uzunluq deyil. Məsələ heç nəyin vacib buraxılmaması və vacib olanın tapılmasının çətin olmamasıdır.

## Struktur

| # | Bölmə | Oxucu ondan nə almalıdır |
|---|---|---|
| 1 | Statement of Confidentiality | Bunu təhlükəsiz paylaşa bilərəm? |
| 2 | Engagement Contacts | Bunu kim sifariş edib və kim icra edib? |
| 3 | Executive Summary | Nə baş verdi, nə dərəcədə ciddidir və ilk nə etməliyik? |
| 4 | Network Penetration Test Assessment Summary | Neçə məsələ var, hansı şiddətdədir və harada? |
| 5 | Internal Network Compromise Walkthrough | Yolu başdan sona təkrar qura bilərəm? |
| 6 | Remediation Summary | Bunu hansı sıra ilə düzəltməliyik? |
| 7 | Technical Findings Details | Kök səbəb, sübut və düzəliş nədir? |
| A | Appendix | Əhatə, təmizləmə, xəritələmə və qalan audit izi. |

### Hesabatın bölmələri nə üçün bu sıradadır

Hesabatı fərqli oxucular fərqli suallarla açır və bu sıra hər birinə cavabı bütün sənədi oxumadan tapmağa imkan verir. İdarə heyətindən olan oxucu qısa versiyanı istəyir: nəyə çatıldı, bunun şirkət üçün nə demək olduğu və ilk növbədə nəyə diqqət yetirilməli olduğu. Bu, 3-cü bölmədir. Rəhbər və ya sistem sahibi adətən məsələlərin siyahısını və düzəlişlərin sırasını axtarır, ona görə növbəti olaraq 4 və 6-cı bölmələrə baxır. Finding-i təkrar yaradacaq və ya düzəldəcək komanda isə addım-addım gedişata və texniki detallara ehtiyac duyur, buna görə onların işi 5 və 7-ci bölmələrdə keçir. Əlavə auditor və ya nəyin yoxlandığını, nəyin dəyişdirildiyini və nəyə toxunulmadığını görmək istəyən hər kəs üçündür. İdarə heyəti üçün nəzərdə tutulan xülasə üç səhifə terminal çıxışının arxasında qalırsa, onlar oxumağı dayandırır. Sübutlar bir-biri ilə əlaqəsi olmayan bölmələrə səpələnibsə, mühəndislər onları axtarmalı olur. Mündəricat və bölmələrin sırası hər oxucunu özünə uyğun yola yönləndirir.

### Walkthrough ilə finding bölməsini ayrı saxlayın

Hücum yolunu bir dəfə yazıb sonra hər finding-ə köçürmək, ya da 5-ci bölməni finding-lər siyahısına çevirmək asan görünə bilər. Bu, vaxta qənaət edir, amma hesabatı istifadə etməyi çətinləşdirir. 5-ci bölmə işin hekayəsidir: o, ilk skandan başlayır, son məqsədlə bitir və hadisələr baş verdiyi sıra ilə gedir. Tester-in hər növbəti addımı niyə seçdiyi, nəyin uğursuz olduğu və yolun necə dəyişdiyi orada izah olunur. 7-ci bölmə isə bir zəiflik üçün arayış səhifəsidir. Orada kök səbəb, sübut, təsir və düzəliş var. Bütün zənciri başa düşmək istəyən oxucu 5-i oxuyur. Bir məsələni yoxlamaq və ya digəri ilə müqayisə etmək istəyən oxucu birbaşa 7-yə keçir. İkisi qarışanda oxucu yolu finding səhifələrindən yenidən qurmalı olur, müştəri isə iki məsələni yan-yana müqayisə edə bilmir. Qısa çarpaz istinad faydalıdır: finding səhifəsi tam qarşılıqlı əlaqəni göstərən 5-ci bölmə addımına işarə edə bilər. Bütün zəncirin ikinci surəti isə artıqdır. Hər iki bölmə yenə də tək başına aydın olmalıdır.

## Bölmə-bölmə

### 1. Statement of Confidentiality

Rəsmi şablon mətnindən istifadə edin. Hüquqi dili yenidən yazmayın. Bir səhifə kifayətdir. Təsnifat işarəsini, məsələn CONFIDENTIAL, şablonun qoyduğu yerdə saxlayın.

### 2. Engagement Contacts

Müştəri kontaktlarını və assessor kontaktını ad, vəzifə və e-poçt ilə göstərin. Laboratoriya ssenarisində verilən adlardan istifadə edin. Ssenaridə olmayan rolu uydurmayın. Məqsəd sadədir: müştəri işi kimin sifariş verdiyini və kimin icra etdiyini bilməlidir.

### 3. Executive Summary

Üç alt bölmə: Approach, Scope və Assessment Overview and Recommendations.

**Approach.** Tarixləri, başlanğıc nöqtəsini, test növünü (məsələn, gray box), tester-in hansı girişə sahib olduğunu və iş qaydalarını yazın. Qısa bir paraqraf və ya iki kifayətdir. Bu, testin necə qurulduğunu izah edir, necə aparıldığını yox.

**Scope.** Cədvəldən istifadə edin. IP-ləri, aralıqları, domenləri və iş zamanı kəşf edilən domenləri sadalayın. Əhatə dairəsindən kənar olan, lakin əlçatan bir şey varsa, bir cümlə əlavə edin. Rəyçi əhatə dürüstlüyünü ilk burada yoxlayır.

**Assessment Overview and Recommendations.** Bu bölmə qalanı heç vaxt oxumayacaq insanlar tərəfindən eninə oxunur. Onlar üçün yazın.

Yaxşı struktur:

1. Tester nəyə çatdı və bunun mənası nədir. Məsələn, "İşin sonunda daxili domen tester-in nəzarəti altında idi." Sonra biznes dilinə tərcümə: hər istifadəçi hesabı, hər iş stansiyası, fayl paylaşımları, ehtiyat nüsxələr.
2. Risklərin ən çoxunu daşıyan iki və ya üç zəiflik. Onları biznes dillə təsvir edin. "Monitoring platforması heç vaxt dəyişdirilməmiş standart parolla gəldi." "Prototip tətbiqi yüklənən faylları qəbul edir və onları kod kimi icra edirdi." Alət adları, payload-lar, CVSS balları yoxdur.
3. Zəifləməyənlər və bunun niyə vacib olması. Dayanan hostları gizlətməyin. Nəyə çatıldığını, nəyə çatılmadığını və müştərinin nəyi yoxlanılmamış hesab etməli olduğunu deyin.
4. İlk nə etmək lazımdır. 6-cı bölməyə yönləndirin və ilk addımı adlandırın.

Dili konkret və müştəriyə xas saxlayın. "İctimai vebsayt autentifikasiyasız ziyarətçiyə işçi etimad məlumatlarını saxlayan sistemlərə çatmağa imkan verir" cümləsi "Qiymətləndirmə ciddi təhlükəsizlik problemlərini üzə çıxardı" cümləsindən yaxşıdır. İkinci cümlə test başlamazdan əvvəl də yazıla bilərdi.

İstifadə etməyin:

- Alət adları və ya əmr adları
- CVE ID-ləri, CVSS balları, payload-lar və ya istismar addımları
- "Bu günün təhdid mühitində" kimi ümumi başlanğıclar
- Vacib səslənən, amma heç nə deməyən sözlər: robust, comprehensive, holistic, seamless, leveraging və s.

Referens hesabatın 3.3 bölməsi heç bir alətin adını çəkmir. Düzgün səviyyə budur.

### 4. Network Penetration Test Assessment Summary

**Summary of Findings.** Ümumi sayları verən qısa paraqrafla başlayın. Sonra şiddət qrafiki. Sonra cədvəl.

Cədvəl sütunları:

| # | Severity Level | Finding Name | Page |
|---|---|---|---|

Qaydalar:

- Critical əvvəl, sonra High, Medium, Low və Info. Bir qrup daxilində ən yüksək CVSS balı əvvəl.
- Şiddət etiketi bala və əlavədəki aralığa uyğun olmalıdır. Referens hesabatda 9.0-dan 10.0-dək Critical, 7.0-dan 8.9-dək High, 4.0-dan 6.9-dək Medium, 0.1-dən 3.9-dək Low, 0.0 Info-dur. Aralıqların və ya CVSS versiyasının dəyişib-dəyişmədiyini cari şablondan yoxlayın.
- Burada istifadə etdiyiniz finding adı 7-ci bölmədəki ilə eyni olmalıdır. Ad komponenti və qüsuru göstərməlidir. "The installer page is open to the internet" bir finding-dir. "Installer issue" sadəcə kateqoriyadır.
- Bu cədvəldəki hər sətrin detallı səhifəsi olmalıdır. Yoxdursa, hesabat səhvdir.
- Mətndəki say, qrafikdəki say və cədvəldəki say eyni olmalıdır.
- Dublikat olmamalıdır. İki host eyni kök səbəbi paylaşırsa, iki əhatə olunan komponenti olan bir finding edin. Sayı şişirtməyin.
- Səhifə nömrələri formatlamadan sonra yenilənən son şeydir.

Referens cədvəl şiddətə və CVSS balına görə sıralanıb. Şiddət etiketləri ballarla uyğun gəlir. 9.6 balı High kimi etiketlənibsə, rəyçi bunu on saniyədə tutur.

### 5. Internal Network Compromise Walkthrough

Burada hesabat işinizi sübut edir. Bu, sıra ilə tam yoldur, baş verməsini sübut edən əmrlər və çıxışlarla.

**Hər addımın ehtiyacı olanlar:**

1. Addımın nə etdiyini deyən başlıq, məsələn, "Monitoring Console Default Credentials".
2. Bir-iki cümlədə məqsəd.
3. Terminaldan köçürülmüş əmr, prompt ilə birlikdə.
4. Çıxış. Uzundursa, işarə ilə qısaldın və nəyin çıxarıldığını yazın. Yenidən yazmayın.
5. Çıxışın nə demək olduğunu və tester-in nə üçün növbəti addımı atdığını izah edən bir-iki cümlə.
6. Uyğun finding səhifəsinə link.
7. Nəticə: hansı girişin əldə edildiyi, hansı flag-in tapıldığı və ya nəyin işləmədiyi.

**Tam əmr blokları.** Rəyçi xüsusilə tam terminal qarşılıqlı əlaqəsini istəyir. Yəni istifadəçi və host konteksti olan prompt, dəqiq əmr və sistemin cavabı. Məsələn:

```
┌──(root㉿kali)-[~]
└─# nmap -Pn -p- --min-rate 2000 -T4 -sV 10.10.10.10 -oN nmap_all.txt
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-11 06:26 -0500
...
Nmap done: 1 IP address (1 host up) scanned in 88.02 seconds
```

Dəqiq prompt üslubu vacib deyil, əmri kimin və harada icra etdiyi görünməlidir. Vacib olan odur ki, oxucu əmri köçürə və nəticəni özü aldığı ilə müqayisə edə bilsin.

**Çıxışı izah edin.** Terminal loqunu töküb bunun walkthrough olduğunu demək olmaz. Hər blokdan sonra qərarı izah edin. "Skan on port qaytardı. SMTP banner-i hostun adını göstərdi. Zona transferi hər mənbədən cavab verdi, ona görə kəşf DNS-ə keçdi." Loqla hesabat arasındakı fərq budur.

**Uğursuz cəhdlər.** Yolu formalaşdıran uğursuz cəhdi daxil edin. Referens hesabatda bir build-in əmr redaktorunu təqdim etmədiyi, tester-in əvəzinə Metasploit modulundan istifadə etdiyi yazılır. Bu real detaldır. Zənciri inandırıcı edir və mühakiməni göstərir. Hər addımın ilk cəhddə işlədiyi hesabat skript kimi oxunur, iş kimi yox.

**Ekran görüntüləri.** UI-nin özü sübut olduqda istifadə edin: installer səhifəsi, konsol rolu, flag açıq RDP sessiyası. Sıx kəsin, yüksək keyfiyyətdə saxlayın, nömrələyin və hərəkətin nə olduğunu və ekranın nəyi sübut etdiyini deyən başlıq yazın. Sübut terminal mətnidirsə, kod bloku istifadə edin. Ekran görüntüləri axtarıla bilmir, köçürülə bilmir və PDF-i böyüdür.

**Alternativ alətlər.** Başqa alət eyni nəticəni verəcəksə, bir sətir əlavə edin, məsələn, "Impacket-in GetUserSPNs-i Rubeus ilə eyni bileti yaradır." Hesabatı alət kataloquna çevirməyin. Məqsəd başqa alətlər istifadə edən müştəriyə kömək etməkdir.

**Başlıqlar.** Zəif başlıq: "Figure 4 - Admin console." Faydalı başlıq: "Figure 4 - REST API-dən standart administrator etimad məlumatı ilə autentifikasiyadan sonra qaytarılan istifadəçi siyahısı. Cavabda daxili administrator və xidmət hesabı var." İkincisi texniki oxucuya nəyin icra edildiyini və nəyə baxmalı olduğunu deyir.

### 6. Remediation Summary

Bu, düzəliş planıdır. Sadəcə 7-ci bölməni təkrarlamayın. Düzəlişləri nə vaxt edilməli olduğuna görə qruplaşdırın:

- **Short Term:** günlər və həftələr. Az səy, yüksək risk azalması. Standart etimad məlumatları, açıq konsollar, təhlükəli sudo qaydaları, lazımsız proqramlar, açıq installer-lər, açıq açarlar.
- **Medium Term:** həftələr və aylar. İdentifikasiya və delegasiya, xidmət hesablarının dizaynı, sirr idarəetməsi, yamaqlar, şəbəkə məruz qalması, kod düzəlişləri.
- **Long Term:** davamlı. Monitorinq, təlim, seqmentasiya, dəyişiklik nəzarəti, qiymətləndirmə dövrü.

Hər bənd bağladığı finding-in adını çəkməlidir. Məsələn:

- Standart monitoring etimad məlumatını silin və hər konsol hesabına 20 simvolluq unikal parol qoyun (monitoring konsolu standart etimad məlumatını qəbul edir).
- Xidmət hesabına backup alətini root kimi işə salmağa imkan verən sudo qaydasını silin və arqumentləri yoxlayan root-a məxsus wrapper ilə əvəz edin (sudo qaydası xidmət hesabına root verir).
- Şifrə bərpası handler-ində string birləşdirməsini parametrləşdirilmiş sorğularla əvəz edin və endpoint-ə rate limiting əlavə edin (SQL injection in the self-service password reset form).

Düzəliş konkret olmalıdır. "Least privilege tətbiq edin" prinsipdir, remediation deyil. "Xidmət hesabını imtiyazlı qrupdan çıxarın və replikasiya hüquqlarını saxlayan qrup üzərindəki FullControl delegasiyasını ləğv edin" remediation-dir. "Şifrə bərpası handler-ində parametrləşdirilmiş sorğular istifadə edin" remediation-dir. "Qiymətləndirmə zamanı bərpa edilən bütün etimad məlumatlarını rotasiya edin" remediation-dir.

Sıranı finding nömrəsinə görə deyil, risk azalmasına və səyə görə müəyyən edin. Müştəri əvvəlcə internetdən domen administratoruna gedən yolu bağlamaq istəyir. Uzunmüddətli bəndlər növbəti büdcə dövrünü gözləyə bilər.

### 7. Technical Findings Details

Hər finding bir səhifə. Yeni səhifədə başlayın. Eyni finding adı və şiddətini xülasə cədvəlindəki kimi istifadə edin.

Hər finding-in öz cədvəli olur:

- **CWE:** zəiflik sinfi.
- **CVSS 3.1:** bal və vektor sətri. Cari imtahan şablonunun tələb etdiyi CVSS versiyasını istifadə edin.
- **Root Cause:** faktiki kod, konfiqurasiya və ya icazə səhvi. Skanerin adlandırdığı şey yox.
- **Impact:** hücumçu nə alır, müştəri nə itirir.
- **Affected Component:** host, yol, versiya, hesab, endpoint.
- **Remediation:** konkret düzəliş, fayl yolları, konfiqurasiya açarları, əmrlər və hər hansı etimad məlumatı rotasiyası ilə.
- **References:** CWE səhifəsi, CVE qeydi və ya vendor advisory.

Sonra:

- **Finding Evidence:** qısa yazı. Nə müşahidə edildi, niyə vacibdir və nəticəsi nədir.
- **Evidence:** dəqiq əmr və ya payload və sistemin cavabı, kod blokunda və ya başlıqlı ekran görüntüsündə.
- **Reproduction:** addımlar və ya walkthrough-dakı uyğun addıma link. Fail rəyi linkin qəbul edildiyini deyir, ona görə 5-ci bölmədə tam ardıcıllıq varsa, link istifadə edin. Finding bunu tələb etmirsə, 20 addımlıq zənciri iki yerdə təkrarlamayın.

Sübutu finding-ə xas edin. Standart etimad məlumatı haqqında finding login cavabını və rol siyahısını göstərməlidir, dashboard ekran görüntüsünü yox. Groovy konsolu haqqında finding əmri və onu qaytaran identity-ni göstərməlidir. Sudo qaydası haqqında finding qaydanı və ondan sonra gələn shell-i göstərməlidir.

Eyni zəifliyi iki hostda göründüyü üçün iki dəfə yazmayın. Bir finding-də bir neçə affected component edin və ya ikincisini açıq şəkildə fərqli məsələ kimi yazın. Dublikat finding-lər hesabatın geri göndərilməsinin ən sürətli yollarından biridir.

Referens hesabatda finding səhifələrinin hər biri yeni səhifədə başlayır. Cədvəl yığcamdır. Əsas hissə sübut blokudur.

### A. Appendix

Əlavə hesabatın əhatəni sübut etdiyi yerdir. Şablon daxil edirsə, bu bölmələri saxlayın:

- **A.1 Finding Severities:** istifadə etdiyiniz şiddət şkalası və CVSS aralıqları.
- **A.2 Host and Service Discovery:** hər əhatədə olan host, portlar, xidmətlər və qeyd. "Həqiqətən hamısına baxdınızmı?" sualına cavab budur.
- **A.3 Subdomain Discovery:** hər hostname, nədir və necə tapıldı.
- **A.4 Exploited Hosts:** host, əhatə, metod, qeydlər. Zəifləməyən hostları da daxil edin. Nəyin sadalandığını və niyə giriş əldə edilmədiyini deyin.
- **A.5 Compromised Users:** istifadəçi adı, növü, etimad məlumatı və ya hash, mənbə. İmtahan hesabatında finding-i sübut edən şeyi daxil edin.
- **A.6 Changes and Host Cleanup:** test zamanı edilən hər dəyişiklik və nəyin silinməli və ya bərpa edilməli olduğu. Bu peşəkar öhdəlikdir, əlavə deyil.
- **A.7 Flags Discovered:** tamamlanan məqsədlər və sübutu.
- **A.8 Methodology:** izlədiyiniz fazalar, məsələn PTES və MITRE ATT&CK.
- **A.9 Engagement Timeline:** tarix, fəaliyyət, nəticə. Müştərinin testi yenidən qurmasına kömək edir.
- **A.10 Tools Used:** işə görə qruplaşdırılmış, sadəcə xam siyahı yox.
- **A.11 Attack Chain Diagram:** girişdən son vəziyyətə qədər təmiz vizual və ya ASCII diaqram.
- **A.12 MITRE ATT&CK Mapping:** texnika, ID və harada istifadə edildi.
- **A.13 CVE and Known Vulnerability Mapping:** CVE, komponent, əhəmiyyəti, status, arayış. CVE olmayan finding-ləri CWE və CVSS ilə xəritələyin.

Əlavə gövdə ilə uyğun olmalıdır. Xronologiya bütün məqsədlərin tamamlandığını deyirsə, flags bölməsi daha az göstərirsə, kimsə bunun səbəbini soruşacaq.

## Sübut: əvvəlcə kod blokları

Fail rəyi bu barədə sərtdir: Markdown kod blokları axtarıla bilir, köçürülə bilir və ekran görüntülərindən yüngüldür. Varsayılan olaraq onlardan istifadə edin. Ekran görüntüsü terminalın göstərə bilmədiyi şey üçündür.

Tam blok belə görünür:

```
┌──(root㉿kali)-[~]
└─# curl -s -u admin:admin http://monitoring.example.local/api/users
[{"username":"admin","role":"administrator"}]
```

Bloklar üçün qaydalar:

- Prompt-u, əmri və cavabı köçürün. Çıxışı təfsir etməyin.
- Qısaldırsınızsa, işarələyin. `[output trimmed: 14 matching users]` kimi bir sətir cavabın yarısını səssizcə silməkdən yaxşıdır.
- Hesabat daxilində prompt üslubunu sabit saxlayın. Dəqiq simvollar vacib deyil; istifadəçi və host konteksti vacibdir.
- Cavab oxunmursa, JSON-u formatlayın. Formatlandığını deyin.
- 400 sətirlik dump sübutun 6 sətri olduğu halda onu yapışdırmayın. 6 sətri göstərin və tam loqun harada olduğunu yazın.

Ekran görüntüləri üçün qaydalar:

- Sübuta qədər kəsin. Küncdə kiçik terminal olan tam masaüstü sübut deyil.
- 100% zoom-da oxunaqlı saxlayın.
- Nömrələyin və başlıq yazın.
- Mətndən ona istinad edin, məsələn, "Figure 9 göstərir ki...".
- Terminal mətninin ekran görüntüsü əvəzinə kod bloku mümkündürsə, kod bloku istifadə edin.

Başlıqlar iki suala cavab verməlidir: nə icra edildi və çıxış nəyi göstərir? Bu, pass rəyidir və kod blokları üçün də yaxşı məsləhətdir. Blokdan üstə əmrin nə etdiyini deyən cümlə, altına nəticənin nə demək olduğunu izah edən cümlə qoyun.

## Yazı üslubu

Hesabat peşəkar sənəddir. Üçüncü şəxs və keçmiş zaman:

- "The tester enumerated the target environment."
- "The assessment identified a default credential."
- "The service account held GenericAll over the group."
- "The tester did not obtain local administrator access on DEV01."

Yox:

- "I enumerated..."
- "We found..."
- "Our scan showed..."
- "You can exploit this by..."

Yazını insan kimi saxlayan bir neçə vərdiş:

- Öz qeydlərinizdən, əmr tarixçəsindən və ekran görüntülərindən yazın. Hesabat faktiki etdiklərinizin təmizləndirilmiş versiyası olmalıdır.
- Finding səhifəsini çıxış hələ qarşınızda ikən yazın. Detallar o vaxt ən təzədir.
- Qəribə detalları saxlayın. Dəqiq xəta, uyğun gəlməyən versiya, uğursuz olan alət və əvəzinə istifadə etdiyiniz alət. Bunlar maşının yazdığı hesabatda olmayan şeylərdir.
- Cümlələri müxtəlif edin. Bəziləri qısadır. Bəziləri zənciri izah etmək lazım olduğu üçün uzundur. Bərabər paraqraf uzunluğu bir şeyin yaradıldığının ən aydın əlamətlərindən biridir.
- Tonu sübut daşısın. Finding-i satmağa ehtiyac yoxdur. Çıxış özü arqumentdir.

### Hesabatı AI yazıb kimi oxunmasına nə səbəb olur

Fail məktubunda deyilir ki, təqdimat "strong indicators of AI-generated content" göstərib. Dəqiq cümlələr qarşımızda deyil, ona görə təxmin etməyin mənası yoxdur. Amma rəyçilərin gördüyü nümunələr bunlardır:

- Hər finding eyni ritmdədir: tərif, nəticə, tövsiyə, hamısı eyni sırada və eyni uzunluqda.
- Doldurucu keçidlər: "It is important to note", "Furthermore", "Moreover", "Additionally", "In conclusion".
- Peşəkar səslənən, amma məlumat daşımayan sözlər: delve, leverage, robust, comprehensive, seamless, meticulous, pivotal, landscape, realm, testament.
- Hər hansı şirkətə uyğun gələn ümumi remediation.
- Arxasında heç bir sübut olmayan iddialar: heç bir çıxışda görünməyən versiya, finding-ə uyğun gəlməyən CVSS vektoru, xronologiya ilə sığmayan zaman.
- Həddindən artıq təmiz. Təkrar yox, uğursuz cəhd yox, plan dəyişikliyi yox.
- Hamısı eyni şəkildə başlayan cümlələr. "The tester discovered... The tester then... The tester used..."
- Maşın formatlaşdırması kimi görünən Markdown: eyni uzunluqda bəndlər, hər sətirdə qalın etiketlər, paraqrafın daha aydın olacağı yerdə yuvalanmış siyahılar.

Əvəzində nə etməli:

- Hesabatı xam qeydlərdən qurun. Bir cümlə üçün əmri və ya ekran görüntüsünü göstərə bilmirsinizsə, cümləni kəsin və ya sübutu gətirin.
- Öz səsinizlə yazın, bir az qeyri-bərabər olsa da. "The build did not expose the command editor, so the tester used the Metasploit module." Bu, insan danışığıdır.
- Mətni AI-ya yazdırmayın. İmtahan qaydaları AI ilə yaradılan məzmunu qadağan edir və ən təhlükəsiz siyasət özünüz yazmaqdır. Strukturu və ya qrammatikanı yoxlamaq üçün alətdən istifadə edirsinizsə, onun mətnini hesabata yapışdırmayın. Onu sual kimi istifadə edin, müəllif kimi yox.
- Hesabatı ucadan oxuyun. Həmkarınıza deməyəcəyiniz cümləni yenidən yazın.

### Kəsməli sözlər və vərdişlər

Təqdim etməzdən əvvəl bunları axtarın:

- "It is important to note", "It is worth noting", "It should be noted"
- "Furthermore", "Moreover", "Additionally", "In conclusion", "In summary"
- "delve", "leverage" (fel kimi), "robust", "comprehensive", "seamless", "meticulous", "pivotal", "landscape", "realm", "testament", "underscore", "showcase"
- "This highlights the importance of..."
- "As an AI"
- Birinci şəxs əvəzlikləri: I, we, our, us, my
- Uzun tirelər. Vergül, mötərizə və ya qısa defis istifadə edin.

"Leverage" sözünün hər istifadəsi səhv deyil. Amma on dəfə görünürsə, bu işarədir.

## Formatlama və son cilalama

- Amerikan ingilisini seçin və ona sadiq qalın. "Gray", "grey" yox. "Organization", "organisation" yox. Bir tarix formatı.
- Məhsul adlarını və versiyaları sübutda göründüyü kimi istifadə edin. Məsələn, `apache` və `openssh` yox, `Apache HTTP Server` və `OpenSSH` yazın.
- Hər rəqəmi yoxlayın: finding sayı, şiddət sayları, səhifə nömrələri, şəkil nömrələri, CVSS balları.
- Son renderdən sonra mündəricatı və səhifə nömrələrini yeniləyin.
- Xülasə cədvəlindəki hər finding-in detallı səhifəsi olduğunu və hər detallı səhifənin cədvəldə olduğunu yoxlayın.
- Hər finding-in yeni səhifədə başladığını və öz cədvəli olduğunu yoxlayın.
- Heç bir finding-in digərini təkrarlamadığını yoxlayın.
- Hər remediation-ın host, tətbiq və ya mühitə xas olduğunu yoxlayın.
- İstismarda istifadə edilən hər etimad məlumatının rotasiya siyahısında olduğunu yoxlayın.
- Zəifləməyən hostların nəyin yoxlandığı ilə birlikdə sənədləşdirildiyini yoxlayın.
- Orfoqrafiya və qrammatika. Ucadan oxuyun. Yoxlayıcının tutmayacağı şeyləri düzəldin, məsələn yarı yolda yazılışı dəyişən host adını.
- Qalan qeydləri, şərhləri, "TODO", "insert screenshot", boş cədvəl xanalarını və şablon yer tutucularını silin. Son hesabatda "placeholder" sözü yalnız finding onunla bağlıdırsa qalmalıdır.
- Fayl ölçüsünün münasib olduğunu yoxlayın. Şəkilləri sıxın. Kod bloklarına üstünlük verin.

## Hesabat şablonu

Bunu köçürün, yer tutucuları əvəz edin və cari şablonun istifadə etmədiyini silin. Şablon qəsdən sadədir. Üz qabığı, başlıq və kənar, hüquqi mətn üçün rəsmi şablondan istifadə edin. Aşağıdakı skelet ingilis dilindədir, çünki hesabat ingilis dilində yazılır.

````markdown
# HTB Certified Penetration Testing Specialist (CPTS) Exam Report

**Report of Findings**
**Candidate:** <Full Name>
**Client:** <Client Name>
**Date:** <Month DD, YYYY>
**Version:** <X.Y>

CONFIDENTIAL

## Table of Contents
1. Statement of Confidentiality
2. Engagement Contacts
3. Executive Summary
   3.1 Approach
   3.2 Scope
   3.3 Assessment Overview and Recommendations
4. Network Penetration Test Assessment Summary
   4.1 Summary of Findings
5. Internal Network Compromise Walkthrough
   5.1 Detailed Walkthrough
6. Remediation Summary
   6.1 Short Term
   6.2 Medium Term
   6.3 Long Term
7. Technical Findings Details
A. Appendix

## 1. Statement of Confidentiality
<Official text>

## 2. Engagement Contacts
| Contact | Title | Email |
|---|---|---|
| <Client contact> | <Title> | <Email> |

| Assessor Name | Title | Assessor Contact Email |
|---|---|---|
| <Name> | <Title> | <Email> |

## 3. Executive Summary
<One paragraph: what was tested, when, and what the test was meant to show.>

### 3.1 Approach
<Dates, starting point, test type, access, constraints.>

### 3.2 Scope
| Host/URL/IP Address | Description |
|---|---|
| <Target> | <Description> |

### 3.3 Assessment Overview and Recommendations
<What the tester reached. The business consequence. The two or three biggest risks, in plain language. What did not fall. What to do first. No tool names, no payloads, no CVSS.>

## 4. Network Penetration Test Assessment Summary
<Short intro and limitations.>

### 4.1 Summary of Findings
<Counts. Severity chart.>

| # | Severity Level | Finding Name | Page |
|---|---|---|---|
| 1 | <Score> (<Severity>) | <Specific finding name> | <Page> |

## 5. Internal Network Compromise Walkthrough
<One paragraph on what the walkthrough covers.>

### 5.1 Detailed Walkthrough

#### <Step name>
<Objective.>

```
<prompt>
<command>
<output>
```

<What the output means. What was done next. Link to the finding.>

#### <Next step>
...

## 6. Remediation Summary
<Short intro. Order of work.>

### 6.1 Short Term
- <Specific fix> (<Finding name>).

### 6.2 Medium Term
- <Specific fix> (<Finding name>).

### 6.3 Long Term
- <Specific fix> (<Finding name>).

## 7. Technical Findings Details
### 1. <Finding name> - <Severity>
| Field | Value |
|---|---|
| CWE | CWE-<ID> - <Name> |
| CVSS 3.1 | <Score> / <Vector> |
| Root Cause | <The code, config, or permission mistake> |
| Impact | <Access gained and business impact> |
| Affected Component | <Host, path, version, account, endpoint> |
| Remediation | <Specific fix and credential rotation> |
| References | <CWE/CVE/vendor link> |

#### Finding Evidence
<Narrative: what was observed and why it matters.>

#### Evidence
```
<prompt>
<command>
<output>
```

#### Reproduction
<Steps, or a link to the matching step in section 5.>

### 2. <Finding name> - <Severity>
...

## A. Appendix
### A.1 Finding Severities
### A.2 Host and Service Discovery
### A.3 Subdomain Discovery
### A.4 Exploited Hosts
### A.5 Compromised Users
### A.6 Changes/Host Cleanup
### A.7 Flags Discovered
### A.8 Methodology
### A.9 Engagement Timeline
### A.10 Tools Used
### A.11 Attack Chain Diagram
### A.12 MITRE ATT&CK Mapping
### A.13 CVE and Known Vulnerability Mapping
````

## Təqdim etməzdən əvvəl yoxlama siyahısı

- [ ] Bütün tələb olunan flag-lər toplanıb və təsdiqlənib.
- [ ] Əhatə imtahanın hədəf siyahısına uyğundur.
- [ ] İcra xülasəsi yüksək səviyyədədir, alət adları və istismar detalları yoxdur.
- [ ] Finding sayları mətndə, qrafikdə və cədvəldə eynidir.
- [ ] Finding-lər şiddətə, sonra CVSS balına görə sıralanıb.
- [ ] Hər şiddət etiketi CVSS balına və CWE-yə uyğundur.
- [ ] Xülasə cədvəlindəki hər finding adı detallı səhifə ilə eynidir.
- [ ] Hər finding yeni səhifədə başlayır və öz cədvəli var.
- [ ] Dublikat finding yoxdur.
- [ ] Hər finding-də əmr və ya payload, cavab və izah var.
- [ ] Əmrlər prompt, əmr və çıxışı əhatə edir.
- [ ] Ekran görüntüləri kəsilib, oxunaqlıdır, nömrələnib və başlıqlanıb.
- [ ] Hər finding walkthrough-dakı sübutuna link verir və ya reproduksiya ehtiva edir.
- [ ] Remediation host, tətbiq və ya mühitə xasdır.
- [ ] Test zamanı istifadə edilən etimad məlumatları rotasiya siyahısındadır.
- [ ] Zəifləməyən hostlar nəyin yoxlandığı ilə birlikdə sənədləşdirilib.
- [ ] Təmizləmə addımları əlavədə göstərilib.
- [ ] Mündəricat və səhifə nömrələri aktualdır.
- [ ] "I", "we", "our", "us", "my" yalnız sitat gətirilən sübutdan kənarda yoxdur.
- [ ] Uzun tire yoxdur.
- [ ] AI ilə yaradılmış mətn yoxdur. Hesabat sizin öz sözlərinizdir.
- [ ] Yer tutucu, qaralama qeydi və şərh yoxdur.
- [ ] Əlavə hər finding-i CWE, CVSS, CVE və ya ATT&CK ilə xəritələyir.
- [ ] Fayl ölçüsü münasibdir və problemsiz açılır.
- [ ] Yayımlamağı planlaşdırdığınız hər şey redaktə edilib.

## Rəy xəritəsi

Bu cədvəl hər rəy parçasının hansı bölmədə həll edildiyini göstərir.

| Mənbə | Rəy | Nə deməkdir | Harada görünür |
|---|---|---|---|
| Fail | Hesabat güclü AI yaradıb əlamətləri göstərdi | Hesabatı öz qeydlərinizdən, öz səsinizlə yazın | Bütün hesabat |
| Fail | İcra xülasəsi yüksək səviyyədə, biznes riski olmalıdır, jarqon və alət adları olmamalıdır | İdarə heyəti tərcüməçisiz oxuya bilməlidir | 3.3 |
| Fail | Finding-ləri yüksəkdən aşağıya sırala və reytinqi CVE/CVSS ilə uyğunlaşdır | Cədvəl detallı səhifələrə və şkalaya uyğun olmalıdır | 4.1, 7 |
| Fail | Hər finding-ə aydın, konkret ad ver | Komponent və qüsur, ümumi kateqoriya yox | 4.1, 7 |
| Fail | Xülasədəki hər finding Technical Findings Details-də olmalıdır | Bir-bir uyğunluq, yetim sətir yox | 4.1, 7 |
| Fail | Walkthrough tam yolu əmrlər və çıxışlarla addım-addım göstərməlidir | Oxucu zənciri təkrar qura bilməlidir | 5 |
| Fail | Nə edildiyini izah et | Çıxış izahsız walkthrough deyil | 5 |
| Fail | Sübut dəqiq əmr və ya payload və cavabı ehtiva etməlidir | Xam terminal çıxışı, təkrar danışmaq yox | 5, 7 |
| Fail | Hər unikal zəiflik ayrı səhifədə, öz cədvəli ilə | Sıx səhifələr və ortaq cədvəllər yox | 7 |
| Fail | Dublikat finding-ləri sil | Bir kök səbəb, bir finding, lazım gələrsə bir neçə komponent | 4.1, 7 |
| Fail | Sübutu walkthrough addımına bağla | Ya reproduksiya bloku, ya da çarpaz istinad | 7 |
| Fail | Remediation tətbiq edilə bilən və hosta xas olmalıdır | Yollar, konfiqurasiya açarları, əmrlər, hesab adları, rotasiya | 6, 7 |
| Fail | Ekran görüntülərindən çox kod blokları istifadə et | Axtarıla bilir, köçürülə bilir, fayl kiçilir | 5, 7 |
| Fail | Kod bloklarında tam terminal qarşılıqlı əlaqəsi olsun | Prompt, əmr, cavab | 5, 7 |
| Fail | Ekran görüntüləri yüksək keyfiyyətdə, kəsilib və oxunaqlı olsun | Sübuta qədər kəs | 5, 7 |
| Fail | Qaralama qeydi və şablon yer tutucusu olmasın; orfoqrafiya və qrammatika yoxlanılsın | Müştəri kimi oxu | Bütün hesabat |
| Fail | Rəsmi, üçüncü şəxs perspektivi | "The tester" və "The assessment", "I" və ya "we" yox | Bütün hesabat |
| Pass | Əmr və çıxışlar üçün izahlı başlıqlar əlavə et | Başlıq nəyin icra edildiyini və nəyin sübut olunduğunu deyir | Şəkillər, kod blokları |
| Pass | Lazım olduqda alternativ alətlər və ya metodlar göstər | Bir sətir, kataloq yox | 5, 7 |
| Pass | Məsələ tapılmayan hostları da sənədləşdir | Əhatə hesabatın bir hissəsidir | A.2, A.4 |

## Son bir söz

Hesabat imtahanın müştəri ilə etibar edilə biləcəyinizi göstərdiyiniz hissəsidir. Flag-lər sistemə girə bildiyinizi göstərir. Hesabat isə nə baş verdiyini demək, onu sübut etmək və necə düzəltmək lazım olduğunu izah etmək bacarığınızı göstərir. İş budur. Yuxarıdakı struktur bunu düzgün etməyin ən asan yoludur.

Həmkarınıza izah edəcəyiniz kimi yazın, sonra cilalayın.

## CPTS hesabatı üçün SysReptor

SysReptor scanner deyil, hesabat platformasıdır. Hesabatı Markdown ilə yazırsan, dizaynını hesabat şablonu müəyyən edir, SysReptor isə yekun PDF-i render edir. O, həmçinin layihələri, hesabat bölmələrini, finding-ləri və finding şablonlarını idarə edir. İmtahan üçün iki rahat variant var: pulsuz SysReptor Labs buludu və ya öz serverində quraşdırılmış Community versiyası. Ödənişli Cloud versiyası kommersiya işləri üçün nəzərdə tutulub və CPTS imtahanı üçün lazım deyil.

### HTB dizaynı sizə nə verir

HTB CPTS üçün SysReptor hesabat dizaynı verir. Dizayn bu bələdçidəki strukturu özündə saxlayır: üz qabığı, mündəricat, bölmələr, finding düzümü, xülasə cədvəli və əlavə. Səhifə başlıqları, altlıqlar, səhifə keçidləri və mündəricat da onun tərəfindən idarə olunur. Bunları yenidən qurmağa ehtiyac yoxdur. Siz məzmunu doldurursunuz və finding sahələrini uyğun saxlayırsınız.

Finding sahələri detallı səhifədə və xülasədə görünən sahələrlə eynidir: finding başlığı, şiddət, CVSS balı, CWE, kök səbəb, təsir, affected component, remediation və references. Başlığı finding-də və mətndə eyni şəkildə işlədin.

### Variant 1: imtahan üçün SysReptor Labs (pulsuz, quraşdırma yoxdur)

Bu, ən qısa yoldur.

1. HTB səhifəsindən qeydiyyatdan keçin: [htb.sysreptor.com/htb/signup/](https://htb.sysreptor.com/htb/signup/).
2. [labs.sysre.pt](https://labs.sysre.pt) ünvanında daxil olun. Qeydiyyat və giriş ayrıdır.
3. Layihə yaradın və HTB CPTS hesabat dizaynını seçin.
4. Bölmələri və finding-ləri yazın, sonra layihənin publish səhifəsindən PDF-i render edin.

Bilməli olanlar:

- Sertifikasiya imtahanı hesabatları üçün pulsuzdur və Pro funksiyalarını ehtiva edir.
- Hesab və məlumatlar üç ay giriş olmadıqda silinir. Kopya saxlamaq istəyirsinizsə, PDF-i yükləyin və layihəni ixrac edin.
- HTB CPTS dizaynı artıq oradadır. Heç nə quraşdırmaq lazım deyil.

### Variant 2: öz serverində Community

Məlumatların öz serverində olmasını istəyirsinizsə və ya artıq laboratoriyanız varsa, bunu istifadə edin. Dəstəklənən platforma Ubuntu və 8 GB RAM-dır. Əvvəlcə Docker-i quraşdırın, sonra SysReptor installer-i işə salın:

```shell
sudo apt update
sudo apt install -y sed curl openssl uuid-runtime coreutils
curl -fsSL https://get.docker.com | sudo bash
sudo usermod -aG docker $USER
newgrp docker
bash <(curl -s https://docs.sysreptor.com/install.sh)
```

Skript `sysreptor` qovluğunu yaradır və konteynerləri işə salır. Tətbiqə `http://127.0.0.1:8000` ünvanından daxil olun. Sonra HTB dizaynlarını və demo layihələri import edin:

```shell
cd sysreptor/deploy
curl -s "https://docs.sysreptor.com/assets/htb-designs.tar.gz" | docker compose exec --no-TTY app python3 manage.py importdemodata --type=design
curl -s "https://docs.sysreptor.com/assets/htb-demo-projects.tar.gz" | docker compose exec --no-TTY app python3 manage.py importdemodata --type=project
```

Community versiyası pulsuzdur. Bəzi çoxistifadəçili və rol funksiyaları üçün Professional lisenziya lazımdır. İnstans şəbəkədən əlçatandırsa, HTTPS arxasına qoyun və birbaşa internetə açmayın. Rəsmi quraşdırma səhifəsi manual qurulumu, ilkin superuser-i və veb server konfiqurasiyasını əhatə edir.

> **Qeyd:** Notlarınızın və hesabatlarınızın qalmasını istəyirsinizsə, SysReptor-u lokal quraşdırın. Self-hosted instans hər şeyi öz maşınınızda saxlayır. SysReptor Labs imtahan üçün rahatdır, amma oradakı hesab və məlumatlar üç aylıq giriş olmadıqda silinir. Uzunmüddətli notlar üçün lokal qurulum daha yaxşı seçimdir.

### İmtahan zamanı necə istifadə etməli

1. İmtahandan əvvəl bir test layihəsi yaradın. Bir finding, Markdown kod bloku və ekran görüntüsü əlavə edin. Render edin və nəticəni yoxlayın.
2. İmtahan zamanı hər finding-i əmr çıxışı hələ ekranda ikən əlavə edin. Terminal mətni üçün Markdown kod bloklarından istifadə edin. Ekran görüntüsünü yalnız ekranın özü sübut olduqda yükləyin.
3. Finding başlığını, şiddətini və balını xülasə ilə uyğun saxlayın. Eyni finding hər yerdə eyni görünməlidir.
4. Hostlar, istifadəçilər, flag-lər, xronologiya və hücum zənciri üçün verilmiş əlavə bölmələrindən istifadə edin.
5. Bitirdikdə PDF-i render edin və yalnız redaktoru deyil, render olunmuş versiyanı oxuyun. Sonra PDF-i yükləyin və ehtiyat üçün layihəni ixrac edin.

### İki praktik xəbərdarlıq

- İmtahan qaydaları AI ilə yaradılan məzmunu qadağan edir. SysReptor-un AI funksiyaları var. Onlardan hesabatı, finding-ləri və ya remediation mətnini yazmaq üçün istifadə etməyin. Hesabat sizin öz sözlərinizlə olmalıdır.
- HTB dizaynının görünüşünü dəyişməyə vaxt sərf etməyin. Bu, HTB-nin imtahan üçün verdiyi formatdır. Vaxtı sübuta, aydınlığa və bu bələdçidəki yoxlamalara sərf edin.

### Ətraflı oxumaq

- [SysReptor sənədləri](https://docs.sysreptor.com/)
- [HTB hesabatı SysReptor ilə](https://docs.sysreptor.com/htb-reporting-with-sysreptor)
- [İmtahan hesabatı FAQ](https://docs.sysreptor.com/faq/exam-reports)
- [Öz serverində quraşdırma](https://docs.sysreptor.com/setup/installation)
- [GitHub-da HTB hesabat şablonları](https://github.com/Syslifters/HackTheBox-Reporting)
