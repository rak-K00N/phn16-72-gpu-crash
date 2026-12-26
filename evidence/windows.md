# Windows minidumps (basic header and stack reading, not a full debugger analysis)

| Time (UTC, 2026) | Stop code | Note |
|---|---|---|
| 25 Oct 22:28 | 0x9F | Device hung on a power change; device not identified |
| 14 Nov 11:04 | 0x9F | Same |
| 17 Nov 16:09 | 0x9F | Same |
| 23 Dec 12:16 | 0x133 | DPC watchdog; NVIDIA driver (nvlddmkm.sys) prominent on the stack |
| 23 Dec 12:24 | 0x113 | Parameters include 0x10DE, 0x28E1 (the RTX 4050) |
