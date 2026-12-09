# Acelogic Agents

<p align="center">
  <img src="screenshots/chat.png" alt="Acelogic Agents: kolom chat, pemilih model, dan panel status agent" width="900">
</p>

<p align="center">
  <b>Coding agent desktop yang bekerja langsung di folder proyek Anda.</b><br>
  Membaca kode, mengedit file, menjalankan perintah, memeriksa hasilnya sendiri, dan melapor saat selesai.<br>
  Pakai model lokal (LM Studio, llama.cpp, Ollama, vLLM), OpenAI API, atau akun ChatGPT Plus/Pro.
</p>

<p align="center">
  <a href="https://github.com/Acelogicdev/Acelogic-Agents-Releases/releases/latest"><b>⬇ Unduh versi terbaru</b></a>
  &nbsp;·&nbsp; <a href="CHANGELOG.id.md">Catatan perubahan</a>
  &nbsp;·&nbsp; <a href="CHANGELOG.md">Changelog (English)</a>
  &nbsp;·&nbsp; <a href="#english">English</a>
</p>

Repositori ini hanya berisi installer resmi dan catatan rilis. Kode sumber aplikasi tidak disimpan di sini.

## Sekilas

| | |
|---|---|
| 🤖 **Agent yang menyelesaikan tugas** | Merencanakan, mengedit, menjalankan lint/typecheck/test/build, memperbaiki error, lalu meringkas apa yang berubah. |
| 🔌 **Model bebas pilih** | Server OpenAI-compatible apa pun, OpenAI API key, atau login ChatGPT Plus/Pro. Semua model tampil di satu daftar. |
| 📱 **Remote dari Telegram** | Beri tugas dari HP, pantau progres live, jawab pertanyaan agent, kirim dan terima file. |
| 🎙️ **Suara, layar, dan kamera** | Dikte, live voice tanpa tangan, dan agent yang bisa melihat layar atau kamera Anda. |
| 📄 **Dokumen dan gambar** | Membaca PDF/Word/Excel, membuat PDF/DOCX/XLSX/CSV/HTML, dan membuat gambar dengan ComfyUI lokal. |
| 💸 **Hemat token** | Output perintah dipadatkan RTK (60–90% lebih hemat), prompt awal kecil, dan konteks dipadatkan otomatis. |
| 🧠 **Ingat dan belajar** | Memori lintas sesi, 52 skill bawaan, pencarian kode semantik, dan server MCP. |
| 🔒 **Aman secara bawaan** | Mode Read-only / Full akses, trust workspace seperti VS Code, dan log audit untuk remote. |

## Unduh

Ambil versi terbaru di halaman **[Releases](https://github.com/Acelogicdev/Acelogic-Agents-Releases/releases/latest)**.

| Sistem | File |
|---|---|
| Windows 10/11 (x64) | `Acelogic-Agents-<versi>-x64-Setup.exe` |
| Linux (x64) | `Acelogic-Agents-<versi>-x86_64.AppImage` atau `.deb` (jika tersedia di rilis tersebut) |

Aplikasi memperbarui dirinya sendiri: mengecek halaman Releases 10 detik setelah dibuka lalu setiap 4 jam, mengunduh di latar belakang, dan menawarkan **Restart & perbarui** lewat lonceng di bilah atas.

## Semua fitur

### 🤖 Agent yang bekerja sampai selesai

- Membaca, mencari (glob, grep, rg), mengedit, dan menulis file, menjalankan perintah shell, dan memakai Git.
- **Memeriksa hasilnya sendiri.** Setelah mengedit kode, agent menjalankan lint, type check, test, atau build proyek dan memperbaiki temuannya sebelum melapor. Didukung untuk JavaScript, TypeScript, Python, Go, Rust, Flutter, .NET, Java, dan PHP. Proyek tanpa test mendapat test kecil yang terfokus memakai runner bawaan bahasanya.
- **Rencana kerja yang terlihat**, timeline aktivitas per langkah (thinking, tool, perintah shell dengan durasinya, kartu perubahan file), progres live dalam token/detik, dan ringkasan setiap file yang diubah di akhir giliran.
- **Bertanya lewat tombol.** Saat agent butuh keputusan, pilihannya muncul di atas kotak pesan: pilih satu, pilih beberapa, tulis jawaban sendiri, atau lewati.
- **Stop benar-benar berhenti**, termasuk perintah dan program yang dijalankan agent. Kirim pesan lagi dan agent melanjutkan dari titik terakhir.
- **Chat di latar belakang.** Buka chat baru atau sesi lain saat agent bekerja; pekerjaan sebelumnya tetap berjalan, ditandai titik berdenyut, dan hasilnya tersimpan otomatis.
- **Konteks dipadatkan otomatis** saat mendekati batas model, plus tombol padatkan manual dan meteran konteks yang diperbarui live.
- **Paham bahasa sehari-hari.** Slang, singkatan, salah ketik, dan campuran bahasa dimengerti; "ya" atau "lanjut" menjalankan usulan sebelumnya. Opsional: **terjemahan otomatis** prompt ke bahasa Inggris (tanpa API key) agar model kecil lebih patuh.
- **Asisten umum juga.** Tanpa workspace, agent tetap bisa diajak diskusi, menjawab pertanyaan, dan mengecek fakta (spesifikasi komputer, versi terbaru sebuah tool, layanan terhubung) sebelum menjawab.
- **Memori lintas sesi** yang diisi agent sendiri: preferensi, fakta, dan keputusan penting diingat di semua percakapan. Cukup satu sakelar untuk mematikan atau mereset.
- **Instruksi kustom** yang bisa diedit dan dikembalikan ke bawaan kapan saja.

### 📂 Workspace dan editor

- Beberapa folder sekaligus, dengan atau tanpa Git, termasuk beberapa repository dalam satu folder.
- **Trust workspace seperti VS Code.** Folder tak tepercaya terbuka dalam Restricted Mode: agent tetap bekerja tetapi mengabaikan hook, MCP, dan instruksi milik proyek itu.
- Penanda status Git di daftar file (**M**, **U**, **A**, **R**, **!**), folder berisi perubahan diberi titik, dan perubahan dari luar aplikasi langsung terlihat.
- Panel Git (status, branch, checkout), terminal terintegrasi, dan panel samping yang bisa diubah lebarnya.
- **Panel preview** di samping chat:
  - Editor kode dengan syntax highlighting, simpan `Ctrl+S`, dan bar perubahan di samping nomor baris seperti VS Code.
  - Preview Markdown, gambar, PDF, XLSX, CSV/TSV, dan DOCX.
  - **Browser bawaan** untuk dev server lokal (`5173` → `http://localhost:5173`), situs web, atau file HTML, lengkap dengan DevTools; halaman berjalan dalam sandbox.
- Agent bisa menambah folder atau meng-clone repository ke workspace (khusus Full akses).

### 📄 Dokumen, file, dan gambar

- **Membaca dokumen:** PDF (teks per halaman), DOCX (heading, list, tabel), dan XLSX/XLSM (semua sheet, nilai, dan formula) hingga 50 MB, di semua mode termasuk Read-only.
- **Membuat dokumen jadi:** PDF, DOCX, XLSX (banyak sheet, format angka, tanggal, formula), CSV, TSV, HTML, Markdown, TXT, JSON, XML, dan SVG. File baru langsung terbuka di preview.
- **Lampirkan apa saja:** tombol penjepit, drag & drop, atau paste (termasuk screenshot), sampai 8 lampiran per pesan.
- **Membuat dan mengedit gambar di GPU sendiri** lewat ComfyUI lokal. Minta ke agent atau ketik `/gambar <deskripsi>`. Edit dari hingga 4 gambar referensi, preview live per langkah, pilih GPU otomatis atau manual, dan ComfyUI dinyalakan serta dimatikan sendiri oleh aplikasi.

### 🔌 Model dan provider

<p align="center">
  <img src="screenshots/compatible-openai.png" alt="Pengaturan koneksi provider OpenAI-compatible" width="900">
</p>

- **OpenAI-compatible:** LM Studio, llama.cpp, Ollama, vLLM, OpenRouter, atau router model apa pun, dengan token dan header kustom (`X-Api-Key`, `api-key`). Daftar model dibaca otomatis dari `/v1/models`.
- **OpenAI** dengan API key, atau **akun ChatGPT Plus/Pro** lewat login browser tanpa API key.
- **Satu daftar model** untuk semua provider yang terhubung, dikelompokkan dan bisa dicari. Nama model tampil di setiap balasan.
- **Thinking dan reasoning effort** mengikuti level yang didukung tiap model, dengan format thinking per model dan **batas thinking** untuk model lokal agar tidak berpikir terlalu lama.
- **Sampling per model** (temperature, Top P, Top K, Min P, presence penalty) dengan rekomendasi sekali klik untuk keluarga Qwen.
- **Ramah model lokal:** tool call yang bocor sebagai teks (`<tool_call>`, `<function=...>`) tetap dijalankan, nama tool yang salah huruf dibetulkan, dan model lambat tidak terputus karena timeout.
- **Error yang jelas:** rate limit (dengan waktu tunggu), kuota habis, API key ditolak, model tidak ditemukan, atau konteks penuh, plus coba ulang dan sambung ulang otomatis.
- **Web search dan web fetch** dari toolbar chat, juga untuk model lokal tanpa API key pencarian.

### 💸 Hemat token

- **RTK** memadatkan output perintah shell (git, grep, rg, ls, tree, log) hingga 60–90% lebih hemat. Sudah dibundel di installer dan aktif secara bawaan.
- **Headroom** (opsional) memadatkan prompt sebelum sampai ke model OpenAI-compatible.
- Prompt awal kecil: sapaan sederhana sekitar 6 ribu token. Skill dan server MCP hanya dikirim saat dibutuhkan.

### 🧠 Skill, pencarian semantik, dan MCP

- **52 skill bawaan** yang dimuat otomatis saat relevan: perencanaan, fitur fullstack, debugging, review kode, keamanan, migrasi database, test (termasuk TDD), Git, rilis, desain UI, tipografi, laporan, dan konvensi platform Acelogic (backend, dashboard, web, Flutter). Tambahkan skill Anda sendiri kapan saja.
- **Embedding** (default Jina `jina-embeddings-v3`) memilih skill paling relevan per pesan dan memberi agent tool `semantic_search` untuk mencari kode berdasarkan makna.
- **Server MCP** lewat stdio, HTTP, atau SSE. Impor sekali klik dari Claude Code, Claude Desktop, Cursor, atau Windsurf, atau dari file JSON (format Claude, Cursor, Windsurf, VS Code, Gemini CLI, dan OpenCode dikenali). `.mcp.json` per proyek ikut dibaca.
- Dukungan knowledge graph kode (codebase-memory MCP) untuk pertanyaan arsitektur, rantai pemanggilan, dan dampak perubahan.

### 📱 Remote lewat Telegram

- Hubungkan bot Telegram buatan Anda dengan kode sekali pakai; satu desktop hanya bisa dikendalikan satu akun.
- Kirim pesan untuk memberi tugas, pantau progres live (status, langkah tool, teks yang sedang ditulis), dan terima jawaban akhir di HP.
- Perintah `/status`, `/new`, `/stop`, `/sessions`, `/history`, `/model`, `/workspace`, `/mode`, dan `/help`.
- Pertanyaan agent dan izin workspace muncul sebagai tombol. Foto dan file yang Anda kirim menjadi lampiran, dan file atau gambar buatan agent dikirim balik.
- Hanya-baca secara bawaan; akses penuh harus diizinkan dulu di desktop. Kontrol perangkat selalu mati dari Telegram. Token bot disimpan terenkripsi dan setiap aksi tercatat di log audit.

### 🎙️ Suara, layar, dan kamera

<p align="center">
  <img src="screenshots/live-voice.png" alt="Live voice layar penuh: orb dan gelombang suara yang bergerak mengikuti mikrofon" width="900">
</p>

- **Dikte:** klik mikrofon, bicara, lalu edit transkripsinya sebelum dikirim.
- **Live voice layar penuh:** jeda bicara otomatis mengirim pesan, jawaban dibacakan, lalu mikrofon mendengar lagi. Bicara saat agent membaca untuk memotongnya.
- **Transkripsi lokal** dengan Whisper (Base, Small, atau Large v3 Turbo; WebGPU bila ada, CPU sebagai cadangan) dan deteksi bahasa campuran Indonesia–Inggris. Untuk komputer tanpa GPU tersedia Cloudflare Workers AI.
- **Suara pembaca** pilihan (termasuk suara Indonesia asli seperti *Microsoft Andika*), enam gaya bicara, serta slider kecepatan dan nada. Pilih mikrofon bila ada lebih dari satu.
- **Bagikan layar dan kamera:** gambar terbaru ikut terkirim setiap kali Anda selesai bicara (butuh model vision).

### 🖱️ Kontrol perangkat (Windows)

- Screenshot, klik, drag, scroll, mengetik, shortcut (`ctrl+c`, `alt+tab`, `win+d`), membuka dan menutup aplikasi, berpindah jendela, volume dan media, clipboard, dan kunci layar, di monitor mana pun.
- Tool `run_command` untuk menjalankan PowerShell di seluruh komputer.
- Hanya aktif bila tombol kursor di toolbar dinyalakan **dan** mode Full akses dipilih.

### 🎨 Tampilan dan kenyamanan

<p align="center">
  <img src="screenshots/preference.png" alt="Pengaturan preferensi: bahasa, tema, dan aksen" width="900">
</p>

- 10 tema (Dark, Light, Graphite, Midnight, Aurora, Forest, Ocean, Sunset, Mist, Sakura) plus **Ikuti sistem**, dengan 9 warna aksen atau warna kustom.
- Antarmuka dalam bahasa Indonesia dan Inggris.
- Salin kode sekali klik, link yang bisa diklik, menu klik kanan, dan statistik pesan (token, tok/s, durasi).
- Pembersihan cache otomatis (7–90 hari) tanpa menyentuh chat, memori, atau model suara.

## Instalasi

**Windows:** jalankan `Setup.exe`, pilih folder instalasi, lalu buka Acelogic Agents dari Start Menu atau shortcut desktop.

**Linux (AppImage)**

```bash
chmod +x Acelogic-Agents-*.AppImage
./Acelogic-Agents-*.AppImage
```

**Linux (deb)**

```bash
sudo apt install ./Acelogic-Agents-*.deb
```

## Mulai dalam 3 langkah

1. Buka **Pengaturan → Koneksi** dan pilih provider: isi base URL server OpenAI-compatible (default `http://127.0.0.1:1234`), tempel API key OpenAI, atau login akun ChatGPT.
2. Tambahkan folder proyek di panel workspace dan pilih apakah Anda memercayai folder tersebut.
3. Pilih model dan mode izin di composer, lalu ketik tugas Anda.

Model tanpa kemampuan tool calling dinonaktifkan karena aplikasi berjalan dalam mode agent.

## Catatan penting

- **Mode izin.** Read-only memblokir penulisan file, perintah shell, server MCP buatan pengguna, dan semua aksi perangkat. Full akses menjalankan semuanya tanpa konfirmasi.
- **Kontrol perangkat** hanya aktif saat tombol kursor di toolbar dinyalakan dan mode Full akses dipilih. Jendela yang berjalan sebagai Administrator tidak bisa dikendalikan. Mouse, keyboard, dan jendela saat ini hanya didukung di Windows.
- **Kamera dan layar** hanya dikirim ke provider model yang Anda pakai, dan hanya saat tombolnya aktif.
- **Embedding** mengirim potongan kode workspace ke provider embedding. Aktifkan hanya untuk proyek yang boleh dikirim ke layanan tersebut.
- **Impor MCP** dari file menjalankan perintah server lokal (stdio) di dalamnya. Impor hanya file yang Anda percaya.
- **Remote Telegram** membutuhkan aplikasi tetap berjalan di PC.
- **Suara pembaca** memakai suara bawaan sistem operasi. Untuk menambah suara di Windows, buka Settings → Time & language → Speech, lalu buka ulang aplikasi.
- **Transkripsi terbaik** membutuhkan GPU. Tanpa GPU, pilih model Seimbang (Whisper Small) atau Cloudflare.
- File `latest.yml`, `latest-linux.yml`, dan `.blockmap` di setiap rilis dipakai oleh pembaruan otomatis. Jangan dihapus.

---

## English

**Acelogic Agents is a desktop coding agent that works inside your project folder.** It reads code, edits files, runs commands, checks its own work, and reports back when it is done, with models from LM Studio, llama.cpp, Ollama, vLLM, the OpenAI API, or a ChatGPT Plus/Pro account. This repository only hosts the official installers and release notes; see the [changelog](CHANGELOG.md) for what is new in each version.

**[⬇ Download the latest version](https://github.com/Acelogicdev/Acelogic-Agents-Releases/releases/latest)** for Windows 10/11 (x64) or Linux (AppImage, deb). The app updates itself.

### Features

- **An agent that finishes the job.** File, search, shell, and Git tools; it runs your project's lint, type checks, tests, or build and fixes what they find (JavaScript, TypeScript, Python, Go, Rust, Flutter, .NET, Java, PHP), writes a small test when a project has none, and ends each turn with a summary of every changed file.
- **Visible work.** A task plan, a step-by-step activity timeline, live tokens per second, clickable answers when the agent needs a decision, a real Stop, and chats that keep running in the background while you start another.
- **Long sessions.** Automatic context compaction, memory across sessions that the agent fills itself, editable custom instructions, and optional automatic translation of prompts to English.
- **Workspace and editor.** Multiple folders with or without Git, VS Code-style workspace trust and Restricted Mode, Git status markers, a Git panel, a built-in terminal, and a preview panel with a code editor, change gutter, Markdown, image, PDF, XLSX, CSV, and DOCX previews, and a sandboxed browser with DevTools.
- **Documents and images.** Read PDF, DOCX, and XLSX up to 50 MB; create PDF, DOCX, XLSX with formulas, CSV, HTML, Markdown, JSON, XML, and SVG; attach up to 8 files; generate and edit images on your own GPU with a local ComfyUI that the app starts and stops for you.
- **Any model.** OpenAI-compatible servers with custom headers, an OpenAI API key, or a ChatGPT account, all in one model list; per-model thinking effort and format, a thinking limit for local models, per-model sampling with Qwen presets, recovery of tool calls that local models write as text, clear provider errors, automatic retries, and web search and fetch.
- **Token saving.** RTK compresses shell output by 60–90% and ships with the installer; optional Headroom prompt compression; a small starting prompt with skills and MCP servers sent only when needed.
- **Skills and MCP.** 52 built-in skills, your own skills, embedding-based skill routing and `semantic_search`, and MCP servers over stdio, HTTP, or SSE with one-click import from Claude Code, Claude Desktop, Cursor, and Windsurf or from JSON files.
- **Telegram remote.** Pair your own bot, send tasks from your phone, watch live progress, answer agent questions with buttons, and send or receive files. Read-only by default, device control always off, encrypted token, and an audit log.
- **Voice, screen, and camera.** Dictation, full-screen hands-free live voice you can interrupt, on-device Whisper or Cloudflare Workers AI transcription, selectable reader voices, and screen and camera sharing with vision models.
- **Device control on Windows.** Screenshots, clicks, typing, shortcuts, apps, windows, media, clipboard, and PowerShell across every monitor, only with the toggle on and Full access chosen.
- **Comfort.** Ten themes plus Follow system, nine accent colors or your own, Indonesian and English UI, one-click code copy, and automatic cache cleanup.
