# EduSynth - Railway Deployment Guide

## Langkah Deploy ke Railway
1. **Siapkan GitHub Repo**
   - Ekstrak project ini.
   - Upload semua file ke repo GitHub (public atau private).

2. **Buat Project di Railway**
   - Buka https://railway.app/
   - Login (pakai GitHub/Google).
   - Klik **New Project** → **Deploy from GitHub Repo**.
   - Pilih repo EduSynth yang baru kamu buat.

3. **Set Environment Variables di Railway**
   Masuk ke tab **Variables** dan tambahkan:
   ```
   OPENAI_API_KEY=sk-xxxxx
   JWT_SECRET=edusynth-secret
   ```

4. **Deploy**
   - Railway akan otomatis build pakai `Dockerfile`.
   - Tunggu build selesai.
   - Klik link publik di Railway (contoh: `https://edusynth.up.railway.app`).

5. **Uji**
   - Buka link publik.
   - Registrasi akun baru → Login → Dashboard.
   - Coba fitur mentor AI.

## Catatan
- Pastikan `OPENAI_API_KEY` aktif.
- Plan gratis Railway akan sleep jika idle 30 menit (bisa dihidupkan kembali).
