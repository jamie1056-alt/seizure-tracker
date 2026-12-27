# Seizure Tracker – change log

Newest first. Written in plain language from the project's commit history. App versions are shown where recorded in the code (2026.11.29-58 onwards); earlier builds were not numbered in the history.

## 27 Dec 2026 – version 2026.12.27-62
- App: **care plan steps can now record what was done.** In Settings, a lead carer marks each step as a VNS swipe, rescue medication or only a reminder. The timer prompt then shows a **VNS swiped** or **Rescue med given** button, and one tap records it. Reminders still show **Done**. Before this, Done only added a note, so Info for 999 and the saved record could still say medication wasn't given.
- App: steps already set up stay as reminders until a lead carer changes them. Settings shows a tip on any that look like a VNS or medication step.
- App: using the **VNS swiped** or **Rescue med given** button also answers the matching prompt, so nothing is recorded twice. The prompt shows if it's already been recorded, and when.
- App: Info for 999 now says "Not recorded as given" and "No swipes recorded".
- Getting Started guide: corrected steps for inviting someone and joining a team, the alarm button's name, and who can change appointments. Added the 18-minute starting alarm time, cluster warnings, and what to do if you see the sign-in screen during a seizure. New timer, 999, appointment and doctor report pictures.

## 19 Dec 2026 – version 2026.12.19-61
- App: the invite link box is now an **Invite someone** button. It opens a share dialog – WhatsApp, email, text message, copy message, or the phone's other share options – with a ready-written message for the person you're inviting. "Share the last invite again" reopens it.
- App: the person who opens an invite sees a clearer sign-in line, then a **Join team** screen showing who invited them, their role, and what to do next.
- App (build 60): new **What's new** card in Settings and a **Watch the welcome video** link.
- Getting Started guide:
  - New 3-step quick start at the top.
  - New 3-minute captioned welcome video in the guide (no voice-over yet).
  - Clear instructions for starting the timer: the large red card on the Home tab, the red "Start timer" button on other tabs, or the Android icon shortcut.
  - New "Can't see it, or can't tap it?" checklist (wrong tab, view-only access, sign-in screen, old version).
  - New troubleshooting rows: repeated sign-ins, an empty or phone-only log, the missing Log Seizure button, adding older seizures.
  - New "What's new" box. Fixed bold text breaking across lines inside tip boxes.

## 6 Dec 2026 – version 2026.12.06-59
- Appointments: add **results and talking points** – read text from a PDF or photo, or type or paste it. Only the text is kept.

## 29 Nov 2026 – version 2026.11.29-58
- Doctor report: choose the period from a drop-down – 1, 2 or 3 weeks, 1, 2, 3 or 6 months, 1 year, or everything. Your choice is remembered on that phone.

## 26–27 Nov 2026
- Home start button now reads **Log Seizure – Tap To Start The Timer**, bigger and centred. The Android icon shortcut has its own red icon.
- Overview tiles redesigned: units beside numbers, short labels, "longest gap", "longest seizure-free run (12 months)".
- Timer and recovery header redesigned as one strip: Started | Alarm at | Night. The alarm shows as "Alarm at 18 min".
- Low-battery reminder on the timer.
- Purple logo in the app header.
- Videos: compact one-line seizure clock on the video.
- Backup card says the log is saved to your account (Google, London).

## 23–25 Nov 2026
- Night mode timer (dim red on black, 9pm–7am) and an "Another seizure has started" button that links seizures as a cluster.
- Awake or asleep, with wake time. Handover notes.
- Appointments with a PDF pack; add to Google Calendar or other calendars; separate address with a Google Maps link.
- Share a calendar event into the app, or paste details; scan a letter (photo or PDF) to fill in an appointment, on the phone only.
- Privacy notice with consent, and a link in Settings.

## 22 Nov 2026 – first release
- Installable app with a phone-only mode, then Firebase sign-in (Google or email link), shared logs, children, roles (Lead carer, Carer, Logger, Viewer) and single-use invites.
- Emergency timer, care plan prompts, VNS and rescue medication, recovery timer and recovery position diagram, Info for 999.
- PDF report and email to the doctor, with the logo and app name.
- Getting Started guide with screenshots; "not a medical device" disclaimer throughout.
- Send feedback button (technical details only, never seizure information).
- Lead carers can delete a child and all their records (type to confirm).
- Seizure type picker with short descriptions.
- New purple stopwatch icon.
