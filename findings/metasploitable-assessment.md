## December 9th 2026

Summary: 3 findings, 1 critical, 1 high, 1 low.
**Target:** Isolated lab VM
**Tool:** nmap
Finding: FTP service is open on port 21
Evidence: 21/tcp open ftp resulted in scan
Risk: High CVE-2011-2523 
Impact: Remote access control from an attacker
Recommendation: Upgrade/Remove service, restrict firewall and use SFTP.

Finding: SSH service open on 22/TCP
Risk: High (CVE-2008-5161)
Impact: Attackers are able to recover plaintext from cipherblocks 
Recommendation: Upgrading to later patch

Finding: Apache HTTP Server 2.2.8 on 80/tcp 
Risk: High 
Impact: Several exploits such as DoS by overlapping range headers, privilege escalation and memory leaks.
Recommendation: Upgrading to the latest releases such as 2.2.x or 2.4.x releases as the end of life was in july 2017.

