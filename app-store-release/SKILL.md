---
name: app-store-release
description: "Use when an iOS app must be prepared, uploaded or submitted to the App Store: renaming the project and bundle ID, archiving and uploading a build, creating the app in App Store Connect, filling name/subtitle/description/keywords/promotional text in many languages, App Store screenshots and header/search-result graphics, generating and hosting support/privacy/marketing pages (GitHub Pages or Vercel), App Privacy, age rating, pricing, review notes and demo video, CloudKit production deploy, and fixing 'Unable to Add for Review' errors."
---

# App Store release playbook

Step-by-step plan for taking an iOS app from code to "Add for Review". Written for:
- Xcode 26/27 and XcodeGen (`project.yml`), though plain `.xcodeproj` works too;
- SwiftUI;
- optionally CloudKit;
- App Store Connect (ASC) driven through a browser where the user is already signed in (Claude in Chrome).

Answer in the user's language.

## Your defaults (fill in once)

Before the first use, ask the user for these and remember them (memory or CLAUDE.md). Never guess them, and never invent personal data.

| Key | Example |
|---|---|
| Apple Developer Team ID | `ABCDE12345` |
| Bundle ID pattern | `com.yourname.<appname>` |
| Copyright line | `© 2026 Your Name` |
| Primary language | `en-US` |
| Store languages | en-US, it, fr-FR, de-DE, es-ES, pt-BR, … |
| Support / contact email | `support@example.com` |
| Where the web pages live | GitHub Pages, Vercel or own domain (§7) |
| GitHub account for repos | `your-username` |
| Default price | Free |

## Ground rules

- **One simulator at a time.** Laptops struggle with several. Before `simctl boot`, check `xcrun simctl list devices | grep Booted` and shut down anything booted.
- **Never install on the user's physical devices** unless asked in the conversation.
- **Never click "Add for Review" or "Submit"** unless the user explicitly asks. Stop at "ready for review" and say so.
- **Irreversible console actions are the user's click.** This covers CloudKit "Deploy Schema Changes…" and environment resets. Open the dialog, let them confirm, then verify the result.
- **Personal data is the user's to enter:** phone, address, review contact, EU trader (DSA) info. Reuse only what they typed in chat.
- **Change only what was asked.** If you notice something else, such as a leftover brand or third-party name in a screenshot, report it and ask.
- **Verify every ASC write** by reading it back after a reload. The UI can show success while a field silently failed.

## 0. Gather once, up front

Ask only what's missing, in one question round:
- **App name, as shown on the Store.**
  - Max 30 characters, and it must be unique store-wide.
  - Default to the bare brand. Add " – tagline" only if the user agrees.
- **Bundle ID**, following the pattern.
- **Price.**
- **Languages.**
- **Category:** primary and secondary.
- **Devices.** iPhone only, or iPhone + iPad? This decides whether 13" iPad screenshots are required (§1.3).
- **Hosting for support/privacy/marketing pages**, and the contact email shown on them.
- **Release mode.** Automatic after approval, or manual.

## 1. Project hygiene before the first upload

1. **Rename everything consistently.** Covers:
   - project/target name, `CFBundleDisplayName`, entitlements files;
   - iCloud container and app group;
   - URL scheme;
   - Keychain service;
   - every user-facing string (`.xcstrings`).

   Build and run the tests afterwards.
2. **Info.plist must-haves**, checked before each upload:
   - A launch screen key (`UILaunchScreen`). Uploads without one are rejected (ITMS-90870, iOS 27 SDK).
   - **All four orientations** in `UISupportedInterfaceOrientations`. Resizable scenes (iOS 27 multitasking, foldable iPhone) are required, and uploads that lock orientation are rejected. Lay out with size classes and `onGeometryChange`, not device checks.
   - `ITSAppUsesNonExemptEncryption = NO` when the app only uses the OS's crypto (CryptoKit, HTTPS). This skips the export-compliance questionnaire. If you ship your own crypto, answer the questionnaire instead.
   - Usage descriptions for every permission, localized via `InfoPlist.xcstrings`.
   - `CFBundleDevelopmentRegion` and `CFBundleLocalizations` listing all shipped languages.
3. **Device family trap (XcodeGen).** The iOS application preset sets `TARGETED_DEVICE_FAMILY = "1,2"` at **target** level, overriding a project-level `"1"`.
   - For iPhone-only, set `TARGETED_DEVICE_FAMILY: "1"` inside **each target's** `settings.base`, app extensions included.
   - Verify in the archive:
     ```bash
     /usr/libexec/PlistBuddy -c "Print :UIDeviceFamily" build/release/<App>.xcarchive/Products/Applications/<App>.app/Info.plist
     ```
   - `1` means iPhone only; `1, 2` means ASC will demand 13" iPad screenshots.
   - Dropping iPad is only possible **before** the first public release.
4. **Screenshot hooks (DEBUG only).**
   - Add an environment switch (e.g. `APP_DEMO=<scene>`) that opens each Store screen with realistic fake data.
   - Add env vars for demo names/texts.
   - Optionally, a watched file (e.g. `Documents/shot.json`) switches language and demo data live without relaunching.
   - Keep it all in `#if DEBUG`.
5. **Bump the build number** (`CURRENT_PROJECT_VERSION`) for every upload, then `xcodegen generate`.

## 2. Archive and upload

`build/release/ExportOptions.plist` (template in `templates/ExportOptions.plist`):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>method</key><string>app-store-connect</string>
  <key>destination</key><string>upload</string>
  <key>teamID</key><string>YOUR_TEAM_ID</string>
  <key>signingStyle</key><string>automatic</string>
  <key>uploadSymbols</key><true/>
  <key>manageAppVersionAndBuildNumber</key><false/>
</dict></plist>
```
```bash
xcodegen generate && rm -rf build/release/<App>.xcarchive build/release/export
xcodebuild -scheme <App> -configuration Release -destination 'generic/platform=iOS' \
  -archivePath build/release/<App>.xcarchive -allowProvisioningUpdates archive -quiet
xcodebuild -exportArchive -archivePath build/release/<App>.xcarchive \
  -exportOptionsPlist build/release/ExportOptions.plist -exportPath build/release/export \
  -allowProvisioningUpdates 2>&1 | grep -vE "Progress [0-9]+%: (Checking|“DTApp)" | tail -8
```
- Success prints `Upload succeeded` and `** EXPORT SUCCEEDED **`.
- Processing takes ~5–15 min. Poll `buildUploads` (§4): a build appears in `builds` only after processing.
- Keep `build/` in `.gitignore`.

## 3. Create the app in ASC

- Go to Apps → "+" → New App.
- Fill in:
  - platform iOS;
  - name;
  - primary language;
  - bundle ID (already registered by Xcode's automatic signing);
  - SKU (e.g. `<app>-ios`).
- Then set the primary/secondary categories.

## 4. Drive ASC through its web API (fast and verifiable)

Run `fetch` inside an ASC tab (e.g. Claude in Chrome's JavaScript tool). The page's session cookies authenticate it.
- Writes need the header `X-Csrf-Itc: [asc-ui]`.
- Keep each script call short (~40 s). For long waits, loop a few 10–12 s sleeps per call.
- This is the private API the ASC web app itself uses. It can change; if a call 404s, fall back to the UI.

```js
const H = {'Content-Type':'application/json','X-Csrf-Itc':'[asc-ui]'};
const get = async u => (await fetch(u,{credentials:'include',cache:'no-store'})).json();
const patch = (type,id,attributes) => fetch(`/iris/v1/${type}/${id}`,{method:'PATCH',credentials:'include',headers:H,
  body:JSON.stringify({data:{type,id,attributes}})});
```

| What | Read | Write (PATCH unless noted) |
|---|---|---|
| Name, subtitle, privacy URL per locale | `/iris/v1/apps/<appId>/appInfos?include=appInfoLocalizations&limit[appInfoLocalizations]=50` | `appInfoLocalizations/<id>` {name, subtitle, privacyPolicyUrl} |
| Description, keywords, promo text, support/marketing URL | `/iris/v1/apps/<appId>/appStoreVersions?include=appStoreVersionLocalizations&limit[appStoreVersionLocalizations]=50` | `appStoreVersionLocalizations/<id>` {description, keywords, promotionalText, supportUrl, marketingUrl} |
| Copyright, release type | version above | `appStoreVersions/<id>` {copyright, releaseType} |
| Attach a build | `/iris/v1/builds?filter[app]=<appId>&filter[version]=<n>` | PATCH `appStoreVersions/<vid>/relationships/build` body `{data:{type:'builds',id}}` → 204 |
| Upload processing | `/iris/v1/apps/<appId>/buildUploads?limit=3` (PROCESSING → COMPLETE) | — |
| Review info | `appStoreVersions/<vid>/appStoreReviewDetail` | `appStoreReviewDetails/<id>` {notes, demoAccountRequired, contact…}. If none exists, POST `appStoreReviewDetails` with relationship `appStoreVersion` |
| Review attachments | `appStoreReviewDetails/<id>/appStoreReviewAttachments` (assetDeliveryState COMPLETE) | use the page's file input (below) |
| App Privacy published? | `/iris/v1/apps/<appId>/dataUsagePublishState` | in the UI |

Lessons learned:
- **Name uniqueness false alarms.** Saving several locales at once with the same name can return "app name … already being used". Save the primary locale first, then PATCH each other locale **one at a time**.
  - A name truly taken by another developer fails even alone.
  - Published apps show up in `https://itunes.apple.com/search?term=<name>&entity=software&country=us`. Names merely reserved don't.
- **Edit text in place.** To change existing descriptions, edit the live ASC text in a script rather than overwriting it with a local copy (the user may have edited it by hand).
  - Match **exact lines**, not keywords: a keyword filter can delete a sentence you meant to keep.
  - Afterwards compare a hash (SHA-256) of online vs local text for every locale.
- **CSP blocks fetching local files** from ASC pages. To bring a large local JSON into the page, inject a hidden `<input type=file>` and fill it with the browser tool's file-upload action, then read it with FileReader.
- **Uploads (screenshots, review video):** locate the page's real file input and use the browser tool's file-upload action. Clicking it opens a native picker you can't drive.
  - Browser tools often cap uploads (e.g. 10 MB), so convert videos first:
    ```bash
    ffmpeg -i in.MOV -map 0:v:0 -map '0:a:0?' -c:v libx264 -preset slow -crf 22 -pix_fmt yuv420p -c:a aac -b:a 128k -movflags +faststart out.mp4
    ```
    Quote `'0:a:0?'` in zsh.
- **Stale tabs.** Old ASC tabs with failed edits keep "unsaved changes". Ask the user to discard them so they can't overwrite good data.

## 5. Metadata per language

Limits:
- name 30;
- subtitle 30;
- promotional text 170;
- description 4000;
- keywords 100 bytes, comma-separated, no spaces after commas, don't repeat words already in the name/subtitle.

Keep a source of truth in the repo, e.g. `AppStore/metadata.json`:
```json
{ "en-US": { "name": "", "subtitle": "", "promotionalText": "", "description": "", "keywords": "", "screenshotCaptions": [] } }
```

Description template (plain text, UPPERCASE section titles, "•" bullets):
1. A hook line.
2. A short paragraph.
3. HOW IT WORKS: numbered steps.
4. WHAT YOU CAN DO: bullets.
5. PRIVACY.
6. MADE WITH CARE.
7. WHAT YOU NEED: only the essentials, e.g. a required accessory.
8. A one-line sign-off.

Avoid:
- obvious requirements ("iCloud account", "Bluetooth on", "iOS version");
- internal model numbers;
- other companies' app names.

Translate natively, not literally. Respect each language's typography (German noun capitals, French space before ":"). Keep Simplified and Traditional Chinese wording distinct.

## 6. Graphics (sizes accepted by ASC in 2026; check ASC if a size is rejected)

| Asset | Size (px) | Notes |
|---|---|---|
| iPhone screenshots (6.9") | 2622×1206 / 1206×2622 (also 2556×1179) | up to 10; first 3 matter most |
| Foldable iPhone screenshots | 2853×2007 (or 2034×1398) | show the open device |
| 13" iPad screenshots | 2064×2752 / 2752×2064 | only if the build supports iPad |
| Header (product page banner) | 5244×2950 (or 3840×1646), **PNG** | per locale |
| Search-results image | 3840×2560 (or 5244×2950, 1920×1280) | per locale |

Workflow:
- Capture with the DEBUG demo hooks on **one** simulator, switching language live.
- Compose with Python/Pillow:
  - background in the app's style;
  - large caption + small sub-caption per locale;
  - a device frame drawn around the capture.
- Inspect every locale's images for leftover untranslated UI. Pickers that didn't refresh are a classic.

## 7. Support, privacy and marketing pages

ASC requires a **Support URL** and a **Privacy Policy URL**. A **Marketing URL** is optional.

### 7.1 Generate them

Make one self-contained HTML file per page, with **all languages in the same file**:
- **support.html:**
  - one-paragraph intro;
  - FAQ as `<details>/<summary>`: setup, pairing/sign-in, common errors and fixes, notifications, how to delete data or unpair, languages;
  - a "Contact us" card with the support email ("include your iPhone model, iOS version and a short description").
- **privacy.html.** Effective date, then:
  1. who is responsible (developer name, country, email);
  2. what the developer collects. Be truthful: if there are no analytics/SDKs/accounts, say "nothing";
  3. where user content lives (e.g. the user's own iCloud via CloudKit) and how long;
  4. on-device data;
  5. each permission and why;
  6. statistics Apple provides to developers (aggregated, opt-in);
  7. how to delete everything;
  8. children;
  9. user rights: GDPR for EU users, including the right to complain to the local data-protection authority;
  10. changes to the policy.

  This mirrors what the App Privacy questionnaire says ("Data Not Collected" only if true). It is a template, not legal advice: ask the user to review it.
- **index.html (marketing):**
  - hero image (the Store header);
  - subtitle + promotional text;
  - the Store description rendered as cards;
  - a screenshot gallery;
  - a "Download on the App Store" text button to `https://apps.apple.com/app/id<appId>`.

    Don't use Apple's badge artwork unless you follow Apple's marketing guidelines.

Structure that works well:
```html
<nav class="langs"><a href="#en">English</a><a href="#it">Italiano</a>…</nav>
<section class="lang" id="en" lang="en">…</section>
<section class="lang" id="it" lang="it">…</section>
<style>
@supports selector(:has(*)){
  .lang{display:none} #en{display:block}
  .lang:target,.lang:has(:target){display:block}
  body:has(.lang:not(#en):target) #en{display:none}
}
</style>
<script>/* no hash → pick the first browser language that has a section */
(function(){if(location.hash)return;for(const l of navigator.languages||[]){const c=l.toLowerCase(),t=c.startsWith('zh-hant')||/zh-(tw|hk|mo)/.test(c)?'zh-hant':c.startsWith('zh')?'zh-hans':c.startsWith('pt')?'pt-br':c.split('-')[0];
if(document.getElementById(t)){if(t!=='en')location.replace('#'+t);break}}})();</script>
```
- Link straight to a language with `support.html#fr`, and use that per locale in ASC.
- Mobile-first, no external dependencies, images in `img/` (JPEG ~1600 px wide is plenty).
- Add `<meta name="apple-itunes-app" content="app-id=<appId>">` to the marketing page for Safari's smart banner.

### 7.2 Host them

Layout of the published folder:
```
site/
  index.html      ← marketing (optional)
  support.html
  privacy.html
  img/…
```
Pick one host:

**GitHub Pages (free, simplest)**
1. Put `site/` in a public repo, e.g. `<app>-site`. On free plans the repo must be public.
   ```bash
   cd site && git init -b main && git add . && git commit -m "Support and privacy pages"
   gh repo create <user>/<app>-site --public --source=. --push
   gh api -X POST repos/<user>/<app>-site/pages -f "source[branch]=main" -f "source[path]=/"
   ```
2. After ~1 minute the pages are at `https://<user>.github.io/<app>-site/support.html` (and `/privacy.html`, `/`).
3. Optional custom domain:
   - add a `CNAME` file with `app.example.com`;
   - create a DNS CNAME record pointing to `<user>.github.io`;
   - enable "Enforce HTTPS" in the repo's Pages settings.

**Vercel (free hobby plan, instant deploys)**
1. `npm i -g vercel`, then inside `site/`: `vercel` (first time: log in and accept the defaults; there is no build step, so the output directory is `.`).
2. `vercel --prod` publishes to `https://<project>.vercel.app/support.html`.
3. Or connect the GitHub repo in the Vercel dashboard so every push redeploys.
4. Custom domain: Project → Settings → Domains.

**Own website.** Upload `site/` into a folder (e.g. `https://example.com/<app>/`) over FTP or the host's file manager.

### 7.3 Verify before pasting the URLs into ASC
```bash
for p in support.html privacy.html index.html; do curl -s -o /dev/null -w "$p %{http_code}\n" "https://<host>/<path>/$p"; done
```
- All must return `200` over **https**.
- Compare checksums with the local files to be sure the latest version is live.
- Then set Support URL (every version locale) and Privacy Policy URL (every app-info locale) in ASC.

## 8. Everything "Add for Review" will demand

- [ ] Newest build attached (`VALID`), with the expected `UIDeviceFamily`.
- [ ] Name, subtitle, description, keywords, promotional text in every locale.
- [ ] **Support URL in every locale** (version localizations). **Privacy Policy URL in every locale** (app-info localizations), not just the primary.
- [ ] Screenshots for every required device class. iPad is required if the build supports iPad.
- [ ] App Privacy questionnaire published.
- [ ] Age rating filled. Content rights answered.
- [ ] Price and availability. Some regions, e.g. China mainland, need extra documents. Exclude them unless they're ready.
- [ ] Copyright.
- [ ] App Review info:
  - contact name/phone/email;
  - **"Sign-in required" unchecked** when there is no login (otherwise provide a demo account);
  - English review notes;
  - demo video when the app needs special hardware, two devices or a hard-to-reach state.
- [ ] Release option: automatic or manual.
- [ ] **CloudKit**, if used:
  - The Production schema is deployed by the user in the CloudKit Console (Deploy Schema Changes…).
  - Then verify that `…/environments/PRODUCTION/types` lists every record type with the same field counts as Development.
  - Indexes are needed only for `CKQuery`. Zone-change fetches and `CKDatabaseSubscription` need none.
  - Without the deploy, the App Store build silently fails to sync, and review will reject it.

Review notes template (English, ≤4000 chars):
```
<App> is … (one paragraph; mention any accessory it needs, sold separately).

NO ACCOUNT / NO SIGN-IN
How to get started, step by step, with exact button names.

TESTING WITHOUT THE DEVICE
Which steps can be skipped, what still works, what is expected to fail.

PRIVACY AND DATA
Encryption, where data lives, retention, no third-party SDKs (if true).

PERMISSIONS
Each permission and why.

A short demo video recorded with the real device is attached.   ← only if it is
```

## 9. After it's ready

- Tell the user it can be submitted. They click Add for Review → Submit, unless they asked you to.
- To back up the code:
  - add a `.gitignore` covering `build/`, `.build/`, `DerivedData/`, `xcuserdata/`, `.DS_Store`, `*.xcarchive`, `*.ipa`;
  - scan for secrets (`*.p8`, `*.p12`, `*.mobileprovision`, tokens);
  - then run `gh repo create <user>/<app> --private --source=. --push`.
