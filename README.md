# Decomp Hub (v0.12)

PS4 homebrew launcher with a native on-console store UI and an optional
PIN-protected phone web UI. Includes the XISO Extractor and 125 installable
homebrew/emulator/game-port PKGs.

## Build
    export OO_PS4_TOOLCHAIN=/path/to/OpenOrbis/PS4Toolchain
    make            # produces IV0000-DCMP00001_00-DECOMPHUB0000000.pkg

## Use (native PS4 UI)
1. Install the PKG, launch **Decomp Hub**.
2. The native store opens on the PS4. No phone, keyboard or PIN is needed.
3. Use the D-pad to move, **X** to install, **O** to quit, **L1/R1** (or
   left/right) to switch category, and **Start** to open the phone web UI.
4. The phone UI remains available at `http://<ps4-ip>:8080/` with a 6-digit
   PIN, for browsing from another device.
5. The XISO Extractor remains under the web tool list.

The store catalog has 125 installable `.pkg` entries (43 apps, 22 game
ports/recomp, 29 emulators, 31 tools), including RPCS3, Xemu, HENkaku (Vita3K),
DolphinPS4, PPSSPP, Flycast, DuckStation, Ship of Harkinian, 2 Ship 2
Harkinian, Perfect Dark and Dark Cloud. Downloads use each project's GitHub
release asset, so they work even when the Brewology mirror is behind a
Cloudflare challenge. `.bin`/`.elf` payloads are not included because they
cannot be installed as packages.

Logs: /data/decomp-hub/hub.log (hub) and /data/xiso-extractor/xiso.log (extractor).

## Layout
    src/core/        hub: logger, tool registry (hubtool.h), web launcher, main
    src/tools/       tools.c = the registry; one folder per tool
    src/tools/xiso/  your extractor modules (tool_xiso.c = old main.c)

Add a tool: write `int my_tool_run(void)`, add one entry in src/tools/tools.c.

## Store catalog
The catalog is generated from a Brewology snapshot:

    python3 tools/gen_catalog.py

Edit `tools/brewology_ps4.json` or re-run the scraper to update entries.
Downloads and installs are logged in `/data/decomp-hub/hub.log`. PKGs are
cached in `/data/pkg` until installation succeeds. No game ROMs, ISOs, BIOS
files or system firmware are included; recomp ports and emulators require
your own legally obtained files.

## Changes made to the extractor code
- main.c -> tool_xiso.c, `main()` renamed `xiso_tool_run()`.
- It no longer calls http_end(); the hub owns the network stack.
- xdvdfs.c: skip recursion into zero-size (empty) directories.
