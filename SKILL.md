---
name: create-avatar
description: Membuat avatar host/narator siap pakai dari foto atau gambar pengguna, lengkap dengan permintaan upload gambar interaktif di paling awal sesi, panduan rekomendasi kualitas gambar, pembuatan 4 varian ekspresi lip-sync (idle, bicara sedang, bicara lebar, berkedip), serta komponen React/Remotion TSX atau aset siap pakai untuk video narasi. Gunakan setiap kali pengguna memanggil create-avatar, "create avatar", meminta membuat avatar host/narator dari foto, ingin mengubah gambar menjadi komponen TSX karakter, atau menyiapkan sprite ekspresi berbicara.
---
# Create Avatar

Skill ini membantu mengubah foto atau ilustrasi pengguna menjadi avatar host/narator siap pakai, mulai dari pengumpulan gambar yang ideal di paling awal sesi, pembuatan 4 varian ekspresi lip-sync yang konsisten secara visual, hingga pembuatan komponen React/Remotion TSX atau paket aset untuk video narasi.

## When to Use

- Pengguna memanggil `create-avatar` atau "create avatar" (dengan atau tanpa melampirkan gambar).
- Pengguna meminta mengubah foto atau ilustrasi menjadi karakter host atau narator video.
- Pengguna ingin membuat komponen `.tsx` (React/Next.js/Remotion) dari sebuah gambar avatar.
- Pengguna membutuhkan paket sprite ekspresi berbicara (lip-sync + kedipan mata) dari satu gambar referensi agar siap dipakai di alur `vidio-narasi`.

## Steps

### 1. Perintah Paling Awal Sesi: Minta Upload Gambar Interaktif + Panduan Rekomendasi

Di **paling awal sesi**, segera periksa apakah pengguna sudah melampirkan gambar referensi di pesan saat ini.

- **Jika BELUM ada gambar yang dilampirkan:** jangan langsung membuat avatar acak atau menebak tampilan karakter. Segera sampaikan **panduan rekomendasi gambar** secara ringkas dan jelas, lalu minta pengguna mengunggah gambar terlebih dahulu:

  **Panduan rekomendasi gambar agar hasil avatar maksimal:**

  - **Sudut wajah:** menghadap lurus ke depan (frontal), kepala tegak dan tidak terlalu miring.
  - **Komposisi framing:** kepala hingga bahu atau dada bagian atas (close-up/medium close-up), wajah berada di tengah.
  - **Ekspresi awal:** netral atau senyum ringan dengan mulut tertutup agar perubahan ekspresi berbicara (`lip-sync`) terlihat natural.
  - **Pencahayaan:** terang merata pada wajah tanpa bayangan keras, silau berlebih, atau *backlight* gelap.
  - **Fokus & kualitas:** tajam/tidak buram, resolusi minimal 512x512 px (disarankan 1024x1024 px ke atas).
  - **Kebersihan visual:** latar belakang rapi atau kontras dengan subjek, tanpa masker, tangan, teks, atau objek yang menutupi area mata dan mulut.
  - **Aksesori:** jika berkacamata, hindari pantulan cahaya terlalu kuat di lensa; jika ingin mempertahankan ciri khas (tali kacamata, seragam, warna pakaian), pastikan terlihat jelas di frame.

  Setelah menampilkan panduan di atas, panggil `ask_question` (maksimal 2 pertanyaan singkat, tanpa opsi "Other"/"Lainnya") untuk mengonfirmasi kesiapan unggah gambar dan preferensi gaya awal, atau persilakan pengguna langsung melampirkan gambarnya di balasan berikutnya.

- **Jika SUDAH ada gambar yang dilampirkan:** langsung inspeksi gambar tersebut dan lanjutkan ke Langkah 2.

### 2. Intake Konfigurasi Avatar (Interaktif dengan `ask_question`)

Setelah gambar diterima, gunakan `ask_question` (maksimal 3 pertanyaan, 2 sampai 5 opsi per pertanyaan, tanpa opsi "Other"/"Lainnya") untuk mengunci spesifikasi berikut (lewati pertanyaan yang sudah jelas disebutkan pengguna):

1. **Gaya visual avatar:**
   - `Pertahankan gaya gambar asli (siap pakai)`
   - `Ilustrasi semi-realistis modern + bingkai lingkaran HUD teknologi`
   - `3D stylized / karakter animasi lembut`
   - `Flat-vector minimalis bersih`

2. **Paket output yang diinginkan:**
   - `Paket lengkap: 4 sprite ekspresi lip-sync + komponen TSX`
   - `4 sprite ekspresi lip-sync saja (idle, bicara sedang, bicara lebar, kedip)`
   - `Komponen TSX saja (React / Remotion)`
   - `Restyle avatar dasar saja (1 gambar utama)`

3. **Kebutuhan animasi host:**
   - `Lip-sync aktif + kedipan mata + pantul mengikuti ritme suara`
   - `Lip-sync aktif + siap gerak lompat kiri-kanan menunjuk objek`
   - `Avatar statis dengan bingkai HUD berputar halus`

### 3. Pembuatan Avatar Dasar & 4 Sprite Ekspresi Terkunci Pixel

- **Jika pengguna memilih restyle:** buat 1 gambar avatar dasar (`aspect_ratio: "1:1"`) dengan `image_gen:generate_image` menggunakan foto unggahan sebagai `image_references`. Pertahankan kemiripan wajah, gaya rambut, warna kulit, pakaian, dan ciri khas pengguna.
- **Jika pengguna memilih mempertahankan gambar asli:** gunakan gambar unggahan tersebut sebagai referensi utama (`idle`).
- **Untuk paket ekspresi lip-sync:** buat **3 varian edit presisi** dengan `image_gen:generate_image` (`aspect_ratio: "1:1"`) yang mengacu pada gambar avatar dasar di `image_references`. Tegaskan di prompt agar wajah, rambut, pakaian, aksesori, latar belakang, simbol, pencahayaan, dan framing **tidak berubah sama sekali**:
  - `talk_mid`: ubah hanya ekspresi mulut menjadi terbuka sedang seolah sedang berbicara normal (gigi atas sedikit terlihat), alis sedikit terangkat ramah.
  - `talk_wide`: ubah hanya ekspresi menjadi berbicara bersemangat (mulut terbuka lebih lebar membentuk vokal tegas), alis lebih aktif.
  - `blink`: ubah hanya kelopak mata menjadi tertutup natural saat berkedip, mulut tetap tersenyum tertutup tenang.
- Periksa seluruh hasil sprite secara visual: jika latar, pakaian, atau posisi kepala bergeser terlalu jauh dari referensi `idle`, regenerasi varian yang melenceng agar transisi *lip-sync* tetap mulus.

### 4. Pembuatan Komponen TSX (Jika Diminta)

Jika paket output menyertakan komponen TSX:

- Buat file `<NamaAvatar>HostCharacter.tsx` di `artifacts/file_generation/ttl=63d/output/` menggunakan `write_to_file`.
- Pastikan komponen menggunakan React + TypeScript murni tanpa dependensi eksternal selain React sehingga langsung kompatibel dengan **Remotion**, **React**, dan **Next.js**.
- Gunakan `useId()` untuk men-scope semua ID gradient/clipPath/filter SVG agar aman saat dipakai lebih dari satu instance di layar.
- Sediakan prop fleksibel yang mudah diikat ke audio dan ritme scene:
  - `size?: number`
  - `frame?: number`
  - `fps?: number`
  - `talking?: boolean`
  - `mouthOpen?: number`
  - `expression?: 'neutral' | 'happy' | 'curious' | 'focused'`
  - `showHud?: boolean`
  - `enableIdleMotion?: boolean`
  - `className?: string`
  - `style?: React.CSSProperties`

### 5. Verifikasi & Penyajian Hasil

- Tampilkan file `.tsx` menggunakan `google:show_file` (tanpa menebak `file_type`).
- Tampilkan gambar avatar utama dan varian ekspresi lip-sync secara inline dengan format markdown gambar yang memakai nama file persis dari respons generator gambar.
- Sertakan catatan singkat cara pakai (misalnya ambang energi suara RMS untuk memicu `idle` / `talk_mid` / `talk_wide` serta pola kedipan mata natural sekitar tiap 3.5 detik) dan tawarkan integrasi langsung ke skill `vidio-narasi` bila pengguna ingin memakainya sebagai narator video.

## Gotchas

- Jangan pernah langsung membuat avatar fiktif saat pengguna memanggil skill tanpa mengunggah gambar. Selalu mulai dengan panduan rekomendasi gambar dan permintaan upload interaktif di awal sesi.
- Jangan mengubah atau membalik teks/simbol di dalam bingkai HUD (seperti kode biner atau ikon) dengan mirror horizontal saat memposisikan avatar di sisi kiri atau kanan; gunakan kemiringan (*tilt*) dan penunjuk arah (*pointer chevron*) agar simbol tetap terbaca normal.
- Selalu jaga konsistensi `image_references` ke satu gambar avatar dasar yang sama untuk seluruh varian ekspresi agar *lip-sync* tidak berkedip atau berubah karakter.
- Jangan menumpuk opsi `"Other"` atau `"Lainnya"` pada `ask_question` karena kolom isian bebas sudah tersedia otomatis.
- Pastikan tidak ada path internal sandbox yang bocor ke respons pengguna.
