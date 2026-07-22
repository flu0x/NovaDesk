# NovaDesk — Design Deliverable

Paket desain UI/UX untuk NovaDesk: aplikasi web pengelolaan client, invoice, project, dan tim untuk UMKM, freelancer, dan agensi kreatif.

## Isi Paket

| File | Isi |
|---|---|
| `NovaDesk-01-Analisis-UserFlow-Sitemap.md` | Analisis kebutuhan pengguna, user flow 4 alur utama, sitemap, dan penjelasan keputusan desain |
| `NovaDesk-Prototype.html` | Prototype interaktif — buka langsung di browser, tidak butuh instalasi apa pun |
| `NovaDesk-Cover.svg` | Cover/sampul untuk dokumen atau proposal |
| `NovaDesk-01-Login.png` s/d `NovaDesk-10-Settings.png` | Screenshot tiap halaman, sudah dibingkai rapi |

## Cara Membuka Prototype

1. Unduh `NovaDesk-Prototype.html`.
2. Buka file-nya langsung di browser (klik dua kali, atau drag ke tab browser). Tidak perlu server atau internet.
3. Ikuti alur: **Masuk → Dashboard → Invoice → Buat Invoice → Kirim ke Email**.
4. Klik toggle **Wireframe / Hi-Fi** di kanan atas untuk melihat versi kerangka low-fidelity dari layout yang sama.

Semua 8 modul (Dashboard, Client, Project, Invoice, Calendar, Team, Notification, Settings) bisa diakses lewat sidebar kiri kapan saja — tidak harus lewat alur login dulu.

## Halaman yang Tersedia

1. Login
2. Dashboard
3. Client — daftar + panel detail (drawer)
4. Project — daftar dengan progress
5. Invoice — daftar
6. Invoice — buat baru
7. Invoice — detail & kirim email
8. Calendar
9. Team
10. Notification
11. Settings

## Design System Singkat

| Token | Nilai |
|---|---|
| Primary | `#5B5CEB` |
| Secondary | `#7C3AED` |
| Background | `#F8FAFC` |
| Success | `#22C55E` |
| Danger | `#EF4444` |
| Warning | `#F59E0B` |
| Font | Inter |
| Radius kartu | 12px |
| Referensi gaya | Linear, Notion, Stripe, Slack, Framer |

Rincian lengkap (spacing, komponen, alasan tiap keputusan) ada di `NovaDesk-01-Analisis-UserFlow-Sitemap.md`.

## Status & Langkah Berikutnya

Yang sudah tercakup: desktop UI, design system, wireframe-to-hifi dalam satu prototype, dan alur inti login → invoice terkirim.

Yang belum: versi tablet dan mobile responsive. Ini bisa dikerjakan di tahap berikutnya begitu arah desktop ini disetujui.
