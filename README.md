# Group Meeting — Private + PIN

Web meeting grup private pakai PIN. Satu file `index.html` (HTML+CSS+JS), hosting GitHub Pages, database Firebase Realtime Database (proyek chat-ruangan, node `meetings/`).

- ID member otomatis (M-XXXX), PIN ditentukan host (4–6 digit), PIN disimpan sebagai hash SHA-256.
- Tidak ada pendaftaran terbuka — join hanya dengan Group ID + PIN dari host.
- Fitur host: ganti PIN, kick member, lock grup, hapus grup.

**Sebelum dipakai:** pasang dulu aturan `meetings/` dari `meetings-rules.json` ke Firebase Console
(proyek chat-ruangan → Realtime Database → Rules). Tanpa itu, tulis ke database ditolak
(`Permission denied`). Batasan keamanan selengkapnya: baca `CATATAN.md`.
