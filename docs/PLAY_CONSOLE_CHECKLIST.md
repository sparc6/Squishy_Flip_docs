# Squishy Flip — Google Play Release Checklist

**Package ID:** `com.spark6developments.squishyflip` (locked permanently on first upload!)
**Developer:** `Spark6Developments`
**Version:** `1.0.0` (`versionCode: 1`)
**Target SDK:** Android API 36 | **Min SDK:** API 25 | **Architecture:** IL2CPP ARM64

---

## 1. Host Your Privacy Policy (Free on GitHub Pages)
1. Replace `support@spark6developments.com` in `docs/privacy-policy.html` with your real support email.
2. In your GitHub repo (`sparc6/Squishy_Flip_version_control`), go to **Settings → Pages**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` (or your release branch) → folder `/docs` → **Save**
3. Your live Privacy Policy URL will be:
   `https://sparc6.github.io/Squishy_Flip_version_control/privacy-policy.html`
   *(Tip: once you have a live AdMob account, you can also drop `docs/app-ads.txt` in this same `/docs` folder if you use a custom domain.)*

---

## 2. Build Signed `.aab` for Google Play
### Closed Testing Build (Recommended First — uses AdMob Test IDs)
- Keeps Google's official AdMob test IDs active so testers never trigger invalid-traffic clicks.
- In Unity:
  1. Open **Project Settings → Player → Android → Publishing Settings**, check **Custom Keystore**, verify `Keystore/spark6.keystore` (`spark6`), and enter your Keystore + Alias passwords.
  2. Click menu **Squishy Flip → Android → Build Google Play Release AAB (Signed)**.
  3. Output file: `Squishy Flip/Builds/Android/SquishyFlip_v1.0.0_vc1.aab`.

### Production Build (Live AdMob IDs)
- Set these environment variables in PowerShell before launching Unity (or building in CI):
  ```powershell
  $env:SQUISHY_ADMOB_APP_ID = "ca-app-pub-XXXXXXXXXXXXXXXX~XXXXXXXXXX"
  $env:SQUISHY_ADMOB_REWARDED_ID = "ca-app-pub-XXXXXXXXXXXXXXXX/XXXXXXXXXX"
  ```
- Bump `AndroidBundleVersionCode` (`2`, `3`, ...) before every new Play Console upload!

---

## 3. Google Play Console Declarations
- **App Access:** All functionality is available without special access (no login required).
- **Ads Declaration:** Select **Yes, my app contains ads** (Google AdMob optional rewarded videos).
- **Content Rating (IARC):** Complete questionnaire — cartoonish physics bouncing/bashing, no realistic violence, no user-generated chat/UGC, no gambling/loot boxes → typically **Everyone / PEGI 3 / USK 0**.
- **Target Audience:** Select **13+ / General Audience** (do NOT check "Under 13" unless you enable AdMob Child-Directed / Families Policy settings!).
- **Data Safety Form (AdMob `25.6.0`):**
  - Collects or shares user data? **Yes** (via Google Mobile Ads SDK).
  - Data types to declare (Collected & Shared, Ephemeral/Encrypted in transit, used for **Advertising or marketing** & **Analytics/App functionality**):
    - **Location:** Approximate location (IP-based by AdMob)
    - **App activity:** App interactions (ad impressions/clicks)
    - **App info and performance:** Crash logs & Diagnostics
    - **Device or other IDs:** Advertising ID (AAID)
  - Data encrypted in transit? **Yes**.
  - Account deletion request needed? **No** (no user accounts).

---

## 4. Store Listing Graphics (Ready in `StoreAssets/`)
- **App Icon:** `StoreAssets/PlayStore_Icon_512x512.png` (exact `512×512` PNG)
- **Feature Graphic:** `StoreAssets/PlayStore_FeatureGraphic_1024x500.png` (exact `1024×500` PNG)
- **Phone Screenshots:** Capture 4–6 vertical screenshots (`1080×1920`) from Unity Game View or your Android phone showing:
  1. Home screen + Daily Chest
  2. Endless Mode mid-flip with Star Trail & Coins
  3. 3D Marketplace + Color Studio
  4. Rivalry 1v1 Knock-Out clash
  5. Co-op Mob Bash Mega Slime Boss wave

---

## 5. Rollout Order (Best Practice)
1. **Internal Testing** (just you on your Android phone via Play Store link — verify Play App Signing + install + AdMob test ads).
2. **Closed Testing** (12+ testers opted in for 14 days — required for personal Play Console accounts).
3. **Production Launch** (swap in live AdMob IDs, bump `versionCode`, upload final `.aab`, submit for review!).
