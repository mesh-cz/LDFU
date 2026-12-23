# Verze a známé problémy / Versions and known issues

**CZ** · [EN](#en)

## Doporučená sestava

| Část | Verze |
|---|---|
| Bootloader LDFU | **1.1.0** |
| Firmware repeateru | **MeshCore Czech v1.19.0.03** a novější, nebo **MeshCore + LDFU v1.19.0-ldfu.1** a novější |
| Updater | **1.2.1** |

## Bootloader

| Verze | Co přináší |
|---|---|
| **1.1.0** | protokol LDFU verze 2: token se nevysílá (START ho dokazuje HMAC-SHA256 s náhodným číslem z beaconu), SHA-256 obrazu se kontroluje před spuštěním; **vyžaduje updater 1.1.0 nebo novější** |
| 1.0.1 | rádiové DFU, USB DFU (disk UF2), aktualizace sebe sama rádiem, povel `start ldfu ota` uložený i ve flash (přežije Cold Boot), 8 desek |

Updater ukazuje verzi bootloaderu číslem (1.1.0); přesnou verzi vypíše na repeateru
`get bootloader.ver`. Starší bootloader LDFU aktualizujte na 1.1.0 – rádiem, pokud ho
stránka LDFU nabídne, jinak jednou přes USB (`.uf2`).

**Nejdřív aktualizujte updater (1.1.0 nebo novější, doporučeno 1.2.1), potom
bootloadery.** Updater 1.0.x repeatery s bootloaderem 1.1.0 v seznamu vůbec neuvidí.
Updater 1.1.0 a novější umí s bootloaderem 1.1.0 (protokol v2) i 1.0.x (protokol v1).

## Firmware repeateru (MeshCore Czech)

| Verze | LDFU |
|---|---|
| **v1.19.0.04** a novější | navíc `start ldfu ota [MHz] [token]` s vlastním tokenem správce (ztracená odpověď repeateru nevadí) |
| v1.19.0.03 | `start ldfu ota [MHz]`; s bootloaderem 1.0.1 a novějším zapisuje povel i do flash (přežije Cold Boot) |
| v1.19.0.02 a starší | bez LDFU; na desku se dostanete přes USB nebo Bluetooth (OTAFIX) |

## Firmware repeateru (MeshCore + LDFU)

Neoficiální buildy: oficiální MeshCore a navíc jen `start ldfu ota [MHz] [token]`
([MeshCore-LDFU](https://github.com/mesh-cz/MeshCore-LDFU), ke stažení i na ldfu.eu).
Nejsou to oficiální vydání MeshCore.

| Verze | LDFU |
|---|---|
| **v1.19.0-ldfu.1** | MeshCore v1.19.0 + `start ldfu ota [MHz] [token]`; Heltec T114 (s displejem i bez), RAK4631, XIAO nRF52840, ProMicro, SenseCAP Solar P1 |

## Updater

| Verze | Co přináší |
|---|---|
| **1.2.1** | stránka updateru stahuje z www.ldfu.eu (se zálohou i pro jednotlivý soubor), nápověda v jazyce stránky; jinak jako 1.2.0 |
| 1.2.0 | displej i stránka anglicky, česky, slovensky, německy nebo polsky; zdroj firmwaru stránky ldfu.eu (MeshCore + LDFU) nebo tools.meshcore.cz (MeshCore Czech); tokeny repeaterů uložené v updateru (nikdy neodcházejí); nahrazení uložených souborů novějšími, odhad doby aktualizace, historie jako CSV; protokol beze změny |
| 1.1.0 | protokol v2 s bootloaderem 1.1.0 a v1 s 1.0.x (pozná podle beaconu), opakování START až 30 s; vlastní Wi-Fi `LDFU-XXXX` se stránkou na http://192.168.111.1; připojení k hotspotu nebo domácí Wi-Fi a stažení firmwaru z tools.meshcore.cz; aktualizace updateru bez USB; historie aktualizací; karta „Příkaz pro repeater“ s vlastním tokenem; menu na displeji, baterie |
| 1.0.0 | Heltec V4, Heltec V3, XIAO ESP32-S3 + Wio-SX1262; až 8 firmwarů, aktualizace firmwaru i bootloaderu, obnova přerušeného přenosu, USB a Bluetooth s PINem, grafický displej |

## Známé problémy

- **YomaMesh:** podle článku a verze desky nice!nano se restart někdy změní
  v Cold Boot a repeater se do bootloaderu nedostane – někdy aktualizace projde,
  někdy ne. Aktualizace rádiem je na vlastní zvážení a bez předchozího ověření ji
  nedoporučujeme: nejdřív v CLI `reboot`, potom `powerlog`. Pokračujte jen tehdy,
  když `Last reset reason` ukazuje **Soft Reset**. Pracujeme na tom.
- **Nízké napětí (např. LiFePO4 kolem 3,0–3,5 V):** restart se může změnit v Cold
  Boot. Bootloader 1.0.1 a novější s firmwarem v1.19.0.03 a novějším to obchází.
- **Bootloader, který nenaběhne,** jde opravit jen programátorem (SWD). Nový bootloader
  zkoušejte nejdřív na desce na stole.

---

## EN

### Recommended set

| Part | Version |
|---|---|
| LDFU bootloader | **1.1.0** |
| Repeater firmware | **MeshCore Czech v1.19.0.03** or newer, or **MeshCore + LDFU v1.19.0-ldfu.1** or newer |
| Updater | **1.2.1** |

### Bootloader

| Version | What it brings |
|---|---|
| **1.1.0** | LDFU protocol version 2: the token never goes on the air (START proves it with HMAC-SHA256 and a random number from the beacon), the SHA-256 of the image is checked before it starts; **needs updater 1.1.0 or newer** |
| 1.0.1 | radio DFU, USB DFU (UF2 drive), updates itself over the radio, `start ldfu ota` request also stored in flash (survives a Cold Boot), 8 boards |

The updater shows the bootloader version as a number (1.1.0); `get bootloader.ver` on the
repeater shows the exact one. Update an older LDFU bootloader to 1.1.0 – over the radio
if the LDFU page offers it, otherwise once over USB (`.uf2`).

**Update the updater first (1.1.0 or newer, 1.2.1 recommended), then the
bootloaders.** Updater 1.0.x does not list repeaters with bootloader 1.1.0 at all.
Updater 1.1.0 and newer works with bootloader 1.1.0 (protocol v2) and 1.0.x (protocol v1).

### Repeater firmware (MeshCore Czech)

| Version | LDFU |
|---|---|
| **v1.19.0.04** and newer | also `start ldfu ota [MHz] [token]` with the admin's own token (a lost answer from the repeater does not matter) |
| v1.19.0.03 | `start ldfu ota [MHz]`; with bootloader 1.0.1 and newer it also writes the request to flash (survives a Cold Boot) |
| v1.19.0.02 and older | no LDFU; reach the board over USB or Bluetooth (OTAFIX) |

### Repeater firmware (MeshCore + LDFU)

Unofficial builds: official MeshCore plus only `start ldfu ota [MHz] [token]`
([MeshCore-LDFU](https://github.com/mesh-cz/MeshCore-LDFU), also on ldfu.eu). They are
not official MeshCore releases.

| Version | LDFU |
|---|---|
| **v1.19.0-ldfu.1** | MeshCore v1.19.0 + `start ldfu ota [MHz] [token]`; Heltec T114 (with and without display), RAK4631, XIAO nRF52840, ProMicro, SenseCAP Solar P1 |

### Updater

| Version | What it brings |
|---|---|
| **1.2.1** | the updater's page downloads from www.ldfu.eu (with a fallback, also for a single file), help in the page's language; otherwise as 1.2.0 |
| 1.2.0 | display and page in English, Czech, Slovak, German or Polish; the page's firmware source ldfu.eu (MeshCore + LDFU) or tools.meshcore.cz (MeshCore Czech); repeater tokens kept in the updater (they never leave it); replacing stored files with newer versions, an estimate of the update duration, history as CSV; protocol unchanged |
| 1.1.0 | protocol v2 with bootloader 1.1.0 and v1 with 1.0.x (told by the beacon), START repeated for up to 30 s; its own Wi-Fi `LDFU-XXXX` with a page at http://192.168.111.1; phone hotspot or home Wi-Fi with firmware downloads from tools.meshcore.cz; updater update without USB; update history; "Command for the repeater" card with an own token; display menu, battery |
| 1.0.0 | Heltec V4, Heltec V3, XIAO ESP32-S3 + Wio-SX1262; up to 8 firmwares, firmware and bootloader updates, resume of a broken transfer, USB and Bluetooth with passkey, graphic display |

### Known issues

- **YomaMesh:** depending on the cell and the nice!nano version, the restart sometimes
  turns into a Cold Boot and the repeater does not get into the bootloader – sometimes
  the update works, sometimes not. The radio update is at your own discretion and we do
  not recommend it without checking first: run `reboot`, then `powerlog` in the CLI, and
  go on only if `Last reset reason` shows **Soft Reset**. We are working on it.
- **Low voltage (e.g. LiFePO4 around 3.0–3.5 V):** the restart can turn into a Cold
  Boot. Bootloader 1.0.1 and newer with firmware v1.19.0.03 and newer works around it.
- **A bootloader that does not start** can only be repaired with a programmer (SWD).
  Try a new bootloader on a board at hand first.
