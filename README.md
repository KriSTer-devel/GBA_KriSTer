# Game Boy Advance for KriSTer (AMD Kria KV260)

KV260 port of **Game Boy Advance** (`gba`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Console
- **Status:** **VERIFIED LIVE HDMI PASS**
- **Live HDMI Output:** 240x160 @ 59.73 Hz, AXI_ERR=0
- **Test Media:** GBA BIOS (boot.rom) + 160p Test Suite (240pee_mb.gba) via PL DDR4 (0x400C0000) *(no ROMs or BIOS files are included in this repository)*
- **PLL:** VCO `1258.333 MHz` (err `0.0067%`)

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/GBA_MiSTer](https://github.com/MiSTer-devel/GBA_MiSTer)
- **Upstream Commit:** `93790a023395`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_gba_kv260.tcl`), clock-domain constraints (`core_async_clks.xdc`), drop-in core manifest (`gba.kvcore`), and `manifest.json`

## Building & Deploying

1. Clone the shared KriSTer base repositories alongside this core:
   ```bash
   git clone https://github.com/KriSTer-devel/Template_KriSTer.git
   git clone https://github.com/KriSTer-devel/Main_KriSTer.git
   git clone https://github.com/KriSTer-devel/GBA_KriSTer.git
   ```
2. Clone the upstream MiSTer core at commit `93790a023395`:
   ```bash
   git clone https://github.com/MiSTer-devel/GBA_MiSTer.git GBA_KriSTer/upstream
   git -C GBA_KriSTer/upstream checkout 93790a023395
   ```
3. Run Vivado 2024.1 in batch mode:
   ```bash
   export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
   export UPSTREAM_CORE_DIR="$(pwd)/GBA_KriSTer/upstream"
   vivado -mode batch -source GBA_KriSTer/kv260/build_gba_kv260.tcl
   ```
4. Deploy the generated `.bit.bin` and `kv260/gba.kvcore` using `Main_KriSTer` (`kv260-hps-daemon` / `kv260-menu`), providing your own legally obtained ROMs on `/media/fat/games`.

## License & Media Policy

This repository contains **source code only**. No copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here. Upstream RTL retains its original open-source license from `https://github.com/MiSTer-devel/GBA_MiSTer`.
