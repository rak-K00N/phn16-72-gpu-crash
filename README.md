# Acer Predator PHN16-72: RTX 4050 crashes on Windows and Ubuntu

**Status:** unresolved. Suspected hardware or BIOS fault (not confirmed by a technician).

## System
- Acer Predator PHN16-72, RTX 4050 Laptop GPU (10DE:28E1)
- Ubuntu, kernel 7.0.0-56, NVIDIA open kernel module 595.112.07
- Windows (build 26100), used before Ubuntu

## Symptoms
The whole system hangs (screen, keyboard, cursor), sometimes about 30 seconds into GPU use, sometimes later. A forced shutdown is needed.

## Findings
- [Linux log excerpt](evidence/linux.md)
- [Windows crash dump summary](evidence/windows.md)
- `nvidia-smi` once reported 590 W on a 95 W limit, which is not a plausible reading.
- A separate Nouveau firmware load error (25 Dec) was resolved. It is not the cause of the 24 Dec crash, which happened earlier.

## Next step
Acer service: test the GPU, motherboard power delivery and BIOS.
