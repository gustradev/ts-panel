# ts-panel

Panel open source untuk mengelola arsitektur Cloudflare Tunnel secara aman, terstruktur, dan siap kolaborasi komunitas.

Proyek ini berfokus pada deployment panel administrasi terisolasi (contoh: aaPanel/Hestia/CyberPanel) dengan prinsip utama:
- satu service = satu tunnel,
- akses panel dilindungi Cloudflare Access,
- minim risiko gangguan ke tunnel produksi yang sudah aktif.

## Visi
Membangun panel tunnel management yang sederhana, aman, dan transparan untuk kebutuhan operasional server komunitas dan infrastruktur desa digital.

## Status Proyek
Saat ini fase perencanaan teknis awal (masterplan) sudah tersedia di [masterplan.txt](masterplan.txt).

## Fitur yang Ditargetkan
- Isolasi tunnel per service.
- Integrasi hostname panel khusus (mis. `panel.desagulingan.online`).
- Integrasi Cloudflare Access (identity-gated).
- Standar operasional service `cloudflared-panel.service` via systemd.
- Validasi pasca-deploy dan rollback plan yang jelas.

## Arsitektur Ringkas
- Tunnel: `prod-service-panel`
- Hostname: `panel.desagulingan.online`
- Upstream contoh: `http://127.0.0.1:7800`
- Unit service: `cloudflared-panel.service`
- Config tunnel terpisah dan kredensial tidak boleh di-commit ke repository.

## Keamanan (Wajib)
- Wajib aktifkan Cloudflare Access untuk hostname panel.
- Dilarang expose panel langsung ke public IP.
- Batasi akun admin dengan allowlist.
- Aktifkan 2FA panel jika tersedia.
- Simpan audit login dan backup konfigurasi panel.

## Struktur Repository
```
.
├── masterplan.txt
├── README.md
└── LICENSE
```

## Cara Kontribusi
Kontribusi sangat terbuka untuk komunitas.

1. Fork repository ini.
2. Buat branch fitur/perbaikan baru.
3. Lakukan perubahan dan dokumentasi seperlunya.
4. Buat pull request dengan deskripsi yang jelas.

Panduan commit singkat:
- `feat:` fitur baru
- `fix:` bug fix
- `docs:` dokumentasi
- `chore:` pekerjaan non-fungsional

## Roadmap Awal
- Menyusun implementasi config cloudflared yang production-ready.
- Menambahkan template unit systemd.
- Menambahkan checklist verifikasi dan runbook rollback.
- Menyiapkan dokumentasi operasional untuk multi-service.

## Credit
Dibuat dengan bangga untuk komunitas oleh:
- gustradev
- Ida Bagus Wisnu Suputra

## Lisensi
Proyek ini menggunakan lisensi MIT. Lihat file [LICENSE](LICENSE) untuk detail lengkap.
