# LDFU protocol specification

Version: **2** (LDFU bootloader 1.1.0 and newer). Protocol version byte: `2`.
Version 1 (bootloader 1.0.x) differs only where section 11 says.

LDFU moves an application image from an **LDFU updater** (Heltec V4, Heltec V3 or XIAO ESP32-S3 + Wio-SX1262) to an
nRF52840 **repeater** running the LDFU bootloader, over an SX1262 GFSK link:
point to point, outside the MeshCore mesh, on its own channel.

Out of scope: SoftDevice updates over the radio (USB only), resume after a
repeater reset (see 7.3). The LDFU bootloader itself can be updated over the
radio (section 8.1).

## 1. Physical layer

| Parameter | Value |
|---|---|
| Default frequency | 869.525 MHz, between MeshCore CZ (869.432 MHz / BW 62.5 kHz) and MeshCore EU (869.618 MHz / BW 62.5 kHz) |
| Other frequencies | set from the firmware (`start ldfu ota <freq>`); allowed bands 430-440, 863-870, 902-928 MHz |
| Modulation | GFSK, 50 kbps, deviation 12.5 kHz, Gaussian BT 0.5 (about 75 kHz occupied) |
| RX bandwidth | 117.3 kHz (SX126x code `0x0B`) |
| Preamble | 32 bits; preamble detector 16 bits |
| Sync word | 16 bits, `0x4C 0x44` ("LD") |
| Packet | variable length, payload max 255 bytes, CRC16 by the SX1262 (CCITT), whitening on |
| Image calibration | SX1262 datasheet table 9-2 for the band in use |

Transmit power:

| Device | Setting | Approximate output |
|---|---|---|
| Updater, Heltec V4 (GC1109 or KCT8103L front end) | SX1262 22 dBm, front end in full-PA mode, as the MeshCore `heltec_v4` variant drives it | ~28-30 dBm |
| Updater, Heltec V3 or XIAO ESP32-S3 + Wio-SX1262 (updater 0.5.0+) | SX1262 22 dBm, no front end | 22 dBm |
| Repeater without PA (XIAO + Wio-SX1262, RAK4631, T114, ProMicro) | 22 dBm | 22 dBm |
| Repeater with EBYTE E22P (YomaMesh, AlbaMesh) | SX1262 5 dBm into the E22P amplifier | ~22 dBm |

The Heltec V4 updater output exceeds the 500 mW e.r.p. limit of the 869.40-869.65 MHz
sub-band; the operator is responsible for using it lawfully. Because the
repeater usually transmits less than the updater, acknowledgements are the weak
direction of the link: they are short and the updater repeats its requests (6.3).

Channel access (updater): before each window the updater measures the channel
(SX1262 instantaneous RSSI, about 5 ms). Above the busy threshold (default
-95 dBm) it waits a random 20-100 ms and measures again; after 1 s it transmits
anyway.

## 2. Frames

### 2.1 Header (all frames, 8 bytes)

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | `type` |
| 1 | 1 | `session`: session id given by the repeater in the START acknowledgement; 0 in BEACON and START |
| 2 | 4 | `target`: repeater id, little endian. Low 32 bits of the nRF52840 device address (FICR `DEVICEADDR[0]`); 0 is replaced by `0x4C444655` |
| 6 | 2 | `seq`: DATA: chunk index; other frames: sequence number. Little endian |
| 8 | n | payload (max 247 bytes) |

All multi-byte fields are little endian. A repeater ignores frames whose
`target` is not its own id. A frame of another session, or any frame except
START while the repeater has no session, is dropped; if it is DATA_ACKREQ,
POLL or FINISH, the repeater answers BAD_STATE with its current session id,
so an updater that lost its session learns it at once.

### 2.2 Types

| Type | Name | Direction | Payload |
|---|---|---|---|
| `0x01` | BEACON | repeater → all | 2.3 |
| `0x10` | START | updater → repeater | 2.4 |
| `0x12` | DATA | updater → repeater | chunk data |
| `0x13` | DATA_ACKREQ | updater → repeater | chunk data; the repeater answers with ACK |
| `0x14` | FINISH | updater → repeater | none |
| `0x15` | ABORT | updater → repeater | none; the repeater answers with ACK |
| `0x16` | POLL | updater → repeater | none; the repeater answers with ACK |
| `0x20` | ACK | repeater → updater | 2.5 |

### 2.3 BEACON payload (31 bytes)

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | protocol version (2) |
| 1 | 2 | board id (section 9) |
| 3 | 4 | bootloader version (`MK_BOOTLOADER_VERSION`: major << 16, minor << 8, patch) |
| 7 | 1 | flags: bit0 token required, bit1 application valid, bit2 suspended session (resumable), bit3 accepts a bootloader update over the radio, bit4 and really copies it |
| 8 | 1 | chunk size the repeater accepts (240) |
| 9 | 1 | window the repeater can buffer, in chunks (32) |
| 10 | 4 | suspended session: image CRC32 (0 if none) |
| 14 | 4 | suspended session: image size |
| 18 | 2 | suspended session: next chunk |
| 20 | 2 | reserved (0) |
| 22 | 1 | RSSI of the last frame received from an updater, dBm (signed; 0 if none) |
| 23 | 8 | nonce: the next START must be proven with it (2.4) |

### 2.4 START payload

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | protocol version (2) |
| 1 | 1 | flags: bit0 resume |
| 2 | 1 | update mode: `0x04` application, `0x02` LDFU bootloader (only when the beacon has bit3, section 8.1) |
| 3 | 4 | image size in bytes (multiple of 4) |
| 7 | 4 | image CRC32 (IEEE 802.3, the whole `.bin`): identifies the image (resume, token record) |
| 11 | 32 | image SHA-256 (the whole `.bin`): checked at FINISH |
| 43 | 1 | init packet length *n* (max 64) |
| 44 | *n* | Nordic init packet (`.dat` from the DFU package) |
| 44+*n* | 16 | MAC: proof of the session token |

The token itself never goes on the air. The MAC is the first 16 bytes of

    HMAC-SHA256(key = session token (8 bytes),
                message = nonce (8) | repeater id (4, little endian) | START payload bytes 0 .. 43+n)

with the nonce of the latest BEACON or ACK of that repeater. Without a token
(the beacon has no flag bit0) the updater uses eight zero bytes as the key and
the repeater does not check the MAC.

A nonce is used up by the first START proven with it: the repeater draws a new
one from its hardware random number generator (also at every start of radio
DFU), so a START recorded from the air is never accepted again. Exception: a
START repeated because its answer was lost carries the nonce that opened the
current session; the repeater accepts it only to keep that session (resume or
repeat, 4.2), never for a new one.

### 2.5 ACK payload (24 bytes)

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | status (2.6) |
| 1 | 1 | session id (the repeater's current session) |
| 2 | 2 | `base`: next chunk expected in order; every chunk below `base` is stored |
| 4 | 4 | `bitmap`: bit *i* set = chunk `base + 1 + i` is buffered |
| 8 | 4 | `hold_ms`: the updater waits this long before its next frame (flash erase or write) |
| 12 | 1 | RSSI of the frame being acknowledged, dBm (signed) |
| 13 | 1 | SNR is not available in GFSK: reserved (0) |
| 14 | 2 | `seq` of the frame being acknowledged |
| 16 | 8 | the repeater's current nonce (2.4) |

### 2.6 Status codes

| Code | Name | Meaning |
|---|---|---|
| 0 | OK | |
| 1 | BUSY_ERASE | START accepted, erase in progress: wait `hold_ms`, then POLL |
| 2 | BAD_TOKEN | START proof wrong: wrong token, or a nonce already used (the ACK carries the current one) |
| 3 | BAD_STATE | frame not valid now (e.g. DATA without a session) |
| 4 | BAD_PARAM | unsupported version, mode, size or init packet |
| 5 | TOO_LARGE | image larger than the application region (bootloader: larger than 40 KiB, or the staging area holds application code) |
| 6 | DFU_ERROR | the DFU core rejected the init packet or a write |
| 7 | INCOMPLETE | FINISH before all chunks are stored |
| 8 | BAD_CRC | SHA-256 of the stored image differs from START (version 1: CRC32) |
| 9 | INVALID_IMAGE | the DFU core rejected the image (init packet CRC16); bootloader: not a bootloader for this board |

## 3. Data transfer

- The image is split into **chunks of 240 bytes**; the last chunk is shorter
  (still a multiple of 4). Chunk *k* holds bytes `240·k .. 240·k+239`.
- The updater sends a **window** of up to *W* chunks back to back (default 16,
  max 32 = repeater buffer). Every chunk is a DATA frame; the last one of the
  window is DATA_ACKREQ.
- The repeater stores chunks in order and buffers chunks that arrive ahead of a
  gap. Its ACK reports `base` and the `bitmap` of buffered chunks.
- The next window starts with the missing chunks, then new ones.
- A chunk below `base` is a duplicate: the repeater drops it silently.

Air time: a full DATA frame is 248 bytes of payload plus 9 bytes of preamble,
sync, length and CRC, about 41 ms. A 16-chunk window carries 3840 bytes in
about 0.7 s including the acknowledgement: about 45 kbps net, **~1.5 min for a
500 KB image** plus the erase.

## 4. Session

1. **Discovery.** The repeater sends BEACON every 3 s (+ random 0-500 ms) while
   it has no active session. The updater lists the repeaters it hears (id, board,
   RSSI, flags).
2. **START.** The updater sends START with the nonce of the beacon it heard. The
   repeater checks version, MAC, mode and size, parses the init packet and answers:
   - BAD_TOKEN when the MAC does not match. If the nonce in that ACK differs
     from the one the updater used (another START or a restart of the
     repeater used it up), the updater proves START again with the new nonce;
     if it is the same, the token is wrong;
   - resume (flag set, CRC32, SHA-256 and size equal to the suspended session): ACK OK
     with the session id and `base` = next chunk; no erase;
   - repeat (CRC32, SHA-256 and size equal to the current session, nothing stored yet):
     the answer to an earlier START was lost; ACK OK, no new erase;
   - new session: it stores the token record (7.2), answers **BUSY_ERASE** with
     the new session id and `hold_ms` = estimated erase time (about 90 ms per
     4 KiB page, e.g. ~11 s for 500 KB, ~18 s for the largest image), erases the
     pages of the image, then answers POLL with OK and `base` = 0.
3. **DATA** windows until `base` × 240 ≥ image size.
4. **FINISH.** The repeater computes the SHA-256 of the stored image, lets the
   DFU core validate it against the init packet, answers OK, activates the
   image and starts the application. On BAD_CRC or INVALID_IMAGE the session
   stays open; the updater sends ABORT or starts again. If the OK acknowledgement
   is lost, the application is already running: an updater whose FINISH stays
   unanswered and that hears no more beacons from the repeater reports the
   update as probably done.
5. **ABORT** ends the session; the application region stays invalid and the
   repeater beacons again.

## 5. Repeater timeouts

| Event | Timeout | Action |
|---|---|---|
| No START since entering radio DFU, application valid | 10 min | start the application |
| No START, application invalid | none | beacon forever (every 3 s for the first hour, then every 10 s) |
| No frame of the active session | 60 s | suspend the session (resumable), beacon again |
| Reset while a session is active or suspended | - | session lost; the application region is invalid, so the bootloader re-enters radio DFU and beacons (token record kept, 7.2) |

## 6. Updater behaviour

### 6.1 Discovery and selection

The updater listens for beacons and keeps a list of repeaters: id, board, RSSI,
flags and **the frequency the beacon was heard on**.

Scanning:

- When the configured frequency is the default (869.525 MHz), the updater listens
  on it continuously.
- Otherwise the updater alternates between the configured frequency and the
  default one, **4 s on each** (longer than the 3-3.5 s beacon interval, so
  every dwell catches a beacon of a repeater in range). A repeater can thus be
  found even if a wrong frequency was entered, or if its firmware was not
  given one.
- A repeater that has been beaconing for more than an hour without an
  application (10 s interval, section 5) may need a few scan rounds to show up.
- The user may add more frequencies to scan (same 4 s dwell each).
- The session (START onwards) runs on the frequency the selected repeater was
  heard on. The updater stops scanning for the duration of the session.

The user (or the unattended drone mode) selects the target and the firmware
file; a file whose board id does not match the beacon is refused.

### 6.2 Timing

| Item | Value |
|---|---|
| Turnaround before the repeater answers | ≥ 5 ms after the end of the received frame |
| Updater wait for an ACK after DATA_ACKREQ, POLL | 300 ms |
| Updater wait for an ACK after FINISH | 5 s (the repeater hashes the whole image first, about 1 s for the largest); 3 tries |
| Retries of DATA_ACKREQ / POLL without an ACK | 10, then pause 2 s and continue with POLL until the 60 s session timeout |
| START retries | 1 s each, at least 5 and until 30 s have passed (an answer lost before the erase: the repeater erases up to ~20 s without listening); on BUSY_ERASE wait `hold_ms` + 1 s, then POLL |

### 6.3 Weak acknowledgement link

An ACK carries the whole state (`base`, `bitmap`), so a lost ACK costs only a
POLL. The updater never assumes a chunk is stored until an ACK says so.

## 7. Entering radio DFU and the session token

### 7.1 Firmware command

`start ldfu ota [freq_mhz] [token]` (MeshCore remote admin, authenticated; MeshCore
Czech v1.19.0.03 and newer; the token argument from the version after it). On an LDFU bootloader `start ota`
replies `ERR: LDFU bootloader, use: start ldfu ota`. The command:

1. Checks that the bootloader version string starts with `ldfu-`, otherwise
   replies `ERR: bootloader is not LDFU`.
2. Validates the frequency (allowed bands, section 1), otherwise
   `ERR: bad frequency`. Default: 869.525 MHz.
3. Takes the administrator's own token (16 hex digits, not all zero; frequency
   and token in any order), otherwise generates a random 8-byte token. A token
   chosen beforehand (the LDFU web page makes one with the whole command)
   makes a lost reply harmless. A bad token: `ERR: bad token (16 hex digits,
   not all zero)`, nothing restarts.
4. Writes the hand-over block (below), sets `GPREGRET = 0xA8` and resets after
   2 s so the reply can go out. With bootloader `ldfu-1.0.1` or newer it also
   writes a request slot in flash (7.4).
5. Replies: `OK: LDFU id 1A2B3C4D f 869.525 token 7F3A9C01D2E4B5F6`.

Hand-over block at `0x20007F80` (RAM the bootloader does not initialise):

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | magic `0x5546444C` ("LDFU") |
| 4 | 4 | frequency in Hz (0 = default) |
| 8 | 8 | token |
| 16 | 4 | check = magic ^ frequency ^ token[0..3] ^ token[4..7] ^ `0xA5A5A5A5` (token words little endian) |

The bootloader reads the block once and clears it. A power-on or brown-out
reset (seen on YomaMesh when the restart turns into a "Cold Boot") clears the
block and `GPREGRET`; the request slot in flash (7.4) survives it.

### 7.2 Token record in flash

When a new session starts with a token, the repeater writes a **token record**
to the bootloader settings page (`0xFF000`, offset `0x800`) before erasing the
application:

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | magic `0x544C444C` ("LDLT") |
| 4 | 4 | frequency in Hz |
| 8 | 8 | token |
| 16 | 4 | image CRC32 |
| 20 | 4 | CRC32 of bytes 0-19 |

While the record exists and there is no valid application, radio DFU requires
that token and uses that frequency, also after a power loss. Every settings
save in the bootloader keeps the record, except the one that marks a valid
application (radio FINISH, USB or UF2 update), which drops it. The record is
written once per session, and only if it differs from the stored one.

### 7.3 Other ways into radio DFU

| Entry | Token |
|---|---|
| `start ldfu ota` (GPREGRET `0xA8` + hand-over block, or a request slot, 7.4) | required |
| No valid application, token record present | required (record) |
| No valid application, no record | not required |
| DFU + FRESET buttons together | not required (physical access) |
| Double reset | USB DFU (UF2 drive + serial), no radio |

### 7.4 Request slots in flash (bootloader 1.0.1+)

Firmware v1.19.0.03 and newer write `start ldfu ota` also to flash when the
bootloader is `ldfu-1.0.1` or newer: 32 slots of 32 bytes in the
bootloader settings page, from `0xFF000` offset `0xC00` to the end of the page.

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | magic `0x5152444C` ("LDRQ"); `0` = taken, `0xFFFFFFFF` = not written |
| 4 | 4 | frequency in Hz (0 = default) |
| 8 | 8 | token |
| 16 | 4 | CRC32 of bytes 0-15 |
| 20 | 12 | not used (`0xFF`) |

- The firmware writes the first free slot (all 32 bytes `0xFF`) with the NVMC
  after the SoftDevice is off, the magic last, and never erases the page. No
  free slot: the RAM block alone.
- At every start, whatever the reset was, the bootloader takes the newest
  valid request into the hand-over block (so it counts as `0xA8` + block) and
  marks every written slot taken (magic `0`, a second write of that word, no
  erase). It rewrites the page only when no slot is free; every settings save
  frees them all as well.
- Older LDFU bootloaders get the RAM block alone.

### 7.5 What the token protects (version 2)

- The token never goes on the air; START proves it with a MAC bound to a fresh
  nonce, the repeater id and the whole START (mode, size, CRC32, SHA-256, init
  packet). A listener can neither start an update nor replay a recorded START,
  also not after the repeater restarted with the same token (token record).
- DATA frames carry no proof, but the SHA-256 of the whole image travels in
  START under the MAC: an image changed on the air is refused at FINISH
  (BAD_CRC) and never started.
- Not covered: someone who jams the channel or sends DATA, POLL or ABORT
  frames of a running session can make it fail (the application region is
  then erased and the repeater waits in radio DFU with the token record, as
  after a power loss). The token is 64 bits: guessing it from a recorded START
  is not practical.

## 8. Image checks

1. START: mode, size (≤ application region minus the 40 KiB application data
   reserve; the region starts after the installed SoftDevice: `0x26000` for
   S140 6.1.1, `0x27000` for S140 7.3.0 on XIAO and SenseCAP), init packet
   (device type and SoftDevice requirement, as with USB DFU).
2. Per frame: SX1262 CRC16.
3. FINISH: SHA-256 of the stored image against START, then the DFU core check
   against the init packet CRC16. Only then is the image marked valid.

### 8.1 Bootloader update (mode `0x02`)

LDFU replaces itself over the radio; beacons carry flags bit3 and bit4. An
older LDFU bootloader that carries only bit3 accepts the image but does not
copy it; update such a bootloader once over USB (UF2). The LDFU page offers a
bootloader only to a repeater with bit4; the updater itself checks bit3.
Entry, token and transfer are the same as for an application. The updater
sends the bootloader `.bin` from a DFU package made with
`adafruit-nrfutil dfu genpkg --bootloader` (manifest key `bootloader`) and
its `.dat`; the repeater does not check the init packet in this mode.

1. START: the image (at most 40 KiB) is staged at `0xE0000`, below the
   40 KiB application data reserve. The repeater refuses (`TOO_LARGE`) when
   that area may hold application code. Only the staging pages are erased:
   the application stays valid and keeps its settings.
2. FINISH: SHA-256 against START, then the image must be a bootloader for this
   board (stack pointer in RAM, reset handler in the bootloader region, the
   board tag of the build); otherwise `INVALID_IMAGE`.
3. The repeater marks the staged copy and resets. At the start the MBR copies
   it over the running bootloader (power-loss safe), the new bootloader erases
   the staged copy and starts the application.

The repeater reports success (`done`) before the copy; the new version shows
in the next beacon or in `get bootloader.ver` of the firmware. A bootloader
that does not start can only be recovered over SWD: try a new bootloader on
a board at hand first.

## 9. Board ids

| Id | Board | Bootloader board directory |
|---|---|---|
| 1 | Heltec T114 | `heltec_t114` |
| 2 | RAK4631 / WisMesh | `wiscore_rak4631_board` |
| 3 | XIAO nRF52840 + Wio-SX1262 | `xiao_nrf52840_ble` |
| 4 | XIAO nRF52840 Sense + Wio-SX1262 | `xiao_nrf52840_ble_sense` |
| 5 | ProMicro (Faketec) + E22-900M22S | `promicro_nrf52840` |
| 6 | YomaMesh (ProMicro + E22P-868M30S) | `yomamesh_e22p` |
| 7 | AlbaMesh nRF E22P | `albamesh_e22p` |
| 8 | Seeed SenseCAP Solar P1 | `sensecap_solar_p1` |

## 10. Updater ↔ application (BLE / Web Serial)

Phase 1 (implemented): USB serial, one text command per line, JSON events
back, one object per line. Command set in `updater/README.md` of the
`ldfu-updater` repository; the LDFU web page (https://tools.meshcore.cz/ldfu)
uses it over Web Serial. The firmware image is stored in the updater
(LittleFS) before the update.

Phase 2 (implemented): the same commands over a BLE GATT service (Web
Bluetooth); several stored firmwares in slots (`fw`, `rm <slot>`,
`flash <id> <slot> [token]`).

Updater 0.4.0: `put bl <size> [name]` stores an LDFU bootloader (at most
40 KiB) instead of an application; `flash` then sends it with mode `0x02`,
only to a repeater whose beacon has flag bit3.

Later: `auto_flash` and firmware mapping by board id.

## 11. Version 1 (bootloader 1.0.x)

LDFU bootloaders 1.0.x speak version 1. Updater 1.1.0 and newer speak both and
choose by the version byte of the beacon; updater 1.0.x knows only version 1
and does not list repeaters with bootloader 1.1.0. Differences from version 2:

- BEACON: 23 bytes, version byte `1`, no nonce.
- ACK: 16 bytes, no nonce.
- START: the token in clear, no SHA-256, no MAC:

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | protocol version (1) |
| 1 | 1 | flags: bit0 resume |
| 2 | 8 | session token (zeros if none) |
| 10 | 1 | update mode |
| 11 | 4 | image size in bytes |
| 15 | 4 | image CRC32 |
| 19 | 1 | init packet length *n* (max 64) |
| 20 | *n* | Nordic init packet |

- FINISH checks the CRC32 of the image instead of its SHA-256.
- A new session stores the token of START in the token record (version 2:
  the token the repeater was given, 7.2).

Known limitations of version 1: someone who listens to a START learns the
token and can start an update of his own, or replay that START later; DATA
frames changed on the air can keep both the CRC32 and the init packet CRC16
and are then accepted. Version 2 closes both.
