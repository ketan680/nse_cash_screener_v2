# NSE Cash Screener V2 (Volume Spike + 200 DMA) — Cloud & Android App Deploy Guide

Saari files flat root folder me hain (koi `static` subfolder nahi) taaki GitHub upload me kabhi 404 na aaye.

## Step 1: GitHub par Upload Karein
1. Is ZIP ko PC par extract karein (saari 10 files seedhi bahar dikhengi).
2. [github.com](https://github.com) par nayi repository banayein (e.g. `nse-cash-screener-v2`) — ya purani repo me **Add file -> Upload files** karke saari 10 files replace kar dein.
3. Green **Commit changes** button dabayein.

## Step 2: Render.com par Deploy Karein
1. [render.com](https://render.com) par **Continue with GitHub** login karein.
2. **New + -> Blueprint** click karein -> apni `nse-cash-screener-v2` repo select karke **Apply** click karein.
3. ~2 minute me status **Live** ho jayega aur permanent `https://nse-cash-screener-v2-xxxx.onrender.com` link mil jayega.

## Step 3: Android Phone par 1-Click Install
1. Phone ke Chrome me wahi `https://...onrender.com` link kholein.
2. Upar yellow **Install App** button (ya Chrome **3 dots -> Install app**) tap karein.
3. Home Screen par app icon aa jayega—open hote hi background me 320D (200 DMA ke liye) NSE data auto-sync ho jayega!
