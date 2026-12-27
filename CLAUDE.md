# Seizure Tracker – notes for Claude

An installable web app for timing and recording a child's seizures, prompting care-plan steps, and sharing one log with the child's care team. People use it during real emergencies, so reliability comes before new features.

Live at https://jamie1056-alt.github.io/seizure-tracker/ (GitHub Pages, served from `main`).

## Rules that always apply

1. **This repo is public.** Never commit seizure records, backup or import JSON files, letters, charts, screenshots of real data, or anyone's personal details. This file is public too.
2. **Use generic wording.** Say "child" or "the child", never a name, "daughter", "son", "he" or "she".
3. **Keep the "not a medical device" wording clear.** Don't weaken, shorten or hide a disclaimer. The app follows the child's own care plan and never gives medical advice.
4. **Don't change `main` without the owner's OK.** Anything pushed or merged to `main` goes live within a minute or two. Work on a branch, show what changed, then ask.
5. **Take extra care with the timer, alarm, rescue medication, VNS and 999 screens.** Don't change their behaviour as a side effect of other work. Test them after any change nearby.
6. **Never lose records.** Changes to storage must still read existing entries and older backup files.

## Working with the owner

- Not a developer, and often on an Android phone. Use plain British English and keep replies short.
- For anything they need to do themselves, give one step at a time, with exact button names.
- For wording changes, offer two or three options.
- Prefers tidy, centred, readable layouts, with separate points on separate lines.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: HTML, CSS and JavaScript. No build step. |
| `sw.js` | Service worker, for offline use and caching |
| `firestore.rules` | Who can read and write what |
| `manifest.webmanifest`, `icon*` | Install details and icons |
| `lib/pdfjs/` | Third-party PDF reader. Don't edit. |
| `guide/index.html` | Getting Started guide, with screenshots and the welcome video |
| `guide/privacy.html` | Privacy notice |
| `CHANGELOG.md` | Plain-language change log, newest first |

`index.html` is split up by `// ---------- name ----------` comments. Search for those to find a section.

## How it works

- **Two modes:** "this phone only" (no account) and signed in with Firebase (Google or an email link). Check changes in both.
- **Shared data** is in Cloud Firestore, in London. Videos stay on the phone that recorded them.
- **Roles:** `owner` (shown as "Lead carer"), `carer`, `logger`, `viewer`. The app hides what a role can't do, but `firestore.rules` is what enforces it. Keep the two in step.
- **Firebase config in `index.html`** is meant to be public. It isn't a secret. Never add a real secret, such as a service account key.
- **Letter scanning** happens on the phone. Don't add anything that uploads letters or sends data to a new service without asking first.
- **Backups** are JSON: `{"app":"seizure-tracker","v":2,"settings":…,"seizures":[…]}`. Restoring only adds entries whose `id` isn't already in the log. It deletes nothing.

## Releasing an app change

1. Set `APP_VERSION` in `index.html`, in the form `YYYY.MM.DD-N`. `N` goes up by one each release.
2. Set `CACHE` in `sw.js` to `seizure-tracker-vN`, using the same `N`. If this is missed, phones can keep old files.
3. Add an entry to `CHANGELOG.md` and to the "What's new" card in Settings (`#whatsNewCard`).
4. Update the guide if the change affects what it says or shows.
5. Test (see below), then get the owner's OK and merge to `main`.
6. Wait for GitHub Pages to finish, then check the live version number.
7. Tell the owner to close the app fully and reopen it with signal.

**Guide-only changes** don't need a new version number.

**If `firestore.rules` changed,** merging does not publish it. The owner has to paste it into Firebase console → Firestore → Rules and press Publish. Say so clearly, and say whether it must happen before or after the merge.

**If an icon changes,** give the file a new name. Chrome holds on to old icons.

## Testing

- Use Playwright with Chromium at phone width (412px) and service workers blocked. Look at the screenshots.
- Use a made-up child and made-up entries. Never test against the live database.
- App code sits inside one closed function. To test internals, make a temporary copy with a test hook, then delete it. Never commit it.
- Don't make a test wait on a dialog that needs an answer. It will hang.
- **Known style trap:** `.disc li>b:first-child` puts the first bold words of a list item on their own line. Check for stray line breaks in new lists.

## Open items (December 2026)

- Add a voice-over to `guide/welcome-video.mp4`. It has captions only.
- Test the invite flow from start to finish on two phones.
- Data protection paperwork (DPIA, ICO registration, consent) needs settling before the app is offered to other families.

**Parked, don't start unless asked:** team alerts when a seizure starts, daily cloud backups, appointment attachments, app lock, native Android app, watch app.

**Decided against:** scheduled automatic reports, a "fast start" setting, AI-written report summaries.
