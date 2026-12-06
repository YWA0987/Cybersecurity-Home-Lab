# Deploying Wazuh in VirtualBox

On December 2, 2026, I deployed Wazuh in VirtualBox and signed in to its dashboard from my Windows host. My first check was the agent summary alongside the alert counts.

![Wazuh Overview with zero agents registered and 24-hour alert counts of zero critical, zero high, two medium, and thirteen low](../screenshots/wazuh/overview.png)

The dashboard showed **2 medium and 13 low alerts** in the last 24 hours, with **0 high and 0 critical**. It also showed **0 registered endpoint agents**. I could verify dashboard access at this point. Collecting events from my Windows or Kali endpoints remained a separate milestone.

## Importing the appliance

I imported the official **Wazuh 4.14.11 OVA** into Oracle VirtualBox and kept the option to import the virtual disk as VDI. The Amazon Linux 2023 appliance came with three components already installed. The manager applies detection rules to events, the indexer stores alerts for search, and the dashboard lets me review them.

![VirtualBox import settings showing Wazuh v4.14.11 OVA as the appliance name and product](../screenshots/wazuh/appliance-import.png)

## Reaching the dashboard from Windows

I set Adapter 1 to **NAT**, kept its virtual cable connected, and added one TCP port-forwarding rule.

| Host IP | Host port | Guest IP | Guest port |
| --- | --- | --- | --- |
| `127.0.0.1` | `8443` | Left blank | `443` |

Binding the host side to loopback kept the forwarded port local to my Windows machine. With the VM running, I opened `https://127.0.0.1:8443` in my Windows browser and signed in.

![VirtualBox TCP forwarding rule from host 127.0.0.1 port 8443 to guest port 443](../screenshots/wazuh/loopback-forwarding.png)

On December 6, I used a monitored log on this appliance to [build an SSH dashboard and verify a custom alert](wazuh-ssh-authentication-monitoring.md). Enrolling a separate endpoint and tracing one of its events remain on my [roadmap](../PROJECT_ROADMAP.md).
