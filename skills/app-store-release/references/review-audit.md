# Pre-submission review audit

Use this before "Add for Review", or whenever the user asks "will Apple reject this?". It checks the **code**, the **build settings** and the **Store metadata** against Apple's App Review Guidelines, and returns evidence-based findings with fixes. It covers native Swift/Objective-C and cross-platform stacks (React Native, Expo, Flutter, Capacitor).

The guidelines change several times a year. Before trusting a rule here, check it against the current text at https://developer.apple.com/app-store/review/guidelines/, especially rules about payments and anything region-specific (EU, US, Brazil, Korea, Japan, China). Section numbers below follow Apple's structure: 1 Safety, 2 Performance, 3 Business, 4 Design, 5 Legal.

## How to run the audit

1. **Inventory.**
   - Stack: Swift / Objective-C / React Native / Expo / Flutter / web wrapper.
   - Platforms.
   - Third-party SDKs: open `Package.resolved`, `Podfile.lock`, `package.json`, `pubspec.lock`.
   - Capabilities and entitlements, `Info.plist` keys, background modes.
   - Whether there are accounts, payments, user-generated content (UGC), AI generation, kids content, health, location, VPN, gambling or crypto.
2. **Read only the sections that apply** (below). An app with no payments skips 3.1. An app with no UGC skips most of 1.2.
3. **Search the code** with the patterns in the "What to grep for" table, then **open each hit** and read the surrounding code. A match alone is not a finding.
4. **Check the metadata** in ASC (or the repo's metadata files): name, subtitle, keywords, description, screenshots, header/search art, review notes. Also confirm that Pricing and Availability has a **current price** and an **app availability** with at least one country/region (`asc-api.md` has the reads). Either one missing blocks "Add for Review": report it as **Blocked**.
5. **Report** in the format at the end, most severe first. Then offer to fix the code-level findings. Never change metadata in ASC or submit without the user's go-ahead.

### Evidence rules (avoid false alarms)
- A finding needs **evidence**: `file:line`, a plist key or a metadata field. Say what you saw.
- **Context decides several rules:**
  - **Tracking (ATT):** the prompt is needed only when data is linked across companies for advertising or measurement, or the IDFA is read. First-party analytics alone doesn't need it. Check the SDK's configuration before flagging.
  - **Payments:** whether a link or a non-IAP checkout is allowed depends on storefront, platform, the kind of goods (digital vs physical / person-to-person / reader app) and any entitlement. Establish that before flagging.
  - **Account deletion:** an in-app button that leads directly to a web page where deletion is completed is acceptable. A link to generic help text is not.
- If you can't verify something from the code, list it as **"needs verification"** and say what to check. Don't present it as a certain rejection.
- Don't pad the report. One clear finding beats five near-duplicates.

## Risk levels

| Level | Meaning | Typical examples |
|---|---|---|
| **Critical** | Very likely rejection, or removal later | private APIs; downloading and executing code; secrets in the binary; digital goods sold outside IAP where IAP is required; hidden features switched on after review; crypto mining on device |
| **High** | Common rejection | tracking without ATT; accounts without in-app deletion; IAP without Restore; UGC or AI generation without moderation; social login without an equivalent privacy-friendly option; crashes; broken demo account; backend not in production |
| **Medium** | Rejection or metadata change requested | vague permission texts; unneeded background modes; mentions of other platforms; "free" or prices in metadata/screenshots; custom rating prompts; thin web-wrapper apps |
| **Low** | Polish or risk reduction | missing privacy link inside the app; IPv6 untested; minor HIG issues |

## What to grep for

| Look for | Swift / Obj-C | React Native / Expo / Flutter | Guideline |
|---|---|---|---|
| Private or undocumented API | `NSSelectorFromString("_`, `perform(Selector("_`, `valueForKey:@"_`, `dlopen`, `dlsym` | native modules doing the same | 2.5.1 |
| Code downloaded and executed | `JSContext.evaluateScript` on remote strings, `dlopen` of downloaded files | `eval(`, `new Function(`; CodePush / `expo-updates` used to ship **new features** (bug fixes are fine) | 2.5.2 |
| Hidden or remotely enabled features | feature flags that unlock unreviewed functionality, kill switches that change the app's purpose, debug menus in Release | the same in JS/Dart config | 2.3.1, 2.5 |
| Secrets in the app | `sk_live`, `-----BEGIN`, `AKIA`, `service_role`, `Bearer `, API keys in plists | `.env` values bundled into JS, `app.json` `extra` | 1.6 |
| External payments for digital goods | links to `stripe.com`, `checkout`, `paypal`, custom card forms, `SFSafariViewController` to a web shop | `Linking.openURL(...checkout...)`, Stripe/PayPal SDKs for in-app content | 3.1.1 |
| IAP basics | `Product.purchase`, `Transaction.updates`, `AppStore.sync()` (Restore) | `react-native-purchases`, `react-native-iap`, `in_app_purchase` | 3.1.1, 3.1.2 |
| Tracking | `ATTrackingManager`, `ASIdentifierManager`, ad SDKs (AdMob, Meta, AppLovin…) | `expo-tracking-transparency`, ad SDK init before ATT | 5.1.2 |
| Accounts | sign-up flows, `ASAuthorizationAppleIDProvider`, Google/Facebook SDKs | `expo-apple-authentication`, Google/Facebook sign-in packages | 4.8, 5.1.1(v) |
| Rating prompts | custom "Rate us" alerts or stars | custom modals instead of `StoreReview.requestReview()` | 5.6.1 |
| Permission texts | every `NS…UsageDescription` in Info.plist (and `InfoPlist.xcstrings`) | `app.json` → `ios.infoPlist`, Expo config plugins | 5.1.1 |
| Background modes | `UIBackgroundModes` entries vs actual use | the same in the generated Info.plist | 2.5.4 |
| Insecure network | `NSAllowsArbitraryLoads = YES` without justification | the same | 1.6 |
| Other platforms or placeholders | "Android", "Google Play", "beta", "test", "lorem ipsum", "TODO", "coming soon" in UI strings | the same in JS/Dart strings | 2.1, 2.3.10 |
| Web wrapper | a root view that is just `WKWebView` | root component is only `<WebView>` | 4.2 |
| Logs with personal data | `print`/`NSLog`/`os_log` of tokens, emails, locations in Release | `console.log` in production bundles | 1.6, 5.1 |
| Kids category | third-party analytics/ads, external links without a parental gate | the same | 1.3, 5.1.4 |
| VPN, crypto, gambling | `NEVPNManager` / Network Extension, mining code, real-money games | the same | 5.4, 3.1.5, 5.3 |

## Checklist by section

### 1. Safety
- **Objectionable content (1.1):** nothing defamatory, discriminatory, overtly sexual, gratuitously violent, or presenting false information as real, e.g. fake trackers or prank "hacks".
- **UGC and AI-generated content (1.2).** If users can post, share or generate content, the app needs:
  - a way to **filter** objectionable material;
  - a way to **report** content and users;
  - **blocking** that hides the blocked user's content immediately;
  - published **contact** info;
  - a timely response to reports (act within about a day: remove the content and the offending user).
  - Users accept terms with zero tolerance for abuse **before** they can post. The checkbox is not pre-checked, or acceptance is an explicit button.
  - AI image or video generation needs safeguards against sexual or nonconsensual imagery of real people.
  - Be ready to send App Review a recording showing reporting and blocking.
- **Kids category (1.3):**
  - no third-party analytics or ads with tracking;
  - a parental gate before links, purchases or permission prompts;
  - content appropriate for the stated age band.
- **Physical harm (1.4):**
  - medical claims need validation, plus disclaimers to consult a doctor;
  - dosage calculators must come from approved entities;
  - no encouragement of dangerous activities or substances.
- **Developer info (1.5):** an easy way to contact the developer (support URL works and is current).
- **Data security (1.6):** protect user data in transit (HTTPS) and at rest (Keychain for secrets). No credentials in the bundle.

### 2. Performance
- **Completeness (2.1):**
  - no crashes;
  - no placeholder text or empty screens;
  - every link works;
  - the backend is live in production;
  - a working **demo account**, or "Sign-in required" unchecked;
  - hardware-dependent features explained in the review notes, with a video.
  - Reviewers test on current iPhone and iPad models, so universal apps must work well on both.
- **Beta (2.2):** no "beta", "test" or "trial version" builds on the App Store. Use TestFlight for those.
- **Accurate metadata (2.3):**
  - Name ≤ 30 characters, unique, with no generic keyword stuffing.
  - Screenshots show the app actually running, not just a splash or title art.
  - **No prices or the word "free"** in the name, subtitle, keywords, screenshots or previews, including text visible inside captured screens.
  - No other platforms or competitors' names; no trademarked terms in keywords.
  - Age rating answered honestly, including the newer questions on social features and user interaction.
  - Header and search-result art must follow the same rules as screenshots: no misleading claims, no prices, appropriate content.
  - New or changed features are described in the review notes and reachable by the reviewer.
- **Hardware compatibility (2.4):**
  - universal apps run on iPad (layout, multitasking);
  - no unnecessary battery drain or heat;
  - no unrelated background processing;
  - don't require users to restart or change unrelated settings.
- **Software requirements (2.5):**
  - only public APIs;
  - no downloading or executing code that changes features;
  - background modes used only for their stated purpose;
  - IPv6-only networks work;
  - no deprecated frameworks (e.g. UIWebView);
  - extensions do what they claim;
  - **no hidden, dormant or undocumented features**, including anything enabled remotely after approval.

### 3. Business
- **In-App Purchase (3.1.1).**
  - Digital content, features, subscriptions and currencies must use IAP, unless the storefront rules or an entitlement allow a link-out or alternative payment. Check the current rules for the US, EU, Japan, Korea, Brazil and others, and the permitted destinations for links.
  - Purchased credits don't expire.
  - Loot boxes show their odds.
  - A **Restore Purchases** button exists for non-consumables and subscriptions.
- **Subscriptions (3.1.2):**
  - show what's included, the price per period and the renewal terms before purchase;
  - provide value that continues over time;
  - link to Terms of Use (EULA) and the Privacy Policy on the paywall and in the metadata.
- **Other purchase methods (3.1.3):** reader apps, multiplatform services, enterprise and person-to-person services each have specific allowances. **Physical goods and real-world services** use other payment methods, not IAP (3.1.3(e), 3.1.5).
- **Crypto (3.1.5):** no on-device mining. Exchanges and wallets need proper licensing and an organization account.
- **Other business models (3.2):**
  - no paid apps that only unlock features you can't see;
  - no forcing users to rate, review or download other apps for features;
  - no artificially inflated prices;
  - no binary-option trading.

### 4. Design
- **Copycats (4.1):** original name, icon and UI. Don't impersonate other apps or brands.
- **Minimum functionality (4.2):** more than a website in a frame, a single static page or a marketing brochure. Use native capabilities where they fit.
- **Spam (4.3):** no near-duplicate apps or one bundle per city or client. Saturated categories need a real point of difference.
- **Extensions (4.4):** keyboards, Safari extensions and widgets follow their specific rules: they work offline where required, and they include no ads in keyboards.
- **Apple services (4.5):**
  - no misuse of push notifications for marketing without consent;
  - no spam via Live Activities or Game Center;
  - Apple Music/MusicKit and similar under their own terms.
- **Mini apps, chatbots, emulators (4.7):** software offered inside the app follows the same guidelines, has content controls and an age gate when needed, and is declared to App Review.
- **Login services (4.8):** if the app uses third-party or social login for the primary account, also offer a login option that limits data to name and email, lets users hide their email, and doesn't track. **Sign in with Apple** meets this.
- **Apple Pay (4.9):** shows all purchase info before payment and uses the Apple Pay brand correctly.
- **Built-in capabilities (4.10):** don't charge for things the system already provides (e.g. push, camera, iCloud storage).

### 5. Legal
- **Privacy (5.1):**
  - a privacy policy URL in ASC **and** reachable inside the app;
  - App Privacy answers match reality;
  - consent before collection;
  - data minimization;
  - **specific permission texts** that explain the user benefit;
  - pre-permission screens use neutral wording ("Continue"), not "Allow", with no fake system dialogs;
  - **in-app account deletion** (5.1.1(v));
  - no tracking without ATT;
  - health, financial and kids data handled under stricter rules.
- **Intellectual property (5.2):** you own or license all content, music, fonts, images and brand names. Apple trademarks only as permitted (e.g. "for iPhone", never in the app icon).
- **Gaming, gambling, lotteries (5.3):** real-money gaming needs licensing, geo-restriction to permitted regions, and must be free on the Store. Sweepstakes need official rules and must say Apple isn't a sponsor.
- **VPN (5.4):** `NEVPNManager` / Network Extension, an organization account, and clear data-use disclosure.
- **MDM (5.5):** only for approved organizations, with a clear privacy disclosure.
- **Developer conduct (5.6):**
  - honest reviews and no manipulation of charts, search or referrals;
  - **ratings requested only via the system API** (`StoreKit` `requestReview`);
  - accurate developer information;
  - respond to App Review in good faith.

## Submission requirements that block before review

These aren't judged by a reviewer: the upload or submission fails outright. Verify the dates and details on Apple's news page.
- **Current SDK.** Builds must be made with the latest required Xcode/SDK (the iOS 26 SDK or later since spring 2026). An old Xcode fails at upload, not at review.
- **Age rating.** Answer the newer questions, including social or user-interaction features. Apps with feeds or chat get extra descriptors.
- **Regulated medical device status** in App Store Connect, for health or medical apps distributed in the EEA, UK or US.
- **Foldable iPhone screenshots.** Apple announced they will become required for submissions; check whether your submission date is affected and add the set (`store-assets.md`).
- **Age-assurance laws** (several US states, Brazil, Australia, Singapore and others). If the app is distributed there and has age-sensitive features, check the obligations and Apple's age-range APIs.
- **Privacy manifest.** `PrivacyInfo.xcprivacy` is needed whenever the app **or any SDK** touches required-reason APIs. Most apps qualify indirectly through analytics or crash SDKs.

## Checklists by app type

Run the universal checks first, then every list that matches the app.
- **AI / generative AI:**
  - **Third-party AI consent (5.1.2(i)).** Before the first request that sends prompts, photos, voice or documents to an external model, show a consent screen that **names the provider** and the data sent, with an explicit action, and keep a way to withdraw consent later (a Settings toggle).
    - A request proxied through your own backend still counts as third-party.
    - On-device Apple models don't count.
    - Name the provider in the privacy policy and in App Privacy "Data shared".
    - Grep for provider endpoints and SDKs (`api.openai.com`, `generativelanguage.googleapis.com`, `api.anthropic.com`, `openrouter.ai`, Firebase AI / Vertex) and for the consent gate.
  - **Moderation** of generated content (see 1.2), plus a report button.
  - **China mainland.** Brand names of foreign AI services (ChatGPT, OpenAI, Gemini, Claude, Midjourney…) and unlicensed generative features are not allowed. Apple checks **every** locale visible in China, not just Chinese. Either remove the names and features for that storefront, or exclude China.
- **Subscriptions / IAP:**
  - The **billed amount** is the most prominent price on the paywall. A derived "per month" figure, or the trial wording, must be visually secondary (size, weight, colour, position).
  - Trial length and what happens after it are clear.
  - **Terms of Use and Privacy Policy links in both** the App Store description (or the EULA field) **and** the in-app purchase screen. A missing link in either place is its own rejection.
  - Restore Purchases.
  - Every IAP product can be found by the reviewer, or is explained in the notes.
- **Social / UGC:**
  - filtering, reporting, immediate blocking, a contact method and terms accepted before posting (1.2);
  - be ready to send a screen recording of reporting and blocking.
- **Kids category:**
  - no third-party analytics or ads;
  - parental gates before links, purchases and settings;
  - age-appropriate content;
  - COPPA/GDPR-K compliant privacy policy.
- **Health & fitness:**
  - claims backed by evidence;
  - disclaimers;
  - HealthKit data never used for ads or sold;
  - regulated medical device status set;
  - the clearance (e.g. FDA) linked in the review notes where applicable.
- **Games:**
  - loot box odds shown;
  - no real-money gambling without a licence and geo-restriction;
  - Game Center not used for spam;
  - emulators and mini-games inside the app follow the rules too.
- **macOS:**
  - sandbox on (App Store);
  - **every entitlement justified**, since Apple asks about each one, and `com.apple.security.temporary-exception.*` gets extra scrutiny;
  - no self-updating outside the Store;
  - no installing helpers or launch agents without consent.
- **Crypto & finance:**
  - no mining on device;
  - exchanges, wallets and trading need licences and an organization account;
  - no promoting unregistered securities.
- **VPN:**
  - Network Extension APIs and an organization account;
  - a clear statement of what data is collected;
  - licence information in the review notes for countries that require it.

## Entitlements and capabilities audit

List what the app declares and match each item to real code. Apple asks you to justify, or remove, anything unused.
```bash
find . -name "*.entitlements" -not -path "*/build/*" -not -path "*/.build/*" -exec plutil -p {} \;
/usr/libexec/PlistBuddy -c "Print :UIBackgroundModes" path/to/Info.plist
```
Match them with the code:

| Entitlement / mode | Look for |
|---|---|
| `aps-environment` | push registration code |
| HealthKit | `HKHealthStore` |
| iCloud | `CKContainer` / `NSUbiquitous…` |
| App Groups | shared `UserDefaults(suiteName:)` or container use |
| background `location` | `allowsBackgroundLocationUpdates` |
| background `audio` | playback that continues in the background |
| `fetch` / `processing` | `BGTaskScheduler` |
| macOS `network.server` | a listener (`NWListener`…) |

Remove what isn't used. For the rest, explain in the review notes why it's needed.

## Sign in with Apple details

- Don't ask again for the name or email that Sign in with Apple already provided.
- Accept relay addresses. Apple's private relay domains change over time (e.g. `privaterelay.appleid.com` and newer `private.icloud.com` addresses), so never hard-code a single domain check.
- Handle credential revocation (the app should notice and sign out).

## Feature flags and review

Remote flags are allowed, but every feature a flag can turn on must be **in the reviewed build**, **reachable by the reviewer**, and **described in the review notes**, including how to enable it. Never detect the review environment (sandbox receipts, TestFlight, Apple IP ranges) in order to hide or change behaviour. That is treated as bait-and-switch and can end the developer account.

## Review notes for a new app or a major version

Apple expects six parts. Missing ones are a frequent cause of "Information Needed" or a rejection under 2.1.
1. **Screen recording on a physical device.**
   - It starts at app launch and walks through the core flow.
   - Include whichever of these the app has: sign-up/login **and account deletion**, purchases or subscriptions, UGC reporting and blocking, and every permission prompt.
2. **Purpose:** the problem the app solves and for whom.
3. **Access:**
   - demo credentials, or "no login needed";
   - steps to reach non-obvious features;
   - every feature flag and how to enable it;
   - specific descriptions of new or changed features. "Bug fixes and improvements" is not enough.
4. **External services** used for core functionality: auth, payments, AI providers (and where the AI consent appears), analytics, storage, data providers.
5. **Regional differences**, or a statement that the app works the same everywhere.
6. **Regulated industries:** licences or clearances for health, finance, gambling, VPN, insurance, legal.

## Fix, then re-check

- After each fix, re-run the checks it affects and mark it resolved only when they pass.
- Safe automatic fixes:
  - trimming metadata over the length limits (show current vs maximum);
  - removing competitor or platform names from metadata;
  - adding the missing Terms/Privacy links.
- Visual or UX fixes (paywall hierarchy, screenshots) need the user's review: describe the change and let them approve it.
- To audit metadata without the browser, pull it into files first, using the ASC API, fastlane `deliver download_metadata`, or the community `asc` CLI (`asc metadata pull`). Grep across **all** locales.

## Report format

Start with a one-line verdict: **"Ready"**, **"Ready after N fixes"**, or **"Blocked"**. Then one table per risk level that has findings:

| # | Guideline | Finding | Evidence | Fix |
|---|---|---|---|---|
| 1 | 5.1.1(v) | Account creation without in-app deletion | `Sources/Auth/SignUpView.swift:42` creates accounts; no deletion path found in Settings | Add "Delete account" in Settings that calls the backend deletion endpoint and signs out |

Then:
- **Passed:** one line per area that was checked and is clean, so the user sees what was covered.
- **Needs verification:** things you couldn't confirm from the code, each with what to check.
- **Metadata:** findings on name, subtitle, keywords, screenshots, header/search art and review notes.
- **Not applicable:** sections skipped and why. Keep it to one line.

Offer to apply the code fixes. Re-run only the affected checks afterwards.

## When this guide gets something wrong

If a finding turns out to be a false alarm, a real rejection was missed, a rule is outdated, or a fix was wrong, **offer once** to draft a feedback issue for the skill's maintainers. Rules:
- Ask first. If the user says no, don't ask again in this session.
- Show the full title and body before sending anything.
- Never include the user's code, app name, bundle ID, file paths or credentials, unless the user writes them in themselves.
- Include:
  - the category (false positive, missed rejection, outdated rule, wrong fix, missing coverage, too noisy);
  - the guideline number;
  - what the skill said;
  - what should have happened;
  - today's date.
- Send only after explicit approval, with `gh issue create --repo Nexuss05/app-store-release-skill --title "[Feedback] <category>: <summary>" --body "..."`, or give the user the "New issue" link to file it themselves.
