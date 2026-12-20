# Lab evidence — Virtualized Cybersecurity Home Lab

The **13 original setup screenshots** were extracted from the Week 1 SOC Analyst and Ethical Hacking setup reports and published without the original report covers or student identifier.

The collection now includes **43 screenshots**. The 27 images from November cover setup, networking, Linux and Apache logs, and Wireshark. The 16 images from December cover Wazuh, scan completion, DVWA and Windows Event Viewer. The public excerpts omit report headers, student identifiers and course-completion pages.

They support the technical claims in the [main README](../README.md), [network configuration](network-configuration.md), and [firewall troubleshooting case study](troubleshooting.md).

| Image | What it demonstrates |
| --- | --- |
| [Kali desktop](../screenshots/kali-desktop.png) | Kali Linux running inside VirtualBox |
| [Windows desktop](../screenshots/windows-desktop.png) | Windows 11 evaluation VM running |
| [Kali VirtualBox network](../screenshots/kali-virtualbox-network.png) | Internal Network selected for Kali |
| [Windows VirtualBox network](../screenshots/windows-virtualbox-network.png) | Matching internal network settings for Windows |
| [Kali static address](../screenshots/kali-static-address.png) | Kali `eth0` using 192.168.50.10/24 |
| [Windows IP configuration](../screenshots/windows-ipconfig.png) | Windows using 192.168.50.20/24 |
| [Initial failed Kali ping](../screenshots/kali-ping-failed.png) | Four transmitted pings with 100% loss |
| [Initial PowerShell access denied](../screenshots/powershell-access-denied.png) | Firewall change blocked by lack of elevation |
| [Successful firewall rule](../screenshots/powershell-firewall-rule.png) | Targeted inbound ICMPv4 rule created in elevated PowerShell |
| [Windows → Kali ping](../screenshots/windows-to-kali-success.png) | Four responses; 0% loss |
| [Kali → Windows ping](../screenshots/kali-to-windows-success.png) | Four responses; 0% loss after firewall adjustment |
| [Kali dual interfaces](../screenshots/kali-dual-interfaces.png) | `eth0` for internal network and `eth1` for NAT |
| [Kali package index update](../screenshots/kali-package-index.png) | Repository connectivity through the NAT interface |

## Evidence highlights

**Firewall troubleshooting — initially blocked inbound ICMP:**

![Kali ping to Windows initially failed](../screenshots/kali-ping-failed.png)

**Successful verification — Kali can reach Windows after creating the rule:**

![Kali to Windows ping succeeded](../screenshots/kali-to-windows-success.png)

**PowerShell — new firewall rule created with administrator privileges:**

![Successful creation of ICMPv4 firewall rule](../screenshots/powershell-firewall-rule.png)

## Notes

- Screenshots are from an **isolated educational lab**, not a production environment.
- The Windows VM displayed an expired evaluation/activation warning; this remains a documented limitation.
- Private lab addresses (192.168.50.0/24) are included for reproducibility. No passwords, VM disks, or original internship report PDFs are published here.
- The December 2 Wazuh overview shows agent and alert counts at first sign-in. The December 6 test shows Wazuh processing records from a local file. Collection from a separate endpoint is pending.

## Linux log inspection and monitoring — November 18, 2026

See the [full walkthrough](linux-log-analysis.md) for commands, observations, and interpretation limits.

| Image | What it demonstrates |
| --- | --- |
| [Available log sources](../screenshots/linux-logs/01-log-sources.png) | /var/log listing; auth.log and syslog are missing on this VM. |
| [Plain-text log tail](../screenshots/linux-logs/02-alternatives-log-tail.png) | Last ten lines of alternatives.log, including older terminal selection entries. |
| [Local sudo authentication failure](../screenshots/linux-logs/03-sudo-authentication-failure.png) | Current-boot journal search returning a local sudo authentication failure. |
| [Following a text log](../screenshots/linux-logs/04-follow-text-log.png) | tail -f waiting after existing alternatives.log entries; no new line demonstrated. |
| [Tagged test message](../screenshots/linux-logs/05-logger-test-message.png) | logger submits a benign message tagged Security-Lab. |
| [Live journal confirmation](../screenshots/linux-logs/06-live-journal-confirmation.png) | The same tagged message appears in the live journal. |

These images show local inspection and event verification, not remote collection, SIEM ingestion, or completed incident response.

## Apache access log analysis — November 22, 2026

| Image | What it demonstrates |
| --- | --- |
| [Before the request](../screenshots/apache-logs/01-empty-access-log.png) | The access log was zero bytes. |
| [After the request](../screenshots/apache-logs/02-local-request.png) | Apache recorded a local HTTP/1.0 request for the homepage and a 200 response. |

[Read the Apache walkthrough](apache-access-log-analysis.md)

## Host-only network verification — November 22, 2026

| Image | Observation |
| --- | --- |
| [Practice VM adapter](../screenshots/host-only-network/target-adapter.png) | VirtualBox shows a connected host-only adapter. |
| [Kali adapter](../screenshots/host-only-network/kali-adapter.png) | Kali uses the same named host-only adapter. |
| [Guest address](../screenshots/host-only-network/target-address.png) | The guest reports 192.168.56.101/24 on eth0. |
| [Connectivity test](../screenshots/host-only-network/ping-from-kali.png) | All four echo requests from Kali received replies. |

[Read the network walkthrough](host-only-network.md)

## Nmap service inventory — November 28, 2026

The [scan excerpts](../evidence/nmap/2026-11-28-scan-excerpts.txt) include the host discovery total, representative service rows, and the OS fingerprint result. Bracketed notes identify counts calculated from the full text files. The [inventory write-up](nmap-service-inventory.md) explains how I identified the practice VM and what the port counts cover.

## Wireshark browser capture — November 29, 2026

| Image | What it shows |
| --- | --- |
| [HTTP request and response](../screenshots/wireshark/http-request-response.png) | With the `http` filter applied, frame 429 shows the request for `/success.txt?ipv4` and frame 434 shows the 200 OK reply. |
| [DNS queries and responses](../screenshots/wireshark/dns-queries-responses.png) | The `dns` filter displays both query and response rows from the same browser capture. |

[Read the Wireshark walkthrough](wireshark-traffic-analysis.md)

## Wazuh deployment and vulnerability review — December 2, 2026

| Evidence | What it shows |
| --- | --- |
| [Wazuh appliance import](../screenshots/wazuh/appliance-import.png) | VirtualBox lists Wazuh v4.14.11 OVA as the imported appliance product. |
| [Dashboard forwarding rule](../screenshots/wazuh/loopback-forwarding.png) | VirtualBox maps TCP port 8443 on the host loopback address to guest port 443. |
| [Wazuh overview](../screenshots/wazuh/overview.png) | The dashboard shows zero registered agents alongside its alert counts for the last 24 hours. |
| [Scan completion](../screenshots/vulnerability-triage/scan-completion.png) | The separate Nmap run finished in 340.66 seconds and reported one host up. |
| [Selected Nmap output](../evidence/nmap/2026-12-02-vulnerability-scan-excerpts.txt) | The December scan covered 1,000 TCP ports on one VM. The excerpt records the two encryption findings, the provisional web result, and a count of script errors. |

[Wazuh deployment walkthrough](wazuh-siem-deployment.md) · [Vulnerability findings and proposed fixes](vulnerability-scan-triage.md)

## SSH dashboard and alert validation — December 6, 2026

| Evidence | What it shows |
| --- | --- |
| [SSH authentication dashboard](../screenshots/wazuh/ssh-authentication-dashboard.png) | The seven-day view groups alert records by source IP and time. The panels total seven and eight records respectively. |
| [Custom rule screenshot](../screenshots/wazuh/ssh-failure-rule.png) · [Rule XML](../configs/wazuh/soc_task12_rules.xml) | Rule 100120 uses base rule 5760 and a same-source threshold of six failures in 600 seconds. |
| [Synthetic input](../screenshots/wazuh/synthetic-ssh-log.png) | Six SSH failed-password records share the same sample account and source address. |
| [Indexed alert in Discover](../screenshots/wazuh/ssh-rule-discover.png) | Filtering by rule ID and test source returns one hit in the 15-minute search window. |

[Read the dashboard and alert walkthrough](wazuh-ssh-authentication-monitoring.md)

## DVWA application reviews — December 9 and 11, 2026

| Evidence | What it shows |
| --- | --- |
| [Name lookup](../screenshots/dvwa/name-lookup.png) | The ordinary lookup returned one sample name. [Database exposure review](dvwa-data-protection.md) |
| [Guestbook](../screenshots/dvwa/guestbook.png) | Two ordinary saved comments show how the page retains text. [Reflected and stored XSS review](dvwa-xss-review.md) |

Both images show normal behavior for comparison. The write-ups summarize the other results without publishing sensitive values or executable inputs.

## Windows logon investigation — December 13, 2026

| Evidence | What it shows |
| --- | --- |
| [Filtered failures](../screenshots/windows-logons/failed-logons.png) | Two visible 4625 entries dated December 13. The time column is truncated. |
| [Successful logon](../screenshots/windows-logons/success-time.png) | Event 4624 at 8:26:39 PM. |
| [Failed logon](../screenshots/windows-logons/failure-time.png) | Event 4625 at 8:31:55 PM, 5 minutes and 16 seconds after the success. |
| [Failure reason](../screenshots/windows-logons/failure-reason.png) | Substatus `0xC000006A` identifies an incorrect password. |
| [Failure source](../screenshots/windows-logons/failure-source.png) | The detailed failure shows the loopback address and port 0. |
| [Success network fields](../screenshots/windows-logons/success-network.png) | A separate success excerpt shows dashes for the workstation, address and port. |

The failure time, reason and source all describe the same 8:31:55 PM event. I counted that failure once in the [Windows logon investigation](windows-logon-investigation.md).

## Password policy and sign-in monitoring — December 13–14, 2026

The [authentication review](password-policy-review.md) compares a local web client error, an SSH connection failure and an incomplete FTP activity record. None confirmed account access. I summarized the observations in a table and kept the raw terminal captures private. The proposed controls remain untested.

## Software integrity and account access — December 16, 2026

The [follow-up review](vulnerability-scan-triage.md#software-integrity-and-account-access) separates the reported software version, anonymous access and an ordinary account sign-in. I summarized these observations without publishing account details or raw terminal output.

## Password storage and sensitive lab results — December 19, 2026

The [password storage review](password-storage-review.md) summarizes a separate exercise with locally generated sample data. I omitted the source files and terminal captures because the output included a readable sample password.
