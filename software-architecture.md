# Colibri software architecture

Status: proposal, 2026-12-01. The decisions made so far are marked **decided**. The rest is the working direction.

## Layers

```
 Browser (Hakkas editor)     third-party clients (JSON API, MQTT broker, mail)
            │ HTTP(S) / WS(S)                    │
┌───────────┴────────────────────────────────────┴───────────────────┐
│ colibri-runtime (Zephyr application = the Hakkas "host")           │
│  ┌──────────────┐  ┌─────────┐  ┌───────────────────────────────┐  │
│  │ Hakkas engine│  │ Lua VM  │  │ services: SNTP, MQTT, SMTP,   │  │
│  │ (one thread, │  │ (own    │  │ JSON API, Modbus, MCUmgr      │  │
│  │  poll loop)  │  │  heap)  │  └───────────────────────────────┘  │
│  └──────┬───────┘  └────┬────┘                                     │
│         │ environment SPI   │ Lua bindings                          │
│  ┌──────┴───────────────────┴───────────────────────────────────┐  │
│  │ colibri-io: slot channels, value cache, actuator ownership   │  │
│  └──────────────────────────────────────────────────────────────┘  │
├────────────────────────────────────────────────────────────────────┤
│ Zephyr: IP stack + sockets (+TLS), LittleFS, drivers               │
│ zephyr-cm: boards (MCU2/6/7) + carrier shields (rev B, later rev C) │
└────────────────────────────────────────────────────────────────────┘
```

- **Hakkas** (`hakkas/`):
  - It becomes a Zephyr module: `zephyr/module.yml`, a generic PAL in `src/platform/zephyr/`, and Kconfig for its
    per-build limits.
  - Its POSIX build, frontend and emulator stay as they are.
  - On Zephyr, `system/crypto.h` builds against Zephyr's mbedTLS, not the vendored subset; the vendored cJSON stays.
  - Hakkas' own web/WebSocket server is used, inside its engine loop.
- **The Colibri environment** (Hakkas' environment SPI, `hakkas/specifications/04-drivers.md`) is implemented in
  colibri-runtime. Its description must match the one Hakkas' Colibri emulator produces, so a process developed
  against the emulator binds unchanged on the device.
- **colibri-io** is the one owner of slot I/O. Hakkas and Lua both go through it. **Decided:** outputs that can't be
  shared are assigned to Lua. The rest of the Lua/Hakkas split is deferred.
- **Services:**
  - SNTP feeds the environment's wall clock.
  - MQTT topics and mail notifications are exposed to Hakkas as environment ports, fixed by configuration at boot.
  - A JSON API on its own port reads and writes through colibri-io.

## Comm modules

- Every IP comm module is a Zephyr network interface. Everything above it (sockets, TLS, Hakkas, services) is the same
  for Ethernet and WiFi.
- **Ethernet:** W5500 with Zephyr's `wiznet,w5500` driver (MACRAW mode, Zephyr's IP stack).
- **WiFi (decided: ESP32, probably a certified module; the part is not chosen):** prefer a driver that makes it a
  native network interface (ESP-Hosted over SPI) over `esp_at` offloaded sockets. Check what Zephyr v4.4 ships before
  choosing the part.
- **RS-485:** Modbus RTU, as a server today and a client later. Bus registers can appear as environment channels
  (`hakkas/specifications/04-drivers.md` §7).
- **LoRaWAN:** out of scope for now.
- One firmware image for all modules: each comm driver is in the devicetree with `zephyr,deferred-init`, and the
  firmware reads the comm slot's ID at boot and initializes only the matching driver.

## TLS and certificates (decided)

- TLS is optional and off by default.
- Customers manage their own certificates, with no CurrentMakers infrastructure involved:
  - the device generates its own key pair on first boot (the key never leaves the device) and a self-signed
    certificate;
  - it offers a CSR for the customer's CA;
  - it accepts an uploaded certificate and chain, or a key with its certificate, through the web UI, MCUmgr or the
    shell.
- Certificates and keys are stored under `/carrier/config`, so they stay with the installation.
- To verify: Zephyr's TLS `accept` may perform the handshake blocking, which would stall Hakkas' single engine thread.

## Memory and flash

| | MCU6 (H735) | MCU2 (H562) | MCU7 (RP2350) |
|---|---|---|---|
| SRAM | about 564 KB in banks; the largest is 320 KB AXI | 640 KB | 520 KB |
| Internal flash | 1 MB | 1 MB | none; XIP from the module's QSPI flash |

**RAM per feature:**
- Each TLS server connection: about 25–35 KB.
- Hakkas' WebSocket outgoing buffer: 16 KB per client on an MCU.
- Network buffers: 30–50 KB.
- Lua: 64–128 KB, in its own `sys_heap`, wiped completely when a script is replaced.
- The MQTT client over TLS: about 30 KB.

With four browser clients over TLS, the total comes to roughly 350–450 KB, so services and capacities are Kconfig
switches set per target.

**Flash on the H7/H5 is the tighter limit:**
- The firmware is estimated at 700–900 KB.
- With MCUboot's A/B slots both in the internal 1 MB, each image is limited to about 450 KB.
- MCUboot's secondary slot therefore goes in the module's external W25Q128. This is to be verified first.

## Order of work (rev B + MCU6 + W5500)

1. **Network bring-up:** W5500 with DHCP and ping, and the `/mcu` and `/carrier` LittleFS mounts (done 2026-12-02 in
   `zephyr-cm/samples/ethernet`). mDNS later. MCUboot is not a first-release requirement (decided 2026-12-03); it is
   revisited on rev C.
2. **Hakkas Zephyr port, plain HTTP/WS, hosted by colibri-runtime** (running on MCU6 + rev B + Comm Ethernet
   since 2026-12-03, without an environment; hakkas plan task 25) (decided 2026-12-03: colibri-runtime is the
   integration project; no separate host app, and no `native_sim` stage, since customers test their programs with
   the desktop (POSIX) Hakkas and the Colibri emulator):
   - Hakkas as a Zephyr module with the Zephyr PAL in `hakkas/src/platform/zephyr/`;
   - colibri-runtime linking on MCU6 first (the code arena's `mpu_config` clashes with the H7 SoC's, T5.3);
   - the frontend in `/mcu/web` and a provisioning file for the users, both uploaded with MCUmgr (no default
     credentials, as European rules require);
   - no environment yet.
3. **colibri-io and the Colibri environment from the slot EEPROMs.** Lua moves onto colibri-io.
   - The environment runs since 2026-12-04: each module's EEPROM holds a module descriptor
     (`colibri-sdk/module-descriptor.md`), and every channel is offered to Hakkas for now.
   - Open: colibri-io as the one owner of the slot I/O, and the Lua/Hakkas split.
4. **TLS**, then measure RAM and the handshake time.
5. **Services:** SNTP, MQTT, SMTP, the JSON API.
6. **Further comm modules:** WiFi (ESP32), then RS-485 with Modbus as environment channels.
