<div align="center">

# NBT CarPlay · Android Auto · Vehicle Data

**Apple CarPlay and Android Auto on the original BMW NBT (iDrive 4) head unit — wired or wireless — plus Waze arrows in the original cluster and a live "Vehicle data" app.**

Unofficial · for the classic **NBT (iDrive 4)** · maintained by **Andrei Ene**

<img src="images/hero.jpg" width="90%" alt="CarPlay and Android Auto on a BMW NBT head unit">

</div>

---

> [!WARNING]
> **Read this first.** This is a **free, non-commercial** package, assembled from existing **open-source projects** (full credits below). It is **not affiliated with, endorsed by, or supported by BMW**. Installing it **modifies your head unit and can leave it unusable — you do this entirely at your own risk.** I take no responsibility for any damage to your car, head unit, or anything else. **This is free. If anyone sold it to you, ask for your money back.** Do not sell it. Back up your coding with E-Sys before you start.

---

## What you get

- **CarPlay & Android Auto**, full screen, wired or wireless
- Wireless runs on the NBT's **own Wi-Fi** (a small Wi-Fi USB stick gives a stronger signal)
- Works with the **iDrive controller** and the **steering-wheel buttons**
- The car's **own speakers and microphone**
- **Turn arrow, distance, distance bar and street name in the instrument cluster**, from Waze, Apple Maps or Google Maps
- **"Vehicle data"**, an iDrive app of its own: seven pages of live values and the fault codes
- Nothing added to the dashboard; iDrive stays as it was

## Waze in the original cluster

<div align="center"><img src="images/cluster-waze.jpg" width="85%" alt="Waze's turn arrow, distance bar and 20 m in the original X3 F25 cluster"></div>

This is the small factory display of a 2015 X3 F25, with a **Waze** route running in CarPlay.

**New in v1.1:** some of these clusters refused every arrow (error `41` in `nbt-cluster.log`). They answer like a 6WB and take drawing only on the MOST transmission type that BMW's own navigation uses. The package now finds this out by itself, there is nothing to set.

If BMW's own navigation is guiding, it has priority in the cluster.

## Vehicle data

Open it: **`MENU` → `Vehicle info` → `Vehicle data`**. Tilt the controller or press for the next page. The photos are from my own car, engine idling.

<div align="center"><img src="images/overview.jpg" width="85%" alt="Overview: oil, coolant, gearbox, tank, battery and DPF around an X3"></div>

<table>
<tr>
<td width="50%"><img src="images/dpf.jpg" width="100%" alt="DPF page"><br><b>DPF</b>: soot, ash, filter temperature and pressure, distance since the last regeneration. A label shows while a regeneration is running.</td>
<td width="50%"><img src="images/engine.jpg" width="100%" alt="Engine page"><br><b>Engine</b>: oil, coolant, boost, rail pressure next to the pressure the engine computer asks for.</td>
</tr>
<tr>
<td><img src="images/gearbox.jpg" width="100%" alt="Transmission page"><br><b>Transmission</b>: gearbox oil temperature, engine speed, outside temperature.</td>
<td><img src="images/battery.jpg" width="100%" alt="Battery page"><br><b>Battery</b>: charge, voltage, current.</td>
</tr>
<tr>
<td><img src="images/tyres.jpg" width="100%" alt="Tyre pressures page"><br><b>Tyres</b>: the four pressures. They stay empty until the sensors have sent, after a few minutes of driving.</td>
<td valign="top"><b>Faults</b>: the codes of all control units, and whether each is present now or only stored.</td>
</tr>
</table>

**Good to know**

- **Tested on one car:** an X3 F25 20d (engine computer `0F1F90`). On any other engine computer the DPF page, boost, rail pressure, voltage, current and engine speed show `--`, because the identifiers are different.
- Oil, coolant, fuel, outside temperature and consumption come from iDrive itself and should work on other F-series cars.
- The labels on the overview are in Romanian: *ulei* = oil, *apă* = coolant, *cutie* = gearbox, *rezervor* = tank, *funingine* = soot, *față / spate* = front / rear.
- **Reading changes nothing stored in the car.** Clearing faults is **locked in this release**: the menu entry is there, but it does nothing.
- These values are for information. They do not replace a proper diagnosis.

## Does it work in my car?

- **Only the classic NBT (iDrive 4).** It does **not** work on NBT EVO (iDrive 5/6), CIC, CCC or EntryNav.
- Check yours: **`MENU` → `Navigation` → `OPTION` → "Navigation system version"**. If unsure, don't install.

## Download & install

1. **Download** [**NBT-AndroidAuto-Installer.zip**](https://github.com/DennexA/NBT-Carplay-AndroidAuto/releases/latest/download/NBT-AndroidAuto-Installer.zip) from the [**Releases**](https://github.com/DennexA/NBT-Carplay-AndroidAuto/releases/latest) page, then **unzip it** — inside is a folder; run `NBT-AndroidAuto-Installer.exe` in it and keep the files together. No Python or setup needed. *(It's zipped because browsers block bare `.exe` downloads.)*
2. Run it. **Windows will warn that it's unsigned** (SmartScreen): click **More info → Run anyway**. Some antivirus programs flag apps packed this way by mistake. The SHA-256 of the zip is on the release page; compare it, and if you are not sure, don't run it.
3. **Unlock SSH once** on your own head unit (see below).
4. Connect the laptop to the car with an **ENET cable**, ignition on (the NBT usually answers at `169.254.199.99`).
5. Open the installer, set your **IP, port and password**, click **Test connection**, then **Install / Update**.
   - The install goes into the **free A/B slot**; your previous version stays as a fallback and comes back by itself if the new one fails.
6. **Reboot the head unit**, wait 3 minutes, then plug in the phone (or hold `BACK`).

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
- **Vehicle data** is switched off by itself if it crashes in its first 2 minutes.
- **Uninstall:** in the installer, or `Settings → System → Uninstall` in the car, then reboot.

## Credits

This package stands entirely on the work of others. Huge thanks to:

- **[valinet/nbt-aacp](https://github.com/valinet/nbt-aacp)** — CarPlay / Android Auto for the BMW NBT (iDrive 4). The foundation of everything here.
- **[nanaisu — NBT-AAD](https://github.com/Sq00ky/Supra-iDrive6-Android-Auto)** (`Sq00ky/Supra-iDrive6-Android-Auto`) — the Android Auto protocol core.
- **[JayJay3071/nbt-android-auto](https://github.com/JayJay3071/nbt-android-auto)** — releases and the head-unit Android Auto identity.
- **[spoolstreet.com — IPL serial, telnet and SSH](https://spoolstreet.com/threads/ipl-serial-telnet-and-ssh.9172/)** — the free serial SSH-unlock method.
- **[Sq00ky/Supra-iDrive6-Android-Auto #176 and #486](https://github.com/Sq00ky/Supra-iDrive6-Android-Auto/pull/486)** (st1ng, deathwalker80) — found on a MINI how such a cluster takes its drawing.
- **[josemalm32/cic-live-monitor](https://github.com/josemalm32/cic-live-monitor)** and **[Metsavend/nbt-drivestats](https://github.com/Metsavend/nbt-drivestats)** — the engine computer's identifiers and scales.
- **[Mbed TLS](https://github.com/Mbed-TLS/mbedtls)**, **[FFmpeg](https://ffmpeg.org/)**, **[Dropbear](https://matt.ucc.asn.au/dropbear/dropbear.html)**, **[OpenSSH](https://www.openssh.com/)**, **lwIP, Monocypher, libopus, FAAD2** — libraries the project builds on.

The **Vehicle data** app and the cluster fix are my own additions, released under the same terms.

## License

Licensed under the **[PolyForm Noncommercial 1.0.0](LICENSE)** and **[GPL-3.0](LICENSE-GPL-3.0.txt)** licenses — see [`LICENSE`](LICENSE), [`LICENSE-GPL-3.0.txt`](LICENSE-GPL-3.0.txt) and [`NOTICE.md`](NOTICE.md) for the full terms and required notices. **Noncommercial use only.**

The BMW HMI libraries the plugin links against are BMW's property and are **not** redistributed — each build uses the two libraries already present on your own head unit.

The full source of this release, with my additions, is **NBT-source.zip** on the [Releases](https://github.com/DennexA/NBT-Carplay-AndroidAuto/releases/latest) page. It is based on **[valinet/nbt-aacp](https://github.com/valinet/nbt-aacp)**.

---

<div align="center"><sub>Maintained by <b>Andrei Ene</b> · shared free for the community · not affiliated with BMW</sub></div>
