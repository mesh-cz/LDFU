# Přechod z OTAFIX na LDFU / Moving from OTAFIX to LDFU

**CZ** · [EN](#en)

Většina repeaterů nRF52840 má bootloader OTAFIX a firmware bez příkazu
`start ldfu ota`. Přechod na LDFU se dělá **jednou**, přes USB nebo přes Bluetooth;
potom už jdou další aktualizace rádiem. Nový bootloader vyzkoušejte nejdřív na desce
na stole.

Soubory najdete na <https://tools.meshcore.cz/ldfu> (záložky Bootloader a Aktualizace
rádiem) a ve vydáních repozitářů `ldfu-bootloader` a `ldfu-updater`.

Vybírejte soubory podle skutečné desky: AlbaMesh a YomaMesh nikdy se soubory pro
ProMicro (Faketec); u XIAO nRF52840 rozhoduje Board-ID v `INFO_UF2.TXT`
(Sense / bez Sense). Viz [how-it-works.md](how-it-works.md#boards).

## Cesta A – přes USB (repeater je po ruce)

Přes USB firmware MeshCore zůstane. Updater k tomu nepotřebujete.

1. Stáhněte bootloader `update-<deska>_ldfu-<verze>_nosd.uf2` a firmware `.uf2`
   s příkazem `start ldfu ota` (MeshCore Czech v1.19.0.03 a novější).
2. Připojte repeater kabelem a dvakrát rychle stiskněte reset. Objeví se disk desky;
   `INFO_UF2.TXT` na něm ukazuje desku a bootloader.
3. Zkopírujte na disk bootloader `.uf2`. Deska ho nainstaluje a restartuje se.
   Během instalace ji neodpojujte.
4. Znovu dvakrát reset a zkopírujte na disk firmware `.uf2`.
5. Kontrola: `get bootloader.ver` ukazuje `ldfu-…`, `ver` nový firmware.

## Cesta B – přes Bluetooth a updater (bez kabelu)

Bootloader se nahraje přes Bluetooth z OTAFIX. **OTAFIX přitom firmware MeshCore
smaže** (tak instaluje balíček s bootloaderem a SoftDevice; LDFU sám firmware nikdy
nemaže). Repeater se hned přepne do bootloaderu LDFU, vysílá beacony a čeká na
firmware, který mu pošlete updaterem bez tokenu. Do té doby v síti nefunguje, proto si
updater připravte předem.

1. Připravte updater: nahrajte ho, připojte a uložte do něj firmware pro svou desku.
   Mějte ho v dosahu repeateru.
2. Stáhněte bootloader `<deska>_ldfu-<verze>_s140_6.1.1.zip`.
3. Na repeateru zadejte `start ota` a v aplikaci nRF Device Firmware Update (Nordic,
   Android i iOS) nahrajte tento `.zip`. Repeater se restartuje do bootloaderu LDFU.
4. Na stránce LDFU se repeater objeví jako „bez aplikace“. Token nezadávejte, vyberte
   firmware a klikněte na **Aktualizovat**.
5. Kontrola: `get bootloader.ver` ukazuje `ldfu-…`, `ver` nový firmware. Zkontrolujte
   i nastavení repeateru (jméno, heslo, frekvence). `start ota` teď odpoví
   `ERR: LDFU bootloader, use: start ldfu ota` – tak je to správně, LDFU Bluetooth DFU
   nemá.

## Dál

Další firmware posílejte rádiem: `start ldfu ota` na repeateru a **Aktualizovat**
na stránce LDFU. Zpět na OTAFIX se vrátíte jeho souborem `update-…uf2` přes USB
(dvojitý reset, disk UF2).

---

## EN

Most nRF52840 repeaters have the OTAFIX bootloader and a firmware without
`start ldfu ota`. The move to LDFU is done **once**, over USB or over Bluetooth; after
that, updates go over the radio. Try a new bootloader on a board on your desk first.

Files are on <https://tools.meshcore.cz/ldfu> (tabs Bootloader and Radio updates) and
in the releases of the `ldfu-bootloader` and `ldfu-updater` repositories.

Pick files by the actual board: never the ProMicro (Faketec) files on AlbaMesh or
YomaMesh; on the XIAO nRF52840 the Board-ID in `INFO_UF2.TXT` decides (Sense / not
Sense). See [how-it-works.md](how-it-works.md#boards).

### Way A – over USB (the repeater is at hand)

Over USB the MeshCore firmware stays. No updater needed.

1. Download the bootloader `update-<board>_ldfu-<version>_nosd.uf2` and a firmware
   `.uf2` with `start ldfu ota` (MeshCore Czech v1.19.0.03 or newer).
2. Connect the repeater and double-press reset. The board's drive shows up; its
   `INFO_UF2.TXT` names the board and the bootloader.
3. Copy the bootloader `.uf2` onto the drive. The board installs it and restarts. Do
   not unplug it meanwhile.
4. Double-press reset again and copy the firmware `.uf2` onto the drive.
5. Check: `get bootloader.ver` shows `ldfu-…`, `ver` the new firmware.

### Way B – over Bluetooth and the updater (no cable)

The bootloader goes on over Bluetooth from OTAFIX. **OTAFIX erases the MeshCore
firmware while doing so** (that is how it installs a bootloader + SoftDevice package;
LDFU itself never erases it). The repeater switches to the LDFU bootloader right away,
sends beacons and waits for a firmware, which you send with the updater without a
token. Until then the repeater is off the network, so get the updater ready first.

1. Get the updater ready: flash it, connect it and store the firmware for your board.
   Keep it in range of the repeater.
2. Download the bootloader `<board>_ldfu-<version>_s140_6.1.1.zip`.
3. Run `start ota` on the repeater and send this `.zip` with the nRF Device Firmware
   Update app (Nordic, Android and iOS). The repeater restarts into the LDFU
   bootloader.
4. On the LDFU page the repeater shows up as "no application". Leave the token empty,
   pick the firmware and click **Update**.
5. Check: `get bootloader.ver` shows `ldfu-…`, `ver` the new firmware. Check the
   repeater settings too (name, password, frequency). `start ota` now answers
   `ERR: LDFU bootloader, use: start ldfu ota` – that is right, LDFU has no Bluetooth
   DFU.

### Next

Send further firmware over the radio: `start ldfu ota` on the repeater and **Update**
on the LDFU page. To go back to OTAFIX, copy its `update-…uf2` onto the UF2 drive
(double reset).
