<p align="center">
  <img src="banner.png" alt="Obrol: chat, telepon, nonton dan musik bareng" width="100%">
</p>

<h1 align="center">Obrol</h1>

<p align="center">
  <a href="../../actions/workflows/apk.yml"><img src="../../actions/workflows/apk.yml/badge.svg" alt="Status build"></a>
</p>

<p align="center">
  <a href="#versi-terbaru"><img src="https://img.shields.io/badge/Versi_terbaru-00a884?style=for-the-badge" alt="Versi terbaru"></a>
  <a href="#fitur"><img src="https://img.shields.io/badge/Fitur-008069?style=for-the-badge" alt="Fitur"></a>
  <a href="#build-dan-rilis"><img src="https://img.shields.io/badge/Cara_build-005c4b?style=for-the-badge" alt="Cara build"></a>
  <a href="#developer"><img src="https://img.shields.io/badge/Developer-1f2c34?style=for-the-badge" alt="Developer"></a>
</p>

Aplikasi chat untuk Android dan web (`app.obrol.chat`), memakai Supabase dan dibungkus dengan Capacitor.

## Versi terbaru

<!--VERSI-->
- **Versi:** 70
- **Build:** 28-12-2026 14:19 WIB
- **Status:** Sudah dirilis ke pengguna
<!--/VERSI-->

## Developer

Dikembangkan oleh **BalzyOfficial**.

## Fitur

- Chat pribadi, grup, dan saluran; status
- Pesan suara, foto, video, dokumen, stiker
- Panggilan suara dan video, panggilan grup
- Nonton YouTube dan dengar musik bersama, dengan musik bawaan

## Isi repo

| Berkas | Fungsi |
|---|---|
| `*.zip` | Kode aplikasi (harus **tepat satu** file zip) |
| `google-services.json` | Konfigurasi Firebase untuk notifikasi |
| `.github/workflows/apk.yml` | Build, tanda tangan, dan rilis APK |

## Secrets

Isi di **Settings → Secrets and variables → Actions**. Jangan pernah menaruh nilainya di dalam file repo.

| Nama | Wajib | Fungsi |
|---|---|---|
| `KEYSTORE_BASE64` | Ya | Kunci tanda tangan APK |
| `KEYSTORE_PASSWORD` | Ya | Kata sandi keystore |
| `SUPABASE_SECRET_KEY` | Untuk rilis | Mengunggah update ke pengguna |
| `YT_API_KEY` | Tidak | Pencarian YouTube di ruang nonton |
| `VT_API_KEY` | Tidak | Pindai APK di VirusTotal |

Simpan cadangan keystore di tempat aman. Tanpa keystore yang sama, update tidak bisa dipasang menimpa aplikasi lama.

## Build dan rilis

1. Ganti file zip dengan versi terbaru.
2. Workflow **Build APK** jalan otomatis, atau lewat **Actions → Build APK → Run workflow**.
3. APK tersedia di bagian **Artifacts** (`obrol-apk`).

> **Perhatian:** kalau `SUPABASE_SECRET_KEY` terisi, setiap build yang sukses **langsung dirilis ke semua pengguna**. Untuk mode tes, tambahkan `if: false` pada step `Rilis update ke aplikasi`.

## Server

Jalankan skrip SQL di folder `sql/` (ada di dalam zip) lewat Supabase SQL Editor. Petunjuk urutan file dan fungsi email ada di `BACA.md` di dalam zip.
