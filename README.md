# Anbernic ROM STORE untuk muOS

<p align="center">
  <img src="[link-gambar-1.png](https://github.com/user-attachments/assets/841af1ba-af57-46c4-b21a-ca6f77ad8ffe)" width="200" height="200" alt="Gambar 1" />
  <img src="[link-gambar-2.pn](https://github.com/user-attachments/assets/c8461e02-051f-4ab8-928b-305479d58af8)" width="200" height="200" alt="Gambar 2" />
  <img src="[link-gambar-3.png](https://github.com/user-attachments/assets/90a89f2d-eff5-44df-839c-c4ac9074b8ea)" width="200" height="200" alt="Gambar 3" />
</p>

<img width="640" height="480" alt="print_20261208_150611" src="" />
<img width="640" height="480" alt="print_20261208_151719" src="" />
<img width="640" height="480" alt="print_20261208_151352" src="" />

[Read in English](README.en.md)
Paket pemasangan Anbernic ROM STORE untuk RG40XX H dengan muOS.
## Cara memasang

1. Ekstrak ZIP rilis di komputer.
2. Salin `Anbernic_ROM_STORE_muOS.muxapp` ke folder `ARCHIVE/` di root SD1 atau SD2. Buat folder itu jika belum ada.
3. Buka **Applications → Archive Manager** di konsol, sorot paket `.muxapp`, lalu tekan **A**.
4. Buka **Applications → Anbernic ROM STORE** dan tunggu pemasangan awal selesai.

Pada pemasangan baru, Store mengekstrak file bawaannya ke `ROMS/Ports/` di SD2 jika tersedia, atau SD1 jika memakai satu kartu. Jika Store sudah terpasang, paket yang lebih baru memperbaruinya saat pertama dibuka dari **Applications** dan membuat cadangan versi sebelumnya. Store memakai setelan dan sampul dari instalasi itu.

Hubungkan konsol ke Wi-Fi untuk sinkronisasi katalog dan unduhan. Jika Store gagal dibuka setelah pemasangan, periksa `ROMS/Ports/Anbernicstore/log.txt` pada kartu tempat Store terpasang.

Anbernic ROM STORE adalah fork oleh Eos Ageng, berdasarkan R36S ROM Store dan R36S PORT HUB karya Lag do Lira. Kode proyek berlisensi GNU GPL versi 3.
