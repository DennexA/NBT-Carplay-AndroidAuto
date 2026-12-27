<div align="center">

# NBT CarPlay · Android Auto · Vehicle Data

**Apple CarPlay and Android Auto on the original BMW NBT (iDrive 4) head unit — wired or wireless — plus a custom live "Vehicle data" page.**

Unofficial · for the classic **NBT (iDrive 4)** · maintained by **Andrei Ene**

<img src="images/hero.jpg" width="90%" alt="CarPlay and Android Auto on a BMW NBT head unit">

</div>

---

> [!WARNING]
> **Read this first.** This is a **free, non-commercial** package, assembled from existing **open-source projects** (full credits below). It is **not affiliated with, endorsed by, or supported by BMW**. Installing it **modifies your head unit and can leave it unusable — you do this entirely at your own risk.** I take no responsibility for any damage to your car, head unit, or anything else. **This is free. If anyone sold it to you, ask for your money back.** Do not sell it. Back up your coding with E-Sys before you start.

---

## What you get

<table>
<tr>
<td width="50%" valign="top">

- **CarPlay & Android Auto**, full screen, wired or wireless
- Wireless runs on the NBT's **own Wi-Fi** (a small Wi-Fi USB stick gives a stronger signal)
- Works with the **iDrive controller** and the **steering-wheel buttons**
- The car's **own speakers and microphone**
- **Instrument cluster + head-up display**: turn arrows, distance, lanes
- A custom **"Vehicle data"** iDrive page (temps, fuel, battery, DPF, tyres) — **read-only**
- Nothing added to the dashboard; iDrive stays as it was

</td>
<td width="50%" valign="top">
<img src="images/carplay-on-nbt.jpg" width="100%" alt="CarPlay running on the NBT screen">
</td>
</tr>
</table>

<table>
<tr>
<td width="50%"><img src="images/cluster-night.jpg" width="100%" alt="Turn, distance and lanes in the instrument cluster"></td>
<td width="50%"><img src="images/hud-night.jpg" width="100%" alt="A roundabout in the head-up display"></td>
</tr>
<tr>
<td align="center"><sub>Directions in the instrument cluster</sub></td>
<td align="center"><sub>Directions in the head-up display</sub></td>
</tr>
</table>

## The Vehicle data page

A custom **"Vehicle data"** screen added to iDrive, showing values read live from the car: **oil, coolant and gearbox temperature, fuel level and range, battery, DPF soot and distance since the last regeneration, and tyre pressures**.

- Open it: **hold `BACK` → `OPTION` → "Vehicle data"**.
- It **only reads** — it never writes, codes, or clears anything.
- The x-ray picture is an **X3 (F25)** render; other F-series models still see an X3.
- Values come from the car's own control units. Confirmed on the **20d diesel**. On other engines or petrol some values — the **DPF** ones especially — may be blank, because the identifiers differ between engines. Oil, coolant, gearbox, fuel and tyres generally read across the F-series.

## Does it work in my car?

- **Only the classic NBT (iDrive 4).** It does **not** work on NBT EVO (iDrive 5/6), CIC, CCC or EntryNav.
- Check yours: **`MENU` → `Navigation` → `OPTION` → "Navigation system version"**. If unsure, don't install.

## Download & install

1. **Download** [**NBT-AndroidAuto-Installer.zip**](https://github.com/DennexA/NBT-Carplay-AndroidAuto/releases/latest/download/NBT-AndroidAuto-Installer.zip) from the [**Releases**](https://github.com/DennexA/NBT-Carplay-AndroidAuto/releases/latest) page, then **unzip it** — inside is a single `.exe`, no Python or setup needed. *(It's zipped because browsers block bare `.exe` downloads.)*
2. Run it. **Windows will warn that it's unsigned** (SmartScreen): click **More info → Run anyway**. That's normal for any unsigned app.
3. **Unlock SSH once** on your own head unit (see below).
4. Connect the laptop to the car with an **ENET cable**, ignition on (the NBT usually answers at `169.254.199.99`).
5. Open the installer, set your **IP, port and password**, click **Test connection**, then **Install / Update**.
   - The install goes into the **free A/B slot**; your previous version stays as a fallback and comes back by itself if the new one fails.
5. **Reboot the head unit**, then plug in the phone (or hold `BACK`).

The installer has tooltips on every field, a built-in **Read me**, and a **How to unlock SSH** guide.

<div align="center"><img src="images/nbt-jacinto-debug-serial.png" width="60%" alt="Debug serial pins on the Jacinto board"></div>

## Unlock SSH (once, on your own unit)

The stock NBT does not accept SSH logins. You unlock it one time, on your own head unit, one of two ways:

1. **Free — debug serial port** on the Jacinto board (no extra tools). Credit and full method: [IPL serial, telnet and SSH (spoolstreet.com)](https://spoolstreet.com/threads/ipl-serial-telnet-and-ssh.9172/). Pinout and commands are in the installer's **How to unlock SSH** window.
2. **FeatureInstaller** — if you already have it.

Default root password: `ts&SK412`. Reference: [SSH access guide — NBT Evo (supramkv.com)](https://www.supramkv.com/threads/ssh-access-guide-supra-nbtevo-headunit.24190/).
Unlocking SSH changes the head unit's configuration and is done **at your own risk**. **No unlock file is distributed here — each person unlocks their own unit.**

## Recovery

- **Slot fallback:** a freshly installed slot that doesn't run for 2 minutes is treated as broken; the head unit starts the previous slot automatically.
- **Disable switch:** an empty file named `disable_aacp.txt` on a FAT32 USB stick, plugged in at restart, stops everything from this package from loading. Remove and restart to re-enable.
- **Uninstall:** in the installer, or `Settings → System → Uninstall` in the car, then reboot.

## Credits

This package stands entirely on the work of others. Huge thanks to:

- **[valinet/nbt-aacp](https://github.com/valinet/nbt-aacp)** — CarPlay / Android Auto for the BMW NBT (iDrive 4). The foundation of everything here.
- **[nanaisu — NBT-AAD](https://github.com/Sq00ky/Supra-iDrive6-Android-Auto)** (`Sq00ky/Supra-iDrive6-Android-Auto`) — the Android Auto protocol core.
- **[JayJay3071/nbt-android-auto](https://github.com/JayJay3071/nbt-android-auto)** — releases and the head-unit Android Auto identity.
- **[spoolstreet.com — IPL serial, telnet and SSH](https://spoolstreet.com/threads/ipl-serial-telnet-and-ssh.9172/)** — the free serial SSH-unlock method.
- **[Mbed TLS](https://github.com/Mbed-TLS/mbedtls)**, **[FFmpeg](https://ffmpeg.org/)**, **[Dropbear](https://matt.ucc.asn.au/dropbear/dropbear.html)**, **[OpenSSH](https://www.openssh.com/)**, **lwIP, Monocypher, libopus, FAAD2** — libraries the project builds on.

The custom **Vehicle data** page is my own addition, released under the same terms.

## License

Licensed under the **[PolyForm Noncommercial 1.0.0](LICENSE)** and **[GPL-3.0](LICENSE-GPL-3.0.txt)** licenses — see [`LICENSE`](LICENSE), [`LICENSE-GPL-3.0.txt`](LICENSE-GPL-3.0.txt) and [`NOTICE.md`](NOTICE.md) for the full terms and required notices. **Noncommercial use only.**

The BMW HMI libraries the plugin links against are BMW's property and are **not** redistributed — each build uses the two libraries already present on your own head unit.

Full source (including the Vehicle data page) is built from **[valinet/nbt-aacp](https://github.com/valinet/nbt-aacp)** plus the additions described above.

---

<div align="center"><sub>Maintained by <b>Andrei Ene</b> · shared free for the community · not affiliated with BMW</sub></div>
