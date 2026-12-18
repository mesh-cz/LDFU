# Verze a známé problémy / Versions and known issues

**CZ** · [EN](#en)

## Doporučená sestava

| Část | Verze |
|---|---|
| Bootloader LDFU | **1.0.1** |
| Firmware repeateru | **MeshCore Czech v1.19.0.03** a novější |
| Updater | **1.0.0** |

## Bootloader

| Verze | Co přináší |
|---|---|
| **1.0.1** | rádiové DFU, USB DFU (disk UF2), aktualizace sebe sama rádiem, povel `start ldfu ota` uložený i ve flash (přežije Cold Boot), 8 desek |

Updater ukazuje verzi bootloaderu číslem (1.0.1); přesnou verzi vypíše na repeateru
`get bootloader.ver`. Starší bootloader LDFU aktualizujte na 1.0.1 – rádiem, pokud ho
stránka LDFU nabídne, jinak jednou přes USB (`.uf2`).

## Firmware repeateru (MeshCore Czech)

| Verze | LDFU |
|---|---|
| **v1.19.0.03** a novější | `start ldfu ota`; s bootloaderem 1.0.1 zapisuje povel i do flash (přežije Cold Boot) |
| v1.19.0.02 a starší | bez LDFU; na desku se dostanete přes USB nebo Bluetooth (OTAFIX) |

## Updater

| Verze | Co přináší |
|---|---|
| **1.0.0** | Heltec V4, Heltec V3, XIAO ESP32-S3 + Wio-SX1262; až 8 firmwarů, aktualizace firmwaru i bootloaderu, obnova přerušeného přenosu, USB a Bluetooth s PINem, grafický displej |

## Známé problémy

- **YomaMesh:** podle článku a verze desky nice!nano se restart někdy změní
  v Cold Boot a repeater se do bootloaderu nedostane – někdy aktualizace projde,
  někdy ne. Aktualizace rádiem je na vlastní zvážení a bez předchozího ověření ji
  nedoporučujeme: nejdřív v CLI `reboot`, potom `powerlog`. Pokračujte jen tehdy,
  když `Last reset reason` ukazuje **Soft Reset**. Pracujeme na tom.
- **ProMicro (Faketec):** aktualizace rádiem zatím nefunguje. Používejte USB.
- **Nízké napětí (např. LiFePO4 kolem 3,0–3,5 V):** restart se může změnit v Cold
  Boot. Bootloader 1.0.1 s firmwarem v1.19.0.03 to obchází.
- **Bootloader, který nenaběhne,** jde opravit jen programátorem (SWD). Nový bootloader
  zkoušejte nejdřív na desce na stole.

---

## EN

### Recommended set

| Part | Version |
|---|---|
| LDFU bootloader | **1.0.1** |
| Repeater firmware | **MeshCore Czech v1.19.0.03** or newer |
| Updater | **1.0.0** |

### Bootloader

| Version | What it brings |
|---|---|
| **1.0.1** | radio DFU, USB DFU (UF2 drive), updates itself over the radio, `start ldfu ota` request also stored in flash (survives a Cold Boot), 8 boards |

The updater shows the bootloader version as a number (1.0.1); `get bootloader.ver` on the
repeater shows the exact one. Update an older LDFU bootloader to 1.0.1 – over the radio
if the LDFU page offers it, otherwise once over USB (`.uf2`).

### Repeater firmware (MeshCore Czech)

| Version | LDFU |
|---|---|
| **v1.19.0.03** and newer | `start ldfu ota`; with bootloader 1.0.1 it also writes the request to flash (survives a Cold Boot) |
| v1.19.0.02 and older | no LDFU; reach the board over USB or Bluetooth (OTAFIX) |

### Updater

| Version | What it brings |
|---|---|
| **1.0.0** | Heltec V4, Heltec V3, XIAO ESP32-S3 + Wio-SX1262; up to 8 firmwares, firmware and bootloader updates, resume of a broken transfer, USB and Bluetooth with passkey, graphic display |

### Known issues

- **YomaMesh:** depending on the cell and the nice!nano version, the restart sometimes
  turns into a Cold Boot and the repeater does not get into the bootloader – sometimes
  the update works, sometimes not. The radio update is at your own discretion and we do
  not recommend it without checking first: run `reboot`, then `powerlog` in the CLI, and
  go on only if `Last reset reason` shows **Soft Reset**. We are working on it.
- **ProMicro (Faketec):** the radio update does not work yet. Use USB.
- **Low voltage (e.g. LiFePO4 around 3.0–3.5 V):** the restart can turn into a Cold
  Boot. Bootloader 1.0.1 with firmware v1.19.0.03 works around it.
- **A bootloader that does not start** can only be repaired with a programmer (SWD).
  Try a new bootloader on a board at hand first.
