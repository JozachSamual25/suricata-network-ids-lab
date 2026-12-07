# Suricata Network IDS Home Lab

Hands-on blue-team lab: a Suricata 8 IDS sensor on Ubuntu Server, attacked from a Kali Linux VM with Nmap, Nikto, Gobuster and a SQL injection probe. Alerts were analysed with `fast.log`, `eve.json` (jq) and Wireshark, four custom rules were written to close the gaps in the default ruleset, and noisy signatures were tuned. **All tools are free and open source.**

## Lab Architecture

!\[Lab topology: Kali attacker to Ubuntu Suricata sensor on VMware NAT VMnet8](architecture/topology.png)
<img width="1192" height="630" alt="topology" src="https://github.com/user-attachments/assets/f78cb99f-7aaa-4c65-a069-e2d3c55cc1de" />

|Item|Detail|
|-|-|
|Host|Windows 11 laptop, 8 GB RAM, VMware Workstation|
|Network|Isolated VMware NAT network (VMnet8), `192.168.189.0/24`|
|Sensor|Ubuntu Server, Suricata 8.0.8 + Apache2, 2 GB RAM, 2 vCPU, `192.168.189.135`|
|Attacker|Kali Linux (Nmap, Nikto, Gobuster, curl), 2 GB RAM, 2 vCPU, `192.168.189.134`|
|Rules|Emerging Threats Open (69,650 rules loaded) + 4 custom rules|
|Framework|MITRE ATT\&CK: T1046, T1595, T1190|

## What was done

1. Built an isolated two-VM lab on a VMware NAT network
2. Installed Suricata from the OISF PPA, set `HOME\_NET` and the capture interface, loaded ET Open rules with `suricata-update`
3. Validated the sensor with a baseline test alert before attacking
4. Ran five attacks from Kali: Nmap SYN scan, Nmap service/OS scan, Nikto, Gobuster, SQL injection probe
5. Reviewed alerts in `fast.log` and `eve.json` with jq, and confirmed the traffic in Wireshark
6. Wrote four custom rules, replayed a capture offline, then verified them on live traffic
7. Tuned noisy signatures and recorded the residual risk

## Results

**Default ET Open rules detected 2 of 5 attack types.**

|Attack|ATT\&CK|ET Open alerts|Signature(s)|
|-|-|-|-|
|A1 Nmap SYN scan|T1046, T1595.001|0 (missed)|none|
|A2 Nmap service/OS scan|T1046, T1595.002|104|ET SCAN Possible Nmap User-Agent Observed (SID 2024364)|
|A3 Nikto|T1595.002|16|ET EXPLOIT signatures (Citrix ADC, F5 TMUI, Cisco ASA)|
|A4 Gobuster|T1595.003|0 (missed)|none|
|A5 SQLi probe|T1190|0 (missed)|none|

**Four custom rules closed the gaps; all five attack types were then detected.**

|SID|Detects|Offline replay (205,989-packet pcap)|Live traffic|
|-|-|-|-|
|1000001|SYN scan (threshold by source)|4,751 alerts|3,120 alerts|
|1000002|Nikto (HTTP header match)|5 alerts|9 alerts|
|1000003|Gobuster (user-agent match)|4,615 alerts|2,980 alerts|
|1000004|SQLi `UNION SELECT` in URI|5 alerts|10 alerts|

* 0 `LOCAL` alerts when browsing the Apache page normally (a single false-positive check, not a full evaluation).
* Tuning: suppressed the noisy `SURICATA ICMPv4 unknown code` signature (SID 2200025, 136 alerts) for the attacker IP, and rate-limited the SYN rule to 1 alert per 60 seconds after it produced 3,120 alerts from one scan.

## Custom rules

See [`rules/local.rules`](rules/local.rules). Final versions as run on the sensor.

|SID|Logic|Known weakness|
|-|-|-|
|1000001|20+ SYN-only packets from one source in 5 seconds (later limited to 1 alert per 60 s)|Slow scans evade the threshold|
|1000002|`Nikto` in HTTP headers|Evaded by changing the header or user-agent|
|1000003|`gobuster` in the User-Agent|Evaded by changing the user-agent|
|1000004|`union` followed by `select` in the URI|Misses encoded or obfuscated variants|

## Key findings

* Default ET Open caught Nmap NSE scripts and Nikto but missed the plain SYN scan, Gobuster and the SQLi probe.
* Signature rules based on a user-agent are easy to write and easy to evade, so the behavioural SYN threshold adds more durable coverage.
* On VMware, NIC offloading (GRO/TSO) disrupted stream inspection. Disabling it with `ethtool` and matching Nikto in `http.header` made detection reliable.
* Rules were first written with `flow:established` and `$HOME\_NET`; they were relaxed after testing so they fired reliably in this lab, which would need re-tightening in production.
* Packets are the ground truth: Wireshark confirmed the SYN burst, RST/SYN-ACK replies and scanner user-agents behind each alert.

## Reproduce the core steps

```bash
sudo add-apt-repository ppa:oisf/suricata-stable -y
sudo apt update \&\& sudo apt install suricata jq apache2 tcpdump -y
sudo ethtool -K ens33 gro off lro off tso off gso off
sudo suricata-update
sudo cp rules/local.rules /var/lib/suricata/rules/local.rules    # add "- local.rules" under rule-files
sudo suricata -T -c /etc/suricata/suricata.yaml -v
sudo systemctl enable --now suricata
```

Full step-by-step build, screenshots and analysis: [`report/Jozach\_Suricata\_IDS\_Home\_Lab\_Report.pdf`](report/Jozach_Suricata_IDS_Home_Lab_Report.pdf)

## Repository structure

```
suricata-network-ids-lab/
├── README.md
├── .gitignore
├── architecture/
│   └── topology.png
├── rules/
│   └── local.rules
├── config/
│   └── suricata-yaml-changes.md
├── attacks/
│   └── commands.md
├── analysis/
│   ├── alert\_summary\_default.txt    alert counts by signature, default ET Open rules only
│   ├── alert\_summary\_custom.txt     alert counts by signature, after adding custom rules
│   ├── fast\_default.log             fast.log after attacks A1-A5 (default rules)
│   ├── fast\_custom.log              fast.log after re-running attacks with custom rules
│   ├── fast\_replay.log              alerts from the offline replay of scan.pcap
│   ├── suricata.log                 Suricata engine log
│   ├── eve\_sample.json              first 50 lines of eve.json (full file excluded)
│   └── jq-queries.md                jq commands used for the analysis
├── pcaps/
│   └── scan.pcap
├── screenshots/
└── report/
    └── Jozach\_Suricata\_IDS\_Home\_Lab\_Report.pdf
```

## Limitations

HTTPS payloads are not inspected; lab traffic is synthetic with almost no benign background, so false-positive rates are not representative; detection is signature-based; ET Open is a community ruleset; single sensor in IDS mode (no blocking).

## Safety

Isolated lab on systems I own. No third-party systems were scanned. For educational use only.

## Author

**Jozach Rajan Samual** | [LinkedIn](https://www.linkedin.com/in/jozach-samual/) | [GitHub](https://github.com/JozachSamual25)

