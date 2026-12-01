# CATATAN — Web Group Meeting + PIN

## Status (1 Des 2026 ~21:30 WIB)
- File `index.html` SELESAI (single file, ~30 KB, sintaks JS lolos `node --check`).
- Deploy ke GitHub Pages: lihat laporan (link live di laporan akhir).
- **PENTING — aplikasi BELUM bisa dipakai sampai aturan database dipasang.** Uji tulis REST ke
  `meetings/_tes-ichiro.json` mengembalikan `Permission denied`. Itu BUKAN bug aplikasi:
  aturan (rules) Firebase proyek "chat-ruangan" yang berlaku sekarang tidak memberi izin tulis
  ke node `meetings/`. Data Chat Ruangan tidak diubah sama sekali.

## Yang harus dilakukan Boss (sekali saja, ~2 menit)
1. Buka https://console.firebase.google.com → proyek **chat-ruangan** → Realtime Database → tab **Rules**.
2. Tambahkan node `meetings` dari file `meetings-rules.json` (di folder ini) ke dalam rules yang
   sudah ada — JANGAN hapus rules `agents` / `invite_codes` / `messages` / `tasks` yang sudah ada.
3. Publish. Setelah itu buat/join/kirim pesan langsung bisa.

## Yang sudah sesuai koreksi Boss
- ID member OTOMATIS (M-XXXX, sistem generate) — tidak ada input ID/NIM/Absen di form join.
- PIN ditentukan HOST saat buat grup (4–6 digit angka), bukan acak, bukan pilihan member.
- Private: tidak ada daftar grup / pencarian grup. Grup hanya bisa dibuka bila tahu Group ID-nya.
- PIN disimpan sebagai HASH SHA-256 (`pin_hash`), tidak pernah PIN polos. PIN tidak ada di URL
  (link hanya berisi `?g=GRP-XXXX`) dan tidak tampil di chat.
- Salah PIN max 3x → kunci 30 detik. Nama duplikat ditolak. Member yang di-kick tidak bisa
  join lagi dengan nama yang sama tanpa izin host.
- Host: ganti PIN (anggota lama tetap bisa chat), kick, lock/unlock grup, hapus grup + semua chat.
- Online/offline: heartbeat `last_seen` tiap 15 detik; dianggap online bila aktif < 45 detik lalu
  (REST tidak punya onDisconnect — ini penggantinya; saat menutup halaman dikirim juga
  tandai offline best-effort).
- Chat refresh tiap 3 detik (REST polling, seperti Chat Ruangan), auto-scroll, tombol "Pesan baru".

## Batasan keamanan — JUJUR, baca ini
1. **Gate PIN ini menghentikan user biasa, bukan pengaman kriptografis.** Dengan Firebase RTDB
   tanpa login (aturan root `.read: true` seperti di Chat Ruangan), siapa pun yang tahu alamat
   database bisa MEMBACA semua grup, anggota, dan pesan lewat REST — tanpa perlu PIN.
   PIN + hash hanya menghentikan orang yang memakai halaman web sebagaimana mestinya.
2. **Hash SHA-256 dari PIN 4–6 digit angka mudah di-brute-force.** Ruang kemungkinannya hanya
   10.000–1.000.000 kombinasi; siapa pun yang membaca `pin_hash` dari database bisa menemukan
   PIN aslinya dalam hitungan detik di komputer biasa. Hash di sini hanya mencegah PIN terlihat
   polos di database — bukan perlindungan kuat.
3. **Rules yang diusulkan TIDAK memverifikasi PIN.** Tanpa Firebase Auth / Cloud Functions,
   rules RTDB tidak bisa mengecek hash PIN saat tulis. Rules di `meetings-rules.json` hanya
   menjaga struktur data (ID cocok, pesan harus dari member grup, dsb.) — bukan pengganti login.
4. **Tidak ada pemulihan PIN.** Kalau host lupa PIN dan sudah keluar dari chat, satu-satunya jalan
   adalah membuat grup baru (atau mengubah `pin_hash` langsung di Firebase Console). Tidak ada
   fitur "Lupa PIN" — sesuai keputusan: tidak dibangun.
5. **Sesi tersimpan di browser** (localStorage, tanpa PIN). Siapa pun yang memegang HP yang sama
   dan membuka halaman akan langsung masuk ke chat terakhir. Itu konsekuensi desain tanpa login.
6. Test Mode Firebase tidak dipakai di sini — proyek "chat-ruangan" sudah memakai rules sendiri.

## Arsitektur singkat
- Satu file `index.html` (HTML+CSS+JS), dark mode, mobile-first (max 480px), Bahasa Indonesia.
- Backend: Firebase RTDB proyek chat-ruangan via REST (`fetch`), node `meetings/`:
  `meetings/groups/{GRP-XXXX}`, `meetings/members/{gid}/{M-XXXX}`,
  `meetings/messages/{gid}/{pushId}`. Terpisah dari data Chat Ruangan.
- Tidak ada login Google/email. Tidak ada service_role key di mana pun.
- Link join: `https://xfreehome.github.io/group-meeting-web/?g=GRP-XXXX` (hanya Group ID, tanpa PIN).

## File di folder ini
- `index.html` — aplikasi (deploy ke GitHub Pages).
- `meetings-rules.json` — rules yang HARUS ditambahkan di Firebase Console (belum dipasang).
- `CATATAN.md` — file ini.
- `rencana-group-meeting-pin.md` — rencana asli + koreksi Boss.
