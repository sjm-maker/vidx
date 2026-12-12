# SilenceCut — Offline Stateless Video Silence Trimmer

A single-purpose, 100% offline, zero-bloat web app that scans a video for intentional pauses (default **3.0+ seconds**), trims out the silence, and exports clean individual clips—or a single `.zip` bundle—straight on your phone, tablet, or desktop.

- **Zero Server / 100% Offline:** All audio scanning and video trimming happen locally in device RAM.
- **Stateless (No Storage Bloat):** No accounts, no project lists, no cached videos. Close the tab and memory is wiped clean.
- **Play Store Ready:** Includes `manifest.json`, `sw.js`, maskable icons, `privacy.html`, and `.well-known/assetlinks.json`.

---

## Step 1: Test on GitHub Pages

1. Create a new public repository on GitHub (for example, `silence-cut`).
2. Upload all files and folders from this zip (`index.html`, `manifest.json`, `sw.js`, `privacy.html`, `icons/`, and `.well-known/`) into the root of that repository.
3. Go to **Settings -> Pages** in your GitHub repository.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
5. Wait ~1 minute and open your live URL: `https://<your-username>.github.io/silence-cut/`.
6. Open that link on your iPad, iPhone, or Android phone and tap **Share -> Add to Home Screen** (or **Install App**) to test it fullscreen offline.

---

## Step 2: Package for Google Play Store (When Ready)

1. Go to **[PWABuilder.com](https://www.pwabuilder.com/)** and paste your live GitHub Pages URL (`https://<your-username>.github.io/silence-cut/`).
2. PWABuilder will verify your `manifest.json`, `sw.js`, and icons automatically.
3. Click **Package for stores -> Android** and generate your signed **Android App Bundle (`.aab`)**.
4. PWABuilder will give you a **SHA-256 certificate fingerprint** (and Google Play Console provides your App Signing SHA-256 under *Setup -> App signing*).
5. Open `.well-known/assetlinks.json` in your GitHub repo, replace `com.yourname.silencecut` with your chosen package ID and paste your SHA-256 fingerprint. Once updated, the browser URL bar disappears completely inside your Android app.
6. Upload the `.aab` to **Google Play Console** and use `https://<your-username>.github.io/silence-cut/privacy.html` as your required **Privacy Policy URL**.
