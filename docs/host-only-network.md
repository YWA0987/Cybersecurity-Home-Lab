# Verifying a host-only network in VirtualBox

On November 22, 2026, I connected my existing Kali VM to a Metasploitable 2 practice VM. I wanted the two guests to be able to reach each other without bridging the practice VM onto my home LAN. I used a VirtualBox host-only adapter for this exercise. The host can participate on this network too.

## Checking the configuration

I created the practice VM from its existing virtual disk. In VirtualBox, I checked that both guests had **VirtualBox Host-Only Ethernet Adapter** selected and that each virtual cable was connected. This was a separate configuration from the `Security-Lab` internal network I used for the earlier Windows connectivity tests.

| Metasploitable 2 | Kali |
| --- | --- |
| ![Host-only adapter selected on the practice VM](../screenshots/host-only-network/target-adapter.png) | ![Same host-only adapter selected on Kali](../screenshots/host-only-network/kali-adapter.png) |

## Verifying the path from Kali

On the practice VM, `ifconfig` showed `192.168.56.101` on `eth0` with mask `255.255.255.0`. I used that interface address when testing from Kali. The other address in the output, `127.0.0.1`, refers back to the machine running the command.

![Practice VM showing its eth0 address and subnet mask](../screenshots/host-only-network/target-address.png)

From Kali, I ran `ping -c 4 192.168.56.101`. All four requests received replies, with 0% packet loss and a mean round-trip time of about 2 ms.

![Four ICMP echo requests sent from Kali and four replies received](../screenshots/host-only-network/ping-from-kali.png)

The adapter settings show how I connected the guests. The replies verify that the practice VM was reachable from Kali on that address during the test. Service availability and internet reachability were outside the scope of this check.

I followed up with a [TCP service inventory of the same guest](nmap-service-inventory.md).
