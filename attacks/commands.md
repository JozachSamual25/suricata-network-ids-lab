### Attack commands (run on the Kali VM against the lab sensor only)

|ID|Technique|ATT\&CK|Command|
|-|-|-|-|
|A1|SYN port scan|T1046, T1595.001|`nmap -sS -p- 192.168.189.135 \| less`|
|A2|Service and OS detection|T1046, T1595.002|`nmap -sV -A 192.168.189.135 \| grep -v "^\|"`|
|A3|Web server scan|T1595.002|`nikto -h http://192.168.189.135`|
|A4|Directory enumeration|T1595.003|`gobuster dir -u http://192.168.189.135 -w /usr/share/wordlists/dirb/common.txt`|
|A5|SQL injection probe|T1190|`curl -s "http://192.168.189.135/?id=1'%20UNION%20SELECT%201,2,3--" \| head -n 15`|

### Run log (fill in from your own runs)

|ID|Start time|End time|Notes|
|-|-|-|-|
|A1|08:26:00|08:26:09|Full TCP SYN scan (-p-) completed in 8.52s; found 6 open ports: 22 (ssh), 80 (http), 443 (https), 1514 (fujitsu-dtcns), 1515 (ifor-protocol), and 55000 (unknown).|
|A2|08:30:00|08:30:41|Service/version \& OS detection (-sV -A) completed in 41.22s; identified OpenSSH 10.2p1 Ubuntu, Apache httpd 2.4.66, OpenSearch Dashboards on port 443, and Linux kernel OS.|
|A3|08:40:25|08:40:45|Nikto web scan sent 8,107 requests in 20s; reported 9 findings on Apache/2.4.66 (outdated server version and missing security headers such as HSTS, CSP, and X-Content-Type-Options).|
|A4|08:48:43|08:48:45|Gobuster tested 4,613 words from common.txt against port 80; found index.html (Status 200) and .hta, .htpasswd, .htaccess, server-status (Status 403).|
|A5|08:50:36|08:50:36|Sent UNION SELECT 1,2,3-- SQL injection payload via HTTP GET; server responded with HTTP 200 (Apache2 Ubuntu Default Page).|



**Isolated lab on systems I own. No third-party systems were scanned.**

