# CPTS Tools

## Tools I used

I used these tools during the CPTS exam. They are grouped by the job they did.

| Category | Tools |
|---|---|
| Recon and enumeration | Nmap, dig, ffuf, NetExec, curl, showmount |
| Web | Burp Suite, SQLMap |
| Exploitation | Metasploit (msfconsole, Meterpreter) |
| Active Directory and Windows | Impacket, Mimikatz, bloodyAD, Inveigh, ldapsearch, nltest, smbclient, xfreerdp, PowerShell |
| Pivoting | ssh, sshuttle, ligolo-ng, nc |
| Credential access | Hashcat, John the Ripper, axcrypt2john, office2john, ansible2john, ansible-vault, onenote-tool |
| File transfer and supporting tools | scp, python3, docker, git |
| Reporting | SysReptor |

## Tools from the official path that I did not use

The official Penetration Tester path also covers these tools. I am listing them separately so it is clear which ones were part of my own exam and which ones come from the official modules.

| Category | Tools |
|---|---|
| Recon | OWASP ZAP, SMBMap |
| Web | Hydra, Medusa |
| Exploitation | msfvenom |
| Active Directory | BloodHound, SharpHound, Rubeus, Responder, Kerbrute, PowerView, enum4linux, DomainPasswordSpray |
| Pivoting | Chisel, proxychains, socat, Rpivot, Dnscat2, plink.exe, netsh, SocksOverRDP |
| File transfer | certutil, Impacket smbserver |
| Privilege escalation | LinEnum, PowerUp, Snaffler, Juicy Potato |

## Notes

- The official AD module also names CrackMapExec. I used NetExec, which is the modern successor.
- The official modules also name service-specific clients such as sqsh, sqlcmd, mysql, mssqlclient.py, dbeaver, lftp, ftp, Thunderbird, swaks, and Remmina. I did not use these in my exam.
