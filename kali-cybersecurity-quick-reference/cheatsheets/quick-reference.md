# Kali Linux & Cybersecurity Tools — Quick Reference

> **Lab-only reminder:** Use these examples only on your own system, your own network, or an explicitly authorized training lab.

## 1. Kali Linux / Linux commands

| Purpose | Command |
|---|---|
| Show current directory | `pwd` |
| List files | `ls -la` |
| Change directory | `cd /path/to/folder` |
| Show current user | `whoami` |
| Show system/kernel details | `uname -a` |
| Show OS release details | `cat /etc/os-release` |
| Show IP/interface details | `ip addr` |
| Show routes | `ip route` |
| Show DNS resolver settings | `cat /etc/resolv.conf` |
| Show listening sockets | `ss -tuln` |
| Show running processes | `ps aux` |
| View command help | `man command` or `command --help` |
| Clear terminal | `clear` |

## 2. Nmap — authorized network inventory

Nmap helps identify hosts and services in an approved lab. Confirm the target range with your lab instructions before scanning.

| Purpose | Example |
|---|---|
| Read Nmap help | `nmap --help` |
| Check version | `nmap --version` |
| Discover active hosts in your own lab subnet | `nmap -sn 192.168.56.0/24` |
| Basic scan of your own lab machine | `nmap 192.168.56.10` |
| Save a lab scan as normal text | `nmap -oN lab-scan.txt 192.168.56.10` |

Replace example addresses with the address assigned to your own isolated lab. Do not scan public or third-party networks without written permission.

## 3. Metasploit Framework — console orientation

Metasploit is a security-testing framework. For beginner learning, start by understanding the console, module documentation, and lab safety. This reference intentionally does not provide exploit execution or payload instructions.

| Purpose | Console command |
|---|---|
| Start console | `msfconsole` |
| Show available help | `help` |
| Search module names/descriptions | `search <keyword>` |
| Read module documentation | `info <module-name>` |
| Show selected module options | `show options` |
| Return to the main prompt | `back` |
| Exit console | `exit` |

Study modules in documentation or a deliberately vulnerable, isolated training lab. Do not test real systems without explicit authorization.

## 4. Proxychains — concept and reminders

Proxychains can route a supported application's connections through proxy servers configured by the system administrator. It does **not** make activity lawful or automatically secure.

- Read the installed Proxychains documentation and configuration comments first.
- Use only a proxy service and lab environment you are authorized to use.
- Never use proxy routing to hide unauthorized scanning, access, or other activity.
- Verify what traffic is routed; DNS handling and application compatibility can vary.
- For defensive learning, focus on understanding proxy routing and how network logs may record it.

## 5. Wireshark — useful display filters

Open a capture that you are authorized to inspect, then enter these in the **Display Filter** bar.

| What to view | Display filter |
|---|---|
| Traffic to/from one IP | `ip.addr == 192.168.56.10` |
| TCP traffic | `tcp` |
| UDP traffic | `udp` |
| DNS traffic | `dns` |
| HTTP traffic | `http` |
| A specific TCP port | `tcp.port == 80` |
| TCP SYN packets | `tcp.flags.syn == 1` |
| ICMP traffic | `icmp` |
| TLS traffic | `tls` |

Change example IPs and ports to match your own lab capture. A display filter changes what is shown; it does not delete packets from the capture.

## 6. Good practice / notes

- Record the lab name, date, scope, and target you are authorized to test.
- Save screenshots and explain what each result means.
- Avoid sharing private IPs, usernames, hostnames, MAC addresses, or captured personal data publicly.
- Keep Kali and tools updated using official Kali documentation.
- Learn networking fundamentals: IP addressing, ports, TCP/UDP, DNS, routing, and HTTP/S.

## Official documentation

- Kali Linux: https://www.kali.org/docs/
- Nmap Reference Guide: https://nmap.org/book/man.html
- Metasploit documentation: https://docs.metasploit.com/
- Proxychains-ng project: https://github.com/rofl0r/proxychains-ng
- Wireshark User's Guide: https://www.wireshark.org/docs/wsug_html_chunked/

---
**Educational use only.** Only assess systems you own or have explicit permission to test.
