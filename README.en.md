# Anbernic ROM STORE for muOS

[Baca dalam bahasa Indonesia](README.md)

Installation package for Anbernic ROM STORE on the RG40XX H running muOS. The Store uses the **LÖVE 11.5** runtime from **Applications → PortMaster**.

## Installation

1. Extract the release ZIP on your computer.
2. Copy `Anbernic_ROM_STORE_muOS.muxapp` to the `ARCHIVE/` folder at the root of SD1 or SD2. Create the folder if needed.
3. Open **Applications → Archive Manager** on the handheld, highlight the `.muxapp` package, and press **A**.
4. Open **Applications → Anbernic ROM STORE** and wait for the initial setup to finish.

On a fresh installation, the Store extracts its bundled files into `ROMS/Ports/` on SD2 when present, or SD1 on a single-card setup. If the Store is already installed, a newer package updates it on its first launch from **Applications** and backs up the previous version. The Store uses the settings and covers from that installation.

Connect the handheld to Wi-Fi to sync the catalog and start downloads. If the Store fails to open after installation, check `ROMS/Ports/Anbernicstore/log.txt` on the card where it was installed.

Anbernic ROM STORE is a fork by Eos Ageng based on R36S ROM Store and Lag do Lira's R36S PORT HUB. The project code is licensed under the GNU GPL version 3.
