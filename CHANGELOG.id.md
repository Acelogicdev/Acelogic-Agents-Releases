# Catatan Perubahan

Semua perubahan penting di Acelogic Agent (sebelumnya Acelogic Agents). Installer tersedia di halaman [Releases](https://github.com/Acelogicdev/Acelogic-Agents-Releases/releases).

English: [CHANGELOG.md](CHANGELOG.md)

## 1.3.16 - 2 Januari 2027

Menu bawaan Electron (File, Edit, View, Window) dihilangkan karena seluruh aksi sudah tersedia di UI aplikasi.

### Diubah

- **Menu bawaan Electron dihilangkan.** Bilah menu default (File, Edit, View, Window) tidak lagi tampil karena seluruh navigasi dan aksi sudah ada di UI aplikasi sendiri; menu konteks klik kanan (potong, salin, tempel, pilih semua) tetap berfungsi.

## 1.3.15 - 29 Desember 2026

Pilih apakah proses berpikir agen ditampilkan di chat, dan model 3D mempertahankan bagian tipis serta menghadap kamera seperti gambar sumber.

### Ditambahkan

- **Sakelar Tampilkan proses berpikir di Pengaturan → Chat.** Grup Tampilan punya sakelar baru **Tampilkan proses berpikir** (bawaan aktif) sebagai induk semua blok berpikir di percakapan, termasuk pratinjau berpikir pada status aktivitas; bila dimatikan semua blok berpikir disembunyikan dan hanya jawaban yang tampil. Sakelar **Buka proses berpikir saat streaming** kini hanya tampil ketika sakelar induk itu aktif.

### Diperbaiki

- **Model 3D tidak lagi kehilangan bagian tipis objek.** Mask subjek pada gambar berlatar polos atau bergradasi sebelumnya diambil dari saliency U²-Netp yang lemah pada struktur tipis seperti tajuk pohon, sehingga mesh hanya direkonstruksi dari sebagian objek (pohon jadi gundul tanpa daun). Subjek kini dipisahkan dengan menumbuhkan latar dari tepi gambar (flood fill dengan toleransi warna per piksel), dan U²-Netp tetap dipakai sebagai cadangan untuk latar kompleks serta gambar transparan.
- **Mask subjek diperkuat kunci warna.** Pada gambar berlatar polos netral mask digabung dengan kunci warna (selisih kanal RGB) sehingga dedaunan dan bagian tipis yang lolos dari flood fill maupun U²-Netp tetap ikut direkonstruksi; nilai mask di bawah 0.35 dipotong supaya bayangan lantai tidak lagi menjadi skirt pipih di dasar model.

### Diubah

- **Orientasi GLB mengikuti gambar sumber.** Pemetaan triplane ke dunia kini menempatkan sisi depan model menghadap kamera seperti pada gambar masukan (sebelumnya terpuntir 90°), dengan dasar model di y=0 dan terpusat pada sumbu X/Z.
- **Detail default `generate_3d_model` kini `high`.** Mesh direkonstruksi pada resolusi 256 secara default (sebelumnya 192) sehingga detail tipis seperti rumpun jarum pohon lebih terpisah; `draft` dan `standard` tetap tersedia untuk blockout yang lebih cepat.
- **Warna vertex model 3D dinaikkan saturasinya.** Warna keluaran decoder lebih pucat dibanding gambar sumber, kini kroma tiap vertex diekspansi terhadap luminansanya (faktor 1.8, di-clamp ke rentang valid) supaya aset mendekati warna referensi.

## 1.3.14 - 27 Desember 2026

Perbaikan: generate gambar remote tidak lagi langsung gagal.

### Diperbaiki

- **Generate gambar remote tidak lagi langsung gagal.** Server mesin gambar di perangkat tujuan menganggap event `close` pada request sebagai putus koneksi klien, padahal di Node event itu menyala segera setelah body request selesai dibaca — setiap job dibatalkan beberapa milidetik setelah mulai dan klien melaporkan "The engine device closed the connection before finishing." Deteksi putus kini memakai event `close` pada response bersama `writableEnded`: stream normal tuntas (progres lalu hasil), dan tombol Stop atau putusnya laptop benar-benar membatalkan job di perangkat tujuan.

## 1.3.13 - 27 Desember 2026

Jalankan generate gambar di perangkat lain dan hasilnya disalin balik ke perangkat ini.

### Ditambahkan

- **Mesin gambar remote antar perangkat.** Generate gambar bisa dijalankan di perangkat lain (misalnya PC sebagai server AI) sementara aplikasi di laptop tetap dipakai untuk kerja. Di Pengaturan → Generate gambar ada grup **Remote**: nyalakan **Jalankan mesin gambar di perangkat ini** untuk mengekspos server HTTP (port dan token, alamat LAN beserta tombol salin ditampilkan), atau **Pakai mesin gambar perangkat lain** lalu isi URL dan tokennya (dengan tombol uji koneksi). Token server dibuat otomatis saat pertama kali diaktifkan. Saat klien aktif, `generate_image` — dari chat maupun `/gambar` — mengirim job ke perangkat tujuan yang menjalankan settings dan model mesinnya sendiri; hasil gambarnya disalin balik ke folder keluaran perangkat ini sehingga muncul di composer/preview seperti biasa. Progres langkah tetap live selama job berjalan, dan tombol Stop di laptop membatalkan job di perangkat tujuan.

## 1.3.12 - 26 Desember 2026

Pilih avatar agen di Preferensi, dan model Qwen4 mendapat tingkat penalarannya yang sebenarnya.

### Ditambahkan

- **Avatar agen yang bisa dipilih.** Bot animasi kini tampil di samping setiap jawaban agen dan di layar sambutan. Preferensi → Tampilan punya pemilih **Avatar agen** dengan lima tampilan (bentuk dan warna berbeda: kerikil biru, lingkaran toska, persegi bulat ungu, bunga merah muda, gumpalan oranye); bawaannya kerikil biru dan pilihan tersimpan di perangkat ini. Bot berkedip, melirik, dan menggerakkan mulut saat agen menjawab; di layar sambutan matanya mengikuti kursor.
- **Tingkat penalaran model Qwen4.** Model `Qwen4-*` yang gateway-nya tidak melaporkan `allowed_options` kini mendapat pilihan effort `low`, `high`, dan `xhigh` (bawaan model `high`) sesuai kartu modelnya, bukan daftar karangan `low/medium/high`; `off` tetap lewat sakelar berpikir.

## 1.3.11 - 24 Desember 2026

Minta gambar dan model 3D lewat chat biasa, tetap mengetik saat agen bekerja, dan buka file sidebar di File Explorer.

### Ditambahkan

- **Antrean pesan saat agen bekerja.** Kirim pesan ketika agen masih berpikir atau menjalankan alat, dan pesan menunggu di atas kotak pesan sampai agen selesai, lalu terkirim sendiri. Pesan antre bisa diedit atau dihapus. Beberapa pesan antre dikirim bersama sebagai satu pesan. Tekan Stop dan pesan kembali ke kotak pesan.
- **Arahkan agen di tengah tugas.** Tekan Ctrl+Enter (Cmd+Enter di macOS) saat agen bekerja, atau tombol panah di pesan antre, untuk langsung menyisipkannya ke pekerjaan yang sedang berjalan. Agen membacanya setelah langkah saat ini tanpa berhenti, jadi arahnya bisa dikoreksi di tengah jalan.
- **Tampilkan di File Explorer.** Klik kanan folder workspace, folder, atau file di sidebar untuk membukanya di File Explorer (Finder di macOS) atau menyalin path dan path relatifnya.

### Diubah

- **Minta gambar dan model 3D dengan kalimat biasa.** Tulis misalnya "buatkan gambar kucing oranye tidur di sofa" atau "buatkan model 3D peti harta karun", dan agen membuatnya. Tidak perlu lagi mengetik `/gambar` atau `/3d`; keduanya tetap bisa dipakai sebagai jalan pintas tanpa model chat.
- **Penjelasan jelas saat generate gambar belum siap.** Bila generate gambar mati di Pengaturan, dimatikan lewat tombol gambar di kotak pesan, atau belum ada model gambar yang dipilih, agen memberi tahu apa yang perlu dinyalakan atau dipilih dan di mana.
- **Bantuan untuk `/gambar` dan `/3d`.** Mengetik `/` menampilkan daftar perintah beserta penjelasan singkat (tekan Tab untuk melengkapi). Setelah perintah diketik, kotak pesan menjelaskan fungsinya dan memberi peringatan bila model gambar atau file model 3D belum ada.

## 1.3.10 - 23 Desember 2026

Jeda unduhan model lalu lanjutkan kapan saja, lihat file Hugging Face yang cocok untuk komputer kamu, dan salin contoh prompt.

### Ditambahkan

- **Jeda dan lanjutkan unduhan model gambar.** Tekan Jeda saat model sedang diunduh, lalu Lanjutkan kapan saja. Unduhan diteruskan dari bagian terakhir, meskipun aplikasi sempat ditutup dan dibuka lagi. Batal menghapus file yang belum selesai.
- **Hasil link Hugging Face yang lebih jelas.** Setelah link dicek, aplikasi menyebut file yang paling cocok untuk komputer kamu beserta total ukuran unduhannya. Aplikasi juga menampilkan file pendukung yang dibutuhkan model (text encoder, VAE): mana yang ada di repo, mana yang sudah ada di komputer, dan mana yang otomatis diunduh dari tempat lain. Bila repo punya text encoder atau VAE yang cocok, file itu yang dipakai.
- **Salin contoh prompt.** Setiap contoh di tips prompt punya tombol salin, di Pengaturan → Generate gambar dan di menu tips pada kotak pesan.

### Diperbaiki

- **Pencarian model di kotak pesan** tidak lagi langsung menutup daftar model saat kolom pencarian diklik atau mulai diketik.

## 1.3.9 - 22 Desember 2026

Buat model 3D dari gambar atau deskripsi, unduh model gambar dari link Hugging Face, dan sambungkan ke Blender serta Unreal Engine.

### Ditambahkan

- **Model 3D untuk game dan Blender (Windows).** Lampirkan gambar lalu ketik `/3d`, tulis bendanya seperti `/3d wooden treasure chest`, atau tekan tombol kubus di hasil gambar. Hasilnya file GLB berwarna yang bisa diputar di chat dan diimpor ke Blender, Unreal Engine, Unity, atau Godot. Unduh TripoSR (sekitar 0,44 GB) satu kali di Pengaturan → Generate gambar. Paling cocok untuk properti dan bentuk sederhana; modelnya tanpa rig atau tekstur terpisah.
- **Gaya gambar.** Ketik `/gambar`, pilih Realistis, Render 3D, Unreal Engine, Karakter game, Item game, atau Environment, lalu cukup tulis subjeknya.
- **Unduh model dari link Hugging Face.** Tempel link di Pengaturan → Generate gambar. Aplikasi mengenali modelnya, menandai versi yang cocok untuk komputer Anda, dan ikut mengunduh file pendukung yang kurang. Model yang mewajibkan login Hugging Face belum didukung.
- **Sambungkan Blender dan Unreal Engine.** Pengaturan → Server MCP punya tombol Tambah dan panduan untuk keduanya. Blender memakai add-on komunitas, dan Unreal Engine memakai plugin eksperimental dari Epic.

### Diubah

- **Halaman Generate gambar lebih ringkas.** Unduhan ada di satu tempat, dan opsi lanjutan bisa dilipat.
- **Model INT8 dan NVFP4 ditandai belum didukung**, bukan siap dipakai.

### Diperbaiki

- **FLUX.2 Klein, Z-Image, dan Qwen-Image 2.1 tidak lagi tampil belum lengkap** setelah semua filenya diunduh. Jika sudah pernah mengunduhnya, Anda tidak perlu mengunduh ulang.

## 1.3.8 - 22 Desember 2026

Pembuatan gambar kini bawaan aplikasi, repo dan chat bisa dikelompokkan dalam proyek, dan chat panjang tetap lancar.

### Ditambahkan

- **Membuat gambar di Windows tanpa program tambahan.** Mesin gambar ikut terpasang bersama aplikasi dan memilih GPU NVIDIA, AMD, atau Intel secara otomatis, dengan prosesor sebagai cadangan. Anda hanya perlu menyiapkan model.
- **Cukup arahkan ke folder model.** Aplikasi mengenali model SDXL/Illustrious, FLUX.2 Klein, Z-Image, dan Qwen-Image 2.1, mencocokkan text encoder dan VAE, serta menunjukkan file yang kurang beserta tombol unduhnya.
- **Saran model dan pengaturan sesuai komputer.** Ada saran model untuk anime, gambar umum, dan edit gambar, serta pilihan Cepat, Seimbang, dan Kualitas. Tes singkat memperkirakan waktu per gambar.
- **Proyek.** Simpan folder yang terbuka sebagai proyek, atau buat proyek dari beberapa repo. Tiap proyek punya repo dan riwayat chat sendiri. Jika nama dikosongkan, nama diambil dari repo.
- **Tombol di hasil gambar.** Salin gambar, buat variasi baru, atau pakai sebagai referensi untuk diedit. Edit memerlukan model yang mendukungnya.
- **Tips prompt.** Tombol lampu di kolom pesan berisi contoh siap pakai untuk chat, coding, dan gambar.

### Diubah

- **Animasi gambar baru.** Pratinjau makin tajam di tiap langkah dan menampilkan ukuran serta sisa waktu.
- **"Hapus semua" hanya menghapus chat di daftar yang terbuka**, yaitu proyek aktif atau "Tanpa proyek".
- **Tombol gambar di kolom pesan kini hanya ikon.** Arahkan kursor untuk melihat modelnya.

### Diperbaiki

- **Lebih lancar.** Mengetik dan menggulir tetap responsif di chat yang sangat panjang dan saat model menulis cepat.
- **Jawaban selesai walau aplikasi diminimize.** Sebelumnya teks bisa berhenti dan baru menyusul saat jendela dibuka lagi.
- **Gambar di folder pilihan tetap tampil setelah aplikasi dibuka ulang.** Gambar yang disimpan di sana sebelum versi ini mungkin masih tampil sebagai tidak ditemukan.

### Dihapus

- **Dukungan ComfyUI.** Mesin bawaan menggantikannya. Pengaturan ComfyUI lama diabaikan, jadi pilih ulang model di Pengaturan → Generate gambar.

## 1.3.7 - 21 Desember 2026

Pertanyaan dari agen lebih mudah dijawab, dan perubahan berkas terlihat tanpa membuka berkasnya.

### Diubah

- **Kartu pertanyaan baru.** Pertanyaan tampil satu per satu, dan memilih jawaban tunggal langsung membawa Anda ke pertanyaan berikutnya. Anda bisa kembali, mengetik jawaban sendiri, atau melewati satu pertanyaan tanpa kehilangan jawaban lain. Jawaban baru terkirim setelah Anda menekan "Kirim jawaban", atau melewati pertanyaan terakhir setelah menjawab yang lain. Tombol X menutup kartu tanpa menjawab.
- **Lihat perubahan dengan mengarahkan kursor.** Arahkan kursor ke berkas di bawah jawaban agen untuk melihat perubahannya, dan klik "+N lainnya" untuk menampilkan semua berkas.
- **Langkah lebih jelas.** Panah muncul saat kursor berada di langkah yang bisa dibuka.
- **Penanda kerja baru.** Kisi piksel bergerak menggantikan spinner, dan langkah rencana memakai tanda baru untuk berjalan, selesai, dan gagal.
- **"Menunggu model" kini menjadi "Memproses".**

## 1.3.6 - 21 Desember 2026

Status yang tampil saat agen bekerja kini sesuai dengan yang sebenarnya dikerjakan.

### Diubah

- **Satu tampilan untuk semua status kerja.** Baris di atas kolom pesan, status di percakapan, dan penanda sesi yang berjalan memakai spinner dan teks berkilau yang sama.
- **Baris status lebih pendek.** Isinya hanya status dan kecepatan, atau jumlah tugas latar. Arahkan kursor ke baris itu untuk melihat nama tugas dan jumlah token.
- **Bahasa bawaan Inggris di semua bagian.** Menu klik kanan dan pesan pemadatan konteks kini mengikuti bahasa aplikasi, tidak lagi selalu Indonesia. Bahasa yang sudah Anda pilih tidak berubah.

### Diperbaiki

- **Status mengikuti pekerjaan yang sebenarnya.** Kini terlihat saat agen menunggu model, menyiapkan berkas, atau mencoba ulang ke provider yang sibuk, lengkap dengan hitung mundur. "Memakai alat" bertahan sampai semua perintah selesai, dan "Menunggu jawaban Anda" tidak lagi tertimpa status lain.
- **Angka tok/s mencakup proses berpikir dan isi berkas.** Sebelumnya hanya teks jawaban yang dihitung.
- **Satu langkah gagal tidak lagi menandai seluruh jawaban gagal.** Jumlah langkah gagal tetap terlihat. "Gagal" kini berarti jawaban berhenti karena galat, dan jawaban yang Anda hentikan tampil "Dihentikan".
- **Galat selalu tampil di percakapan**, termasuk saat provider gagal tepat setelah agen menjalankan alat.
- **Rincian langkah menampilkan lama tiap perintah.**

## 1.3.5 - 21 Desember 2026

Rencana kerja agen kembali tampil, dan pengaturan model kini benar-benar sampai ke model.

**Sebelum memperbarui:** pengaturan temperature, sampling, dan thinking yang pernah Anda simpan sebelumnya diabaikan dan kini berlaku. Bila provider menolak salah satunya, kosongkan di Pengaturan → Chat.

### Diperbaiki

- **Agen menampilkan rencananya lagi.** Untuk tugas dengan beberapa langkah, daftar langkah muncul di atas kolom pesan dan diperbarui selama pekerjaan berjalan.
- **Header kustom dikirim saat agen berjalan.** Sebelumnya header hanya dipakai untuk mengambil daftar model dan panjang konteks.
- **Temperature, Top P, Top K, Min P, dan Presence penalty kini sampai ke model.**
- **Mematikan thinking kini benar-benar menghentikannya.** Sakelar dan tingkat upaya mengubah permintaan, bukan hanya tampilan aplikasi. Sebagian model Claude tetap berpikir walau dimatikan.
- **Mode read-only tidak lagi bisa membuat git worktree.** Alat penjadwalan agen juga dimatikan di semua mode, karena jadwalnya hilang saat agen selesai.
- **Perintah agen muncul lagi di panel terminal.** Penanda perubahan file disegarkan setelah tiap perintah, dan diff menampilkan nomor baris yang sebenarnya.
- **Hasil alat mudah dibaca.** Hasil dari server MCP tampil sebagai teks biasa, bukan JSON mentah, dan alat bawaan aplikasi kembali memakai nama serta ikonnya.
- **Gambar buatan agen terkirim lagi ke Telegram.**

## 1.3.4 - 20 Desember 2026

Percakapan panjang terbuka cepat dan tetap lancar.

### Diperbaiki

- **Sesi panjang tidak lagi membuat aplikasi membeku.** Membuka sesi berisi ribuan pesan bisa membekukan aplikasi beberapa detik. Dalam uji kami, sesi berisi 2.000 pesan turun dari sekitar 5 detik menjadi 0,2 detik.
- **Mengetik dan menerima jawaban tetap lancar di sesi panjang.** Chat menampilkan pesan terbaru dulu, lalu memuat pesan lama saat Anda menggulir ke atas.
- **Catatan agen tetap berada di langkah kerjanya setelah sesi dibuka lagi.** Sebelumnya, teks yang ditulis agen saat bekerja muncul kembali sebagai jawaban terpisah. Sesi lama dirapikan saat Anda membukanya.

## 1.3.3 - 20 Desember 2026

Tampilan baru, dan jawaban agen yang lebih mudah dibaca.

### Diubah

- **Tampilan baru yang terinspirasi dari [Beautiful UI](https://www.beautifului.dev/).** Tema Gelap dan Terang kini memakai abu netral berlapis dengan aksen biru, garis tipis, dan bayangan halus. Tema warna lain tetap dengan paletnya sendiri.
- **Font Inter dan JetBrains Mono sudah disertakan.** Tampilan aplikasi sama di setiap komputer tanpa perlu memasang font.
- **Langkah agen lebih mudah dibaca.** Nama alat tampil tebal, dengan berkas atau perintahnya di dalam chip. Berkas yang diubah agen muncul sebagai chip di bawah ringkasan; klik untuk membuka pratinjau.

### Diperbaiki

- **Tabel dan daftar kini tampil dengan benar di jawaban.** Tabel, daftar berpoin, bernomor, dan bertingkat, daftar centang, judul, teks tebal, miring, dan kutipan sudah terformat. Sebelumnya tabel muncul sebagai teks mentah dan tanda daftar hilang.
- **Chat tetap di pesan terbaru.** Gulir otomatis kadang berhenti setelah prompt dikirim, terutama prompt panjang, atau saat agen menjawab. Gulir ke atas untuk membaca pesan lama; kembali ke bawah atau tekan tombol panah untuk mengikuti lagi.
- **Tombol kirim tidak lagi terpotong di jendela sempit.**

## 1.3.2 - 20 Desember 2026

Pekerjaan di latar belakang kini terlihat, dan model lokal yang lambat ditangani lebih baik.

### Ditambahkan

- **Request paralel maksimal kembali.** Di Pengaturan → Chat, pilih 1, 2, 3, 4, atau tanpa batas (bawaan 2). Agen utama, subagent, dan chat latar berbagi batas yang sama, dan request selebihnya menunggu giliran. Samakan dengan jumlah slot paralel server model lokal Anda.
- **Kirim pesan selagi tugas latar berjalan.** Saat agen hanya menunggu tugas latar, Anda bisa mengirim pesan dan lampiran. Agen menjawab di percakapan yang sama dan tugasnya tetap berjalan.
- **Status tugas latar belakang.** Chat menampilkan jumlah dan nama perintah latar serta subagent yang masih berjalan. Telegram juga menampilkannya.

### Diperbaiki

- **Jawaban lanjutan agen kini tampil.** Saat tugas latar selesai, jawaban yang ditulis agen berikutnya muncul di chat. Sebelumnya jawaban itu hilang.
- **Model lokal yang lambat tidak lagi diputus setelah sekitar 5 menit.** Aplikasi kini menunggu jawaban sampai 1 jam, tidak lagi memutus request dan mengulangnya dari awal.
- **Stop juga menghentikan tugas latar.** Perintah latar tidak lagi tetap berjalan setelah agen dihentikan.

## 1.3.1 - 19 Desember 2026

Workspace dengan banyak repo kini lebih mudah dijelajahi.

### Diubah

- **Judul Ruang kerja tetap terlihat saat digulir.** Di panel kanan, judul beserta tombol muat ulang dan tambah folder kini menempel di atas daftar, dan jumlah repo ditampilkan di samping judul, sehingga jelas bila masih ada repo lain di bawah.

## 1.3.0 - 19 Desember 2026

Acelogic Agent kini berdiri sendiri: memori, setelan, dan sesinya terpisah penuh dari Claude Code CLI dan VSCode.

### Ditambahkan

- **Halaman Memori di Pengaturan.** Nyalakan atau matikan memori otomatis agen, atau reset semua yang sudah disimpan. Sakelar yang sama tersedia di perintah Telegram `/features`. Mematikan memori tidak menghapus yang sudah tersimpan.

### Diubah

- **Memori punya folder sendiri.** Agen menyimpan memori per workspace di `~/.acelogic-agent/memory`, tidak lagi berbagi folder dengan Claude Code CLI/VSCode. Memori dari versi sebelumnya tidak dipindahkan, jadi agen mulai dengan memori kosong.
- **Setelan global Claude Code tidak lagi memengaruhi agen.** `CLAUDE.md`, rules, setelan, hook, dan plugin di `~/.claude` tidak dimuat lagi. Tulis instruksi global Anda di Pengaturan → Instruksi. `CLAUDE.md` dan setelan `.claude` milik proyek tetap dimuat di workspace terpercaya, dan percakapan lama tetap bisa dilanjutkan.
- **Instruksi bawaan lebih lengkap.** Aturan kode bawaan agen kini merinci kapan komentar kode diperbolehkan dan bagaimana dashboard web dibangun. Instruksi kustom yang sudah Anda simpan tidak diubah.

## 1.2.2 - 19 Desember 2026

Meter konteks kini menampilkan konteks Anda yang sesungguhnya, bukan angka yang terus membengkak.

### Diperbaiki

- **Indikator konteks kini menampilkan konteks nyata.** Sebelumnya meter menjumlahkan token prompt semua request dalam satu run, sehingga setelah run panjang meter mengklaim juta-juta token terpakai dan 100% penuh meski konteks sebenarnya masih jauh di bawah limit, dan berhenti bergerak setelah giliran selesai. Kini meter membaca laporan konteks dari mesin: bergerak live selagi agen bekerja, menampilkan konteks nyata saat giliran selesai, dan langsung mengikuti kompaksi.

## 1.2.1 - 18 Desember 2026

Skill yang Anda tambahkan di Acelogic Agent kini tinggal di folder milik aplikasi sendiri, terpisah penuh dari Claude Code CLI dan VSCode.

### Diubah

- **Skill app terpisah dari Claude Code CLI/VSCode.** Skill yang ditambahkan di Pengaturan → Skill disimpan di `~/.acelogic-agent/skills`, bukan lagi di `~/.claude/skills`, sehingga tambah/hapus dari aplikasi tidak pernah menyentuh setelan Claude Code Anda. Agen hanya memuat skill bawaan dan skill app Anda sendiri; skill di `~/.claude/skills` dan `.claude/skills` proyek tidak lagi dipakai agen. Memori `CLAUDE.md` tetap bekerja seperti CLI. Skill yang dulu Anda tambahkan (masih di `~/.claude/skills`) tidak lagi dimuat — tambahkan ulang di Pengaturan → Skill bila dibutuhkan di agen.

## 1.2.0 - 18 Desember 2026

Agen kembali berjalan di aplikasi yang diinstal, dan skill bawaan plus halaman Skill di Pengaturan kembali.

### Diperbaiki

- **Agen kembali berjalan di aplikasi yang diinstal.** Pada 1.1.0, aplikasi yang diinstal tidak bisa menjalankan mesin Claude Code dari dalam paket aplikasi, sehingga setiap giliran gagal dengan galat "failed to launch". Mesin kini berjalan normal dan setiap giliran bekerja kembali.

### Ditambahkan

- **Skill bawaan kembali.** Katalog 52 skill kurasi — termasuk standar Acelogic untuk pekerjaan backend, web, dan Flutter — ikut aplikasi dan dimuat otomatis, sehingga agen bisa langsung memakainya tanpa penyiapan apa pun.
- **Halaman Skill di Pengaturan kembali.** Telusuri skill bawaan, tambahkan skill Anda sendiri, dan hapus skill yang Anda tambahkan. Skill yang ditambahkan tersimpan di `~/.claude/skills` dan dipakai bersama Claude Code CLI dan ekstensi VSCode.

## 1.1.0 - 18 Desember 2026

Agen kini berjalan di mesin baru (Claude Agent SDK): model yang sama menjawab lebih cepat dan lebih andal memakai tool — plus lampiran gambar, memori native, dan skill native.

### Ditambahkan

- **Lampiran gambar sampai ke model.** Lampirkan screenshot atau foto, agent bisa melihat dan menjelaskannya (model vision).
- **Pekerjaan subagent tetap di bawah kartunya.** Langkah subagent (membaca, mencari, mengedit) tampil menjorok di bawah kartu **Subagent**, dan narasi internal subagent tidak lagi bercampur ke jawaban utama.
- **Memori dan skill native.** Agen memakai memori Claude Code (`CLAUDE.md`) serta skill di `~/.claude` dan folder `.claude` proyek, persis seperti Claude Code CLI dan ekstensi VSCode.

### Diubah

- **Mesin agent baru.** Pemakaian tool lebih cepat dan andal dengan model yang sama, caching prompt native, kompaksi konteks otomatis native, dan skema tool MCP hanya dimuat saat dibutuhkan — konteks awal jauh lebih kecil.
- **Satu jenis provider: endpoint Anthropic-compatible** (base URL + token + header kustom), misalnya gateway Strata. Daftar model tetap dibaca dari `/v1/models`.
- Sakelar **Izinkan subagent** dan mode **Read-only** kini benar-benar memblokir tool subagent mesin baru dan PowerShell; mematikan alat memblokir semua tool builtin.

### Dihapus

- **Provider OpenAI dan ChatGPT.** Arahkan Pengaturan → Koneksi ke endpoint Anthropic-compatible.
- **Halaman Skill dan katalog skill bawaan.** Skill kini datang dari setelan Claude Code Anda: `~/.claude/skills` dan `.claude` proyek.
- **Memori lintas sesi, RTK, dan Headroom.** Memori kini native; penghematan token ditangani mesin (caching prompt, skema MCP tertunda, kompaksi otomatis).

## 1.0.59 - 18 Desember 2026

Kini Anda bisa mengikuti apa yang dikerjakan subagent selagi ia bekerja.

### Ditambahkan

- Langkah yang dijalankan subagent (membaca file, mencari, menjalankan perintah, mengedit) kini tampil di chat, menjorok di bawah kartu **Subagent**-nya. Bila beberapa subagent berjalan bersamaan, langkah masing-masing tetap berada di bawah kartunya sendiri. Token yang dihasilkan subagent juga ikut dihitung di progres live.

## 1.0.58 - 18 Desember 2026

Subagent kini bisa dinyalakan, dan jumlah request yang berjalan bersamaan bisa dibatasi, berguna untuk server AI lokal.

### Ditambahkan

- Sakelar **Izinkan subagent** di Pengaturan → Chat. Bila dinyalakan, agen boleh menyerahkan pencarian besar atau tugas sampingan ke subagent yang bekerja di konteksnya sendiri, sehingga chat utama tetap ringkas. Subagent memakai model, mode izin, dan pengaturan web yang sama, tidak bisa membuat subagent lagi, dan tidak bisa mengajukan pertanyaan ke Anda. Bawaannya mati.
- **Request paralel maksimal** di Pengaturan → Chat (1, 2, 3, 4, atau tanpa batas; bawaan 2). Request selebihnya menunggu giliran, sehingga server lokal tidak pernah menerima lebih banyak request bersamaan daripada slot paralelnya (misalnya llama.cpp `--parallel 2`). Hanya berlaku untuk provider custom.

## 1.0.57 - 17 Desember 2026

Skill Acelogic bawaan kini menetapkan letak test untuk web frontend.

### Diubah

- Untuk aplikasi web React/Vite, agen kini menaruh test di folder `tests/` di root proyek, terpisah dari kode sumber di `src/`, sama seperti backend. Agen memakai Vitest dan menambahkan script `test` yang sesuai.

## 1.0.56 - 16 Desember 2026

Aplikasi kini bernama Acelogic Agent, dan agen menjawab dengan lebih jelas dan konsisten.

### Diubah

- Nama aplikasi berubah dari Acelogic Agents menjadi Acelogic Agent. Pembaruan tetap menyimpan chat, pengaturan, memori, dan server MCP Anda, dan instalasi yang ada diperbarui di tempat. Shortcut dan nama program kini memakai nama baru.
- Instruksi bawaan agen kini disusun per bagian yang jelas. Jawaban lebih ringkas dan hanya memakai list bila isinya memang daftar, agen mengakui kesalahan dengan lugas, menganggap teks dari file, halaman web, dan alat sebagai data dan bukan perintah, serta memeriksa web untuk informasi terbaru. Cara agen membaca permintaan dan mengerjakan tugas tetap sama.

### Ditambahkan

- Skill bawaan baru `acelogic-web-noir` untuk situs portofolio, landing page, company profile, dan showcase produk bergaya gelap, lengkap dengan pilihan bahasa Inggris/Indonesia, transisi teks yang halus, scroll dan fokus otomatis ke section, serta section CV untuk situs pribadi.

## 1.0.55 - 15 Desember 2026

Rilis ini membuat agen mengikuti skill bawaan yang tepat untuk setiap tugas.

### Diubah

- Sebelum mulai bekerja, agen memeriksa skill bawaan dan mengikuti skill yang sesuai dengan tugasnya.
- Untuk pekerjaan backend, web, dan Flutter, agen memakai skill Acelogic bawaan sebagai satu-satunya acuan dan tidak lagi mencari proyek contoh atau repositori lain.
- Template skill Acelogic bawaan kini memakai nama contoh yang netral.

## 1.0.54 - 13 Desember 2026

Rilis ini memperbaiki aplikasi yang macet ("Not Responding") saat agen bekerja.

### Diperbaiki

- Aplikasi tidak lagi macet beberapa detik berulang kali saat agen bekerja di folder dengan banyak file baru, misalnya setelah `npm install` di proyek tanpa `.gitignore`.
- Instalasi dependensi atau build yang mengubah ribuan file tidak lagi memperlambat jendela aplikasi.

## 1.0.53 - 13 Desember 2026

Rilis ini membuat semua fitur agen bisa dipakai dari Telegram, gambar bisa dikirim dua arah dengan PC Anda, dan hasil koneksi provider langsung terlihat.

### Ditambahkan

- Perintah Telegram `/features`: dalam mode akses penuh, nyalakan atau matikan fitur agen lewat tombol (alat, web, MCP, memori, generate gambar, kontrol perangkat, thinking, ringkas konteks otomatis, terjemahan prompt, penghemat token, kompresi konteks), atau nyalakan semuanya sekaligus. Sakelarnya sama dengan di aplikasi desktop.
- Perintah Telegram `/compact` meringkas percakapan supaya hemat token, dan `/status` kini menampilkan pemakaian konteks.
- Minta agen mengirim gambar atau file dari PC ke Telegram (maksimal 50 MB). Dalam mode hanya-baca, hanya file di dalam workspace yang bisa dikirim. Dengan akses penuh dan kontrol perangkat menyala, agen juga bisa mengirim tangkapan layar.
- Balas foto atau file lama di Telegram untuk menanyakannya atau memintanya diedit. Bot memberi tahu bila model aktif tidak bisa melihat gambar.
- ComfyUI ditemukan otomatis di folder umum, dan **Pengaturan → Generate gambar** punya tombol **Jelajahi…** untuk memilih foldernya.

### Diubah

- Kontrol perangkat kini bisa dipakai untuk permintaan dari Telegram, tetapi hanya bila Anda mengizinkan akses penuh, memilihnya lewat `/mode`, dan menyalakan sakelar kontrol perangkat. Permintaan hanya-baca tidak pernah memakainya.

### Dihapus

- Fitur embedding, termasuk **Pengaturan → Embedding** dan tool `semantic_search`. Pengaturan, API key, dan indeks yang tersimpan dihapus saat aplikasi dibuka berikutnya.

### Diperbaiki

- **Pengaturan → Koneksi** kini menampilkan apakah koneksi provider berhasil atau penyebab gagalnya, dan berhenti menunggu setelah 15 detik, bukan memuat terus.
- Kolom pesan dan sidebar workspace tidak lagi terkunci setelah berganti provider atau model, dan dialog pilih folder tidak lagi terbuka di belakang jendela aplikasi.
- Pesan Telegram tampil rapi tanpa simbol mentah `**`, `***`, `##`, atau backtick. Tabel lebar diubah menjadi daftar supaya terbaca di ponsel.

## 1.0.52 - 11 Desember 2026
Rilis ini memperbarui identitas visual aplikasi dan menyederhanakan skill bawaan.
### Diubah
- Skill bawaan kini satu pintu untuk pengembangan dashboard web: `acelogic-dashboard` digabung ke `acelogic-web-uiux` ("Acelogic Web Dashboard & UI/UX") dengan dua generasi tampilan, termasuk varian token dengan dark mode dan kit grafik SVG.
- Ikon aplikasi, logo di header, dan favicon kini memakai logo berwarna asli di atas tile putih (sebelumnya ikon aplikasi hitam-putih).
### Diperbaiki
- Logo di header tidak lagi berubah warna menjadi kemerahan kekuningan saat mode gelap.
## 1.0.51 - 11 Desember 2026

Rilis ini membuat folder yang ditambahkan langsung dipercaya, dan remote Telegram jauh lebih andal.

### Diubah

- Folder workspace yang ditambahkan kini otomatis dipercaya: dialog "Apakah Anda memercayai pembuat file di folder ini?" hilang, dan hook proyek, server MCP, instruksi, serta pengaturan runtime langsung dimuat. Sakelar baru "Percayai folder workspace otomatis" (aktif secara bawaan) tersedia di **Pengaturan → Server MCP** bila Anda ingin mengonfirmasi tiap folder secara manual; folder yang pernah Anda tolak tetap di Mode Terbatas sampai tombol **Percayai folder** ditekan.
- Pesan di Telegram kini berformat: teks tebal, daftar, kode sebaris, dan blok kode tampil rapi, bukan tanda `**` dan backtick mentah. Bila pesan memuat karakter yang tidak bisa diformat Telegram, pesan dikirim ulang sebagai teks bersih, jadi tidak ada yang hilang. Jawaban panjang yang dipecah juga tidak lagi memotong blok kode di tengah.

### Diperbaiki

- Agen tidak lagi tertukar dengan OpenCode atau membaca konfigurasi dari instalasi OpenCode terpisah di komputer Anda (konfigurasi global, instruksi, skill, dan plugin kini terisolasi penuh).
- Pertanyaan agen selalu kembali muncul di Telegram. Sebelumnya, menolak atau membatalkan satu pertanyaan bisa membuat semua pertanyaan berikutnya tidak pernah tampil, baik di desktop maupun Telegram. Prompt baru juga ditahan selama ada pertanyaan yang menunggu jawaban, supaya jawaban tidak tertukar.

## 1.0.50 - 9 Desember 2026

Rilis ini memungkinkan Anda mengendalikan agen di PC dari bot Telegram.

### Baru

- **Remote Telegram** di **Pengaturan → Remote Telegram**: buat bot lewat @BotFather, tempel token-nya, lalu hubungkan akun Telegram Anda dengan kode sekali pakai (`/pair <kode>`). Satu desktop hanya bisa dikendalikan satu akun Telegram; pesan dari akun lain diabaikan. Aplikasi harus tetap berjalan di PC.
- Kirim pesan biasa untuk memberi tugas ke agen. Pesan masuk ke chat desktop yang aktif, progresnya diperbarui live di Telegram (status, langkah tool, dan teks yang sedang ditulis), dan jawaban akhir dikirim sebagai pesan baru. Giliran yang dimulai dari desktop juga tampil di Telegram.
- Perintah: `/status`, `/new`, `/stop`, `/sessions` (lanjutkan sesi tersimpan), `/history` (riwayat panjang dikirim sebagai file `.md`), `/model [nama]`, `/workspace`, `/mode`, dan `/help`.
- Pertanyaan agen dan izin workspace muncul sebagai tombol di Telegram. Jawaban pertama, dari Telegram atau desktop, yang dipakai.
- Foto dan file yang dikirim ke bot menjadi lampiran (maksimal 20 MB per file, 8 per prompt). File dan gambar yang dibuat agen dikirim balik setelah giliran selesai.
- Permintaan dari Telegram berjalan hanya-baca secara bawaan. Akses penuh harus diizinkan dulu di pengaturan lalu dipilih lewat `/mode`. Kontrol perangkat selalu mati untuk permintaan dari Telegram.
- Token bot disimpan terenkripsi di perangkat, dan setiap aksi dari Telegram dicatat di log audit yang bisa dibuka dari pengaturan.

## 1.0.49 - 9 Desember 2026

Terjemahan otomatis kini tidak perlu API key.

### Diubah

- Terjemahan otomatis di **Pengaturan → Chat** kini memakai Google Translate langsung, bukan SerpApi, jadi tidak perlu API key SerpApi dan tidak memakai kuota pencarian SerpApi. Kolom API key sudah dihapus; cukup aktifkan sakelarnya.
- Bila Google sedang membatasi permintaan, prompt dikirim dalam teks aslinya dan status menampilkan alasannya.

## 1.0.48 - 9 Desember 2026

Rilis ini membuat chat tetap bekerja saat Anda memulai chat baru atau membuka sesi lain.

### Diperbaiki

- Menekan **Chat baru** atau membuka sesi lain saat agen masih bekerja tidak lagi menghentikan pekerjaan itu. Chat yang sedang berjalan pindah ke latar belakang dan tetap berjalan sampai selesai. Sesinya ditandai titik berdenyut di daftar sesi, hasilnya disimpan otomatis ke sesi tersebut, dan membuka sesinya lagi menampilkan kembali progres live-nya, termasuk pertanyaan agen yang menunggu jawaban.
- Anda bisa bekerja di chat baru sementara chat lain tetap berjalan di latar belakang. Menghapus sesi yang masih berjalan menghentikan pekerjaannya.

## 1.0.47 - 9 Desember 2026

Rilis ini bisa menerjemahkan prompt Anda ke bahasa Inggris sebelum dikirim ke model, karena banyak model lebih patuh pada instruksi berbahasa Inggris.

### Baru

- Terjemahan otomatis di **Pengaturan → Chat**. Bila sakelar "Terjemahkan prompt ke bahasa Inggris otomatis" aktif, setiap prompt yang Anda ketik diterjemahkan ke bahasa Inggris dengan Google Translate lewat SerpApi, dan model diminta membalas dalam bahasa Anda. Chat tetap menampilkan teks asli dengan penanda "Diterjemahkan"; arahkan kursor ke penanda itu untuk melihat teks Inggris yang dikirim.
- Blok kode tidak diterjemahkan, prompt yang sudah berbahasa Inggris dikirim apa adanya, dan mode suara live tidak diterjemahkan. Bila terjemahan gagal, teks asli yang dikirim.
- Isi API key SerpApi di grup pengaturan yang sama; ada tombol untuk membuka dashboard SerpApi. Setiap terjemahan memakai kuota pencarian dari paket SerpApi Anda.

## 1.0.46 - 8 Desember 2026

Rilis ini mencegah model lokal seperti Qwen berpikir terlalu lama, dan mengumpulkan pengaturan chat di satu tempat dengan rekomendasi sampling untuk model Qwen.

### Baru

- Proses berpikir kini punya batas panjang untuk model lokal dan custom. Bila proses berpikir melewati batas, aplikasi menghentikannya lalu meminta model langsung bertindak berdasarkan pemikiran yang sudah ada, tanpa mengulang dari awal. Batas mengikuti tingkat yang dipilih (Rendah ±2K, Sedang ±6K, Tinggi ±16K, Sangat tinggi ±32K token; Bawaan ±8K). Pilih gaya "Jangan kirim pengaturan thinking" untuk berpikir tanpa batas.
- Halaman pengaturan **Chat** baru berisi Top P, Top K, Min P, dan Presence penalty, disimpan per model dan dikirim ke server custom OpenAI-compatible (llama.cpp, LM Studio, Ollama, vLLM). Kosongkan kolom untuk memakai bawaan server.
- Rekomendasi sampling untuk model Qwen (Qwen 2.x, Qwen 3.x termasuk 3.5–3.8 dan Next, Qwen 4, QwQ, Qwopus) yang menyesuaikan status thinking dan bisa diterapkan dengan satu klik.
- Panel agen di kanan punya tombol di samping model untuk membuka pengaturan Chat, serta tombol untuk menerapkan rekomendasi sampling model aktif.

### Diubah

- Model Qwen 4 ke atas dikenali sebagai model thinking dari namanya.
- Temperature, "Buka proses berpikir saat streaming", dan "Padatkan konteks otomatis" dipindah ke halaman pengaturan Chat.

## 1.0.45 - 7 Desember 2026

Rilis ini membantu model kecil memahami maksud Anda, dalam bahasa apa pun dengan bahasa Indonesia sebagai yang utama.

### Diubah

- Agen kini membaca pesan dari maksudnya, bukan kata persisnya, termasuk bahasa gaul, singkatan, salah ketik, dan campuran bahasa.
- Persetujuan singkat seperti "ya", "lanjut", "yes", atau "go ahead" menjalankan usulan agen di balasan sebelumnya tanpa bertanya lagi.
- Permintaan memeriksa atau menjelaskan ("cek", "apakah", "check", "why") dijawab tanpa mengubah file; commit, push, dan rilis hanya dilakukan saat Anda memintanya.
- Rujukan seperti "itu", "semua", atau "all" dipahami dari percakapan, setiap permintaan dalam satu pesan dikerjakan, dan agen membalas dalam bahasa pesan terakhir Anda.

## 1.0.44 - 7 Desember 2026

Rilis ini memperbarui skill Acelogic bawaan agar aplikasi web yang dibuat agen selalu punya notifikasi bell dengan progres proses latar secara realtime.

### Baru

- Skill web dan UI/UX bawaan kini mewajibkan satu notifikasi bell per aplikasi yang menampilkan proses berjalan dan antrean beserta progress bar realtime di atas kotak notifikasi, plus toast yang bisa diklik saat proses selesai.
- Template baru untuk pembaruan realtime (`realtime.tsx`, `activity.tsx`), bell (`NotificationBell.tsx`), dan progress bar (`ProgressBar`, `ProgressCell`); layar diperbarui lewat topik socket.io, bukan polling.
- Skill backend menambahkan pelaporan progres job dan snapshot realtime `activity:get` yang mengisi bell.

### Diubah

- Skill bawaan `acelogic-conventions` kini lebih ringkas dan memuat detail per platform dari file referensi hanya saat dibutuhkan.

## 1.0.43 - 4 Desember 2026

Rilis ini membuat memori bekerja otomatis: agen menyimpan hal penting sendiri, dan Pengaturan kini hanya berisi sakelar aktif/nonaktif serta reset.

### Diubah

- Memori kini diisi oleh agen, bukan oleh Anda. Agen otomatis menyimpan preferensi, fakta, dan keputusan yang bertahan lama tanpa perlu diminta, lalu mengingatnya di semua percakapan.
- Pengaturan, Memori kini hanya berisi Aktifkan memori dan Reset memori. Daftar manual serta tambah, ubah, dan hapus dihapus. Reset menghapus semua memori tersimpan.
- Saat memori dimatikan, agen tidak membaca maupun menyimpan memori.

## 1.0.42 - 4 Desember 2026

Rilis ini menambahkan memori yang bertahan antarpercakapan, jadi agen mengingat preferensi dan keputusan penting di semua sesi.

### Baru

- Memori lintas sesi: tambah, ubah, hapus, dan bersihkan memori di Pengaturan, Memori. Memori disimpan oleh aplikasi, dikirim di setiap pesan baru, dan dipakai di semua percakapan, bukan terikat satu sesi.
- Agen bisa menyimpan dan melupakan memori sendiri lewat tool `save_memory` dan `forget_memory` saat Anda menyampaikan preferensi, fakta, atau keputusan yang layak diingat, atau memintanya melupakan sesuatu.

## 1.0.41 - 4 Desember 2026

Rilis ini membuat percakapan panjang tetap ringan, membungkam peringatan hook RTK, dan memperjelas dukungan `grep`/`rg` di Penghemat token.

### Diperbaiki

- Layar obrolan tidak lagi melambat saat percakapan memanjang: pesan lama tidak diparse dan digambar ulang setiap potongan teks streaming, ringkasan grup aktivitas turn lama tidak dihitung ulang, dan timer durasi tool hanya berjalan selama tool aktif.
- Peringatan `[rtk] No hook installed` tidak lagi muncul di keluaran tool saat Penghemat token RTK aktif; RTK tetap memadatkan output dan mencatat penghematan seperti biasa.
- Halaman Penghemat token menyebut `rg` selain `grep`, dan keterangan tool `grep` menegaskan polanya setara `grep`/`rg`.

## 1.0.40 - 30 November 2026

Rilis ini menambahkan impor MCP dari file JSON dan pengaturan temperature per model, merapikan halaman Pengaturan, dan membetulkan angka tok/s di statistik pesan.

### Baru

- Impor server MCP dari satu atau beberapa file JSON: Pengaturan, Server MCP, Impor, Dari file JSON. Format Claude, Cursor, Windsurf, VS Code, Gemini CLI, dan OpenCode dikenali. Server langsung ditambahkan dan dihubungkan, dan nama yang sudah ada dilewati. Server lokal (stdio) menjalankan perintah dari file begitu diimpor, jadi impor hanya file yang Anda percaya.
- Pengaturan lanjutan untuk tiap model di halaman Koneksi, berisi temperature: bawaan model, atau nilai kustom 0 sampai 2. Tidak tersedia untuk akun ChatGPT, dan model reasoning OpenAI mengabaikannya selama proses berpikir aktif.
- Halaman Penghemat token menampilkan cara memasang RTK dan Headroom di sistem Anda bila belum terpasang, dengan perintah yang bisa disalin.
- Skill dan alat dikelompokkan per kategori, dan alat MCP per server. Tiap kelompok bisa dibuka dan ditutup.

### Diubah

- Aplikasi tidak lagi selalu mengirim temperature 0,7 ke provider kustom; yang dipakai bawaan model. Jawaban dari model yang sama bisa terasa berbeda. Pilih Kustom 0,7 untuk kembali seperti sebelumnya.
- Format thinking dan panjang konteks dipindah ke Pengaturan lanjutan.

### Diperbaiki

- Kotak teks panjang, seperti konfigurasi MCP, instruksi, skill, dan kotak pesan, bisa digulir tanpa harus diperbesar.
- tok/s di statistik pesan kini hanya menghitung waktu model menghasilkan token, gabungan semua langkah. Sebelumnya waktu menunggu prompt dan menjalankan tool membuatnya jauh terlalu rendah. Token keluaran kini menjumlahkan semua langkah.

### Batasan

- tok/s disembunyikan bila tidak bisa diukur, misalnya saat router mengirim jawaban sekaligus atau jawabannya sangat pendek. Router yang menahan sebagian jawaban masih bisa menampilkan angka yang terlalu tinggi.

## 1.0.39 - 30 November 2026

Rilis ini mematikan subagent supaya agent tidak lagi macet saat mendelegasikan pekerjaan, yang sering terjadi pada model lokal.

### Diubah

- Agent tidak lagi memakai subagent, di semua provider dan mode. Setiap langkah dikerjakan sendiri di percakapan yang sama.
- Skill TDD, Whitepaper Audit, App Map, dan Codebase Memory kini berjalan tanpa subagent.

### Batasan

- Pada skill TDD dan Whitepaper Audit, penulisan dan penilaian kini berbagi percakapan yang sama, jadi penilaiannya kurang independen. Untuk audit independen, jalankan di sesi baru.

## 1.0.38 - 29 November 2026

Rilis ini menambahkan tema baru dan warna aksen, pilihan untuk melihat seluruh proses berpikir model saat streaming, dan memperbaiki panggilan tool yang muncul sebagai teks di chat.

### Baru

- Tema "Ikuti sistem" yang berganti antara Gelap dan Terang sesuai Windows, dan empat tema baru: Grafit, Aurora, Kabut, dan Sakura. Tema kini dipilih lewat kartu pratinjau.
- Warna aksen bisa dipilih sendiri: sembilan preset, warna kustom, atau mengikuti tema. Kecerahannya disesuaikan agar tetap terbaca.
- Pengaturan, Preferensi, Obrolan: "Buka proses berpikir saat streaming" (bawaan mati). Proses berpikir tampil lengkap dan mengikuti teks terbaru selagi ditulis, lalu menutup sendiri. Saat aktif, proses berpikir tiap langkah sebelumnya juga tersimpan di grup aktivitas.

### Diubah

- Tema bawaan Gelap dan Terang kini memakai netral dingin dengan aksen indigo, menggantikan oranye.

### Diperbaiki

- Pada provider OpenAI-compatible, panggilan tool yang ditulis model sebagai teks (`<tool_call>`, `<function=...>`) tidak lagi bocor ke chat. Panggilan itu kini benar-benar dijalankan, dan awalan server yang tertukar dibetulkan, termasuk untuk server MCP milik Anda.
- Bila nama tool tidak cocok dengan tepat satu tool, model menerima kesalahan dan bisa mencoba lagi. Bila panggilan tetap datang sebagai teks, misalnya karena terpotong, teksnya disembunyikan dan agent diminta memanggil tool itu lagi, paling banyak dua kali per giliran.

## 1.0.37 - 29 November 2026

Rilis ini membuat agent bisa membaca file PDF, Word, dan Excel, dan ruang kerja menerima folder apa pun, dengan atau tanpa git.

### Baru

- Agent bisa membaca PDF (teks per halaman), DOCX (judul, daftar, dan tabel), serta XLSX/XLSM (semua sheet, nilai, dan rumus) lewat tool baru `read_file_content`. Tool ini jalan di semua provider dan semua mode, termasuk Read-only. File panjang dibaca bertahap; ukuran maksimum file 50 MB.
- File PDF, DOCX, dan XLSX yang dilampirkan ke chat dibaca dengan cara yang sama.
- Ruang kerja menerima folder apa pun. Branch dan status git muncul sendiri bila foldernya memakai git, juga saat `git init` dijalankan kemudian. Agent juga bisa menambahkan folder biasa.

### Diubah

- Memilih subfolder repo kini membuka subfolder itu sendiri, dengan branch repo induknya, bukan akar repo.
- Di folder tanpa git, pencarian semantik melewati file berawalan titik (seperti `.env`) dan file kunci.

### Batasan

- PDF hasil scan belum bisa dibaca karena belum ada OCR. PDF berkata sandi serta format lama `.doc` dan `.xls` juga tidak bisa dibaca.

## 1.0.36 - 29 November 2026

Rilis ini membuat agent bisa membuat dokumen jadi dan menampilkannya langsung di aplikasi, membangun ulang tampilan dengan shadcn, dan menambahkan 16 skill bawaan.

### Baru

- Agent bisa membuat file lewat tool baru `generate_file`: PDF, DOCX, XLSX (beberapa sheet, format angka, tanggal, dan rumus), CSV, TSV, HTML, Markdown, TXT, JSON, XML, dan SVG. File disimpan di workspace aktif, atau di folder Dokumen bila tidak ada workspace. Tool ini tidak tersedia pada mode Read-only.
- Panel pratinjau menampilkan file PDF, XLSX, CSV/TSV, dan DOCX. File baru langsung terbuka di pratinjau, dan kartunya di chat punya ikon Pratinjau, Tampilkan di folder, dan Buka di aplikasi lain.
- 16 skill bawaan baru dari koleksi `claude-skills` (Gleb Kalinin, MIT): `agent-cli`, `app-map`, `balanced`, `cms-migration-checklist`, `feature-factory`, `font-features`, `repo-prep`, `repo-publish`, `research-to-integration`, `tdd`, `tufte-report`, `typography`, `ui-tokens`, `user-journeys`, `versioned-release`, dan `whitepaper-audit`. Total skill bawaan kini 52.

### Diubah

- Chat dibangun ulang dengan shadcn: pesan baru menempel di dekat atas dan jawaban mengalir di bawahnya, gulir otomatis berhenti saat Anda menggulir, dan kotak pesan, lampiran, layar awal, serta pertanyaan agent tampil baru. Pertanyaan agent selalu menyediakan jawaban bebas.
- Topbar, kedua sidebar, pohon file, pemberitahuan pembaruan, dan dialog kepercayaan workspace memakai komponen yang sama. Obrolan dikelompokkan per waktu, Simpan dan Hapus semua pindah ke menu, dan panel agen menampilkan statusnya dalam satu daftar.
- Pengaturan punya tata letak baru: navigasi dikelompokkan menjadi Model, Agen, dan Aplikasi, grup kecil dengan label di kiri dan kontrol di kanan, dan satu tombol Terapkan atau Simpan per grup. Menghapus koneksi, skill, atau server MCP dikonfirmasi lewat dialog aplikasi.

### Diperbaiki

- Langkah-langkah dalam giliran yang punya lebih dari satu grup aktivitas tidak lagi tertukar di layar.

## 1.0.35 - 28 November 2026

Rilis ini membuat setiap chat baru dimulai dengan konteks jauh lebih kecil, menyertakan skill platform Acelogic sebagai skill bawaan, dan menghentikan perintah shell panjang yang terpotong di tengah jalan.

### Baru

- Skill platform Acelogic kini bawaan aplikasi: `acelogic-design-system`, `acelogic-backend`, `acelogic-dashboard`, `acelogic-web-uiux` (kit komponen bersama dan resep halaman untuk layar web admin, mitra, dan petugas), `acelogic-web-user`, dan `acelogic-flutter`, lengkap dengan templates-nya. Tidak perlu lagi disalin terpisah.
- Agent memakai graph kode (MCP codebase-memory) lebih dulu untuk pertanyaan struktural, seperti letak sebuah fitur, call chain, dependensi, dan dampak perubahan.
- Kartu perintah shell menampilkan berapa lama perintah sudah berjalan dan total durasinya setelah selesai. Saat perintah kena batas waktu, kartu menjelaskan bahwa perintah dihentikan.

### Diubah

- Chat baru dimulai dengan konteks jauh lebih kecil: pada uji "halo", request pertama turun dari sekitar 31.000 ke sekitar 9.600 token sebelum instruksi aplikasi sendiri. Skill dari `~/.claude/skills`, `~/.agents/skills`, dan folder skill Claude lain, `AGENTS.md` global milik OpenCode CLI, serta server MCP dari konfigurasi global OpenCode yang tidak dikelola aplikasi tidak lagi dimuat, dan deskripsi skill yang panjang dipendekkan.
- Server MCP selalu mati setiap aplikasi dibuka. Server menyala sendiri pada pesan berikutnya begitu pesan Anda atau balasan agent sebelumnya menyebut server yang dikonfigurasi, dan agent kini tahu server apa saja yang tersedia sehingga bisa memintanya saat memang dibutuhkan.
- Skill bawaan yang tumpang tindih dihapus (`report-to-user`, dilebur ke `self-check`, serta `plan-task`, `explore-codebase`, `flutter-mobile`, dan `config-deploy`), dan beberapa skill lain kini mengikuti konvensi Acelogic. Skill bawaan kini berjumlah 36.

### Diperbaiki

- Perintah shell tidak lagi dihentikan setelah 120 detik bawaan OpenCode: perintah kini mendapat 5 menit (test tetap dibatasi 3 menit), sehingga install dan build panjang tidak lagi tampak macet lalu diulang.
- Deteksi timeout tidak lagi salah tangkap teks yang hanya memuat frasa timeout, misalnya pencarian frasa itu, sehingga agent tidak lagi diberi tahu soal timeout yang tidak terjadi.
- Peringatan Node yang tidak berbahaya di stderr tidak lagi dianggap sebagai tool atau modul yang hilang.

## 1.0.34 - 28 November 2026

Rilis ini membuat pemilih tingkat penalaran mengikuti kemampuan yang benar-benar didukung tiap model.

### Diperbaiki

- Pilihan tingkat penalaran kini mengikuti level yang dideklarasikan model. Level `minimal` dan `xhigh` dari `allowed_options` provider tidak lagi dibuang, dan model yang hanya mendukung `on`/`off` tidak lagi menampilkan level `low`/`medium`/`high` karangan yang akan ditolak provider.
- Label tingkat penalaran (`default`, `minimal`, `low`, `medium`, `high`, `xhigh`) diterjemahkan di pemilih effort composer dan pengaturan koneksi, bukan lagi tampil sebagai teks mentah berbahasa Inggris di UI Indonesia.

## 1.0.33 - 27 November 2026

Rilis ini membuat edit file tetap tampil di tempatnya di dalam grup aktivitas agent.

### Diperbaiki

- Di dalam grup aktivitas, edit file tidak lagi terkumpul jadi satu kartu di posisi edit pertama. Kartu "Perubahan file" kini hanya menggabungkan edit yang berurutan; narasi, tool lain (baca file, perintah shell), atau teks asisten di antaranya memulai kartu baru, sehingga tiap langkah edit tampil di tempatnya.

## 1.0.32 - 27 November 2026

Rilis ini membuat agent tidak lagi kembali bekerja setelah jawaban akhirnya hanya untuk menjalankan ulang typecheck, lint, atau build.

### Diperbaiki

- Setelah jawaban akhir keluar, agent tidak lagi mulai bekerja lagi untuk menjalankan ulang pemeriksaan yang sudah lulus. Item rencana pemeriksaan yang lupa ditutup dianggap selesai bila pemeriksaan sudah jalan setelah edit kode terakhir, dan item lain yang masih terbuka cukup ditutup tanpa mengulang pekerjaan.
- Mengedit dokumen atau konfigurasi (misalnya `CHANGELOG.md`, `README.md`, atau `package.json`) setelah pemeriksaan tidak lagi memicu typecheck atau build ulang.
- Tool yang tidak terpasang dan bukan pemeriksaan (misalnya `rg`) tidak lagi membuat agent menjalankan ulang semua pemeriksaan proyek, dan peringatannya hilang begitu perintah yang sama berhasil.

## 1.0.31 - 27 November 2026

Rilis ini membuat agent tidak lagi macet saat test, dan agent membuat test sendiri bila proyek belum punya.

### Diperbaiki

- Agent tidak lagi tertahan lama saat test. Perintah test dibatasi 3 menit, dan bila kena batas waktu agent diarahkan memakai perintah sekali jalan atau yang lebih sempit (misalnya `vitest run` atau hanya file yang diubah), bukan mengulang dengan timeout lebih besar.
- Perintah shell berjalan non-interaktif: git tidak menunggu prompt password, pager dimatikan, dan Playwright tidak lagi membuka server report.
- Agent menjalankan tiap pemeriksaan sekali. Test yang sudah lulus tidak dijalankan lagi; test diulang hanya setelah kegagalan karena kode diperbaiki.

### Baru

- Bila proyek belum punya test, agent membuat test kecil untuk perilaku yang diubahnya dengan runner bawaan bahasa (`node --test`, `python -m unittest`, `go test`, …) tanpa menambah dependensi.

### Diubah

- Instruksi default agent diringkas sekitar separuhnya dan kini merujuk ke design system serta skill platform Acelogic.
- Skill bawaan `acelogic-conventions`, `codebase-memory`, dan `write-tests` diperbarui ke versi terbaru.

## 1.0.30 - 27 November 2026

Rilis ini membuat agent berhenti tepat waktu: tidak ada lagi build/test/typecheck berulang, dan timeline chat menampilkan tiap langkah di tempat aslinya.

### Diperbaiki

- Agent tidak lagi menjalankan typecheck, test, atau build ulang setelah pemeriksaan itu lulus, dan perubahan dokumen/konfigurasi saja tidak lagi memicu pemeriksaan.
- Saat agent menjawab "selesai" tapi rencananya masih punya item terbuka, ia cukup menutup status rencananya, bukan mengerjakan ulang yang sudah selesai; jawaban final yang terpotong dipulihkan, bukan dibiarkan menggantung.
- Kartu perubahan file tampil per langkah di posisi aslinya, bukan satu kartu besar yang menumpuk di awal turn.
- Status "Compacting context" tidak lagi menempel di kartu aktivitas turn sebelumnya; ia muncul sebagai kartu baru sendiri.

## 1.0.29 - 26 November 2026

Rilis ini menambahkan Penghemat token untuk mengurangi token yang dibaca model, serta merapikan composer dan chat.

### Baru

- Pengaturan punya tab baru **Penghemat token**. **Padatkan output alat (RTK)** menjalankan perintah shell agent (git, grep, ls, tree, log) lewat RTK, sehingga outputnya memakai token input 60-90% lebih sedikit. RTK ikut terpasang bersama installer dan aktif secara bawaan.
- **Padatkan konteks (Headroom)** memadatkan prompt sebelum dikirim ke model OpenAI-compatible kustom. Mati secara bawaan dan butuh Headroom terpasang (`pip install "headroom-ai[proxy]"`). Bila Headroom gagal, prompt asli tetap dikirim.
- "Proses berpikir" kini menampilkan lama model berpikir, misalnya "Berpikir selama 12 detik".

### Diubah

- Pemilih model dan effort di composer kini berupa menu: model dikelompokkan per provider dengan pencarian, dan effort berupa daftar singkat.
- Statistik pesan muat dalam satu baris; sorot untuk melihat detail lengkapnya.
- Saat agent bekerja hanya ada satu baris status dengan loader piksel, label berkilau, dan timer.

### Diperbaiki

- Installer hasil build lokal kini memperbarui instalasi yang ada, bukan muncul sebagai aplikasi kedua.

## 1.0.28 - 26 November 2026

Rilis ini memperbarui tampilan chat dan memudahkan pemeriksaan proses berpikir model serta pemakaian konteks.

### Baru

- Proses berpikir model pada jawaban yang selesai dapat dibuka di atas jawaban.
- Sorot indikator konteks untuk melihat persentase, progres, token terpakai, batas, dan sisa.

### Diubah

- Percakapan kini memakai bubble pesan ringkas dan aksi dengan tooltip; aktivitas agent, rencana, edit file, dan status tampil sebagai jejak yang dapat dibuka.
- Blok kode di jawaban, keluaran tool, dan diff dapat disalin sekali klik serta menandai baris yang ditambah atau dihapus; saran di layar sambutan menjadi tombol ringkas dengan tooltip.

## 1.0.27 — 21 November 2026

Rilis ini fix dua annoyances dalam composer dan add repo, plus panel yang bisa dragged wider.

### Baru

- Panel kiri (session) and right (agent) can be resized by dragging the edge; width remembered after restart.
- Add folder now explains itself: pick a plain folder says "not a git repository", pick an open one says already added, failed add shows error instead of doing nothing.

### Diubah

- Context window read from more provider fields (`meta.n_ctx`, `n_ctx`), so llama-server reports real number (e.g. 262144) not "unknown".
- Model with unknown context still auto-compacts using safe fallback 32768 tokens, until provider reports real value.

### Fixed

- Composer could not type after picking a model in the picker: focus lost when menu closed; now refocused on every close path (pick, Escape, outside click).
- OpenCode auto-compact notice missing token numbers ("Konteks dipadatkan otomatis" without X → Y); meter rebases from post value instead of staying stuck high.

## 1.0.26 — 16 November 2026

Rilis ini membuat sesi agent yang panjang tetap berjalan: konteks dipadatkan lalu agent melanjutkan tugasnya, dan pesan error kini menyebutkan penyebab sebenarnya.

### Baru

- Pemadatan konteks otomatis seperti Claude Code. Saat percakapan hampir memenuhi jendela konteks model, atau provider menolak permintaan karena terlalu panjang, agent merangkum percakapan lalu melanjutkan tugas, bukan berhenti dengan error. Kartu "Padatkan konteks" menunjukkan berapa token yang dibebaskan.
- Tombol padatkan di sebelah meter konteks di atas composer, untuk memadatkan percakapan sendiri kapan saja.
- Meter konteks kini ter-update langsung selama agent bekerja, bukan hanya setelah selesai.

### Diubah

- Agent lebih konsisten mengikuti instruksi default. Instruksi dikirim sebagai aturan yang wajib diikuti, dan pengingat singkat berisi aturan inti ikut di setiap pesan. Saat web tools menyala, prompt bawaan OpenCode yang bertentangan dengan aturan ini diganti.
- Di model tanpa vision, gambar yang dilampirkan dikirim sebagai file beserta path-nya, sehingga agent tetap bisa memakainya di tools seperti generate gambar. Gambar yang di-paste juga bisa.
- Saat sesi tidak bisa dilanjutkan, riwayat chat yang sangat panjang dipangkas agar muat di jendela konteks model.

### Diperbaiki

- Model vision tidak bisa melihat gambar lampiran saat web tools menyala ("this model does not support image input").
- Di model tanpa vision, membaca gambar atau PDF lewat tool tidak lagi menggagalkan permintaan.
- `/gambar` kini memakai gambar yang dilampirkan di model tanpa vision sebagai referensi.
- "Runtime Acelogic Agents gagal." dan "berhenti dengan kode 1" tanpa detail: error kini menampilkan penyebab sebenarnya, misalnya model melebihi batas output atau konteks penuh, dan giliran yang sebenarnya sudah selesai tidak lagi dilaporkan gagal.
- Peringatan "claude.ai connectors are disabled" tidak lagi muncul di detail error.
- Error konteks penuh dari llama.cpp ("exceeds the available context size") kini dikenali sebagai konteks penuh.

## 1.0.25 — 15 November 2026

Rilis ini membuat agent bisa membuat dan mengedit gambar di GPU Anda sendiri dengan ComfyUI.

### Baru

- Generate gambar dengan ComfyUI lokal. Minta gambar ke agent, atau ketik `/gambar` (juga `/image` atau `/img`) diikuti deskripsi untuk mengirimnya langsung ke ComfyUI tanpa model chat. Aktifkan di Settings → Image generation, tempat Anda memilih model, ukuran, steps, dan sampler, atau memakai workflow ComfyUI sendiri.
- Edit gambar dari referensi: lampirkan hingga 4 gambar lalu jelaskan perubahannya, misalnya "ganti latar belakangnya jadi pantai". Hasilnya mengikuti rasio gambar pertama.
- ComfyUI menyala sendiri. Anda tidak perlu lagi membuka ComfyUI Desktop: aplikasi menemukan instalasi ComfyUI Desktop beserta modelnya, menjalankan ComfyUI di latar belakang saat gambar pertama dibutuhkan, dan mematikannya saat aplikasi ditutup. Anda juga bisa memilih folder ComfyUI lain.
- Pilih GPU untuk ComfyUI. Di komputer dengan lebih dari satu GPU, mode Otomatis menaruh ComfyUI di GPU yang sedang kosong, misalnya bukan GPU yang menjalankan LLM lokal Anda, supaya tidak saling berebut memori. Anda juga bisa memilih GPU sendiri.
- Preview langsung selama gambar dibuat, lengkap dengan hitungan langkah.
- Gambar hasil generate tampil di chat. Klik untuk melihat ukuran penuh, pakai Folder untuk menampilkan file di File Explorer, atau Buka untuk melihatnya di aplikasi default.

## 1.0.24 — 15 November 2026

Rilis ini mengganti skill bawaan dengan kumpulan baru yang lebih terarah, yang mengajarkan agent untuk memverifikasi pekerjaannya, terutama saat memakai model lokal.

### Baru

- 33 skill bawaan untuk pekerjaan fullstack sehari-hari: perencanaan, menelusuri kode, membangun fitur dari database, API, web, hingga Flutter, debugging, review, keamanan, migrasi, penanganan uang dan waktu, background job, integrasi, testing, git, dan deployment.
- Skill yang membuat model lokal lebih andal: pemeriksaan akhir sebelum menjawab, menangani output tool yang panjang tanpa kehilangan hasil, mencatat progres pada tugas panjang, dan berhenti dengan jujur saat buntu alih-alih menebak.

### Diubah

- Skill konvensi sekarang lengkap dengan sendirinya dan tidak lagi membutuhkan project contoh di komputer Anda.

### Dihapus

- 41 skill umum (desain, branding, slide, marketing, penulisan, dan pengantar bahasa pemrograman) yang tumpang tindih dengan kumpulan baru atau tidak berkaitan dengan coding.

## 1.0.23 — 14 November 2026

Rilis ini membuat model lokal seperti Qwen menjalankan tool dengan benar dan menambahkan kepercayaan workspace seperti VS Code.

### Baru

- Saat menambahkan folder, aplikasi bertanya apakah Anda memercayai pembuat file di folder itu. Folder yang dipercaya memuat hook, server MCP, instruksi, dan pengaturan milik proyek. Folder yang tidak dipercaya dibuka dalam Mode Terbatas: agent tetap bekerja tetapi mengabaikan konfigurasi itu. Pilihan Anda diingat.
- Banner Mode Terbatas muncul di atas chat untuk folder yang belum dipercaya, dengan tombol untuk memercayainya nanti.

### Diperbaiki

- Beberapa model Qwen menampilkan pemanggilan tool sebagai teks mentah seperti `<function=bash>` alih-alih menjalankannya. Sekarang pemanggilan itu dijalankan.
- Nama tool dengan huruf besar-kecil berbeda, misalnya `bash` untuk `Bash`, sekarang dikenali.

## 1.0.22 — 14 November 2026

Rilis ini merapikan jawaban dari model kecil.

### Diperbaiki

- Jawaban tidak lagi diakhiri baris template nyasar seperti "skipped: [X], add when [Y]". Beberapa model kecil menyalinnya dari catatan internal agent.
- Agent tidak lagi menyebut layanan terhubung yang dilewati untuk suatu pesan, kecuali memang dibutuhkan.

## 1.0.21 — 14 November 2026

Rilis ini membuat agent menuntaskan pekerjaannya dengan benar: memeriksa perubahannya sendiri, tetap berjalan saat memakai subagent, dan menjaga ruang kerja tetap sinkron seperti VS Code.

### Baru

- **Agent memeriksa hasil kerjanya sendiri.** Setelah mengubah kode, agent menjalankan pemeriksaan proyek Anda, seperti lint, type check, test, atau build, lalu memperbaiki temuannya sebelum melapor. Ini berlaku untuk proyek JavaScript, TypeScript, Python, Go, Rust, Flutter, .NET, Java, dan PHP. Jika tool pemeriksaan belum terpasang, agent memasang dependensi proyek lalu mencoba lagi, tidak melewatkan pemeriksaannya.
- **Ruang kerja memperbarui dirinya sendiri.** File yang dibuat, diubah, atau dihapus di luar aplikasi, serta branch yang diganti dari terminal lain, langsung tampil di panel ruang kerja, bahkan saat agent sedang berjalan.
- **Hapus server MCP.** Buka **Pengaturan → MCP** dan hapus server yang tidak lagi dibutuhkan.

### Ditingkatkan

- **Cari kode tanpa diberi tahu lokasinya.** Jelaskan apa yang ingin diubah, dan agent mencari kode yang tepat sendiri, memeriksa bagian lain yang memakainya, lalu memberi tahu apa saja yang diubah.
- **Satu tempat untuk instruksi agent.** **Pengaturan → Instruksi** menampilkan instruksi agent dalam satu kotak yang bisa diedit. Ubah sesuai kebutuhan, atau klik **Reset ke default** untuk kembali. Instruksinya juga lebih ringkas.
- **Ruang kerja tetap bisa dipakai saat agent bekerja.** Anda bisa memilih, menambah, menghapus, dan me-refresh folder saat agent berjalan.
- **Top bar lebih bersih.** Label repository dan branch dipindah dari top bar. Keduanya tetap bisa dilihat dan diganti di panel Agent.
- **Tidak ada "semua beres" yang terlalu dini.** Jika model mengklaim semuanya lulus sebelum benar-benar memeriksa, jawaban itu disembunyikan dan diganti hasil yang sebenarnya.

### Diperbaiki

- Agent tidak lagi macet saat menyerahkan pekerjaan ke subagent.
- Menghentikan agent lalu mengetik "lanjutkan" atau mengirim pesan baru tetap mempertahankan percakapan, bahkan jika dihentikan tepat saat baru mulai.
- Panel ruang kerja tidak lagi meluber atau tidak bisa di-scroll dan diklik saat beberapa folder dibuka.
- Kotak instruksi di Pengaturan bisa di-scroll.
- Pesan error tidak lagi menyebut LM Studio.

## 1.0.20 — 2 November 2026

Rilis ini membuat agent berguna untuk pertanyaan dan diskusi sehari-hari, tidak lagi melupakan percakapan, dan memberi pengaturan thinking untuk lebih banyak model.

### Baru

- **Pengaturan thinking untuk lebih banyak model.** Model reasoning dari provider OpenAI-compatible mana pun kini mendapat tombol thinking dan pilihan tingkat penalaran: bawaan model, rendah, sedang, atau tinggi. Ini termasuk OpenAI, OpenRouter, DeepSeek, Groq, Gemini, Ollama, vLLM, dan lainnya.
- **Format thinking per model.** Jika model mengabaikan tombol thinking, pilih cara pengaturannya dikirim di **Pengaturan → Koneksi → Format thinking**. Pilihan disimpan untuk model itu. **Otomatis** cocok untuk sebagian besar provider.

### Ditingkatkan

- **Asisten umum, bukan hanya agent coding.** Ngobrol, diskusikan ide, atau ajukan pertanyaan umum dan dapatkan jawaban langsung yang natural, dengan atau tanpa ruang kerja. Tanpa ruang kerja, agent bekerja dalam mode umum dan tetap bisa memakai semua alatnya.
- **Agent mengecek sendiri.** Saat pertanyaan bergantung pada sesuatu yang bisa dicek, seperti spesifikasi komputer Anda, versi terbaru sebuah tool, file Anda, atau layanan yang terhubung, agent mengeceknya dulu tanpa diminta, lalu menjawab. Jika fitur yang dibutuhkan mati, agent tetap menjawab dan memberi tahu fitur mana yang perlu dinyalakan.
- **Layanan yang terhubung selalu terjangkau.** Agent mengetahui semua server MCP yang terhubung, termasuk yang tidak dimuat untuk suatu pesan, dan bisa memakainya saat membantu.
- **Model reasoning lebih cepat dikenali.** Banyak model reasoning terbaru dikenali dari namanya, dan model yang pernah menampilkan proses berpikirnya tetap diingat setelah aplikasi dibuka ulang.

### Diperbaiki

- Agent tidak lagi melupakan percakapan saat Anda menyalakan atau mematikan web tools atau fitur lain, mengganti provider, atau mengganti ruang kerja di chat yang sama. Agent juga tetap ingat apa yang ditemukan alatnya sebelumnya.
- Mematikan **Memori** di Pengaturan tidak lagi membuat agent melupakan chat yang sedang berjalan. Pengaturan ini hanya memengaruhi memori antar-chat.
- Provider yang menolak pengaturan tak dikenal tidak lagi gagal saat thinking dimatikan. Pengaturan thinking yang tidak diterima provider otomatis dibuang.

## 1.0.19 — 23 Oktober 2026

Rilis ini membuat panel preview bekerja seperti tab di VS Code.

### Baru

- **Lebih banyak cara menutup tab.** Klik kanan tab di panel preview untuk menutupnya, menutup semua tab lain, menutup tab di sebelah kanannya, menutup tab yang tidak punya perubahan belum disimpan, atau menutup semuanya. Anda juga bisa menyalin path file, atau alamat halaman di tab browser. Klik tab dengan tombol tengah mouse untuk menutupnya.

### Ditingkatkan

- **Browser hanya terbuka saat dibutuhkan.** Panel preview tidak lagi langsung membuka browser. Buka browser lewat tombol globe di bagian atas panel, atau lewat **Buka di browser** pada file HTML. Tab browser bisa ditutup seperti tab lain, dan namanya menampilkan situs yang sedang dibuka.
- **Konfirmasi lebih sedikit.** Saat Anda menutup beberapa tab yang punya perubahan belum disimpan, Anda cukup ditanya sekali, tidak lagi satu per satu.

### Diperbaiki

- Browser tidak lagi membuka halaman terakhir dari sesi sebelumnya, jadi dev server lokal yang sudah Anda matikan tidak dimuat saat preview dibuka.

## 1.0.18 — 19 Oktober 2026

Rilis ini membuat Anda bisa menjawab pertanyaan agent dengan sekali klik, menampilkan apa saja yang berubah di sebuah file, dan membuat Stop serta lanjutkan bekerja sesuai harapan.

### Baru

- **Jawab agent dengan sekali klik.** Saat agent perlu Anda memilih, pilihannya muncul di atas kotak pesan. Pilih satu atau lebih, tulis jawaban sendiri di **Lainnya**, atau **Lewati**, lalu agent melanjutkan dengan jawaban Anda.
- **Lihat apa yang berubah di editor.** File yang dibuka di editor preview menampilkan garis berwarna di samping nomor baris, seperti di VS Code: hijau untuk baris baru, biru untuk baris yang diubah, dan tanda merah di tempat baris dihapus. Klik garisnya untuk melihat teks asli dan membatalkan perubahan itu. Toolbar menampilkan jumlah baris yang ditambah dan dihapus, dengan tombol (atau `Alt+F5` / `Shift+Alt+F5`) untuk berpindah antar perubahan.
- **Notifikasi pembaruan di semua halaman.** Ikon lonceng di bar atas menampilkan progres unduhan versi baru, memberi tahu saat siap dipasang, dan bisa dipakai untuk mengecek pembaruan sendiri.
- **Agent memahami workspace dengan banyak repository.** Agent melihat semua repository di folder workspace Anda, termasuk beberapa repository di dalam satu folder, dan menentukan repository mana yang Anda maksud sebelum mulai bekerja.

### Ditingkatkan

- **Stop benar-benar berhenti.** Menghentikan agent kini juga menghentikan perintah dan unduhan yang sedang dijalankannya, termasuk program yang dijalankan perintah itu. Langkah yang masih berjalan ditandai **Dihentikan**.
- **Lanjutkan setelah Stop.** Saat Anda menghentikan agent lalu mengirim pesan lagi di chat yang sama, agent melanjutkan dari titik terakhir dan tidak lupa apa yang sedang dikerjakannya.
- **Daftar aktivitas lebih rapi.** Saat model sempat memanggil tool yang tidak ada lalu memperbaikinya sendiri, percobaan itu tidak lagi ditampilkan sebagai kegagalan.

### Diperbaiki

- Agent tidak lagi menunggu tanpa akhir setelah menanyakan pilihan.
- Menyalakan kembali tools di Settings kini langsung berlaku di chat yang sama; sebelumnya agent bisa terus bilang tidak ada tool yang tersedia.

## 1.0.17 — 13 Oktober 2026

Rilis ini menampilkan sekilas file mana saja di workspace yang berubah.

### Baru

- **File yang berubah ditandai di workspace.** Di daftar file, file yang diubah berwarna kuning dengan **M**, file baru hijau dengan **U** (atau **A** setelah di-stage), file yang diganti nama biru dengan **R**, dan konflik merge merah dengan **!**. Folder yang berisi perubahan diberi titik, jadi Anda tahu folder mana yang perlu dibuka. Arahkan kursor ke file untuk melihat statusnya.
- **Diperbarui saat agent bekerja.** Daftar file dan tandanya diperbarui setiap kali agent mengedit file atau menjalankan perintah.

Tanda diambil dari Git, jadi muncul di folder yang merupakan repo Git dan mencakup semua perubahan yang belum di-commit, bukan hanya buatan agent.

## 1.0.16 — 13 Oktober 2026

Rilis ini membuat agent terus bekerja sampai tugas selesai dan membuat pergantian model di tengah chat berjalan dengan benar.

### Ditingkatkan

- **Agent tidak lagi berhenti di tengah jalan.** Kalau model menyebut langkah berikutnya tetapi berhenti tanpa mengerjakannya, atau memberi balasan kosong di tengah tugas, agent diminta melanjutkan. Rencana tugas yang panjang terus berjalan selama agent masih membuat kemajuan.
- **Koneksi yang putus tidak lagi mengakhiri tugas diam-diam.** Kalau koneksi ke provider terputus di tengah balasan, permintaan dicoba ulang; kalau tetap gagal, muncul pesan yang jelas, bukan balasan yang tiba-tiba berhenti.

### Baru

- **Nama model di setiap balasan.** Statistik di bawah balasan menampilkan model yang menulisnya, jadi tetap jelas setelah Anda berganti model dalam chat yang sama.

### Diperbaiki

- Setelah berganti model dalam chat yang sama, batas konteks dan pemadatan otomatis kini mengikuti model yang sedang dipakai, bukan model sebelumnya (server sejenis llama.cpp).
- Balasan panjang dari OpenAI API dan akun ChatGPT tidak lagi terputus setelah 5 menit.
- Pemanggilan tool dalam format XML yang dipakai sebagian model Qwen kini dijalankan, bukan tampil sebagai teks lalu mengakhiri giliran.

## 1.0.15 — 10 Oktober 2026

Rilis ini menambahkan sejumlah skill desain untuk agent dan membuat skill yang sudah ada berfungsi penuh.

### Baru

- **Skill desain.** Agent kini bisa membantu identitas brand, design token dan design system, styling UI dengan shadcn/ui dan Tailwind, presentasi HTML, serta banner untuk media sosial dan iklan. Setiap skill membawa script, data, dan referensinya sendiri.
- **Skill graf pengetahuan kode.** Memandu agent menelusuri struktur proyek (arsitektur, pemanggil fungsi, alur pemanggilan, dampak perubahan) saat server MCP codebase-memory terhubung.

### Ditingkatkan

- **Skill bawaan lengkap.** Skill UI/UX dan skill pembuat skill kini menyertakan data pencarian dan script pembantunya, jadi pencarian dan tool-nya benar-benar jalan, bukan hanya panduan tertulis.

### Diubah

- Skill bawaan untuk Word, PDF, PowerPoint, dan Excel dihapus. Agent tetap bisa membaca dan membuat berkas tersebut dengan tool standar.

Sebagian script desain membutuhkan Python terpasang di komputer. Pembuatan logo dan ikon juga membutuhkan API key Gemini.

## 1.0.14 — 10 Oktober 2026

Rilis ini membuat provider OpenAI-compatible bisa mengirim header sendiri, merapikan pengaturan koneksi, dan meningkatkan kualitas kode yang ditulis agent.

### Baru

- **Header kustom untuk provider OpenAI-compatible.** Settings → Koneksi → *Header kustom* menambahkan header HTTP di setiap permintaan ke provider itu, untuk layanan yang butuh header sendiri seperti `X-Api-Key`, `api-key`, atau ID organisasi. Header bernama `Authorization` menggantikan token API. Nilai header disamarkan seperti token dan ikut terhapus lewat *Hapus koneksi*.
- **Skill struktur proyek.** Skill bawaan baru berisi praktik terbaik untuk menyiapkan backend, frontend web, dan aplikasi mobile: dependensi, struktur folder, konfigurasi, penanganan error, migrasi database, dan deploy. Agent memakainya saat membuat proyek atau menambah fitur.

### Ditingkatkan

- **OpenAI jadi satu.** Settings → Koneksi kini hanya punya dua provider: *Kompatibel OpenAI* dan *OpenAI*. Di OpenAI, pilih metode masuk: *API key* atau *Akun ChatGPT (OAuth)*.
- **Kode dari agent lebih baik.** Agent mengikuti gaya dan konvensi proyek yang sudah ada, tidak menaruh konfigurasi dan secret di kode, tidak menampilkan error teknis ke pengguna aplikasi Anda, dan tidak commit, push, atau deploy kecuali diminta.
- **Settings → Preferensi.** Bagian *Perilaku* kini bernama *Preferensi*, karena isinya pilihan bahasa, tema, memori, dan cache.

## 1.0.13 — 5 Oktober 2026

Rilis ini memungkinkan melampirkan berkas apa pun ke pesan, menjaga cache aplikasi tetap ringan, dan membuat kode serta link di jawaban mudah dipakai.

### Baru

- **Lampirkan berkas.** Tombol penjepit kertas di composer kini bisa melampirkan berkas apa pun, bukan hanya gambar. Berkas juga bisa di-drag ke composer atau di-paste. Maksimal 8 lampiran per pesan.
  - Berkas teks sampai 256 KB (kode, Markdown, JSON, CSV, log…) dikirim bersama pesan, jadi model apa pun bisa membacanya.
  - Berkas yang lebih besar atau biner (PDF, ZIP, Word…) dikirim berupa path-nya, lalu agent membacanya dengan tool-nya.
  - Model vision tetap menerima gambar sebagai gambar.
- **Pembersihan cache otomatis.** Settings → Perilaku → *Bersihkan cache otomatis* menghapus cache aplikasi setiap 30 hari secara default (pilihan 7, 14, 30, 60, atau 90 hari). *Bersihkan sekarang* menampilkan ukuran cache saat ini dan langsung menghapusnya. Riwayat chat, memori, pengaturan, dan model suara yang sudah diunduh tetap aman.
- **Salin kode.** Blok kode di jawaban punya tombol *Salin*, dan kode atau command inline seperti `npm run build` bisa disalin dengan sekali klik.
- **Link bisa diklik.** Link di jawaban, termasuk link Markdown, terbuka di browser default.

### Ditingkatkan

- Lampiran tampil di dalam kotak pesan sebagai kartu rapi berisi nama, jenis, dan ukuran berkas, serta mengikuti tema yang dipilih.

### Diperbaiki

- Kode inline di jawaban tampil persis seperti aslinya. Nama seperti `my_var_name` dulu kehilangan garis bawahnya.
- Berkas yang di-drop di luar kotak pesan tidak lagi menimpa jendela aplikasi, dan link tidak bisa lagi terbuka di jendela aplikasi baru.

## 1.0.12 — 4 Oktober 2026

Rilis ini membuat jelas kenapa agent berhenti, dan memperbaiki jawaban yang hilang di runtime ChatGPT/OpenCode.

### Baru

- **Pesan error provider yang jelas.** Saat provider AI menolak permintaan, chat menyebutkan penyebab dan langkah berikutnya, lalu menampilkan pesan asli dari provider:
  - kena rate limit, berikut lama menunggu jika provider memberitahukannya
  - kuota atau saldo habis
  - API key ditolak, atau akses ke model tidak diizinkan
  - model atau endpoint tidak ditemukan
  - percakapan melebihi batas konteks model
  - provider timeout, sibuk, atau mengalami gangguan
  - server model tidak bisa dihubungi (misalnya LM Studio belum jalan)
- **Status saat mencoba ulang.** Kedua runtime mencoba ulang sendiri saat kena rate limit atau provider sibuk. Selama menunggu, status bar dan composer menampilkan alasannya, dengan hitung mundur bila provider memberitahukan waktunya, misalnya *Kena rate limit provider — mencoba lagi dalam 18 dtk*.
- **Hapus koneksi OpenAI-compatible tersimpan.** Settings → Koneksi → *Hapus koneksi* membuang URL dan token API yang tersimpan, termasuk sisa pengaturan versi lama yang dulu muncul lagi setelah aplikasi dibuka ulang.

### Diperbaiki

- **Jawaban tidak lagi hilang di ChatGPT dan model lain yang memakai runtime OpenCode.** Mulai pesan kedua dalam satu sesi, jawaban kadang sudah dibuat model tetapi tidak pernah tampil, dan giliran berakhir tanpa pesan. Aplikasi kini menunggu aliran event runtime tersambung sebelum mengirim, dan melengkapi teks yang masih terlewat dari hasil akhir.
- Jika model selesai tanpa jawaban sama sekali, chat kini memberi tahu, bukan kosong begitu saja.
- Runtime OpenCode diberi waktu 90 detik untuk menyala (sebelumnya 15), sehingga pembukaan pertama di komputer lambat atau yang sedang dipindai antivirus tidak lagi gagal dengan *startup timed out*. Jika tetap terjadi, pesan errornya menunjuk ke antivirus dan log OpenCode.
- Ditanya soal suara, agent sebelumnya menjawab aplikasi tidak punya fitur itu. Sekarang agent mengenal fitur aplikasinya sendiri (dikte, live voice, berbagi layar dan kamera, panel pratinjau, terminal, dan lainnya) dan menunjukkannya.

## 1.0.11 — 1 Oktober 2026

### Baru

- Menu klik kanan di composer (Tempel, Potong, Salin, Pilih Semua) dan Salin untuk teks yang dipilih di gelembung chat.
- Tempel screenshot dan gambar langsung dari clipboard ke composer.

### Ditingkatkan

- Pemakaian token lebih rendah dan stabil: sesi yang dilanjutkan tidak lagi mengirim ulang seluruh riwayat, dan prompt sistem tetap sama di setiap giliran sehingga cache provider tetap bekerja.

### Diperbaiki

- Pesan error lebih jelas saat runtime agent gagal dijalankan, dan folder workspace diperiksa sebelum sesi dimulai.

## 1.0.10 — 25 September 2026

Rilis ini menekan biaya token setiap pesan, membuat pekerjaan panjang di model lokal lebih stabil, dan menambahkan panel pratinjau untuk file dan halaman web.

### Baru

- **Panel pratinjau.** Tombol `</>` di topbar membuka panel di samping chat, dengan dua jenis tab:
  - **File.** Klik file mana pun di pohon workspace untuk membukanya di editor kode dengan syntax highlighting. Simpan dengan `Ctrl+S`. Line ending (CRLF/LF) tidak diubah. Kalau file sudah berubah di disk sejak dibuka, penyimpanan ditolak supaya perubahan dari luar tidak tertimpa. Markdown langsung tampil ter-render dan bisa dialihkan ke kode sumbernya. Gambar tampil sebagai gambar. Setelah agent selesai satu giliran, tab yang belum Anda edit dimuat ulang dengan hasil kerjanya.
  - **Browser.** Buka dev server lokal, situs web, atau file HTML dari workspace. Alamat singkat juga diterima: `5173` otomatis menjadi `http://localhost:5173`. Tersedia tombol mundur, maju, muat ulang, DevTools, dan buka di browser sistem. Halaman berjalan dalam sandbox tanpa akses ke aplikasi.
- **Satu daftar model untuk semua provider yang tersambung.** Model dari server Kompatibel OpenAI, API key OpenAI, dan akun ChatGPT dimuat bersamaan, dikelompokkan per provider. Memilih model otomatis berpindah ke provider-nya. Tab provider di Settings → Koneksi kini hanya untuk mengatur masing-masing provider. Kalau satu provider sedang offline, model dari provider lain tetap tampil dan error provider tersebut ditampilkan di Settings.
- **Agent bisa menambahkan repositori ke workspace.** Minta agent menambahkan folder lokal atau meng-clone repositori, dan hasilnya langsung masuk daftar workspace. Hanya tersedia di mode Full akses. Dialog kepercayaan workspace tetap muncul sebelum config dari repositori tersebut dijalankan.
- **Agent tahu fitur aplikasi mana yang sedang mati.** Kalau permintaan butuh fitur yang dinonaktifkan (alat web, kontrol perangkat, MCP, embedding, memori, atau Full akses), agent menyebut fiturnya dan letak persis tombolnya dengan label yang sama seperti di aplikasi. Agent tidak lagi mencari jalan pintas atau mengaku berhasil padahal tidak.

### Peningkatan

- **Pemakaian token per pesan jauh lebih kecil.** Sapaan sederhana sebelumnya memakan sekitar 18 ribu token, sekarang sekitar 6 ribu. Agent kini memakai system prompt yang lebih ringkas dan hanya menerima tool yang benar-benar dipakai. Daftar skill hanya berisi skill milik aplikasi. Server MCP hanya ikut dikirim saat pesan membutuhkannya: pertanyaan tentang struktur kode, pesan yang menyebut nama server atau tool-nya, lanjutan dari giliran yang sudah memakainya, atau yang cocok dengan tool-nya menurut embedding (bila embedding aktif).
- **Setiap giliran yang mengubah file diakhiri ringkasan.** Kalau agent berhenti tanpa menjelaskan hasil editnya, agent diminta satu kali untuk menjelaskan tiap file yang berubah, apa yang diubah dan bagaimana caranya, serta pengecekan apa saja yang benar-benar dijalankan. Kalau agent tetap diam, aplikasi menampilkan daftar file yang berubah beserta jumlah baris yang ditambah dan dihapus.
- **Model lokal yang lambat tidak lagi terputus.** Memproses prompt panjang di hardware lokal bisa memakan lebih dari lima menit. Sebelumnya, koneksi diputus tepat di menit kelima dan permintaan diulang dari awal beberapa kali sebelum gagal. Sekarang koneksi dijaga tetap hidup selama model bekerja, dengan batas tunggu hingga 30 menit di runtime Claude. Berlaku untuk kedua runtime.
- **Sambung ulang otomatis.** Kalau provider sempat tidak bisa dihubungi (sedang restart, atau membalas 502/503/504), permintaan dicoba lagi setelah 1, 3, dan 7 detik, dan baris status menampilkan *Menyambung ulang ke provider…*. Gangguan hingga sekitar 30 detik pulih sendiri tanpa memutus giliran.

### Perbaikan

- Berpindah dari provider lain ke ChatGPT bisa tertahan di loading tanpa model yang muncul. Penyebabnya: pengecekan model me-restart runtime ChatGPT saat status akun dan daftar model masih diambil.
- Berganti provider saat daftar model masih dimuat bisa terlewat, sehingga daftarnya tidak diperbarui sampai di-refresh manual.

### Perubahan

- Tool subagent dihapus dari runtime Claude. Setiap subagent mengirim ulang seluruh prompt, sehingga pemakaian token di model lokal berlipat. Pencarian sekarang dikerjakan langsung oleh agent utama.

## Versi sebelumnya

Catatan untuk 1.0.9 ke bawah ada di [halaman rilis](https://github.com/Acelogicdev/Acelogic-Agents-Releases/releases) masing-masing versi.
