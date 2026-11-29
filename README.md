# App Store Release: a Claude Code skill

This is a step-by-step playbook that lets [Claude Code](https://claude.com/claude-code) take an **Apple-platform app** from source code to **"Add for Review"**, or to a notarized download for the Mac. It started from shipping a real SwiftUI + CloudKit app in 2026 and was then generalized to every platform and the common backends.

| Platforms | Backends and services |
|---|---|
| iOS, iPadOS | CloudKit (schema deploy, indexes, sharing) |
| macOS: Mac App Store **and** Developer ID + notarization (DMG, Sparkle) | Firebase (rules, App Check, FCM, privacy) |
| watchOS (companion or independent) | Supabase (RLS, migrations, keys, auth redirects) |
| visionOS (native or iPad-compatible) | Your own server / serverless (Vercel, Cloudflare, AWS…) |
| tvOS | Push notifications (APNs keys, sandbox vs production) |
| TestFlight, Ad Hoc, custom apps | In-app purchases and subscriptions, Sign in with Apple, account deletion |

What it covers:
- **Project hygiene:**
  - launch screen and orientation rules of the iOS 27 SDK;
  - sandbox and hardened runtime;
  - privacy manifests;
  - export compliance;
  - the XcodeGen trap that silently ships an iPhone app as iPhone + iPad.
- **Archive, upload, processing.** Multi-platform app records and Universal Purchase.
- **App Store Connect at speed:**
  - fill metadata in many languages through the ASC web API (or the official API / fastlane);
  - avoid the false "name already in use" error;
  - upload screenshots and review videos.
- **Screenshot and icon sizes for every platform**, plus the product-page header and search-results art.
- **Support, privacy and marketing pages:**
  - generate multilingual single-file pages;
  - host them on **GitHub Pages**, **Vercel** or your own site;
  - verify they're live.
- **The complete "Add for Review" checklist**, review notes template, and what to do after a rejection.

## Structure

```
app-store-release/
  SKILL.md                    ← the workflow (always loaded)
  references/
    platforms.md              ← iOS, iPadOS, macOS, watchOS, visionOS, tvOS, TestFlight
    backends.md               ← CloudKit, Firebase, Supabase, servers, push, IAP, accounts
    asc-api.md                ← driving App Store Connect quickly and verifiably
    web-pages.md              ← support/privacy/marketing pages and hosting
  templates/
    ExportOptions.plist                 ← App Store Connect upload
    ExportOptions-DeveloperID.plist     ← Mac direct distribution
```
Claude reads only the reference files that apply to the app in front of it.

## Install

Claude Code loads skills from `~/.claude/skills/` (all projects) or `<project>/.claude/skills/` (one project).

```bash
git clone https://github.com/Nexuss05/app-store-release-skill.git
mkdir -p ~/.claude/skills
cp -R app-store-release-skill/app-store-release ~/.claude/skills/
```

Open a new chat. The skill is picked up automatically when you ask things like:
- *"publish this app on the App Store"*;
- *"notarize my Mac app"*;
- *"prepare the Apple Watch screenshots"*;
- *"get Firebase ready for production"*;
- *"why can't I add for review?"*.

You can also invoke it explicitly with `/app-store-release`.

## First use

The skill starts with a **"Your defaults"** table: Team ID, bundle ID pattern, copyright, languages, support email, hosting, price. On first use Claude asks you for these values. To avoid repeating them, put them in your `CLAUDE.md` or let Claude remember them. The skill itself contains no personal data.

## What Claude will *not* do on its own

These stay with you, by design:
- submitting for review or releasing;
- deploying a CloudKit schema or running production migrations;
- entering personal data, banking or tax details;
- handling secrets: `.p8` keys, passwords, service-role keys;
- installing builds on your devices.

## Requirements

- macOS with Xcode 26 or later, and a paid Apple Developer Program membership.
- Optional, but recommended:
  - [XcodeGen](https://github.com/yonaskolb/XcodeGen);
  - the [GitHub CLI](https://cli.github.com);
  - `ffmpeg`;
  - Python 3 with Pillow;
  - the Vercel / Firebase / Supabase CLIs as needed;
  - a browser automation tool for Claude (e.g. Claude in Chrome) for the App Store Connect steps.

## Disclaimer

Not affiliated with Apple, Google, Supabase or Vercel. App Store Connect, its internal web API, review guidelines and accepted asset sizes change over time, so trust what App Store Connect and Apple's documentation tell you. Privacy-policy guidance is a template, not legal advice.

## License

MIT. See [LICENSE](LICENSE).
