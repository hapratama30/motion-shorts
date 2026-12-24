---
name: cartoon-2d-dunia-3d-video
description: >-
  Panduan terstruktur untuk membuat video Shorts/Reels storytelling (tema bebas) bergaya
  karakter yang dikustomisasi/dipilih ulang tiap video (2D kepala bulat, stickman/referensi
  gambar, rig Remotion/Three.js, atau gaya bebas) di dalam dunia 3D stylized: kamera sinematik
  terus bergerak, ekspresi wajah ganti-ganti, efek VFX, voice over naratif ekspresif,
  caption 1–2 kata di tengah layar, storyboard gabungan, dan rendering MP4 berkualitas tinggi.
  Gunakan skill ini setiap kali user meminta video animasi gaya "kartun 2D di dunia 3D",
  video cerita sejarah/fakta/cara kerja sesuatu dengan karakter kartun, atau menyebut
  gaya video seperti referensi Shorts ini. Diperluas untuk integrasi Antigravity IDE dan
  Remotion (D:\motion) dengan gerbang wajib konfirmasi ganti karakter tiap video baru
  serta gerbang review pra-render sebelum render final.
---

# Cartoon 2D in 3D World — Story Video Workflow (Antigravity IDE + Remotion)

Jalankan alur kerja **5 tahap berurutan** di bawah ini secara *to the point* dan terukur.
**ATURAN WAJIB:**
- Setiap tahap **HARUS dikonfirmasi dan disetujui user** sebelum lanjut ke tahap berikutnya. Jangan pernah melompat ke render sebelum user menyetujui *storyboard* dan hasil **Review Pra-Render**.
- **Wajib Konfirmasi Ganti Karakter Tiap Video Baru:** Setiap kali memulai video/episode baru, agent **dilarang** langsung memakai ulang karakter, gaya, anatomi, kostum, aksesori, atau cast dari episode sebelumnya. Agent harus menampilkan *Character Reset Gate* dan meminta konfirmasi eksplisit user (**ganti karakter baru**, **modifikasi karakter**, atau **pakai ulang karakter lama**).
- **Kompatibilitas Antigravity IDE & Remotion (`D:\motion`):** Mendukung dua jalur eksekusi yang berbagi kontrak data yang sama (`timeline.json`, `cues.json`, `shots.json`, `storyboard.png`):
  - **Jalur A — Remotion (`D:\motion`):** Komposisi TSX/React + WebGL/Three.js di dalam `src/episodes/<Episode>/` atau folder fitur proyek, *preview* di Remotion Studio, lalu `npx remotion still` & `npx remotion render`.
  - **Jalur B — Headless Three.js + Puppeteer (`@resvg/resvg-js`):** Sesuai spesifikasi teknis asli untuk *bake* SVG/PNG dan *pipe* ke FFmpeg.

---

## Gerbang 0: Konfirmasi Ganti Karakter & Mode Eksekusi (Wajib Sebelum Tahap 1/2)

Sebelum mengunci konsep video baru, tampilkan blok konfirmasi singkat:
- **Status Cast:** `PENDING_CONFIRMATION` (tidak mewarisi karakter video sebelumnya secara otomatis).
- **Konfirmasi Karakter:** Baru (dari gambar/prompt/referensi baru), Modifikasi (ubah aksesori/warna/ekspresi), atau Ulang (hanya jika user menyetujui).
- **Opsi Karakter Terpilih:** `Opsi A` (Kepala Bulat 2D), `Opsi B` (Referensi Gambar / Komik Stick), `Opsi C` (Rig / Komposisi Proyek Remotion/Three.js), atau `Opsi D` (Bebas / Custom).
- **Target Engine di `D:\motion`:** `Remotion` (default untuk proyek aktif), `Three.js + Puppeteer`, atau `Hybrid (Remotion + aset .glb/.png dari Three.js/MCP)`.
- **Mode Render:** `Fast Draft` (validasi cepat) atau `Full Polish` (kualitas penuh).
- **Aturan Visual Repo:** Patuhi `AGENT_RULES.md`, `remotion.config.ts`, *safezone* `9:16`, serta preferensi warna proyek (hindari ungu/pink bila tidak diminta eksplisit).

---

## Tahap 1: Ide Konten (Singkat & Terukur)
Jika user belum menyebutkan detail dasar, tanyakan **hanya hal penting** secara ringkas (maksimal 4 poin):
1. **Topik & cerita utama** video (mis. kisah sejarah, fakta unik, "bagaimana X bekerja", kejadian lucu)
2. **Rasio video** (`9:16` Vertikal untuk Reels/TikTok/Shorts — default — atau `16:9` Landscape)
3. **Target durasi** (mis. `45 detik`, `60 detik`, atau `90 detik`)
4. **Tokoh utama, pilihan opsi karakter (A/B/C/D), konfirmasi ganti karakter & gaya bahasa** (mis. Tukang bangunan polos vs saingan sombong, Astronot baru, Prajurit, atau cast referensi gambar; narator santai/lucu/dramatis)

Setelah user menjawab, konfirmasi ringkasan konsep dalam 2–3 baris (tokoh terkonfirmasi, dunia/latar 3D, alur cerita + *punchline*) dan minta persetujuan untuk lanjut ke **Tahap 2**.

---

## Tahap 2: Naskah Konten
Susun naskah **bercerita** (narator orang ketiga) yang padat dan ber-retensi tinggi, siap dibacakan.
- **Pola cerita:** pembuka langsung masuk konflik/keanehan dalam 1 kalimat → tokoh punya masalah/tujuan → percobaan & rintangan (eskalasi) → twist/hasil tak terduga → penutup singkat yang lucu atau "nendang". Kalimat pendek, kata kerja aktif, banyak detail visual yang bisa langsung digambarkan.
- **Format Tampilan Wajib Clean:** Tampilkan **teks narasi saja secara bersih** (mengalir per kalimat/paragraf) **tanpa** label adegan (`Adegan 1`, `Scene 1`), tanpa label struktur (`Hook:`, `Isi:`, `CTA:`), dan tanpa catatan visual.
- Pembagian alur visual, shot kamera, dan penempatan adegan cukup diatur di belakang layar untuk tahap *storyboard*.

Tampilkan teks narasi bersih tersebut dan **minta persetujuan user** sebelum masuk ke **Tahap 3**.

---

## Tahap 3: Naskah ke Voice Over
1. Sajikan naskah siap-suara dengan memisahkan **arahan ekspresi** dan **teks bersih yang akan dibacakan** agar `[tag]` tidak ikut terbaca oleh mesin TTS (Google AI Studio / ElevenLabs):
   - Tampilkan **arahan nada/ekspresi** per bagian secara ringkas di luar blok teks (mis. *Baris 1: penasaran & cepat; Baris 2: menahan tawa; Baris 3: dramatis pelan; dst.*). Gaya narator: bercerita, tempo cepat, jeda dramatis sebelum *punchline*.
   - Sajikan **teks Voice Over bersih (tanpa `[tag]` di dalam kalimat)** di dalam **code block (`text ...`)** sehingga muncul tombol **Copy** sekali klik (user tinggal klik Copy lalu tempel langsung ke Google AI Studio / ElevenLabs tanpa perlu seleksi manual dan tanpa tag terbaca).
2. Tawarkan **3 opsi pembuatan Voice Over**:
   - **Sistem (`msedge-tts`):** Gratis, otomatis, dilengkapi *word-boundary* presisi.
   - **Google AI Studio (`gemini-2.5-flash-preview-tts`):** Suara natural & ekspresif.
   - **ElevenLabs:** Suara ultra-natural.
   - **Jika user memilih Google AI Studio atau ElevenLabs (Buat Semudah Kirim Chat):**
     - **Langsung buatkan file `.env`** di folder proyek dengan template siap isi (`GEMINI_API_KEY=TEMPEL_DISINI` atau `ELEVENLABS_API_KEY=TEMPEL_DISINI` + `ELEVENLABS_VOICE_ID=TEMPEL_DISINI`).
     - **Langsung berikan link file `.env` yang bisa diklik** di chat agar terbuka otomatis di editor Antigravity (`[.env](file:///.../proyek/.env)`), lalu beri instruksi super singkat: *"Klik file `.env` di atas untuk menempelkan API Key lalu tekan `Ctrl+S`, **atau** cukup kirim API Key-nya langsung di chat ini nanti saya yang masukkan."*
     - Sertakan 1 baris cara ambil API Key: Google AI Studio (`aistudio.google.com` → **Get API Key**) / ElevenLabs (`elevenlabs.io` → **Profile → API Key**). *(User juga boleh langsung kirim file `.wav/.mp3` jika sudah generate manual).*
3. Setelah user memilih dan audio selesai dibuat:
   - Untuk video *short-form* ber-retensi tinggi, rapikan jeda kosong (`silenceremove`) dan percepat tempo bila perlu (`atempo=1.15–1.25`) tanpa mengubah *pitch*.
   - Ekstrak `timeline.json` (durasi, *30fps RMS envelope* untuk *lip-sync*, dan *word timestamps* untuk *auto-caption* & pemicu animasi/kamera per kata).
   - **Minta persetujuan user** atas hasil voice over sebelum masuk ke **Tahap 4**.

---

## Tahap 4: Still Frame Storyboard (Gabungan) & Gerbang Review Pra-Render
1. Bangun proyek renderer 3D berbasis **Three.js (WebGL)** yang dijalankan di **Chrome headless (Puppeteer)** mengikuti **Standar Visual & Teknis** di bawah — **atau** sinkronkan ke komposisi **Remotion** di `D:\motion` dengan `shots.json` + `timeline.json` yang sama:
   - Dunia 3D dibangun dari *primitive*/geometri prosedural (atau model `.glb` bebas lisensi bila tersedia) dengan material stylized.
   - Karakter 2D digambar sebagai **SVG** (dirender ke tekstur PNG via `@resvg/resvg-js`) lalu dipasang sebagai *plane/billboard* di dalam scene 3D (atau komponen `<img>`/SVG billboard di Remotion sesuai opsi karakter yang dipilih).
   - Setiap adegan = daftar *shot* (posisi kamera, target, lensa, aksi karakter, ekspresi, VFX) yang di-*sync* ke `timeline.json`.
2. Ekspor 1 *still frame* representatif per adegan/shot penting (termasuk frame pembuka *hook*, momen twist, dan *punchline*) lalu **gabungkan menjadi 1 gambar storyboard** (`storyboard.png`) menggunakan FFmpeg `hstack`/`vstack` (atau `tile`) agar user bisa mengecek semua adegan sekaligus tanpa membuka file terpisah.
3. **Checklist Review Pra-Render (Wajib Lulus Sebelum Tahap 5):**
   - **Visual & Cast:** `storyboard.png` sesuai opsi & konfirmasi karakter di Gerbang 0 (tidak nyangkut dari video lama), proporsi & *safezone* `9:16` aman.
   - **Audio & Sinkronisasi:** durasi `timeline.json` cocok dengan panjang komposisi Remotion/scene, *word timestamps* tidak merangkum/menggeser frasa penting.
   - **Kode & Build:** *typecheck* / `tsc --noEmit` lulus, *asset* & font `.ttf` ter-load tanpa *broken path*.
   - **Dry-Run Render:** uji *still* kritis (`remotion still`) atau *preview* segmen pendek (mis. 5–10 detik) sebelum render penuh.
4. Periksa `storyboard.png` secara visual, kirimkan ke user, dan **minta persetujuan** (atau lakukan revisi jika ada catatan) sebelum masuk ke **Tahap 5**.

---

## Tahap 5: Render Video Final
1. Render seluruh frame secara **deterministik** (waktu dikendalikan manual: `t = frame / 30`, tanpa `requestAnimationFrame`/`Date.now()`/`Math.random()` tanpa *seed*) lalu *pipe* PNG/raw RGBA langsung ke FFmpeg (`libx264`, `yuv420p`, `30 fps`, `crf 16–18`, `aac 192k`, `+faststart`). Gunakan `preserveDrawingBuffer: true` dan tunggu semua tekstur/font selesai dimuat sebelum frame pertama.
   - Jika memakai **Remotion** di `D:\motion`, gunakan *concurrency* yang aman untuk memori/disk (mis. turunkan dari 6x bila Chrome kehabisan memori/disk) dan pastikan output mengarah ke folder episode yang benar.
2. Verifikasi output `.mp4` menggunakan `ffprobe` (resolusi, fps, durasi, stream audio/video) dan cek beberapa frame acak secara visual (tidak ada frame hitam/tekstur hilang).
3. Berikan tautan file `.mp4` final kepada user.

---

## Standar Visual, Animasi & Teknis (Wajib Rapi)

### 1. Karakter (Multi-Opsi — Wajib Dipilih & Dikonfirmasi Tiap Video)
Pilih salah satu opsi di bawah pada **Gerbang 0 / Tahap 1** (atau sesuaikan dengan referensi user; **jangan mengunci satu gaya secara permanen**):
- **Opsi A — Kepala Bulat 2D (Preset Asli):** Kepala **bulat/oval putih besar** (`#FFFFFF`, sedikit *shading* abu tipis di bawah) dengan *outline* gelap tipis rata (`#1A1A1A`, `4–6px`). Badan **bentuk kacang/kapsul** berwarna solid sesuai peran (merah, kuning, biru, ungu, hijau) dengan detail pakaian sederhana (kancing, *badge*, tali overall, rompi, baju zirah bertitik). **Tangan & kaki berupa garis hitam tipis** (*stick limbs*) dengan ujung membulat, kaki menapak di lantai.
- **Opsi B — Referensi Gambar / Komik Stick:** Mengikuti karakter pada gambar referensi yang diunggah (mis. penjual celemek, pembeli keranjang, warga, juru parkir, pemotor, kasir) dengan proporsi, aksesori, & ekspresi sesuai cerita.
- **Opsi C — Rig / Komposisi Proyek (`D:\motion`):** Memakai karakter, *rig*, atau *layer* SVG/Three.js/Remotion yang sudah disiapkan untuk episode tertentu.
- **Opsi D — Bebas / Custom:** Mengikuti deskripsi atau referensi baru dari user (wajib konfirmasi ulang tiap video baru).
- **Wajah minimalis (bila memakai Opsi A/B):** mata titik/oval kecil atau mata bulat besar (kaget), alis tebal ekspresif, mulut garis. Pipi tanpa warna. Tanpa hidung (atau hidung garis kecil).
- **Aksesori identitas:** topi/helm/headset/rambut berwarna (topi baseball merah, helm prajurit dengan jambul, sanggul, rambut cokelat, atau aksesori sesuai referensi), agar tiap tokoh mudah dikenali dari jauh.
- **Set ekspresi wajib (swap per kalimat/kata kunci):** `netral`, `sombong/smug` (mata setengah tertutup, senyum miring), `kaget` (mata bulat besar, mulut "O"), `ngakak/menyipit` (mata `> <`, gigi terlihat), `marah` (alis turun tajam), `cemas` (tetes keringat), `senang`.
- **Lip-sync & gestur:** saat tokoh "berbicara"/bereaksi, gunakan **5+ bentuk mulut** (`closed`, `small_open`, `mid_open`, `wide_open`, `round_o`, `smile_e`) berbasis *RMS amplitude* audio; selain itu mulut mengikuti ekspresi. Tambahkan *breathing bob*, kedipan mata, *squash & stretch* kecil saat melompat/kaget, dan gestur tangan (menunjuk, memukul palu, menekan tombol, melambai).
- **Integrasi 3D / Remotion:** karakter adalah *plane* 2D yang **menghadap kamera (billboard sumbu-Y)** (atau *layer* terkalibrasi di Remotion), memakai `alphaTest` sehingga **memberi bayangan nyata di lantai 3D**, dan bisa tertutup objek di depannya (depth benar). Gunakan *rim/outline* putih tipis agar tetap kontras di latar gelap.
- **Figuran:** kerumunan/pasukan = salinan karakter yang sama dengan variasi warna & aksesori, diberi sedikit *offset* animasi agar tidak seragam.

### 2. Dunia 3D Stylized & Pencahayaan
- **Gaya lingkungan:** 3D *semi-realistic stylized* seperti game modern — tekstur sederhana namun rapi (rumput, kayu, batu bata, logam panel, lantai kotak-kotak), proporsi sedikit kartun, objek properti cerita dibuat jelas dan besar (mesin, tombol, wahana, senjata, kendaraan).
- **Variasi lokasi:** 3–5 lokasi sesuai cerita (mis. ruang kontrol → kamar mandi pesawat → luar angkasa; lapangan siang → malam bulan purnama → hari peresmian). Perubahan waktu (siang/senja/malam/hujan) dipakai untuk menandai lompatan waktu cerita.
- **Pencahayaan sinematik:** `DirectionalLight` + bayangan lembut (`PCFSoftShadowMap`), `HemisphereLight` untuk langit, lampu aksen berwarna (neon, obor, lampu panggung), *tone mapping* `ACESFilmic`, *bloom* (`UnrealBloomPass`) untuk lampu/ledakan, sinar volumetrik/kabut tipis (`FogExp2`) untuk kedalaman, dan *depth of field* ringan (`BokehPass`) pada shot close-up.
- **Langit:** gradasi biru cerah dengan awan *low-poly* putih, atau langit malam berbintang dengan bulan bercahaya.

### 3. Kamera, Shot & Transisi (Kunci Gaya)
- **Kamera tidak pernah diam:** setiap shot memiliki gerakan halus (*dolly-in*, *orbit*, *crane up/down*, *push-in*, *tracking*) dengan *easing* `easeInOutCubic`, ditambah *handheld shake* sangat halus.
- **Ganti shot cepat:** shot baru setiap **1,5–3 detik**, mengikuti kalimat/kata kunci narasi. Campur ukuran shot: *wide establishing* → *medium* dua tokoh → *close-up* ekspresi → *macro* objek/detail mekanisme (tombol, roda gigi, selang, anak panah).
- **Transisi kontinu (minim hard cut):** utamakan **whip-pan dengan motion blur**, **fly-through** (kamera terbang menembus jendela/pintu/lubang ke lokasi berikutnya), **match-cut** bentuk, dan **zoom-through** objek. Hard cut hanya untuk efek komedi (reaksi tiba-tiba).
- **Sudut dramatis:** gunakan *low angle* untuk tokoh sombong/besar, *top-down* untuk skala (kerumunan, lintasan), *POV* objek (mis. dari ujung anak panah, dari dalam kendaraan) untuk momen aksi.
- **Pembuka (hook):** 0–2 detik pertama langsung shot paling menarik/aneh dari cerita (objek ikonik atau tokoh dalam situasi lucu), kamera bergerak cepat masuk ke subjek.

### 4. VFX & Detail Aksi
- Efek partikel 3D untuk momen penting: **ledakan bola api** (sprite *flipbook* + *bloom* + guncangan kamera), asap, debu, percikan, kilau/*glitter*, serpihan terbang, salju/hujan, jejak cahaya (*light trail*) pada objek cepat, ikon bintang/tanda seru kecil.
- Objek mekanis wajib bergerak (roda berputar, tuas ditarik, layar UI menyala "GO/NO GO", angka berjalan).
- UI di dalam dunia (layar monitor, papan nama, spanduk, HP) dibuat sebagai tekstur kanvas di permukaan 3D — **bukan** kartu yang menempel di layar.
- **Tanpa judul besar menempel di layar, tanpa kartu UI overlay, tanpa progress bar.** Semua informasi visual ada *di dalam* dunia 3D.

### 5. Auto-Caption & Safezone
- **Auto-Caption gaya pendek:** **1–2 kata per tampilan** (maks 3 kata bila sangat pendek), berganti tepat mengikuti *word timestamps*.
- **Tipografi caption:** font sans tebal statis `.ttf` (**Montserrat `800ExtraBold`** atau Nunito `900Black` sebagai cadangan), ukuran besar (`64–80px` untuk `1080×1920`), **putih** (`#FFFFFF`), *outline stroke* hitam tebal (`#000000`, `6–8px`, `paint-order="stroke"`) + *drop shadow* lembut. **Tanpa pill/kotak latar.** Huruf mengikuti ejaan asli (kapital hanya di awal kalimat).
- **Animasi caption:** *pop-in* cepat (scale `0.85 → 1.0`, 80–120 ms) setiap kata baru; tanpa highlight warna.
- **Posisi caption:** **di tengah horizontal**, sedikit di bawah tengah layar (untuk `1080×1920` di kisaran `y: 1320–1380`), selalu di atas lapisan 3D (overlay 2D terakhir).
- **Safezone:** Semua elemen penting berada dalam margin aman (`80px` kiri/kanan, `110px` atas, `>350px` ruang aman bawah pada `9:16`). Wajah tokoh utama diatur agar tidak tertutup caption (komposisi wajah di sepertiga atas–tengah).

### 6. Audio
- Voice over naratif sebagai lapisan utama (normalisasi ke `-14 LUFS`).
- Tambahkan **SFX** pendek tersinkron aksi (whoosh di setiap whip-pan, pop untuk ekspresi kaget, klik tombol, ledakan, sorakan kerumunan) dan **musik latar** ringan bernuansa sesuai cerita di volume rendah (`-24` s/d `-20 dB` di bawah VO, *ducking* saat VO bicara). Gunakan hanya aset audio bebas lisensi atau yang dibuat sendiri.

### 7. Catatan Teknis
- **Stack:** Node.js + `three` + `puppeteer` (Chrome headless, flag `--use-gl=angle` atau `--enable-gpu`; fallback `--use-angle=swiftshader`) + `@resvg/resvg-js` untuk tekstur karakter/caption + FFmpeg.
- Render tiap frame dengan memanggil fungsi `renderFrame(frameIndex)` di halaman lalu ambil hasil kanvas (`canvas.toDataURL`/`readPixels`) — jangan merekam layar secara real-time.
- Simpan semua parameter shot di satu file `shots.json` agar revisi storyboard cukup mengubah data, tanpa menulis ulang renderer.
- Gunakan font statis `.ttf` (bukan variabel/`.woff`) untuk teks yang dirender lewat `@resvg/resvg-js`.
- Batasi jumlah bayangan dinamis & partikel agar render tetap stabil; *bake* ulang tekstur karakter hanya saat ekspresi/mulut berubah (cache per kombinasi).