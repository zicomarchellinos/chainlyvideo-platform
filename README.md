# ChainlyVideo

Semua video YouTube dalam ekosistem Chainly: trending, kategori, Live, Shorts, dan channel siapa pun.

- Live: https://zmsg.my.id/chainlyvideo/
- Terhubung ChainlySSO (satu akun semua aplikasi) dan Chainly Super App (37 layanan).
- Tanpa API key: katalog terverifikasi oEmbed + tempel link video YouTube apa pun, diputar lewat embed resmi.
- Dengan YouTube Data API v3 key milik pengguna (diisi di Pengaturan, hanya tersimpan di browser pengguna): search, trending, kategori, live, Shorts, dan channel langsung dari youtube.com.
- Tidak ada API key di repo ini.

## v1.1.0
- PWA installable (manifest, service worker, offline shell, install banner, shortcuts)
- Background play: mini player persisten, Media Session API, mode audio saja, PiP fallback mini player, timer tidur, loop, autoplay berikutnya
- UI/UX gaya Netflix: hero billboard, row carousel kategori, detail modal, dark cinematic
- Catatan jujur: background play terbaik setelah PWA terpasang; iOS Safari bisa menjeda embed YouTube saat layar terkunci. Playback tetap embed resmi YouTube.
