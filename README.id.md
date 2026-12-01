# Cheat MH4U (USA v1.3.0)

[English](README.md)

Satu file cheat untuk **Monster Hunter 4 Ultimate (USA, v1.3.0, title ID `0004000000126300`)**, dalam format teks
Gateway / Azahar-Citra. Dibuat untuk diimpor ke port [4u-native](https://github.com/khorne-hub/4u-native) (Android dan
PC), dan seharusnya juga bisa dipakai di Azahar/Citra.

**File:** [`mh4u_cheats_v1.3.0.txt`](mh4u_cheats_v1.3.0.txt) (13 cheat, sekitar 3.200 baris kode)

> **Hanya untuk solo.** Jangan dipakai di room online atau bersama hunter lain. **Backup save dulu.** Kode diberikan apa
> adanya, tanpa garansi.

## Daftar cheat

**Status:** *tested* = terbukti jalan di game. *matches source* = dicocokkan dengan source port, belum dikonfirmasi di
game. *eksperimental* = bisa bermasalah. *belum dites* = belum dicoba.

| Cheat | Fungsi | Status |
|---|---|---|
| Monster HP 1 | HP semua monster di quest jadi 1: sekali pukul mati, quest clear seperti biasa. | tested |
| Monster HP 0 | Monster mati tanpa dipukul. Tidak langsung menyelesaikan quest delivery (misalnya Paw Pass) dan belum dicoba di quest hunt. Pakai HP 1 kalau game bermasalah. Jangan nyalakan keduanya. | eksperimental |
| Infinite Health | HP hunter selalu penuh (lewat `sPlayer`, hunter 1). Bar HP dan stamina di layar ikut memanjang. | tested |
| Infinite Stamina | Stamina tidak berkurang. Rantai yang sama dengan Infinite Health. | tested |
| Quest complete instan (SELECT+R) | Saat quest berjalan, tekan SELECT+R: status quest jadi complete, hadiah keluar normal, lalu hitung mundur ke desa. Di gamepad ada jeda singkat karena port menahan SELECT sekitar 60 ms untuk mendeteksi kombinasi START+SELECT: pakai yang berikutnya. | tested |
| Quest complete instan (tahan L + D-pad Bawah) | Sama, untuk gamepad, tanpa jeda. | eksperimental |
| Tanpa tunggu 20 detik setelah quest | Waktu tunggu sebelum kembali ke desa jadi sekitar 1 detik. Jangan dipakai kalau masih mau carve. | eksperimental, belum dites |
| Gathering tak terbatas | Titik herba, tambang, serangga, dan tulang tidak pernah habis. | matches source |
| Carve tak terbatas | Titik carve bangkai dan ekor tidak pernah habis. | matches source |
| Item pouch tidak habis (x99) | Semua item di pouch yang jumlahnya di atas 0 ditahan di 99 selama quest. Jumlahnya ikut tersimpan setelah quest. `00000063` bisa diganti nilai lain. | matches source |
| Hadiah quest jadi x99 | Di layar hadiah, setiap item jadi 99. Kalau item box penuh, sisanya tetap di daftar. | matches source |
| Sharpness ungu penuh semua senjata | Mengubah tabel sharpness game: semua warna jadi ungu sepanjang batas senjata. Aktifkan di desa, ganti/pakai ulang senjata, lalu masuk quest. Matikan dan restart game untuk kembali normal. | matches source, eksperimental, belum dites |
| Monster selalu ter-paint di peta | Semua monster tampil di peta sejak awal quest. Port juga punya fitur ini bawaan (**Hunting aids**), jadi pakai salah satu saja. | |

Catatan di dalam tiap cheat pada file menjelaskan detailnya.

## Cara cheat ini dibuat

Developer port sudah memetakan sebagian memori game di source port. Alamat dan rantai pointer di sini diambil dari
source itu (contoh HP monster: `sEnemy`, lalu slot monster, lalu `+0xE28`, lalu HP di `+0x3E8`), bukan dari memindai
memori game. Tiap cheat hanya aktif saat quest berjalan, dan yang menulis nilai lebih dulu memeriksa bahwa nilai di
memori masuk akal, jadi kalau alamatnya salah hasilnya tidak ada efek, bukan merusak data. Kode Infinite Health /
Stamina berasal dari kode lama v1.1 yang dikonversi ke rantai pointer yang jalan di 1.3.0.

## Belum ada

Cheat yang mengubah kode game (serangan x10, defense, dan sejenisnya) serta cheat zenny / item box: alamatnya perlu
dikonversi dulu.

## Cara pakai

**4u-native (Android / PC):** buka **Mods & Cheats**, lalu **Cheats**, lalu **Add cheats**, pilih
`mh4u_cheats_v1.3.0.txt`, dan nyalakan cheat yang diinginkan. Cheat yang mengubah kode game tidak langsung berefek di
port; lihat README port (**Make a code mod**).

**Azahar / Citra:** ganti nama file jadi `0004000000126300.txt`, taruh di folder `cheats` emulator untuk game ini, lalu
aktifkan cheat dari menu cheat emulator.

Kalau cheat tidak berefek, pastikan game-mu **USA v1.3.0**: alamatnya hanya cocok untuk versi itu.

## Kredit

- **FORT42**: kode asli Infinite Health / Infinite Stamina (v1.1), disesuaikan di sini.
- **[4u-native](https://github.com/khorne-hub/4u-native) oleh khorne-hub** (GPL-3.0): sebagian besar cheat lain disusun
  dengan membaca source port dari repo GitHub-nya (`gather.cpp`, `hooks.cpp`, `weapon_tree.cpp`, `hunt_aids.cpp`) untuk
  mencari tata letak memori dan alamat game, lalu ditulis sebagai kode Gateway. Risetnya milik mereka; repo ini hanya
  mengemasnya ke format cheat.
- Dikumpulkan dan disesuaikan oleh [@your-github-username](https://github.com/your-github-username).

Kalau kamu pembuat salah satu kode di sini dan ingin kreditnya diubah atau kodenya dihapus, buka issue.

## Disclaimer

Proyek ini tidak berafiliasi dengan, didukung, atau disponsori oleh Capcom atau Nintendo. Monster Hunter adalah merek
dagang Capcom Co., Ltd.; Nintendo 3DS adalah merek dagang Nintendo. Repositori ini tidak berisi file game, ROM, save,
atau kunci, dan tidak boleh ditambahi. Kamu butuh salinan game milikmu sendiri.

## Lisensi

Dirilis di bawah **GNU General Public License v3.0 atau lebih baru** (lihat [LICENSE](LICENSE)), sama seperti port yang
source-nya jadi dasar cheat ini (4u-native, GPL-3.0). Kode pihak ketiga tetap menjadi hak penciptanya.
