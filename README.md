# Word Smart 1 — iPhone App (IPA)

An unofficial active-recall study app for the Memrise community course
**WORD SMART 1 (English to Bangla/English)** by **Chandra_Shakhar**
(course 980428). All 833 words (Levels 2–18) are built into the app — it
works fully offline, no internet needed while studying.

**Not an official Memrise app.** The app says so on its home screen.

## How it teaches (Memrise's method, plus improvements)

- **Spaced repetition ladder** (verified from Memrise's own FAQ): a correct
  review moves a word to the next interval —
  4 hours → 12 hours → 24 hours → 6 days → 12 days → 48 days → 96 days →
  6 months. A wrong answer sends the word back to 4 hours.
- **Planting new words**: 6 steps per word — multiple choice English→Bangla,
  multiple choice Bangla→English, typing the English word, then all three
  again. Max 10 new words per day; due reviews always come first.
- **Reviews**: multiple choice at first, typing from the 3rd–4th successful
  review. After revealing an answer you grade yourself:
  **Again** (back to 4h), **Hard** (short step, stage stays),
  **Good** (one rung up the ladder), **Easy** (skip one rung).
  Typing mistakes open a copy-typing correction step.
- **Difficult Words**: any missed word is auto-flagged and gets its own
  review mode (max 20 per session). You can also flag/unflag words manually.
  **Known**: mark a word you already know and it never appears in
  Learn/Review again.
- **Levels 2–18** with per-level progress, browse/search all 833 words,
  a progress dashboard, a personal mnemonic ("mem") note per word, and a
  device-voice speaker button (your phone's own speech — not a
  native-speaker recording).

## Files in this folder

| File / folder | What it is |
|---|---|
| `all-words.json` | All 833 words (n=1–833), the app's data source |
| `level-02.json` … `level-18.json` | The same words, one file per Memrise level |
| `app/` | The web app itself (`index.html`, self-contained, works in any browser) |
| `ios-project/` | Capacitor iOS project — push **the contents of this folder** to GitHub (see below) |

## Try the app right now (no install needed)

Open `app/index.html` in any browser on your phone or PC. It works offline.
Add it to your iPhone home screen (Share → Add to Home Screen) and it
behaves like an app while you wait for the IPA.

## Get the IPA — step by step

You need: a **free GitHub account** (you already have one), a PC with
**Sideloadly** installed (free, from sideloadly.io), your iPhone, and your
**Apple ID** (the one on your iPhone). **Never share your Apple ID password
with anyone, and never type it into any website or chat — you only type it
into Sideloadly itself, on your own PC.**

### 1. Create a free public repo on GitHub

1. On github.com, click **+ → New repository**.
2. Repository name: `word-smart-1` (any name works).
3. Choose **Public** (public repos get free macOS build minutes; a private
   repo would use up a limited free allowance).
4. Do **not** tick "Add a README" — leave the repo empty. Click
   **Create repository**.

### 2. Push this project to the repo

On your PC, open a terminal/command prompt in the `ios-project` folder
(the folder that contains `package.json`, `capacitor.config.json`, `www/`
and `ios/`). Run these commands one by one (replace `YOUR-USERNAME` with
your GitHub username):

```bash
git init
git add .
git commit -m "Word Smart 1 iPhone app"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/word-smart-1.git
git push -u origin main
```

GitHub will ask you to sign in — use your normal GitHub sign-in (it may
ask for a personal access token instead of a password; create one at
GitHub → Settings → Developer settings → Personal access tokens, if so).

### 3. Run the build on GitHub

1. Open your repo on github.com → click the **Actions** tab.
2. Click **"Build unsigned IPA"** in the left sidebar → **"Run workflow"**
   → **"Run workflow"**.
3. Wait for the run to finish (usually 5–15 minutes). A green tick means
   it worked; a red cross means it failed — click into the failed step to
   see the error.

### 4. Download the .ipa

1. On the finished run's page, scroll to the bottom → **Artifacts** →
   **WordSmart1-unsigned-ipa** → download the zip.
2. Unzip it. Inside is `WordSmart1-unsigned.ipa`.

### 5. Install with Sideloadly

1. Connect your iPhone to your PC with a cable and trust the computer on
   the phone if asked.
2. Open **Sideloadly** on your PC.
3. Drag `WordSmart1-unsigned.ipa` into Sideloadly (or click the IPA icon
   and choose the file).
4. Make sure your iPhone is selected as the device.
5. Enter your **Apple ID** (email) when asked, then your Apple ID password
   in the Apple prompt that appears. This signs the app with your free
   Apple ID — Sideloadly sends it only to Apple.
6. If your iPhone asks, go to **Settings → General → VPN & Device
   Management** (or "Profiles & Device Management") and **Trust** the
   developer certificate with your Apple ID on it.
7. Open **Word Smart 1** on your iPhone and study.

## Free Apple ID limits (important)

- The app certificate lasts **7 days**. After 7 days the app stops opening
  until you re-sign it: just repeat step 5 in Sideloadly (same .ipa file,
  it takes a minute). Sideloadly can also refresh it automatically over
  Wi-Fi if you enable that in Sideloadly's settings.
- A free Apple ID can have **at most 3 sideloaded apps** installed at once.
  If you already have 3, remove one before installing this.
- Your study progress is stored on the phone inside the app. Re-signing
  the same app keeps your progress; deleting the app erases it.

## If the GitHub build fails

- **"npm ci" fails**: the `package-lock.json` is included in the repo —
  make sure it was pushed (`git add .` covers it).
- **xcodebuild fails**: open the failed step's log in the Actions run;
  the error line usually names the missing file or setting. The project
  builds with `CODE_SIGNING_ALLOWED=NO` on purpose — do not add any
  signing settings.
- **No artifact appears**: the workflow is set to fail loudly
  (`if-no-files-found: error`) if the .ipa was not produced, so check the
  "Package the unsigned .ipa" step's log.
