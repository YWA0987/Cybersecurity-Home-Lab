# Virtualized Cybersecurity Home Lab

**VirtualBox · Kali Linux · Windows 11 · IPv4 Networking · Windows Firewall · Event Viewer · Linux Logs · Nmap · Wireshark · Wazuh · DVWA**

A growing, hands-on lab for Windows/Linux administration, networking, security monitoring, and investigation practice. This is an **educational environment**, not a production SOC. The initial phase was completed in November 2026 during practical SOC Analyst and Ethical Hacking training.

## Recent lab work

| December 2026 | What I learned |
| --- | --- |
| [Dec 19 · Password storage and sensitive results](docs/password-storage-review.md) | I reviewed how applications should store passwords and why lab output can expose sensitive data. |
| [Dec 16 · Software integrity and account access](docs/vulnerability-scan-triage.md#software-integrity-and-account-access) | I confirmed a regular sign-in and explained why the software’s origin remained unverified. |
| [Dec 13–14 · Password policy and sign-in monitoring](docs/password-policy-review.md) | I reviewed three services and documented why a connection error alone can’t establish that a password was rejected. |
| [Dec 13 · Windows logon investigation](docs/windows-logon-investigation.md) | I traced one failed sign-in to a local password error. The only success with a visible timestamp came 5 minutes and 16 seconds earlier. |
| [Dec 11 · Reflected and stored XSS](docs/dvwa-xss-review.md) | I compared a greeting with a saved guestbook comment and documented what persisted after a reload. |
| [Dec 9 · SQL injection and data exposure](docs/dvwa-data-protection.md) | I reviewed why a name lookup could return sensitive fields and proposed limits on database access. |
| [Dec 6 · Wazuh SSH dashboard and alert](docs/wazuh-ssh-authentication-monitoring.md) | I verified that six synthetic failures from one source produced one indexed alert for my custom rule. |

## What I've built

- Deployed a **Kali Linux 2026.3** prebuilt VirtualBox VM and installed a **Windows 11 Enterprise Evaluation** VM from an ISO.
- Configured both guests on a VirtualBox **Internal Network** named **Security-Lab**.
- Manually assigned static IPv4 addresses and checked the subnet configuration on both systems.
- Diagnosed one-way ping failure: Windows reached Kali, but Kali initially could not reach Windows.
- Used elevated PowerShell to create a narrowly scoped **Windows Firewall ICMPv4 inbound rule** rather than disabling the firewall.
- Verified **4/4 successful ICMP replies in both directions** after the change.
- Added a separate **NAT interface to Kali** for package-index downloads while retaining the internal lab interface.

## Linux log inspection and monitoring

On **November 18, 2026**, I extended the lab with introductory Linux log practice:

- Checked available log sources and used `journalctl` when `auth.log` and `syslog` were absent on this VM.
- Practiced `cat`, `less`, `tail`, and `grep` on `/var/log/alternatives.log`.
- Identified a **local sudo authentication failure** after an incorrect password entry.
- Followed the system journal and confirmed a **Security-Lab** test message submitted with `logger`.

**[Read the walkthrough and view six screenshots →](docs/linux-log-analysis.md)**

I verified these events directly in the Kali journal.

On November 22, I traced a local curl request to its Apache access-log entry and used the recorded HTTP version and status to explain a command-line typo. [Apache access log walkthrough](docs/apache-access-log-analysis.md)

## Environment

| Component | Recorded setup |
| --- | --- |
| Host | Intel Core i7-10700K, 16 GB RAM, SSD |
| Hypervisor | Oracle VirtualBox 7.2.22 |
| Kali Linux VM | 2026.3, prebuilt VirtualBox image, 2 GB RAM, 2 vCPUs |
| Windows VM | Windows 11 Enterprise Evaluation |
| Wazuh VM | 4.14.11 appliance on Amazon Linux 2023, with dashboard access through a loopback-bound NAT rule |
| Internal network | Security-Lab, 192.168.50.0/24 |
| Kali internal interface | 192.168.50.10/24 (eth0) |
| Windows internal interface | 192.168.50.20/24 |
| Kali NAT interface | 10.0.3.15/24 (eth1, observed) |

## Network architecture

```mermaid
flowchart LR
    W["Windows 11 VM<br/>192.168.50.20/24"]
    K["Kali Linux VM<br/>eth0: 192.168.50.10/24"]
    N["VirtualBox NAT<br/>Kali eth1: 10.0.3.15/24"]
    W <-->|"ICMP: 0% packet loss"| K
    K -. "Package downloads" .-> N
```

Both VMs communicate over the isolated **Security-Lab** internal network. Kali also has a *separate* NAT adapter used for software repository access. In a separate exercise, I connected Kali and a Metasploitable 2 guest on a VirtualBox host-only network (`192.168.56.0/24`). Kali received four replies from the guest in four attempts. [Host-only network setup and verification](docs/host-only-network.md)

On November 28, Nmap reported four hosts up on the host-only subnet. I matched my practice VM to its discovery entry and counted 23 open ports among 1,000 TCP ports tested on that guest. I followed up on November 29 by checking which SMB shares permitted directory listing. [Service inventory and SMB findings](docs/nmap-service-inventory.md)

## Troubleshooting highlight

**Problem:** Windows could ping Kali, but a Kali-to-Windows ping returned **100% packet loss**.

**Investigation:** Checked the network names and static IPs, then tested whether Windows Firewall was filtering inbound ICMP echo requests. The first firewall-rule command returned **Access is denied (System Error 5)** because PowerShell was not elevated.

**Fix:** Restarted PowerShell as administrator and created an inbound ICMPv4 rule restricted to traffic from **192.168.50.10** destined for **192.168.50.20**. Kept Windows Firewall enabled.

**Result:** Verified **four replies out of four** in both directions, with **0% packet loss**.

Read the [detailed troubleshooting case study](docs/troubleshooting.md) and [network configuration](docs/network-configuration.md).

## Portfolio evidence

The [screenshot collection](screenshots/) contains 43 images covering VM setup, connectivity, Linux and Windows logs, Apache, Wireshark, Wazuh, scan evidence, and DVWA. The [evidence index](docs/evidence.md) explains each one. Two of the original connectivity tests are shown below.

| Windows → Kali: 4/4 successful | Kali → Windows: 4/4 successful |
| --- | --- |
| ![Windows ping to Kali](screenshots/windows-to-kali-success.png) | ![Kali ping to Windows](screenshots/kali-to-windows-success.png) |

The original setup screenshots also show VM desktops, VirtualBox network settings, static IP configuration, the initial blocked ping, the administrator privilege error, the firewall rule, and NAT verification.

## Roadmap

- [x] Deploy Kali and Windows virtual machines
- [x] Configure internal network and static addressing
- [x] Diagnose firewall restrictions and verify bidirectional ICMP
- [x] Configure Kali's separate NAT connection for package updates
- [x] Practice local Linux log inspection and verify a live journal test event
- [x] Review Windows Security events 4624 and 4625 in Event Viewer
- [ ] Inspect the Windows System log
- [x] Capture and interpret Firefox HTTP and DNS traffic on Kali in [Wireshark](docs/wireshark-traffic-analysis.md)
- [ ] Capture traffic between two controlled lab VMs
- [x] Deploy the [Wazuh appliance](docs/wazuh-siem-deployment.md) and verify dashboard sign-in from Windows
- [ ] Enroll a lab endpoint and verify that its logs arrive in Wazuh
- [x] Build an [SSH authentication dashboard and verify a custom Wazuh alert](docs/wazuh-ssh-authentication-monitoring.md) from a local sample log
- [x] Build a [Windows logon timeline](docs/windows-logon-investigation.md) and document the limits of the evidence
- [x] Connect a practice VM to a separate host-only network and verify reachability from Kali
- [x] Inventory the practice VM’s reachable TCP services with Nmap
- [x] Review the practice VM’s [scanner findings and remediation priorities](docs/vulnerability-scan-triage.md)
- [x] Review database exposure and unsafe browser output in DVWA and propose fixes
- [x] Review authentication evidence and propose password policy and monitoring improvements
- [ ] Verify the proposed fixes in a repaired lab application

Details: [PROJECT_ROADMAP.md](PROJECT_ROADMAP.md). Completed work will be added in new commits with supporting evidence.

## Limitations and safe use

- The Windows evaluation image displayed an expired evaluation/activation warning. Licensing status needs resolution before continued use.
- These results were produced in **my own virtual lab**; no third-party systems were tested.
- Lab VM images, credentials, private data, and internship reports are not included.
- I reviewed Windows sign-ins directly in Event Viewer. The Wazuh alert test used a separate local file of synthetic SSH events. Endpoint enrollment is still pending.
- Both DVWA reviews cover a deliberately vulnerable training application. The proposed fixes still need implementation and testing.

## Documentation

- [Network configuration](docs/network-configuration.md)
- [Host-only network setup and verification](docs/host-only-network.md)
- [Nmap service inventory and SMB share permissions](docs/nmap-service-inventory.md)
- [Firewall troubleshooting walkthrough](docs/troubleshooting.md)
- [Windows 11 VM black screen during startup](docs/windows-vm-boot-troubleshooting.md)
- [Windows logon investigation and event timeline](docs/windows-logon-investigation.md)
- [Linux log analysis and live monitoring](docs/linux-log-analysis.md)
- [Apache access log analysis](docs/apache-access-log-analysis.md)
- [Wireshark traffic analysis](docs/wireshark-traffic-analysis.md)
- [Wazuh appliance deployment and dashboard verification](docs/wazuh-siem-deployment.md)
- [SSH authentication dashboard and custom Wazuh alert](docs/wazuh-ssh-authentication-monitoring.md)
- [Vulnerability scan review and remediation priorities](docs/vulnerability-scan-triage.md)
- [DVWA · SQL injection and data exposure](docs/dvwa-data-protection.md)
- [DVWA · Reflected and stored XSS](docs/dvwa-xss-review.md)
- [Password policy and sign-in monitoring](docs/password-policy-review.md)
- [Password storage and sensitive lab results](docs/password-storage-review.md)
- [Lab evidence index](docs/evidence.md)
- [Project roadmap](PROJECT_ROADMAP.md)

**Skills demonstrated:** VirtualBox, Windows, Kali Linux, Linux commands, IPv4 networking, static IPs, ICMP, Windows Firewall, PowerShell elevation, systematic troubleshooting, journalctl, grep, tail, logger, Windows Security log analysis, event timelines, Wireshark display filters, HTTP and DNS packet analysis, VirtualBox NAT port forwarding, Wazuh setup, authentication dashboards, correlation rule testing, vulnerability triage, web application remediation planning, technical documentation.
