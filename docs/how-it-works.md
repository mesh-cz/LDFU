# How LDFU works

LDFU moves a firmware image from an **LDFU updater** to an nRF52840 **repeater** with
the **LDFU bootloader**, over a point-to-point SX1262 GFSK link outside the MeshCore
mesh. The byte-level protocol is in [PROTOCOL.md](PROTOCOL.md); this page explains
the whole chain.

## The parts

| Part | Role |
|---|---|
| Repeater firmware (MeshCore Czech) | `start ldfu ota [MHz] [token]`: hands a session token (its own or the admin's) and the frequency to the bootloader and restarts into it |
| LDFU bootloader (repository `ldfu-bootloader`) | sends beacons, receives the image, checks it and starts it; USB DFU (UF2 drive + serial) stays for recovery |
| LDFU updater (repository `ldfu-updater`) | runs the whole radio protocol: listens for beacons, stores up to 8 images, sends them, resumes broken transfers |
| Web page (<https://tools.meshcore.cz/ldfu>) | only stores firmware in the updater and gives commands, over Web Serial (USB) or Web Bluetooth |
| Updater page (updater 1.1.0 and newer, http://192.168.111.1 on its Wi-Fi `LDFU-XXXX`) | the same from any browser over Wi-Fi; through a phone hotspot or home Wi-Fi it downloads firmware from tools.meshcore.cz, or from updater 1.2.0 from ldfu.eu (setting `site`) |

The updater does the radio work by itself, so the browser, its own Wi-Fi page or a
script can drive it with a few text commands.

## Radio

| Parameter | Value |
|---|---|
| Frequency | 869.525 MHz by default (between MeshCore CZ 869.432 and EU 869.618); `start ldfu ota <MHz>` picks another one (430–440, 863–870, 902–928 MHz) |
| Modulation | GFSK 50 kbps, deviation 12.5 kHz, BT 0.5, RX bandwidth 117.3 kHz, about 75 kHz occupied |
| Frame | preamble 32 bits, sync word `0x4C44`, CRC16, whitening |
| Repeater TX power | 22 dBm (E22P boards: 5 dBm into the amplifier, about 22 dBm at the output) |
| Updater TX power | 22 dBm (Heltec V4 with its front end about 28–30 dBm); short listen-before-talk before each window |

869.40–869.65 MHz allows 500 mW ERP and a 10 % duty cycle in the EU (ETSI). A
transfer of about 470 KB takes about 3 minutes.

## Entering an update

An admin logs in to the repeater and runs `start ldfu ota`. The firmware checks that
the bootloader is LDFU (`get bootloader.ver` starts with `ldfu-`), answers
`OK: LDFU id <id> f 869.525 token <16 hex>` and restarts into the bootloader a few
seconds later. From v1.19.0.04 the firmware also takes the admin's own token,
`start ldfu ota [MHz] <16 hex>`: the LDFU page makes a random one with the whole
command to copy, so a reply lost on the mesh does not matter. The token goes with
the restart:

- a hand-over block in RAM plus `GPREGRET = 0xA8` (all LDFU versions);
- with bootloader 1.0.1 and firmware v1.19.0.03 or newer, also a request in flash.
  On some boards a software restart turns into a power-on or brown-out reset
  ("Cold Boot"), which clears the RAM and `GPREGRET`; the flash request survives it.

| How the bootloader was started | What happens |
|---|---|
| `start ldfu ota` from the firmware | radio DFU, token required |
| The firmware asks for DFU without `start ldfu ota` (for example Bluetooth `start ota`) and is valid | the firmware starts again, no radio DFU |
| An update was interrupted (reset or power loss during the transfer) | radio DFU with the same token (kept in flash) |
| No valid firmware (for example right after a Bluetooth install from OTAFIX) | radio DFU without a token |
| DFU + FRESET buttons held at power-up | radio DFU without a token |
| Double reset | USB DFU (UF2 drive + serial), not the radio |

Radio DFU without a session returns to a valid firmware after **10 minutes**.

## The transfer

1. The repeater sends a beacon every 3 s (every 10 s after an hour without a session).
   The beacon carries its board id, bootloader version, flags (token needed, valid
   firmware, interrupted session, bootloader update support) and the signal it hears;
   from bootloader 1.1.0 (protocol version 2) also a fresh random number (nonce).
2. The updater sends START with the image size, the Nordic init packet and the
   token: in protocol version 2 only a proof of it (HMAC-SHA256 over the nonce) and
   the SHA-256 of the image, in version 1 the token itself and a CRC32. The repeater checks them, erases the image area and answers when it is
   ready. From this point the old firmware is gone: the repeater stays in the
   bootloader until a new image is complete.
3. DATA in windows of 240-byte chunks. Each acknowledgement says the next chunk
   expected and which later chunks already arrived, so only missing chunks are sent
   again.
4. FINISH: SHA-256 (version 2) or CRC32 (version 1) of the whole image, then the
   CRC16 from the init packet. Only then is
   the firmware marked valid and started.

A session that goes silent for 60 s is suspended. START with the resume flag continues
where it stopped, until the bootloader restarts. After a restart the token record in
flash still protects the half-written image.

## Updating the bootloader over the radio

LDFU also replaces itself (START mode `0x02`). The entry, token and transfer are the
same; what differs:

- The image (at most 40 KiB) goes to a staging area; the firmware and its settings stay.
- FINISH checks that it really is an LDFU bootloader for **this** board (stack pointer,
  reset handler, board tag). OTAFIX, the bootloader of another board or a broken file
  is refused.
- At the next start the MBR copies it over the old bootloader; the copy survives a
  power loss. Then the firmware starts again.
- The updater offers it only to repeaters whose beacon says the bootloader can copy
  itself (bit `0x10`). An older LDFU bootloader without it: update it once over USB.

A bootloader that does not start at all can only be repaired with an SWD programmer,
so try a new bootloader on a board at hand first.

## Boards

| Board | Board id | File name part |
|---|---|---|
| Heltec T114 | 1 | `heltec_t114` |
| RAK4631 / WisMesh | 2 | `wiscore_rak4631_board` |
| XIAO nRF52840 + Wio-SX1262 | 3 | `xiao_nrf52840_ble` |
| XIAO nRF52840 Sense + Wio-SX1262 | 4 | `xiao_nrf52840_ble_sense` |
| ProMicro (Faketec) + E22-900M22S | 5 | `promicro_nrf52840` |
| YomaMesh (ProMicro + E22P-868M30S) | 6 | `yomamesh_e22p` |
| AlbaMesh nRF E22P (ProMicro + E22P-868M30S) | 7 | `albamesh_e22p` |
| Seeed SenseCAP Solar P1 | 8 | `sensecap_solar_p1` |

Pick files by the actual board:

- **XIAO nRF52840:** `INFO_UF2.TXT` on the UF2 drive decides; `Board-ID:
  nRF52840-SeeedXiaoSense-v1` means the Sense files.
- **ProMicro, YomaMesh, AlbaMesh:** stock bootloaders all say `ProMicro NRF52840`.
  Never put the ProMicro files on an E22P board: they drive the amplifier with 22 dBm.
  The LDFU bootloaders of YomaMesh and AlbaMesh report their own Board-ID
  (`nRF52840-YomaMesh-E22P`, `nRF52840-AlbaMesh-E22P`).

## Security

An update started from the firmware needs the token that the repeater showed to its
admin, so only someone logged in as admin can start one. Without a valid firmware
(a fresh install) no token is needed. From bootloader 1.1.0 (protocol version 2) the
token never goes on the air: the updater proves it for each update with a fresh random
number from the repeater, and the repeater checks a SHA-256 of the whole image before
it starts it. A listener can neither start an update nor slip in a changed image.
Bootloader 1.0.x (protocol version 1) sends the token unencrypted: it keeps out
updaters that do not know it, not a listener on the channel.

Bootloader 1.1.0 needs updater 1.1.0 or newer (updater 1.0.x does not list it);
updater 1.1.0 speaks both versions. Update the updater first.
