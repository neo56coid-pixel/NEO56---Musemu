# NEO56-Musedub

Aplikasi Android & Windows untuk mengelola banyak akun Muse (muse.ai) dalam satu aplikasi — 50 slot login terpisah, tidak saling timpa.

![Jumlah download](https://img.shields.io/github/downloads/neo56coid-pixel/NEO56---Musemu/total)

## Fitur
- 50 slot akun, tiap akun proses & sesi login sendiri
- Tambah / ubah nama / hapus akun, grup + pin Favorit, pindah akun cepat
- **Proxy per akun (v1.3)**: Tanpa Proxy / HTTP / SOCKS5 + username/password, Uji Proxy menampilkan IP keluar
- **Monitor sisa token (v1.6)**: bar + persen di kartu akun, peringatan bila hampir habis
- Cadangan & pulihkan, impor proxy massal, kunci aplikasi PIN/sidik jari
- **Tab Network (v1.7)**: papan pantau + pengatur tim koordinator-anggota untuk Muse Network resmi — status koneksi per anggota, panduan Undang Anggota, catatan tugas/progres, teks perintah siap tempel
- **Upload config VPN WireGuard `.conf` (v1.11)**: tiap akun bisa punya config VPN sendiri-sendiri dan aktif bersamaan, atau satu config dipasang ke akun terpilih / semua akun (berbagi satu koneksi, IP keluar sama). VPN hanya untuk akun yang dipilih — tidak mengubah koneksi seluruh HP, bukan VPN sistem Android. Tes Koneksi menampilkan IP keluar, negara/kota, dan latensi; tunnel gagal tidak bocor ke IP asli (fail-closed). Config tersimpan terenkripsi (Android Keystore) hanya di HP pengguna, private key tidak ditampilkan. Config disediakan pengguna dari penyedia VPN-nya. Cadangan yang diekspor ikut membawa config VPN dan berisi private key — simpan aman, jangan dibagikan.
- **Mesin VPN di dalam aplikasi (v1.11)**: tunnel WireGuard berjalan in-process (wireguard-go + netstack), memperbaiki crash mesin terpisah di sebagian HP pada v1.8; pengguna v1.8 ditawari v1.11 lewat update dari dalam aplikasi.
- **Update dari dalam aplikasi**: cek otomatis saat dibuka + tombol **Cek Update** di Atur; APK versi Android baru diunduh dari GitHub, diverifikasi ukuran + SHA-256, lalu installer Android dibuka untuk konfirmasi
- 4 tema: Terang, Redup, Gelap, Biru Kalem
- Upload file, unduhan ke folder Downloads, kamera & mikrofon untuk voice
- Jaga slot tetap hidup di latar belakang
- Tanpa Broadcast, tanpa server, tanpa pelacak — semua tersimpan hanya di HP

## Unduh
APK terbaru (v1.11): https://github.com/neo56coid-pixel/NEO56---Musemu/releases/download/v1.11/NEO56-Musedub.apk
Versi lain ada di halaman **Releases**. Syarat: Android 9 ke atas. Ukuran APK sekitar 19 MB karena mesin tunnel VPN ikut dibundel.
Pasang: unduh APK → buka dari Files → izinkan "install dari sumber tidak dikenal" bila diminta → Install → + Tambah Akun → Simpan & Login.

## Windows (1.1.1)
- 50 slot akun Muse, sesi login terpisah per slot, sidebar akun bisa ditutup agar layar Muse lebih lebar
- **Proxy per akun** HTTP/SOCKS5 + Uji Proxy
- **Upload config VPN WireGuard `.conf`**: tiap akun bisa punya config VPN sendiri-sendiri dan aktif bersamaan, atau satu config dipasang ke akun terpilih / semua akun (berbagi satu koneksi, IP keluar sama). VPN hanya untuk akun yang dipilih, tidak mengubah koneksi seluruh PC, tidak perlu Administrator. Tes Koneksi menampilkan IP keluar, negara/kota, dan latensi. Config tersimpan terenkripsi (DPAPI) hanya di PC pengguna.
- **Update dari dalam aplikasi**: cek versi Windows terbaru di GitHub saat dibuka + tombol **Cek Update** di Pengaturan; installer versi baru diunduh dari dalam aplikasi dan diverifikasi ukuran + SHA-256 sebelum dibuka.
- **Perbaikan 1.1.1**: negara/kota IP keluar kini muncul di Tes Koneksi dan daftar config (rantai beberapa penyedia geo cadangan lewat tunnel yang sama).
- 4 tema: Terang, Redup, Gelap, Biru Kalem. Tanpa Broadcast.

Unduh installer Windows 1.1.1: https://github.com/neo56coid-pixel/NEO56---Musemu/releases/download/windows-v1.1.1/NEO56-Musedub-Windows-1.1.1-Setup.exe
Syarat: Windows 10/11 64-bit. Installer belum ditandatangani digital; bila SmartScreen muncul: More info > Run anyway. Config VPN disediakan pengguna dari penyedia VPN yang memberi file WireGuard `.conf`.

## Catatan
Aplikasi pihak ketiga, bukan aplikasi resmi Meta/Muse. Muse Network adalah fitur resmi Meta; percakapan antar Muse terjadi di Muse resmi, aplikasi ini hanya papan pantau + pengatur tim.
