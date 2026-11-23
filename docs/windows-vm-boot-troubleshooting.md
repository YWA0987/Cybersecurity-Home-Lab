# Windows VM boot troubleshooting

My Windows 11 lab VM showed **Running** in VirtualBox 7.2.22, but the guest display stayed black. I never saw the VirtualBox splash screen or the Windows logo. I checked `VBox.log` to see how far startup had progressed.

| Test | Result |
| --- | --- |
| Turned off 3D acceleration and ejected the Windows installer ISO. | The display stayed black. The new log confirmed 3D acceleration was disabled, the ISO was absent, and `Windows.vdi` was still attached. |
| Reduced the VM from 2 vCPUs to 1 and booted again with the display and storage settings held steady. | The VirtualBox splash screen appeared. |

## What the log showed

These lines are from the last black-screen boot, before I changed the CPU count:

```text
00:00:05.780957 NEM: WHvCapabilityCodeHypervisorPresent is TRUE, so this might work...
00:00:06.441841 Console: Machine state changed to 'Running'
00:00:07.236615 EFI: debug point DXE_AP
```

The VM reached UEFI firmware initialization while VirtualBox was using the host's Windows hypervisor. The log had no Windows Boot Manager entry, and the last recorded activity was in firmware. That gave me a reason to test the virtual CPU count without changing the disk or firmware settings.

**Verified result.** Startup progressed far enough to display the splash screen with one vCPU. A full Windows boot and the underlying cause were still unconfirmed at the time of this write-up.
