# CPTS alətləri

## İstifadə etdiyim alətlər

CPTS imtahanında bu alətləri istifadə etmişəm. Onlar yerinə yetirdikləri işə görə qruplaşdırılıb.

| Kateqoriya | Alətlər |
|---|---|
| Recon və enumeration | Nmap, dig, ffuf, NetExec, curl, showmount |
| Web | Burp Suite, SQLMap |
| Exploitation | Metasploit (msfconsole, Meterpreter) |
| Active Directory və Windows | Impacket, Mimikatz, bloodyAD, Inveigh, ldapsearch, nltest, smbclient, xfreerdp, PowerShell |
| Pivoting | ssh, sshuttle, ligolo-ng, nc |
| Credential access | Hashcat, John the Ripper, axcrypt2john, office2john, ansible2john, ansible-vault, onenote-tool |
| File transfer və köməkçi alətlər | scp, python3, docker, git |
| Reporting | SysReptor |

## Rəsmi path-də olub, mənim istifadə etmədiyim alətlər

Rəsmi Penetration Tester path bu alətləri də əhatə edir. Onları ayrıca yazıram ki, hansının mənim imtahamda olduğu, hansının rəsmi modullardan gəldiyi aydın olsun.

| Kateqoriya | Alətlər |
|---|---|
| Recon | OWASP ZAP, SMBMap |
| Web | Hydra, Medusa |
| Exploitation | msfvenom |
| Active Directory | BloodHound, SharpHound, Rubeus, Responder, Kerbrute, PowerView, enum4linux, DomainPasswordSpray |
| Pivoting | Chisel, proxychains, socat, Rpivot, Dnscat2, plink.exe, netsh, SocksOverRDP |
| File transfer | certutil, Impacket smbserver |
| Privilege escalation | LinEnum, PowerUp, Snaffler, Juicy Potato |

## Qeydlər

- Rəsmi AD modulunda CrackMapExec də adı çəkilir. Mən NetExec istifadə etmişəm; o, müasir davamçıdır.
- Rəsmi modullarda service-specific client-lər də var: sqsh, sqlcmd, mysql, mssqlclient.py, dbeaver, lftp, ftp, Thunderbird, swaks, Remmina. Mən bunları imtahanda istifadə etməmişəm.
