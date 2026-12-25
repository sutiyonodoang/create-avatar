# Create Avatar — Agent Skill

Skill untuk membuat **avatar host/narator siap pakai** dari foto atau ilustrasi pengguna, lengkap dengan permintaan upload gambar interaktif di awal sesi, panduan rekomendasi kualitas gambar, pembuatan **4 varian ekspresi *lip-sync*** (`idle`, `talk_mid`, `talk_wide`, `blink`), serta komponen **React/Remotion `.tsx`** murni tanpa dependensi eksternal.

## Struktur Repositori

```text
create-avatar-skill/
├── README.md      # Ringkasan & panduan cepat
├── LICENSE        # Lisensi MIT
├── .gitignore     # Daftar file yang diabaikan Git
└── SKILL.md       # Definisi & instruksi utama skill create-avatar
```

## Fitur Utama

1. **Upload Gambar Interaktif + Panduan Kualitas**: Meminta gambar frontal, pencahayaan merata, ekspresi netral tertutup, dan resolusi minimal 512×512 px di awal sesi.
2. **Intake Konfigurasi**: Pilihan gaya visual (asli, semi-realistis HUD, 3D stylized, flat-vector), paket output (sprite + TSX, sprite saja, TSX saja, restyle dasar), dan mode animasi host.
3. **4 Sprite Ekspresi Lip-Sync Konsisten**:
   - `idle.jpg` — energi suara RMS `< 0.15` (diam / jeda)
   - `talk_mid.jpg` — energi suara RMS `0.15` – `0.45` (bicara normal)
   - `talk_wide.jpg` — energi suara RMS `>= 0.46` (vokal terbuka / intonasi kuat)
   - `blink.jpg` — kedipan mata natural ~0,13 detik setiap ~3,5 detik
4. **Komponen TSX Siap Pakai**: Kompatibel dengan React, Next.js, dan Remotion (`useId()` untuk *scoping* SVG ID).

## Cara Instalasi & Penggunaan

1. Unggah folder yang berisi `SKILL.md` ke **Skills Manager** pada platform agen AI Anda.
2. Ketik `@create-avatar` atau `"create avatar"` di chat, lalu ikuti panduan unggah gambar dan pilihan konfigurasi.
3. Avatar yang sudah jadi siap langsung dipadukan dengan skill [**`vidio-narasi`**](https://github.com/sutiyonodoang/gemini-vidio-narasi-skill).

## Lisensi

Dirilis di bawah lisensi **MIT** (lihat `LICENSE`).
