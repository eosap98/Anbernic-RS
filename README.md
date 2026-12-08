# Anbernic ROM STORE untuk muOS

[Read in English](README.en.md)

Paket pemasangan Anbernic ROM STORE untuk RG40XX H dengan muOS. Store memakai runtime **LÖVE 11.5** dari **Applications → PortMaster**.

## Cara memasang

1. Ekstrak ZIP rilis di komputer.
2. Salin `Anbernic_ROM_STORE_muOS.muxapp` ke folder `ARCHIVE/` di root SD1 atau SD2. Buat folder itu jika belum ada.
3. Buka **Applications → Archive Manager** di konsol, sorot paket `.muxapp`, lalu tekan **A**.
4. Buka **Applications → Anbernic ROM STORE** dan tunggu pemasangan awal selesai.

Pada pemasangan baru, Store mengekstrak file bawaannya ke `ROMS/Ports/` di SD2 jika tersedia, atau SD1 jika memakai satu kartu. Jika Store sudah terpasang, paket yang lebih baru memperbaruinya saat pertama dibuka dari **Applications** dan membuat cadangan versi sebelumnya. Store memakai setelan dan sampul dari instalasi itu.

Hubungkan konsol ke Wi-Fi untuk sinkronisasi katalog dan unduhan. Jika Store gagal dibuka setelah pemasangan, periksa `ROMS/Ports/Anbernicstore/log.txt` pada kartu tempat Store terpasang.

Anbernic ROM STORE adalah fork oleh Eos Ageng, berdasarkan R36S ROM Store dan R36S PORT HUB karya Lag do Lira. Kode proyek berlisensi GNU GPL versi 3.
