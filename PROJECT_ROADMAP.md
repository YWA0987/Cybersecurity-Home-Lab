# Cybersecurity Home Lab — Project Roadmap

This is a **living checklist**, not a list of completed experience. Each future item will be marked complete only after the practical exercise is performed, checked, and documented.

## Phase 1: Virtualization and networking — COMPLETE
- [x] Deploy Kali Linux and Windows 11 as separate VirtualBox guests
- [x] Configure the Security-Lab internal network
- [x] Assign static addresses in the 192.168.50.0/24 subnet
- [x] Troubleshoot Windows Firewall ICMP filtering
- [x] Verify bidirectional connectivity with 0% packet loss
- [x] Add a separate NAT adapter to Kali for package-list updates

## Phase 2: OS logs — IN PROGRESS
- [x] Explore Linux logs under /var/log
- [x] Read plain-text logs with cat, less, tail, and grep
- [x] Use journalctl when expected auth.log and syslog files are absent
- [x] Search the current journal for a local sudo authentication failure
- [x] Compare [Windows Security events 4624 and 4625](docs/windows-logon-investigation.md) in Event Viewer
- [ ] Inspect the Windows System log
- [x] Generate a safe local journal event with logger and verify it in journalctl -f
- [x] Trace a local HTTP request and interpret the corresponding [Apache access-log entry](docs/apache-access-log-analysis.md)

I reviewed the [Linux journal](docs/linux-log-analysis.md) on November 18 and the Windows Security log on December 13, 2026. Both reviews used local logs.

## Phase 3: Wireshark — IN PROGRESS

- [x] Capture browser traffic on Kali and use display filters to identify HTTP, DNS, and traffic to or from the VM
- [x] Match a Firefox GET request with its HTTP response and publish [two packet-list screenshots](docs/wireshark-traffic-analysis.md)
- [ ] Capture and analyze traffic between two controlled lab VMs

## Phase 4: SIEM deployment — IN PROGRESS

- [x] Import the Wazuh appliance into VirtualBox
- [x] Configure local access and [verify dashboard sign-in and agent status](docs/wazuh-siem-deployment.md)
- [ ] Review resource requirements for endpoint monitoring on the 16 GB host
- [ ] Enroll a lab endpoint and verify that a test event arrives in Wazuh
- [ ] Verify log ingestion from separate Windows and Linux endpoints
- [x] Build an [SSH failure dashboard](docs/wazuh-ssh-authentication-monitoring.md#building-the-dashboard) grouped by source IP and time
- [x] Test a [same-source correlation rule](configs/wazuh/soc_task12_rules.xml) with six synthetic records in a monitored local log and [verify the indexed alert](docs/wazuh-ssh-authentication-monitoring.md#testing-the-rule)

## Phase 5: Security investigation — IN PROGRESS

- [x] Investigate two failed sign-ins in a controlled Windows lab
- [x] Document the [event timeline](docs/windows-logon-investigation.md#timeline), source attribution and gaps in the evidence
- [ ] Compare the second failure with later successes using complete event records
- [ ] Write a professional incident report with suggested mitigations

## Optional ethical hacking track — IN PROGRESS
- [x] Set up a practice VM on a separate host-only network and [verify connectivity from Kali](docs/host-only-network.md)
- [x] Identify the practice VM and document its [TCP service inventory](docs/nmap-service-inventory.md)
- [x] Compare the advertised SMB shares with [verified directory-listing access](docs/nmap-service-inventory.md#smb-share-visibility-and-permissions)
- [x] Review the practice VM scan and [prioritize findings and proposed fixes](docs/vulnerability-scan-triage.md)
- [x] Document the difference between [software integrity and account access](docs/vulnerability-scan-triage.md#software-integrity-and-account-access) in the December 16 review
- [x] Limit the web application exercises to my local DVWA instance
- [x] Compare the lookup results with the source and document [SQL injection impact and proposed fixes](docs/dvwa-data-protection.md)
- [x] Compare [reflected and stored XSS](docs/dvwa-xss-review.md) and document safe rendering recommendations
- [ ] Verify normal behavior and data protection after remediation
- [x] Review [authentication evidence and password policy](docs/password-policy-review.md) across DVWA, SSH and FTP
- [x] Review [password storage and safe handling of lab results](docs/password-storage-review.md) using local sample data
- [ ] Verify MFA, login throttling and authentication logging after implementation

## Update process
For each milestone: run the lab, collect safe evidence, add a dedicated document in docs/, update the main README, and commit a descriptive change. Do not publish passwords, tokens, private traffic, virtual machine disks, or proprietary training materials.
