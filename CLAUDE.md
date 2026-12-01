# Colibri workspace

The west workspace for the CurrentMakers **Colibri** automation hardware: Zephyr firmware, our Zephyr modules, the
Hakkas visual programming runtime and the I/O-module code. This file covers what spans repositories. Each repository
has its own CLAUDE.md for its own rules. Read it before working there.

Workspace root (west topdir): `~/dev/currentmakers/colibri-zephyr`. Start sessions there. Every repository has exactly
one checkout, the one in this workspace. There are no other clones under `~/dev`.

## Direction (as of 2026-12-01)

- **MCU modules:**
  - Targets: **MCU2 (STM32H562RGT6)**, **MCU6 (STM32H735RGV6)** and **MCU7 (RP2350A)**.
  - MCU3 (STM32F405) is deprecated: keep it building as the reference port, but don't add new features to it.
- **Carrier:** **Colibri 8 rev B** (7 I/O slots + 1 Communications slot). **All software is developed and tested on
  rev B** until rev C boards exist. Rev C is in schematic and layout, not fabricated (branch `rev-c` in `../colibri_8`).
  Keep rev C behaviour in a separate shield variant.
- **Comm modules:**
  - Ethernet first: Colibri Comm Ethernet rev A, a WIZnet W5500 over SPI.
  - WiFi next: an ESP32 module, part not chosen yet. It should appear as a real Zephyr network interface (e.g.
    ESP-Hosted) rather than as offloaded AT-command sockets, so TLS and sockets behave as on Ethernet.
  - RS-485 is for legacy Modbus installations.
  - LoRaWAN is out of scope for now.
- **Programming:**
  - **Hakkas** (live, multi-user visual programming over WebSocket) becomes the primary way to write automation.
  - **Lua** upload stays.
  - I/O that can't be shared (outputs) is assigned to Lua. The detailed Lua/Hakkas split is not designed yet.
- **Networking:**
  - Services: HTTPS + WebSocket (Hakkas), a JSON API, an MQTT client, SMTP and SNTP, within what memory allows per
    target.
  - TLS is optional and off by default.
  - Customers must be able to manage their own certificates without any CurrentMakers infrastructure: the device
    generates its own key, offers a CSR and accepts their certificate.

See [`software-architecture.md`](software-architecture.md) for the layering, and `zephyr-cm/specifications/` for the
hardware plan and the task list.

## Repositories

| Path | West project | What | Boundary |
|------|--------------|------|----------|
| `colibri-manifest/` | manifest | `west.yml`, this file, cross-repository documentation | no code |
| `zephyr/`, `modules/` | upstream | Zephyr v4.4.0 and the allow-listed HALs and libraries | **never patched**: fixes go upstream or into one of our modules |
| `zephyr-cm/` | module | boards (`colibri_mcu*`), shields (carriers), dts bindings, low-level Colibri drivers, **hardware specifications** | hardware description only, no application logic |
| `modules/lib/zephyr-ws2812b-pwm/` | module | our WS2812 PWM+DMA led-strip driver (STM32 backend only) | |
| `hakkas/` | project (module later) | the FBP runtime: portable C core, POSIX build, browser frontend, Colibri emulator | knows nothing about Colibri hardware. Zephyr code only in `src/platform/zephyr/`. Its own rules in `hakkas/CLAUDE.md`. |
| `colibri-runtime/` | project | the Zephyr application: Hakkas host, the Colibri environment, slot I/O, Lua, Modbus, MCUmgr, services | no SoC or pin references: only devicetree labels, aliases and `colibri,*` compatibles |
| `colibri-sdk/` | module | the **Colibri SDK**: host/module contract (host API, events, EEPROM layout) for I/O and Comm modules | headers only; every change is an API change for modules in the field |
| `colibri-drivers/` | project | I/O-module (PIC) driver code. `include/colibri-sdk` is a symlink into `colibri-sdk` | not a Zephyr module |

**colibri-sdk** is the package customers use to create their own I/O and Comm modules. We use it too, so that what
belongs to the module/host contract is never mixed into the firmware: colibri-runtime and colibri-drivers both take
their `colibri-sdk/*.h` from it, and neither keeps a copy.

Not a west project: `wasi-sdk/`, a toolchain from an earlier plan to run drivers as WASM.

Outside the workspace (KiCad hardware projects, not built by west), in `~/dev/currentmakers/`:
- `colibri_mcu2/`, `colibri_mcu3/`, `colibri_mcu6/`, `colibri_mcu7/`, `colibri_8/`, `colibri_comm_ethernet/` and the
  other `colibri_comm_*/` modules;
- `kicad_libraries/` (`cmlib`);
- `colibri-sdk/`, a stale May 2026 snapshot of the SDK headers (not under git). Don't use it: the SDK is
  `colibri-zephyr/colibri-sdk`.

Public docs: https://stm32world.com/wiki/Colibri and https://currentmakers.com/products/colibri. The wiki has no
pin tables. Use the netlists (`zephyr-cm/CLAUDE.md`, "Extracting hardware facts").

## Building

```bash
cd ~/dev/currentmakers/colibri-zephyr
source .venv/bin/activate
west build -p -b colibri_mcu3 --shield colibri_carrier colibri-runtime        # the reference port
west build -p -b colibri_mcu6 zephyr/samples/basic/blinky                     # MCU6 bring-up
west flash -r stm32cubeprogrammer                                             # connect-under-reset
```

`zephyr-cm` is a module of this workspace (`zephyr/module.yml`: `board_root`, `shield_root`), so its boards and
shields are found without `BOARD_ROOT`. Board-specific flashing and debugging notes are in `zephyr-cm/CLAUDE.md`.

**`west update`:** `update.keep-descendants` is set, so a project on a branch ahead of its manifest revision is left
on that branch. Our own repositories usually carry uncommitted work, so prefer updating only upstream
(`west update zephyr` and the HALs). Never run `west update` on a project with uncommitted changes without asking.

Hakkas' POSIX build is plain CMake inside `hakkas/` (`./build-debug.sh`, `./run-tests.sh`). See `hakkas/README.md`.

**Python venv:** `.venv` was rebuilt on Python 3.14 on 2026-11-29, and the old 3.12 venv is kept as `.venv-py312`.
`python3.14-venv` (ensurepip) is not installed, so the venv has no pip of its own. Install with
`python3 -m pip --python .venv/bin/python install …`.

## Bench

- **Hardware:** Colibri 8 rev B with MCU6, an ST-Link on SWD (NRST wired) and USB-C (J4) to this host.
- **Bench shell image:** USB CDC-ACM, with the i2c/gpio/flash/spi shells. `zshell.py` sends shell commands
  non-interactively:

  ```bash
  west build -p -b colibri_mcu6 zephyr/samples/subsys/shell/shell_module -- \
    -DEXTRA_CONF_FILE="overlay-usb.conf;$PWD/zephyr-cm/specifications/tools/bench-shell.conf" -DDTC_OVERLAY_FILE=usb.overlay
  python3 zephyr-cm/specifications/tools/zshell.py "device list" "i2c scan i2c@40005400"
  ```

- **USB:** it is the bench console only for now. It will be repurposed later (MCUmgr etc.). A udev rule
  (`/etc/udev/rules.d/70-zephyr-cdc.rules`, VID 0x2fe3 → plugdev) gives non-root access.

## Working rules

- **Don't commit unless asked**, and never push unless asked. The user often has uncommitted hardware-tuning changes
  in several repositories.
- A change that spans repositories lists every repository it touched in its report.
- Hardware facts come from the KiCad netlists, never from memory or the wiki. Read
  `zephyr-cm/specifications/hardware-reference.md` before changing any pin, devicetree node or chip-select setting.
- License header: `SPDX-License-Identifier: Apache-2.0`, Copyright CurrentMakers.
