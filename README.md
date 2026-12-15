# 🐤 Flappy Bos — game-fulpybird

Game burung ala Flappy Bird buat main bareng teman: bisa **senggol-senggolan**,
rebut **equip** di tengah arena, dan main **online pakai kode room** dari
halaman depan game.

Satu file saja: `index.html` (MQTT.js dimuat dari CDN). Tidak ada server
sendiri, tidak ada kredensial/API key, cocok di-deploy ke **GitHub Pages**.

## Cara main

Di halaman depan ada menu besar:

- **🐤 Main Sendiri** — 1 pemain.
- **👯 Main Berdua** — 2 pemain di 1 layar.
- **👥 Add Teman** — tulis nama kamu & nama teman, lalu buat/masuk room.
- **🚪 Room** — klik buat membuka panel room: **Buat Room** langsung
  memunculkan **kode room besar + tombol Salin Kode**, atau **Masuk Room**
  pakai kode dari teman.

### Kontrol

| Mode | Mengepak | Pakai equip |
| --- | --- | --- |
| Sendiri | `Spasi` / `W` / klik / ketuk | `S` atau `E` |
| Berdua 1 layar — Pemain 1 (kuning) | `W` / ketuk sisi kiri | `S` |
| Berdua 1 layar — Pemain 2 (pink) | `↑` / ketuk sisi kanan | `↓` |
| Online (host & tamu) | `Spasi` / `W` / klik / ketuk | `S` atau `E` |

`P` = jeda (mode lokal), `R` = main lagi setelah ronde selesai.
Di HP ada tombol sentuh di bawah arena.

### READY + hitung mundur 3-2-1

Main berdua (1 layar maupun online) tidak langsung mulai: muncul panel
lobby berisi nama kedua pemain dan statusnya (⏳ Belum Ready / ✅ Ready).
**Dua-duanya harus tekan tombol ✅ READY** (bisa dibatalkan lagi sebelum
lawan ready). Yang buat room (host) bisa tekan READY duluan selagi
menunggu teman masuk. Begitu dua-duanya ready, muncul **hitung mundur
besar 3-2-1 lalu MULAI!** — selama hitung mundur burung melayang santai,
pipa belum jalan, dan input mengepak diabaikan. Rematch juga lewat READY
lagi. Kalau teman putus koneksi saat ready/hitung mundur, game balik ke
keadaan menunggu dengan pesan jelas. Mode sendiri langsung hitung mundur
3-2-1 sebelum mulai.

Kalau gagal masuk room (kode salah / room belum dibuat / koneksi putus),
panelnya menampilkan tombol **🔁 Coba Lagi** (masuk lagi pakai kode yang
sama), **🏠 Buat Room Sendiri**, dan **↩️ Batal / Keluar Room** — tidak
akan macet di layar "Menyambung…". Saat masuk room, game mengirim
salam (hello) berulang sampai tuan rumah menjawab, maksimal 15 detik,
sebelum menyatakan room tidak ditemukan. Kode room host baru ditampilkan
setelah room benar-benar terdaftar di server, jadi tunggu kodenya keluar
dulu baru kirim ke teman.

### Tombol Skill (equip)

Begitu dapat equip, **tombol Skill besar di bawah arena menyala dan
berdenyut**, bertuliskan equip-nya, contoh: **🪢 Tali — Pakai Skill**.
Klik/ketuk tombol itu buat mengaktifkan equip/skill-nya (tidak ikut
mengepak, tidak perlu keyboard). Kalau belum punya equip, tombolnya
abu-abu bertuliskan "🎁 Belum ada equip". Online: tiap perangkat hanya
menampilkan tombol skill pemainnya sendiri. Berdua 1 layar: ada tombol
P1 (kiri) dan P2 (kanan). Sendiri: satu tombol. Shortcut keyboard
(`S`/`E`, `↓` buat P2) tetap jalan.

### Senggol-senggolan

Dua burung punya badan fisik: kalau bertabrakan mereka saling mental
(knockback), yang kena senggol keras jadi pusing sebentar. Dorong lawan ke
pipa atau ke tanah — burung terakhir yang bertahan menang ronde. Skor pipa
dan jumlah menang ronde tercatat di layar.

### Equip (diambil di dalam game)

Equip muncul melayang di arena; terbang menembusnya buat mengambil.
Maksimal pegang **1 equip**, sekali pakai langsung habis, dan equip yang
dipegang tampil di HUD + di atas burung.

- 🪢 **Tali** — menarik lawan ke arahmu.
- ❄️ **Bola Salju** — dilempar; kena lawan = terdorong + beku sebentar.
- 🛡️ **Perisai** — menahan 1x tabrakan fatal / serangan lawan.
- 🧲 **Magnet** — menarik equip melayang ke arahmu selama beberapa detik.
- 🍄 **Raksasa** — badan membesar, senggolan jauh lebih kuat.
- ⚡ **Petir** — menyambar lawan sampai pusing dan jatuh.

## Main online pakai kode room

1. Pemain pertama klik **Add Teman** (isi nama) atau **Room** →
   **Buat Room Sekarang**. Kode room 5 karakter muncul besar-besar.
2. Klik **Salin Kode**, kirim kodenya ke teman (chat apa saja).
3. Teman membuka halaman game yang sama, klik **Room**, ketik kodenya di
   **Masuk Room Teman**, lalu klik **Masuk Room**.
4. Begitu teman masuk, muncul panel lobby: **dua-duanya tekan tombol
   ✅ READY** (status masing-masing kelihatan: Belum Ready / Ready).
   Setelah dua-duanya ready, **hitung mundur 3-2-1** jalan dan ronde
   dimulai. Host = burung kuning, tamu = burung pink. Nama masing-masing
   tampil di HUD dan di atas burung.
5. Ronde selesai? Klik **Main Lagi** buat rematch di room yang sama —
   lalu dua-duanya tekan **READY** lagi dan hitung mundur 3-2-1 lagi.
   Kode room tetap aktif selama halaman host masih terbuka, jadi teman yang
   terputus bisa masuk lagi pakai kode yang sama.
6. Link bisa juga dibagikan dengan kode sekalian, contoh:
   `https://<username>.github.io/game-fulpybird/?room=ABC12` — panel Room
   langsung terbuka dan kodenya sudah terisi.

### Cara kerja online-nya

GitHub Pages hanya melayani file statis, jadi koneksi online memakai
**relay MQTT publik** (MQTT over WebSocket, tanpa server sendiri, tanpa
signup, tanpa API key). Pesan game dikirim sebagai JSON ke topik
`flappy-bos-game/v1/<KODE>/h2g` (host → tamu) dan
`flappy-bos-game/v1/<KODE>/g2h` (tamu → host). Host dan tamu sama-sama
menyambung ke beberapa broker publik sekaligus sebagai fallback
(EMQX `wss://broker.emqx.io:8084/mqtt`, HiveMQ
`wss://broker.hivemq.com:8884/mqtt`, Mosquitto
`wss://test.mosquitto.org:8081/mqtt`) sampai berpasangan, jadi tidak
tergantung satu broker dan tidak kena masalah NAT/WebRTC. Kode room host
baru ditampilkan setelah tersambung ke broker. Tamu mengirim `hello`
berulang sampai menerima `welcome` (batas 15 detik, setelah itu panel
gagal dengan tombol Coba Lagi / Buat Room Sendiri / Keluar). Modelnya
**host-authoritative**: host mensimulasikan kedua burung, pipa, equip,
dan senggolan; tamu hanya mengirim input READY/mengepak/equip; host yang
menentukan kapan dua-duanya ready dan menjalankan hitung mundur 3 detik,
lalu mengirim snapshot keadaan 20x/detik dan tamu menggambarnya dengan
interpolasi biar mulus, jadi angka 3-2-1 di kedua layar sama. Status
READY juga ikut heartbeat, jadi pesan READY yang hilang di jalan sembuh
sendiri. Room yang sudah ada 2 pemain menolak tamu berikutnya
("room penuh"), dan heartbeat yang hilang >6 detik dianggap putus.

Catatan jujur:

- Online butuh internet dan minimal satu broker MQTT publik di atas
  sedang hidup; kalau jaringan memblokir WebSocket ke broker-broker itu
  (beberapa Wi-Fi kantor/sekolah), koneksi bisa gagal — game menampilkan
  pesan error berbahasa Indonesia, dan mode sendiri/berdua 1 layar tetap
  bisa dimainkan.
- Broker publik itu dipakai bersama orang lain dan topiknya bisa dibaca
  siapa saja yang tahu kode room-nya, jadi jangan pakai nama/data pribadi
  yang sensitif di game ini. Kode room acak 5 karakter.
- Kualitas online tergantung koneksi kedua pemain; host dengan koneksi
  stabil memberi pengalaman paling mulus.

## Deploy ke GitHub Pages

1. Buat repository GitHub bernama **`game-fulpybird`** (publik).
2. Upload `index.html` dan `README.md` ini ke root repository
   (branch `main`).
3. Di repository: **Settings → Pages → Build and deployment →
   Source: Deploy from a branch**, pilih branch `main`, folder `/ (root)`,
   lalu **Save**.
4. Tunggu sebentar, game live di
   `https://<username>.github.io/game-fulpybird/`.
5. Bagikan link itu ke teman; buat room, kirim kode room-nya, main bareng.

Jalan juga dibuka langsung dari file (`index.html` di browser) buat mode
lokal; mode online tetap butuh internet buat broker MQTT publik.

## Struktur

```
game-fulpybird/
├── index.html   # seluruh game (UI, simulasi, online relay MQTT)
└── README.md    # dokumen ini
```
