# QA Capture: tester setup

QA Capture lives in your Mac's menu bar (the little ladybug). It takes a screenshot or a screen
recording, lets you mark it up and write a note, and files it straight into Topo or BK UP as a bug
or a feature request, with the page you were on attached.

## 1. Install

1. Download `QACapture.dmg` from the latest release:
   https://github.com/ttringas/qa-capture-releases/releases/latest
2. Open the DMG and drag **QA Capture** onto **Applications**.
3. Open QA Capture from Applications. The ladybug appears in the menu bar, and a short setup
   window walks you through the steps below.

## 2. Permissions

- **Screen Recording** (needed). Turn on QA Capture in System Settings › Privacy & Security ›
  Screen & System Audio Recording. macOS asks you to quit and reopen the app; do that.
- **Automation for Chrome** (recommended). The first time you capture Chrome, macOS asks whether
  QA Capture may control Google Chrome. Click **Allow**. This is how the report knows which page
  you were on. If you said no, you can turn it on later in System Settings › Privacy & Security ›
  Automation.
- **Microphone**. Recordings include your voice so you can talk through the bug. macOS asks the
  first time you record. Click **Allow**.

## 3. Sign in

Open the ladybug menu › **Settings…** › **Accounts** (or use the setup window).

- **Topo**: click **Sign in…**. Your browser opens Topo admin. Log in as usual (password and
  2FA), then click **Allow**.
- **BK UP**: click **Sign in…**. Log in with your BK UP staff login, then click **Allow**.

Back in QA Capture, each project shows "Signed in as" your name.

## 4. Take a screenshot or a recording

From any app, use the hotkeys or the ladybug menu:

| Hotkey | Does |
| --- | --- |
| `⌃⌥⌘S` | Screenshot a region: drag a box |
| `⌃⌥⌘W` | Screenshot a window: hover a window and click it |
| `⌃⌥⌘R` | Record video: click a window, drag a region or press Return for the whole screen. After a 3 second countdown (click it to start right away) it records. Press again, or click **Finish** on the floating panel, to finish |

Press `Esc` to cancel a capture. Drag the panel from the upper right to move it. You can also pause or discard the recording there. Recordings
finish by themselves after an hour. You can change the hotkeys in Settings › Shortcuts.

Recordings include sound from your microphone. **Automatic** uses the input chosen in System
Settings › Sound. To always use a particular microphone, or none, pick it in Settings › Capture.
To use a different one for just the next recording, pick it in the ladybug menu › **Record with**,
which also turns on a camera bubble or your computer's sound. The panel shows whether the
microphone is recording.

After a recording you can watch it and **Trim** it before sending. QA Capture skips compression
when the recording already fits the size budget and needs no trimming or audio mixing.
Otherwise the panel shows compression progress before upload.

Then the report panel opens:

1. **Mark it up** (screenshots): drag on the screenshot to draw red boxes or arrows on the problem.
   `⌘Z` undoes the last mark and `⇧⌘Z` redoes it (`⌃Z` works too), as do the arrow buttons. To get
   closer to a detail, pinch on the trackpad or press `⌘+` / `⌘-` with the pointer over that spot
   (`⌘0` fits it again), and scroll with two fingers while zoomed.
2. **Write the note.** The first line becomes the title, so make it a short summary. Add the
   details below it.
3. Pick **Bug** or **Feature** (`⌘1` / `⌘2`).
4. **Check where it goes.** The line at the top shows the project and environment it detected
   from the page you were on (for example "Topo · Staging"). If it's wrong, click it and choose
   the right project and environment. You can also fix the page URL. Topo demo sites (for example
   `hexrockdemo.topoclimb.com`) are detected as **Topo · Demo sites**. When there's no web address
   to go by (iPhone Mirroring, other apps), the line turns orange with "Guessed, please check": it
   shows where your last report went, so pick **Demo sites** there when you're testing a demo on
   the phone. The next phone capture remembers it.
5. Click **Send** (`⌘↩`). **Discard** throws the capture away.

A small message confirms when it's sent. If you're offline, it waits and sends later by itself.

## 5. iPhone Mirroring

1. Open **iPhone Mirroring** on your Mac and unlock your phone.
2. Use **Screenshot window** (`⌃⌥⌘W`) or record (`⌃⌥⌘R`) and click the iPhone window.
3. There's no page URL for the phone, so the report goes to the **last project you used**, with
   the **iOS** environment. Check the line at the top and pick Topo or BK UP and the right
   environment if needed.

## 6. History

The ladybug menu › **History…** lists everything you've captured:

- **Status**: Filed, Queued, Uploading, Needs sign-in, Failed, or Draft.
- **FB links**: a filed report shows its reference (like FB-123). Click it to open the report in
  Topo or BK UP.
- **Retry**: sends a waiting or failed report again right away. **Sign in** appears when a
  report is waiting for you to sign in.

## 7. Sign out

- **In the app**: Settings › Accounts › **Sign out**. This also revokes the app's access on the
  server.
- **On the web**: in Topo at https://admin.topoclimb.com/admin/qa_capture and in BK UP at
  https://app.bkup.nyc/staff/qa_capture, where you can revoke QA Capture for any Mac.

## 8. Where reports are saved

Every report stays on your Mac as well, in
`~/Library/Application Support/QA Capture/reports` (one folder per report with the screenshot,
the recording and the note). Settings › Capture › **Open folder** takes you there, and History ›
**Show in Finder** opens one report's folder.

## 9. Updates

The ladybug menu › **Check for updates** tells you if there's a newer version and opens the
download. Install it the same way: drag it to Applications and replace the old one.
