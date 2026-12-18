# READ-GITHUB.md — Bandarban Night Ride GitHub & cPanel Auto-Deploy Guide

> **Note for AI Agents & Developers:** Read this file BEFORE editing or pushing changes in this folder. Every `git push origin main` from this directory updates GitHub AND deploys directly to the live cPanel subdomain below.

---

## 1. Deployment Map (Where `git push` Goes)

| Setting | Value |
|---|---|
| **Local Project Folder** | `/Users/marxansheikh/Documents/Codex/2026-12-17/c/outputs` |
| **Main Editable File** | `Bandarban-Night-Ride.html` (standalone WebGL2 + WASM app) |
| **GitHub Repository** | `https://github.com/marzan3698/bandarban-night-ride.git` |
| **Default Branch** | `main` |
| **Live Production URL** | `https://bandarban.thoughtsit.com/` |
| **Android APK Direct Download** | `https://github.com/marzan3698/bandarban-night-ride/releases/download/apk-latest/Bandarban-Night-Ride.apk` |
| **Android App Project** | `android-app/` (Capacitor 7, Landscape Immersive Fullscreen, Offline Bundle) |
| **cPanel Host / User** | `thoughtsit.com:2083` (`thoughts`) |
| **cPanel Git Repo Path** | `/home/thoughts/repositories/bandarban-night-ride` |
| **cPanel Live Document Root** | `/home/thoughts/bandarban.thoughtsit.com/` |
| **Live Entrypoint File** | `/home/thoughts/bandarban.thoughtsit.com/index.html` |

---

## 2. How Automatic Deployment Works

1. **Edit locally:** Make all code changes in `/Users/marxansheikh/Documents/Codex/2026-12-17/c/outputs/Bandarban-Night-Ride.html`.
2. **Commit & push to GitHub (`main`):**
   ```bash
   cd "/Users/marxansheikh/Documents/Codex/2026-12-17/c/outputs"
   git add Bandarban-Night-Ride.html READ-GITHUB.md .htaccess .cpanel.yml
   git commit -m "Describe your update"
   git push origin main
   ```
3. **cPanel Deployment (`.cpanel.yml`):**
   - cPanel's **Git™ Version Control** clones `https://github.com/marzan3698/bandarban-night-ride.git` into `/home/thoughts/repositories/bandarban-night-ride`.
   - On deployment, `.cpanel.yml` automatically copies:
     - `Bandarban-Night-Ride.html` → `/home/thoughts/bandarban.thoughtsit.com/index.html`
     - `.htaccess` → `/home/thoughts/bandarban.thoughtsit.com/.htaccess`
   - **Active Auto-Deploy Cron (`* * * * *` — Once Per Minute in cPanel Cron Jobs):**
     ```bash
     PATH=/usr/local/cpanel/3rdparty/bin:/usr/local/bin:/usr/bin:/bin; cd /home/thoughts/repositories/bandarban-night-ride && git fetch -q origin main && [ "$(git rev-parse HEAD)" != "$(git rev-parse origin/main)" ] && git reset -q --hard origin/main && cp -f Bandarban-Night-Ride.html /home/thoughts/bandarban.thoughtsit.com/index.html && cp -f .htaccess /home/thoughts/bandarban.thoughtsit.com/.htaccess >/dev/null 2>&1
     ```
     Every `git push origin main` automatically updates `https://bandarban.thoughtsit.com/` within ~60 seconds (or immediately via cPanel → **Git™ Version Control → Manage → Pull or Deploy → Update from Remote & Deploy HEAD Commit**).
4. **Automatic Android APK Build (`.github/workflows/build-apk.yml`):**
   - Every `git push origin main` that touches `Bandarban-Night-Ride.html` or `android-app/**` automatically compiles a fresh offline fullscreen landscape **`Bandarban-Night-Ride.apk`** in GitHub Actions and publishes it to the `apk-latest` release (`https://github.com/marzan3698/bandarban-night-ride/releases/download/apk-latest/Bandarban-Night-Ride.apk`).

---

## 3. Strict `.gitignore` & Editing Safety Rules

- **DO NOT remove `*` from `.gitignore`!** This folder also contains 1.1+ GB of local `.mp4` recordings, `.zip` backups, and assets that must NEVER be committed to GitHub.
- Only whitelisted files are tracked:
  - `Bandarban-Night-Ride.html` (~48.4 MB standalone build)
  - `.htaccess` (GZIP/Brotli compression + caching)
  - `.cpanel.yml` (cPanel deployment script)
  - `.gitignore`
  - `READ-GITHUB.md`
  - `.github/**` (if workflows are added)
- **Editing `Bandarban-Night-Ride.html`:** The file contains a single ~50.6 MB line holding all Base64-embedded 3D meshes, textures, audio, `world.wasm`, and `shaders`. Never rewrite or regex-scan that line blindly—only make targeted edits to CSS/HTML above it or JS below it, and validate JS syntax with `node --check` (slicing lines after the asset line) before pushing!
