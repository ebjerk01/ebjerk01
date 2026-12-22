### Hi, I'm ebjerk01

I reverse-engineer car electronics (ECUs, head units, infotainment) and turn what I learn into open tools.
I also run a homelab and write the software to manage it.

#### Projects

- **[OpenTune](https://github.com/ebjerk01/opentune)**: an open-source ECU diagnostics, coding and tuning suite in Rust.
  It supports UDS, KWP2000 and OBD, corrects checksums, flashes ECUs and edits calibration maps over cheap J2534 hardware.
  Early alpha, with signed releases.
- **[Labradoor](https://github.com/ebjerk01/labradoor)**: one self-hosted control room for a homelab.
  It covers Proxmox, backups, DNS, the reverse proxy, the media stack and identity, as modules.
- **[drivesalvage](https://github.com/ebjerk01/drivesalvage)**: clean-room disc and drive recovery for Linux, in Rust with a GTK 4 app and a CLI.
  It backs up CDs, DVDs and Blu-ray, rescues failing hard disks, SSDs and USB sticks, and captures DV tapes over FireWire.
  It only reads unless you choose otherwise. First release candidate (1.0.0-rc1).

#### Reverse-engineering notes

These repos contain analysis and original tooling only, no proprietary firmware.

- **[rns510-re](https://github.com/ebjerk01/rns510-re)**: the VW RNS-510 navigation unit (MPC5200, VxWorks).
  Covers firmware, SD-card flashing, coding and compatibility. [Read it as a site](https://ebjerk01.github.io/rns510-re/).
- **[pioneer-firmware-re](https://github.com/ebjerk01/pioneer-firmware-re)**: Pioneer head units on the Panasonic Gerda platform (dual Cortex-A9, uITRON).
  Covers `.avh` images, the update flow and CarPlay/Android Auto.
- **[android-headunit-re](https://github.com/ebjerk01/android-headunit-re)**: cheap aftermarket Android head units (MediaTek AC8227L, AllWinner F133, QCM6125).
  Covers bootloaders, root and the MCU/CAN link to the car.
- **[n1awifi-lineage21-fixes](https://github.com/ebjerk01/n1awifi-lineage21-fixes)**: a working IR blaster and performance tuning for the Galaxy Note 10.1 2014 on LineageOS 21.

#### Upstream

- **[nvdriver](https://github.com/nvdriver/nvdriver)**, a clean-room Rust kernel driver for NVIDIA GPUs.
  My work there covers Pascal (GTX 1060) display bring-up, UVM and procfs parity with the stock driver, HDMI audio and benchmark tools, and field reports from real hardware.
  [My merged PRs](https://github.com/nvdriver/nvdriver/pulls?q=is%3Apr+author%3Aebjerk01+is%3Amerged).

#### How I work

I build with [Claude Code](https://claude.com/claude-code) as a pair programmer.
That's why most commits carry a `Co-Authored-By: Claude` line.
The research, hardware testing and decisions are mine.
