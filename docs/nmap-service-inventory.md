# Which services could Kali see on the practice VM?

My [host-only network test](host-only-network.md) showed that Kali could reach my Metasploitable 2 guest. On November 28, 2026, I used Nmap to see which TCP services that guest exposed to Kali.

## Picking the right host

Nmap reported four hosts up on the VirtualBox host-only subnet. I matched the IP and MAC address in the guest’s `ifconfig` output to its discovery entry. That identified the guest for the service inventory. The discovery output alone didn’t establish the roles of the other three addresses.

## Reading the inventory

| What I checked | What the saved output showed |
| --- | --- |
| How many TCP ports were open? | On the practice VM, 23 of the 1,000 tested ports were open and 977 were closed. The more detailed scan listed the same 23 open ports. |
| What was listening? | Nmap identified an HTTP service and a PostgreSQL database among the open ports. These service labels describe what answered from Kali’s point of view. |
| What configuration detail could I verify? | A certificate returned during the scan had a recorded expiration date of April 16, 2010. It had already expired by the lab date. |
| Could I identify the exact operating system from the scan? | Nmap returned no exact OS fingerprint match. I could identify the VM from its adapter details, but its precise OS version remained undetermined from the scan. |

These counts cover one VM and the 1,000 TCP ports tested from Kali that day. UDP and the remaining TCP ports were outside the inventory.

[View selected text output from the three scans](../evidence/nmap/2026-11-28-scan-excerpts.txt)

## SMB share visibility and permissions

On November 29, 2026, I followed up on the practice VM’s file-sharing service. Its main SMB account listing returned **35 distinct account names**. That count excludes the tool’s built-in list of candidate names.

The VM advertised **five shares**. In the access check, **one share** could be mapped and its directory listed. All five showed `N/A` for writing, so write permission remained unverified.

On December 2, I used the inventory as a starting point for a [review of vulnerability findings and proposed fixes](vulnerability-scan-triage.md).
