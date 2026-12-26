# Windows minidumps (parsed headers, device stacks, and raw stack references; no WinDbg symbols)

All five dumps are x64 kernel triage minidumps (`PAGEDU64`, `DumpType = 4`) from Windows build `15.26100` (28 logical processors). Raw `.dmp` files are intentionally excluded via `.gitignore`.

| Time (UTC, 2026) | File | Stop code | Parameters | Findings |
|---|---|---|---|---|
| 25 Oct 22:28:31 | `102626-29171-01.dmp` | `0x9F` (`DRIVER_POWER_STATE_FAILURE`) | `0x3`, PDO, stack, IRP | Blocked `IRP_MJ_POWER` / `IRP_MN_SET_POWER` (`DevicePowerState` → `D0`) on `PCI\VEN_8086&DEV_A70D&SUBSYS_17311025&REV_01` (Intel Raptor Lake PCIe Root Port, parent of the RTX 4050). Stack: `\Driver\pci` → `\Driver\ACPI` → `\Driver\pci`; completion routine `pci.sys+0x4570`. |
| 14 Nov 11:04:02 | `111426-20687-01.dmp` | `0x9F` (`DRIVER_POWER_STATE_FAILURE`) | `0x3`, PDO, stack, IRP | Blocked `IRP_MJ_POWER` / `IRP_MN_SET_POWER` (`DevicePowerState` → `D0`) on `PCI\VEN_10DE&DEV_28E1&SUBSYS_17311025&REV_A1` (RTX 4050 Laptop GPU; parent `PCI\VEN_8086&DEV_A70D`). Stack: `\Driver\pci` → `\Driver\ACPI` → `\Driver\nvlddmkm`; completion routine `dxgkrnl.sys+0x53dc0`. |
| 17 Nov 16:09:12 | `111726-14062-01.dmp` | `0x9F` (`DRIVER_POWER_STATE_FAILURE`) | `0x3`, PDO, stack, IRP | Same as 14 Nov: blocked `IRP_MJ_POWER` / `IRP_MN_SET_POWER` (`DevicePowerState` → `D0`) on `PCI\VEN_10DE&DEV_28E1&SUBSYS_17311025&REV_A1` (parent `PCI\VEN_8086&DEV_A70D`). Stack: `\Driver\pci` → `\Driver\ACPI` → `\Driver\nvlddmkm`; completion routine `dxgkrnl.sys+0x53dc0`. |
| 23 Dec 12:16:59 | `122326-20078-01.dmp` | `0x133` (`DPC_WATCHDOG_VIOLATION`) | `0x1`, `0x1E00`, ... | Cumulative DPC watchdog timeout. Raw captured stack references `nvlddmkm.sys` most frequently (58 entries vs 49 `ntoskrnl.exe`, 9 `iaStorVD.sys`, 4 `storport.sys`). |
| 23 Dec 12:24:17 | `122326-19640-01.dmp` | `0x113` (`VIDEO_DXGKRNL_FATAL_ERROR`) | `0x19`, `0x2`, `0x10DE`, `0x28E1` | Subcode `0x19` (`UNEXPECTED_DEFERRED_DESTRUCTION`) identifying the RTX 4050 (`10DE:28E1`). Stack transitions through `watchdog.sys`, `dxgkrnl.sys`, and `nvlddmkm.sys`. |

## Loaded GPU driver versions across dumps

- **Oct 25, Nov 14, Nov 17 (`0x9F` dumps):** `nvlddmkm.sys` timestamp `2026-07-02` (`SizeOfImage 0x7370000`), `nvpcf.sys` `2026-06-02`, `nvhda64v.sys` `2025-12-01`. Intel iGPU driver `igdkmdn64.sys` was not loaded.
- **Dec 23 (`0x133` and `0x113` dumps):** `nvlddmkm.sys` timestamp `2026-09-17` (`SizeOfImage 0x6D45000`), `nvpcf.sys` `2026-05-20`, `nvhda64v.sys` `2026-07-24`. Intel iGPU driver `igdkmdn64.sys` (`2024-06-08`) was loaded.

## Notes on analysis

- For the `0x9F` (`0x3`) dumps, the blocked device IDs, parent relationships, device stacks, and pending `IRP_MJ_POWER` / `IRP_MN_SET_POWER` (`PowerDeviceD0`) requests were read directly from the captured `TRIAGE_DATA_BLOCK` `DEVICE_OBJECT`, `DEVOBJ_EXTENSION`, `DEVICE_NODE`, and `IRP` structures.
- Stack module counts for `0x133` and `0x113` come from scanning the captured kernel stack for pointers within loaded driver ranges, not symbolized call-stack unwinding. Run `!analyze -v` in WinDbg for a full symbolized report.
- Crashes persisted across two different NVIDIA driver builds (`2026-07-02` and `2026-09-17`) and align with the Linux `D0`/resume failure (`gpuPowerManagementResume: GSP boot failed at resume`, Xid 79).
