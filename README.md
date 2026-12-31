# New Year 2027 Scrapbook & Gift Box — Shrawani

A cozy, daylight-first, mobile-friendly interactive New Year 2027 wish website made for **Shrawani** (chhoti behen) from **Samyak**.

## What's Inside
1. **Gift Box (`"Happy New Year 2027, Shrawani"`)** — Tap once to untie the coral ribbon bow, tap again to pop the lid open with golden confetti.
2. **Hamari Chhoti Si Scrapbook** — 4 tilted washi-taped Polaroid cards featuring custom watercolor still-life illustrations (`assets/*.jpg`); tap each card to flip and read the backside sibling note.
3. **Teen Sach (Scratch Cards)** — 3 interactive HTML5 canvas metallic foil scratch-off cards (teasing, proud, and heartfelt) with sparkle audio and a quick-reveal fallback button.
4. **Chhoti Behen Ke Naam (Letter)** — Tap the wax heart seal to unfold a warm, funny, brother-to-sister ruled-paper letter.
5. **2027 Ke VIP Coupons** — 3 perforated brother pass coupons (`Treat Pass`, `Emergency Bachao Pass`, `Anytime Call`) that stamp **`CLAIMED ✓`** and persist in `localStorage`.
6. **Quick Sibling Quiz** — 3 lighthearted questions with playful Hinglish reactions and a **Best Chhoti Behen Certificate (100/100)**.
7. **Phuljhadi Finale & Keepsake Card** — Smooth shift to warm twilight dusk, 3-2-1 countdown into interactive tap-anywhere Phuljhadi sparklers, downloadable **`1080×1350` PNG keepsake card**, and quick reply sender.

## Background Song (`music.mp3`)
Includes **`music.mp3`** (**Tenu Sang Rakhna**) right next to `index.html`:
- Plays on loop with smooth fade-in on first tap and top-right mute toggle.
- Replace `music.mp3` anytime to switch songs, or remove it to fall back to the built-in Web Audio ukulele/music-box melody.

## Optional URL Parameters
- `?wa=91XXXXXXXXXX` — routes Shrawani's reply straight to your WhatsApp chat without storing your number in the repo.
- `?from=Tera+Bhai` — customizes the sender signature (defaults to `Samyak`).
- `?name=Shrawani&full=Shrawani` — customizes display name and full name.
- `?start=30` — starts `music.mp3` at 30 seconds.
- `?music=https://...` — optional direct MP3 URL override.

## Deploying on GitHub Pages
This repository deploys directly from branch `main`, folder `/ (root)` via GitHub Pages.
