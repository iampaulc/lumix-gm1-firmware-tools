# Panasonic Lumix DMC-GM1 - Firmware Reverse Engineering & Decompilation

Full **Ghidra MN103S C decompilation (8,907 functions / 8,893 clean — 99.8%)** for the **Panasonic Lumix DMC-GM1** (`v1.1`, `encMode=3` 5-round AES-128-CBC, MN103S / AM33), powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)**.

> **Read-Only Analysis (No CFW)**: `encMode=3` firmware containers are signed with **ECDSA P-256**, which prevents flashing modified firmware. AES-128-CBC key (`350481b566d22d5b89dc46775e644622`, contributed by `@velventis`) is indexed in `keys.json` for offline unpacking and reverse engineering.

## Repository Structure

| Path | Description |
| :--- | :--- |
| `open-camera-firmware.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/gm1_v11_decompiled.c` | Full Ghidra 12.2 C decompilation of `00_program.bin` (`@0x40000000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `GM1__V11.bin` | Official `v1.1` firmware image |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |
