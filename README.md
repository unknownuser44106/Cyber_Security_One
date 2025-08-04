4 .After performing a TCP SYN scan on the 192.168.1.0/24 network using Nmap, no hosts with open ports were found. All 1000 commonly scanned ports on each IP responded as closed or filtered. 
This likely indicates the use of host-based firewalls or the absence of listening services on the scanned hosts.


6 .Even though you found no open ports, the question is asking:

What services usually run on those ports?

Here's a sample table you can include in your report:

Port	Protocol	Common Service	Description
21	TCP	FTP	File transfers (can leak sensitive data if misconfigured)
22	TCP	SSH	Secure remote login (vulnerable to brute-force if exposed)
23	TCP	Telnet	Insecure remote login (cleartext, outdated)
25	TCP	SMTP	Mail transfer (can be used to send spam or spoof)
53	TCP/UDP	DNS	Domain resolution (can be abused for DNS tunneling)
80	TCP	HTTP	Web services (can have vulnerabilities like SQLi or XSS)
443	TCP	HTTPS	Secure web services (still may expose misconfigurations)
3306	TCP	MySQL	Database access (if exposed, high risk)
3389	TCP	RDP	Remote desktop (commonly targeted in attacks)

7. Now describe: “If those ports had been open, what problems could occur?”

Here's a sample summary you can use or adapt:

If any of the commonly scanned ports had been open, each would present different security risks. For example, open SSH (port 22) could be subject to brute-force attacks if weak credentials are used. 
An open FTP (port 21) might allow anonymous access, risking data leakage. Web ports like 80 or 443 might expose outdated web applications with known vulnerabilities such as SQL injection or XSS. 
Exposed RDP (port 3389) can be used by attackers for remote access or ransomware attacks.
