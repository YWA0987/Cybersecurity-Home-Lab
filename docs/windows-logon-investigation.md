# Windows logon investigation

**December 13, 2026 · Windows 11 VM · Event Viewer · Security log**

I checked whether two failed sign-ins on my lab VM were followed by a successful one. I could verify **one local sign-in with an incorrect password**. The only success I could place on the timeline came **5 minutes and 16 seconds before that failure**.

## Counting the failures

My first view returned 483 events because it included both successful logons (`4624`) and failed logons (`4625`). Filtering for failures showed two December 13 rows. I excluded a November 20 failure and counted the two detail views of the 8:31:55 PM event only once.

![Windows Security log filtered to Event ID 4625 with two visible December 13 rows](../screenshots/windows-logons/failed-logons.png)

## Timeline

I used the times displayed by Event Viewer on December 13. I couldn't place the second failure in the sequence.

| Time shown | Event | What I could establish |
| --- | --- | --- |
| 8:26:39 PM | 4624 · Success | Windows recorded a successful logon before the timed failure. |
| 8:31:55 PM | 4625 · Failure | An interactive sign-in failed because of an incorrect password. |
| Time cut off | 4625 · Failure | A second row is visible. I couldn't match it to an account or source. |

| Earlier success | Timed failure |
| --- | --- |
| ![Audit Success, Event ID 4624 at 8:26:39 PM](../screenshots/windows-logons/success-time.png) | ![Audit Failure, Event ID 4625 at 8:31:55 PM](../screenshots/windows-logons/failure-time.png) |

## Why I classified one failure as local

The error message alone couldn't distinguish an unknown username from a bad password. **Sub Status `0xC000006A`** narrowed the cause to an incorrect password. Logon type `2` indicated an interactive sign-in, and the source was the VM's loopback address (`127.0.0.1`). Those details fit my console test.

| Failure details | Source for the same event |
| --- | --- |
| ![Windows failure reason, status 0xC000006D and substatus 0xC000006A](../screenshots/windows-logons/failure-reason.png) | ![Source network address 127.0.0.1 and port 0](../screenshots/windows-logons/failure-source.png) |

## Why I left the sequence unresolved

A separate success excerpt showed `SYSTEM` under **Subject**. The **New Logon** section that would identify the signed-in account was outside the capture. The excerpt lacked a timestamp and showed dashes in the network fields.

![Successful logon excerpt with dashes for workstation, source address and port](../screenshots/windows-logons/success-network.png)

I found insufficient evidence of a burst of password guesses or unauthorized access. To resolve the sequence, I'd compare full timestamps, target accounts, logon types and source addresses for both failures and any later successes. Even a match would need context about who was using the VM.

I reviewed these events locally. The [Wazuh SSH alert test](wazuh-ssh-authentication-monitoring.md) used a separate sample log.

[Lab overview](../README.md) · [Evidence index](evidence.md)
