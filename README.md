# App Store Release: a Claude Code skill

This is a step-by-step playbook that lets [Claude Code](https://claude.com/claude-code) take an iOS app from source code to **"Add for Review"** in App Store Connect. It was written while shipping a real SwiftUI + CloudKit app to the App Store in 2026, and it records the traps that cost time along the way.

It covers:
- **Project hygiene:**
  - launch screen and orientation requirements of the iOS 27 SDK;
  - the export-compliance key;
  - the XcodeGen trap that silently ships an iPhone app as iPhone + iPad.
- **Archive and upload** from the command line, and waiting for processing.
- **App Store Connect at speed:** filling name, subtitle, description, keywords and promotional text in many languages through the ASC web API. Also covered: the false "name already in use" error, editing text in place safely, and uploading screenshots and review videos.
- **Store graphics:** current screenshot, header and search-result sizes.
- **Support, privacy and marketing pages:**
  - generating multilingual single-file pages;
  - hosting them on **GitHub Pages** or **Vercel**;
  - checking they are live.
- **The full "Add for Review" checklist:**
  - App Privacy and age rating;
  - support/privacy URLs for every locale;
  - review notes template;
  - demo video;
  - CloudKit Production deploy.

## Install

The skill is the `app-store-release/` folder. Claude Code loads skills from `~/.claude/skills/` (all projects) or `<project>/.claude/skills/` (one project).

```bash
git clone https://github.com/Nexuss05/app-store-release-skill.git
mkdir -p ~/.claude/skills
cp -R app-store-release-skill/app-store-release ~/.claude/skills/
```

Restart Claude Code, or open a new chat. The skill is picked up automatically when you ask things like *"publish this app on the App Store"*, *"prepare the App Store screenshots"* or *"why can't I add for review?"*. You can also invoke it explicitly with `/app-store-release`.

## First use

The skill starts with a **"Your defaults"** table: Team ID, bundle ID pattern, copyright, languages, support email, hosting, price. On first use Claude asks you for these values. To avoid repeating them, put them in your `CLAUDE.md` or let Claude save them to memory. The skill contains no personal data.

## What Claude will *not* do on its own

These stay with you, by design:
- Click **Add for Review / Submit**.
- Click **Deploy** in the CloudKit Console.
- Enter your phone number or other personal data.
- Install builds on your devices.

## Requirements

- macOS with Xcode 26 or later, a paid Apple Developer account, and the app's bundle ID available.
- Optional, but recommended:
  - [XcodeGen](https://github.com/yonaskolb/XcodeGen);
  - the [GitHub CLI](https://cli.github.com) (`gh`);
  - `ffmpeg` for review videos;
  - Python 3 with Pillow for composing screenshots;
  - a browser automation tool for Claude (e.g. Claude in Chrome) for the App Store Connect steps.

## Disclaimer

Not affiliated with Apple. App Store Connect's internal web API and the accepted asset sizes change over time, so treat the numbers as a starting point and trust what App Store Connect tells you. The privacy-policy guidance is a template, not legal advice.

## License

MIT. See [LICENSE](LICENSE).
