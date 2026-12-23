# LDFU – aktualizace repeaterů MeshCore rádiem

[![Ko-fi: Podpořte vývoj · Support](https://img.shields.io/badge/Ko--fi-Podpo%C5%99te%20v%C3%BDvoj%20%C2%B7%20Support-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/wamidev)

**CZ** · [EN](#en)

LDFU nahrává firmware do repeaterů MeshCore s nRF52840 **rádiem**. Stačí být
s updaterem v dosahu repeateru: nemusíte na stožár ani do dosahu Bluetooth.

Tady se dozvíte, co LDFU je a jak funguje, a najdete odkazy na všechny jeho části.
Kód je ve dvou samostatných repozitářích.

| Část | Kde | Co to je |
|---|---|---|
| **Bootloader** | repozitář `ldfu-bootloader` | bootloader repeateru: přijme firmware rádiem (GFSK přes SX1262), USB (disk UF2) zůstává |
| **Updater** | repozitář `ldfu-updater` | firmware updateru (Heltec V4, Heltec V3, XIAO ESP32-S3 + Wio-SX1262): drží firmwary a posílá je repeaterům |
| **Webová stránka** | <https://tools.meshcore.cz/ldfu> | ovládání updateru z prohlížeče (Chrome, Edge) přes USB nebo Bluetooth, soubory ke stažení, nápověda; updater má navíc vlastní stránku přes svou Wi-Fi (`LDFU-XXXX`, http://192.168.111.1) |
| **Firmware repeateru** | MeshCore Czech | příkaz `start ldfu ota`, kterým správce pošle repeater do aktualizace |

```
prohlížeč ── USB / Bluetooth / Wi-Fi ── LDFU updater ── GFSK 869,525 MHz ── repeater (bootloader LDFU)
```

## Jak aktualizace probíhá

1. Do updateru nahrajete firmware pro desku repeateru (webová stránka nebo stránka
   updateru přes Wi-Fi).
2. Na repeateru, ke kterému jste přihlášení jako správce, zadáte `start ldfu ota`.
   Repeater odpoví tokenem a restartuje se do bootloaderu. Od firmwaru v1.19.0.04
   může token zvolit správce sám (`start ldfu ota [MHz] [token]`), takže ztracená
   odpověď nevadí.
3. Updater repeater uvidí v seznamu i s deskou a silou signálu. Kliknete na **Aktualizovat**.
4. Firmware se přenese asi za 3 minuty, zkontroluje se a repeater naběhne s novou verzí.
   Nastavení, identita, hesla ani poloha se nemění.

Podrobně: [docs/how-it-works.md](docs/how-it-works.md).

## Hlavní vlastnosti

- **8 desek:** Heltec T114, RAK4631 / WisMesh, XIAO nRF52840 (i Sense), ProMicro, YomaMesh,
  AlbaMesh, SenseCAP Solar P1.
- **Do aktualizace jen na povel správce** (token z `start ldfu ota`). Když nic nepřijde,
  repeater se za 10 minut sám vrátí do firmwaru.
- **Přerušený přenos jde obnovit**, repeater na updater počká.
- **Rádiem jde aktualizovat i samotný bootloader**; firmware a nastavení zůstanou.
- **Token se nevysílá** (bootloader 1.1.0, protokol v2): START ho dokazuje HMAC-SHA256
  a repeater před spuštěním zkontroluje SHA-256 celého obrazu.
- **Updater přes Wi-Fi** z jakéhokoli telefonu s prohlížečem, i bez internetu; přes
  hotspot nebo domácí Wi-Fi stáhne firmware rovnou z tools.meshcore.cz (MeshCore Czech)
  nebo od updateru 1.2.0 z ldfu.eu (MeshCore + LDFU).
- **USB zůstává:** dvojitý reset, disk UF2.
- **Rádio:** GFSK 50 kb/s, 869,525 MHz (lze změnit), šířka asi 75 kHz.

## Začínáme

1. Repeater potřebuje **bootloader LDFU** a firmware s příkazem `start ldfu ota`
   (MeshCore Czech v1.19.0.03 a novější). Přechod z OTAFIX se dělá jednou:
   [docs/migration-otafix.md](docs/migration-otafix.md).
2. Updater nahrajete z webové stránky <https://tools.meshcore.cz/ldfu> (záložka Updater).
   **Bootloader 1.1.0 vyžaduje updater 1.1.0:** nejdřív aktualizujte updater, pak
   bootloadery repeaterů.
3. Pak už aktualizujete rádiem.

Které verze spolu fungují a známé problémy: [docs/compatibility.md](docs/compatibility.md).

## Dokumentace

| Soubor | Obsah |
|---|---|
| [docs/how-it-works.md](docs/how-it-works.md) | jak LDFU funguje: vstup do aktualizace, přenos, kontroly, aktualizace bootloaderu |
| [docs/migration-otafix.md](docs/migration-otafix.md) | přechod z OTAFIX na LDFU krok za krokem (USB nebo Bluetooth) |
| [docs/compatibility.md](docs/compatibility.md) | verze bootloaderu, updateru a firmwaru, známé problémy |
| [docs/PROTOCOL.md](docs/PROTOCOL.md) | specifikace rádiového protokolu LDFU (verze 2, verze 1 v oddílu 11) |

## Podpořte vývoj

Pokud vám LDFU ušetřilo cestu k repeateru a chcete podpořit další vývoj, můžete
přispět na [Ko-fi](https://ko-fi.com/wamidev). Děkujeme!

## Původ a poděkování

LDFU má vlastní implementaci a vlastní protokol. Inspirací byly projekty
[GDFU](https://github.com/jbrazio/gdfu-bootloader) (Joao Brazio, MeshCore Portugal) a
[drone_meshcore_updater](https://github.com/recrof/drone_meshcore_updater) (recrof).

- Bootloader vychází z [OTAFIX](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX)
  (oltaco) a [Adafruit nRF52 Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader).
- Ovladač SX1262 v bootloaderu je odvozený z GDFU (MIT).

Licence: MIT, viz [LICENSE](LICENSE). Licence a autoři převzatého kódu jsou uvedeni
v repozitářích s kódem.

---

## EN

LDFU updates the firmware of nRF52840 MeshCore repeaters **over the radio**. You only
need to be within radio range of the repeater with an updater: no climb, no Bluetooth
range.

Here you learn what LDFU is and how it works, with links to all its parts. The
code lives in two separate repositories.

| Part | Where | What it is |
|---|---|---|
| **Bootloader** | repository `ldfu-bootloader` | repeater bootloader: receives firmware over the radio (GFSK on the SX1262); USB (UF2 drive) stays |
| **Updater** | repository `ldfu-updater` | updater firmware (Heltec V4, Heltec V3, XIAO ESP32-S3 + Wio-SX1262): stores firmwares and sends them to repeaters |
| **Web page** | <https://tools.meshcore.cz/ldfu> | controls the updater from the browser (Chrome, Edge) over USB or Bluetooth, downloads, help; the updater also has its own page over its Wi-Fi (`LDFU-XXXX`, http://192.168.111.1) |
| **Repeater firmware** | MeshCore Czech | the `start ldfu ota` command an admin uses to send the repeater into an update |

### How an update runs

1. Store the firmware for the repeater's board in the updater (web page or the
   updater's page over Wi-Fi).
2. On the repeater, logged in as admin, run `start ldfu ota`. The repeater answers with
   a token and restarts into the bootloader. From firmware v1.19.0.04 the admin can pick
   the token (`start ldfu ota [MHz] [token]`), so a lost answer does not matter.
3. The updater lists the repeater with its board and signal level. Click **Update**.
4. The firmware arrives in about 3 minutes, is checked and the repeater starts the new
   version. Settings, identity, passwords and location stay.

Details: [docs/how-it-works.md](docs/how-it-works.md).

### Highlights

- **8 boards:** Heltec T114, RAK4631 / WisMesh, XIAO nRF52840 (and Sense), ProMicro,
  YomaMesh, AlbaMesh, SenseCAP Solar P1.
- **Updates only on the admin's command** (token from `start ldfu ota`). With no update,
  the repeater returns to its firmware after 10 minutes.
- **An interrupted transfer can be resumed**; the repeater waits for the updater.
- **The bootloader itself can be updated over the radio**; firmware and settings stay.
- **The token never goes on the air** (bootloader 1.1.0, protocol v2): START proves it
  with HMAC-SHA256 and the repeater checks the SHA-256 of the whole image before it starts it.
- **Updater over Wi-Fi** from any phone with a browser, no internet needed; through a
  hotspot or home Wi-Fi it downloads firmware straight from tools.meshcore.cz (MeshCore
  Czech) or, from updater 1.2.0, from ldfu.eu (MeshCore + LDFU).
- **USB stays:** double reset, UF2 drive.
- **Radio:** GFSK 50 kbps, 869.525 MHz (configurable), about 75 kHz wide.

### Getting started

1. The repeater needs the **LDFU bootloader** and firmware with `start ldfu ota`
   (MeshCore Czech v1.19.0.03 or newer). Moving from OTAFIX is done once:
   [docs/migration-otafix.md](docs/migration-otafix.md).
2. Flash the updater from <https://tools.meshcore.cz/ldfu> (tab Updater).
   **Bootloader 1.1.0 needs updater 1.1.0:** update the updater first, then the
   repeaters' bootloaders.
3. From then on, update over the radio.

Compatible versions and known issues: [docs/compatibility.md](docs/compatibility.md).

### Support the development

If LDFU saved you a trip to a repeater and you want to support further development,
you can chip in on [Ko-fi](https://ko-fi.com/wamidev). Thank you!

### Origin and credits

LDFU has its own implementation and its own protocol. It was inspired by
[GDFU](https://github.com/jbrazio/gdfu-bootloader) (Joao Brazio, MeshCore Portugal) and
[drone_meshcore_updater](https://github.com/recrof/drone_meshcore_updater) (recrof).

- The bootloader is based on [OTAFIX](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX)
  (oltaco) and the [Adafruit nRF52 Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader).
- The SX1262 driver in the bootloader is derived from GDFU (MIT).

License: MIT, see [LICENSE](LICENSE). Licenses and authors of reused code are listed in
the code repositories.
