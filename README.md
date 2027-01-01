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

Back in QA Capture, check the logo, account name and server for each project. A green check means it is connected.

## 4. Take a screenshot or a recording

From the ladybug menu, choose **Screenshot** or **Record Video**.

- **Full Screen** captures the selected display. Check the display name before clicking **Go**.
- **Select** opens the picker after you click **Go**. Hover over a window and click it, drag a box around an area, or press Return for the whole display under the pointer.
- For a video, check the microphone, computer sound and optional camera bubble before you start.

The keyboard shortcuts go straight to the picker:

| Hotkey | Does |
| --- | --- |
| `⌃⌥⌘S` | Screenshot a region: drag a box |
| `⌃⌥⌘W` | Screenshot a window: hover a window and click it |
| `⌃⌥⌘R` | Record video: click a window, drag a region or press Return for the whole screen. After a 3 second countdown (click it to start right away) it records. Press again, or click **Finish** on the floating panel, to finish |

Press `Esc` to cancel a capture. Drag the panel from the upper right to move it. You can also pause or discard the recording there. Recordings
finish by themselves after an hour. You can change the hotkeys in Settings › Shortcuts.

Recordings include sound from your microphone. **Automatic** uses the input chosen in System
Settings › Sound. To always use a particular microphone, or none, pick it in Settings › Capture.
To use a different one for just the next recording, pick it in **Record Video** before clicking **Go**. The panel shows whether the
microphone is recording.

After a recording, the New recording window asks where it should go. Pick a card, then press its button (`⌘↩`). The window closes at once and the work finishes in the background; History has the recording if anything goes wrong.

- **Feedback queue** files it with the app's team, with a Bug or Feature label, a note and the page address.
- **Public link** (Topo accounts that have it) uploads it and copies a link. Set a title, what it is for, and a thumbnail from the current frame.
- **This Mac** saves an MP4 in Downloads and uploads nothing. History links to that file, so there is no second copy.

Tick **Keep a copy in Downloads** to also save an MP4 there. Each app remembers the card you used last. Closing the window without sending keeps the recording as a draft in History; **Discard…** throws it away.

After a recording you can watch it and **Trim** it before sending. QA Capture skips compression
when the recording already fits the size budget and needs no trimming or audio mixing.
For larger QA videos, the app prepares a smaller copy while you record and adds the original audio when the review window opens. If more compression is needed, it starts locally while you review the recording. Changing the trim or file size limit can restart preparation. Upload to an app starts only after you press the button. Public links still use the original recording.

**Coding agent** appears only on a Mac signed in to Bridge. One searchable list has the best matches, your open T3 threads (when T3 Code is installed), each project's own agent, and **Copy prompt for any chat**. Threads get a message saying where the video is; a small copy goes to `~/.local/share/qa-reviews`. To also list threads on another Mac, enter its SSH host alias in Settings › Advanced › **Remote T3 host**. Recordings are then copied to that Mac while you review them, so sending is quick. A copy you don't use is removed.

After a screenshot, the report panel opens:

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
2. Use the window shortcut (`⌃⌥⌘W`) or record (`⌃⌥⌘R`) and click the iPhone window.
3. There's no page URL for the phone, so the report goes to the **last project you used**, with
   the **iOS** environment. Check the line at the top and pick Topo or BK UP and the right
   environment if needed.

## 6. History

Open **History** in the ladybug menu. Choose **Videos** to see recordings or **Screenshots** for still images. Select a recording to play it. Choose **Download** to save a copy in Downloads.

For accounts with screencasts enabled, **Videos** includes both QA videos and screencasts. Use **Screencasts** to see only shared videos and their upload status. You can open the page or copy its link. New screencasts keep a local copy after upload. Removing just that copy frees space and leaves the shared page intact. Older videos without a local file may only be available on their share page.

Recordings handed to an agent show **Unprocessed** until the agent has written the feedback down and removed the video. **Copy prompt** copies the message again. **Mark cleaned** deletes the video and keeps any transcript. Videos in the QA reviews folder are removed after 14 days.

For QA reports:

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
the recording and the note). Once a project confirms it received a video, the copy on your Mac is removed and the
picture stays. Settings › Capture › **Open folder** takes you there, and History ›
**Show in Finder** opens one report's folder.

## 9. Updates

Starting with 1.4.0, QA Capture checks for updates on launch and every six hours while running from Applications. It downloads and verifies new versions in the background. Once you close the app's windows and any captures or uploads finish, QA Capture updates in place and reopens. You can also choose **Settings › App options › Check for updates** to check immediately.

If your Mac requires an administrator to change apps in Applications, ask them to install the latest release. Older versions need one last manual install to enable automatic updates.
