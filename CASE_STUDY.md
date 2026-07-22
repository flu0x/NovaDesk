# NovaDesk — Proses Desain
Disusun sebagai tahap awal sebelum masuk ke high-fidelity mockup. Dokumen ini menjawab empat hal: siapa yang pakai, bagaimana mereka bergerak di dalam produk, bagaimana informasi disusun, dan kenapa keputusan visual diambil seperti itu.

---

## 1. Analisis Kebutuhan Pengguna

NovaDesk punya tiga jenis pengguna dengan kebutuhan yang beda, meskipun berbagi satu dashboard. Ini penting karena kalau didesain untuk "pengguna umum", hasilnya biasanya tidak pas untuk siapa pun.

**Pemilik usaha kecil (contoh: pemilik butik online, katering)**
Biasanya paling sedikit waktunya, paling banyak titik cemasnya soal uang. Yang mereka cek pertama kali saat buka aplikasi: *ada uang masuk atau belum, ada yang nunggak atau tidak*. Tidak butuh grafik yang rumit — butuh angka besar yang jelas jawabannya "aman" atau "perlu tindakan".

**Freelancer**
Kerja sendiri, jadi client management dan invoice adalah inti hidupnya. Yang penting buat mereka: kecepatan bikin invoice baru (idealnya di bawah 1 menit) dan status pembayaran yang mudah dipantau tanpa harus buka WhatsApp bolak-balik ke client.

**Agensi kreatif**
Kerja tim, jadi yang penting adalah visibilitas: siapa ngerjain apa, project mana yang mepet deadline, siapa yang online sekarang. Mereka butuh Team dan Project section yang informatif tanpa perlu klik banyak.

**Benang merah dari ketiganya:** target user "tidak semuanya paham teknologi", artinya densitas informasi harus rendah di permukaan (dashboard, list view) dan detail baru muncul saat diklik. Istilah yang dipakai juga harus istilah yang mereka pakai sehari-hari — "Belum Dibayar", bukan "Outstanding AR" — mengingat sebelumnya mereka terbiasa dengan spreadsheet dan WhatsApp, bukan software SaaS.

**Implikasi desain:**
- Dashboard = ringkasan status, bukan laporan analitik.
- Aksi utama (Buat Invoice Baru, Tambah Client) harus selalu satu klik dari mana saja, bukan terkubur di menu.
- Bahasa Indonesia sehari-hari untuk label, bukan istilah SaaS yang kaku.
- Konfirmasi visual yang jelas tiap kali aksi selesai (invoice terkirim, client tersimpan) — karena pengguna datang dari WhatsApp yang selalu punya centang biru sebagai kepastian.

---

## 2. User Flow — Empat Alur Utama

### A. Login → Dashboard
```
Buka aplikasi → Form login (email + password) → Loading singkat →
Dashboard tampil dengan ringkasan hari ini
```
Tidak ada onboarding tour yang memaksa. Karena target user cepat lelah dengan tutorial, dashboard itu sendiri yang mengajarkan lewat label yang jelas dan empty state yang mengarahkan aksi berikutnya.

### B. Mengelola Client
```
Dashboard → Sidebar "Client" → Lihat daftar client →
  ├─ Cari client (search bar, realtime filter)
  ├─ Klik client → Detail muncul di panel kanan (bukan pindah halaman)
  └─ "+ Tambah Client" → Form slide-in dari kanan → Simpan → Kembali ke list, client baru muncul di atas
```
Keputusan penting: pakai **panel/drawer**, bukan pindah halaman penuh, supaya pengguna tidak kehilangan konteks daftar client saat mengedit satu orang.

### C. Project
```
Dashboard atau Sidebar "Project" → Lihat daftar project (card dengan progress bar) →
Klik project → Detail: status, deadline, anggota tim, budget, progress
```
Progress ditampilkan sebagai bar visual, bukan cuma angka persen — supaya pemilik bisnis yang awam teknologi bisa langsung "membaca" seberapa jauh tanpa berhitung.

### D. Invoice — Alur Inti yang Diminta Client
```
Dashboard → Sidebar "Invoice" → Klik "+ Buat Invoice"
  → Pilih client (dropdown dari client yang sudah ada)
  → Isi item pekerjaan + harga (baris bisa ditambah)
  → Sistem hitung total otomatis
  → Simpan sebagai draft ATAU langsung lanjut
  → Halaman Detail Invoice muncul → tombol "Kirim ke Email" & "Download PDF"
  → Klik "Kirim ke Email" → konfirmasi singkat → status berubah jadi "Pending" → notifikasi muncul di lonceng
```
Ini alur yang paling sering dipakai harian, jadi jumlah klik sengaja ditekan ke minimum: dari dashboard ke invoice terkirim idealnya 4 klik.

---

## 3. Sitemap

```
NovaDesk
├── Login
├── Dashboard
├── Client
│   ├── Daftar Client
│   └── Detail Client (drawer)
├── Project
│   ├── Daftar Project
│   └── Detail Project
├── Invoice
│   ├── Daftar Invoice
│   ├── Buat Invoice Baru
│   └── Detail Invoice
├── Calendar
├── Team
├── Notification
└── Settings
    ├── Profile
    ├── Company
    ├── Billing
    ├── Security
    └── Notification Preference
```

Sidebar kiri bersifat tetap (persistent) di semua halaman setelah login — pola yang sama dipakai Linear dan Notion — supaya pengguna selalu tahu "saya di mana" tanpa harus breadcrumb.

---

## 4. Ringkasan Keputusan Desain

**Kenapa sidebar kiri, bukan top nav?**
Karena ada 8 modul utama. Top nav akan penuh atau butuh dropdown tersembunyi, sedangkan sidebar bisa menampung semua dengan ikon + label yang selalu terlihat — penting untuk user yang "tidak semuanya paham teknologi" dan tidak suka menebak-nebak menu.

**Kenapa banyak white space?**
Selain permintaan brief, ini juga fungsional: user datang dari spreadsheet yang padat dan WhatsApp yang linear. White space membantu mata langsung menemukan angka penting (pendapatan, invoice jatuh tempo) tanpa harus menyaring noise visual.

**Kenapa warna status (hijau/merah/kuning) dipakai konsisten di semua modul?**
Paid selalu hijau, Overdue selalu merah, di mana pun munculnya — dashboard, invoice list, atau notifikasi. Konsistensi warna status membangun "bahasa visual" yang bisa dibaca sekilas, cocok untuk pemilik bisnis yang scan aplikasi sambil buru-buru.

**Kenapa drawer/panel untuk edit, bukan halaman baru?**
Mengurangi rasa "berpindah tempat" yang bikin user awam mudah tersesat. Drawer juga secara implisit bilang "ini masih bagian dari list yang sama", bukan tugas terpisah.

**Kenapa toggle Wireframe ↔ Hi-Fi ada di prototype?**
Ini bagian dari cara kami bekerja: keputusan struktur (tata letak, hierarki informasi) divalidasi dulu sebelum warna dan detail visual ditambahkan. Toggle ini di prototype yang dikirim supaya Anda bisa melihat langsung bagaimana satu layout yang sama bertransformasi dari kerangka ke tampilan akhir, bukan cuma membaca klaim di dokumen ini.
