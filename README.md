# Desert Glass

A one-tap time tracker and time audit for your phone. It shows where your day actually went, including the hours that seem to disappear.

Part of the gem app family, next to **Quartz** (command center) and **Citrine** (idea sandbox).

## Why

Time usually disappears in the gaps between tasks: the quick phone check, the half-started thing, the switch you never noticed. Desert Glass makes those gaps visible. Untracked time shows as gray **unaccounted** blocks, so nothing hides.

## Features

### Now
- **Quick switch:** your 6 most recent tasks as big one-tap buttons. **Everything else** sits in category tiles: tap one, then tap the task. Search finds any task by name.
- **One-tap switching.** Tap a task and the previous one stops automatically. You never stop a timer by hand.
- **Big live clock** for the current block. When nothing is running, untracked time counts up in red.
- **Full focus or multitasking.** Mark each block, and note what else you're doing (e.g. "TV + email").
- **Why did you switch?** After each switch, tag it *Done*, *Interrupted* or *Drifted*. Undo is there if you mis-tap.
- **What pulled you away?** For interruptions and drifts, pick a cause (phone notification, bored, felt stuck…) or type your own, either right away or later.
- **Going to bed:** ends your day. The running task stops at your bedtime, and nothing after it counts as unaccounted. Tap any task if you get back up. Bedtime and sleep length (bedtime to the next morning's start) show in Day and Week.
- **"Still on it?" check-in** when a block runs long. The interval is adjustable or can be turned off.
- **Tasks grouped by category** (Work, Home, Self-care, Leisure, or your own).

### Day
- **Day strip** from when your day started until now, with lost time shown as hatched gray gaps.
- **Blocks timeline:** a calendar-style view of your day. Drag a block to move it, or drag its top or bottom edge to change the length (on a phone, press and hold first). Blocks snap to their neighbours' edges, and every move can be undone. A **List** view is also available.
- **Google Calendar events** (GitHub version) show as dashed blocks beside your timeline. Tap one to log it as time. It's read-only, so your calendar is never changed.
- **Tap a gap to fill it in:** set the times, then tap a task to log it, with no Save button. Not sure of the specifics? Pick a category and tap **Just “Work” for now**. It shows up under **Needs detail** so you can refine it later.
- **Tap any block to edit it:** task, times, focus mode, reason and cause.
- **Totals by task, subcategory or category**, plus switches per hour, longest focus stretch, and focus vs. multitasking time.
- **End-of-day review** lists every interruption or drift still missing a cause.

### Week
- Last 7 days side by side, showing unaccounted time and switch counts.
- Patterns: when you switch most, what you drift away from, your top causes, how your time splits between multitasking and focus, and average block length.

### Settings (⚙︎)
- **Categories, subcategories & tasks** are edited as one simple list, so you can paste a whole structure at once:
  ```
  Work
  - Business 1
  -- Deep work
  -- Emails & messages
  For Me
  - Creative
  -- Drawing
  - Workout
  ```
  No dash means a category. One dash means a task, or a subcategory if two-dash lines sit under it. Two dashes means a task in that subcategory. Indenting with spaces works too.
- Tasks take their category's colour (tap a category to change it), or turn that off to colour tasks individually.
- On the Now screen, categories fold up so a long list stays manageable. You can also add tasks right from any task picker with **+ New**.
- Edit the quick-pick list of interruption causes.
- Copy all your data as JSON.

## Using it

1. Open the app and set **when your day started**.
2. Tap whatever you're doing. Tap the next thing when you switch.
3. When a switch asks why, answer with one tap.
4. At night, open **Day**, fill the gray gaps, and finish the review.
5. After a few days, check **Week** for your patterns.

Tip: phone alarms every 30 minutes work well as nudges to log. If you use them, set the in-app check-in to *Never* to avoid double prompts.

## Install on your phone

Open the GitHub Pages link in your browser, then use **Add to Home Screen**. It opens like an app.

## Data & sync

- **Hosted on GitHub Pages:** data is saved on the device and synced through **Google Drive**, in a file called `desert-glass-data.json` in your Drive. Connect once on each device in **Settings → Sync & backup**. It syncs when the app opens, when you come back to it, and a few seconds after each change. If two devices change the same day, the most recent save wins.
- **Run inside Claude:** data syncs privately to your Claude account across devices.
- **Moving data between copies:** use **Settings → Copy my data** in one copy, then **Import data** in the other.

### Google Drive setup (one time)

1. In [Google Cloud Console](https://console.cloud.google.com/), open the project you use for Citrine, or create one with the **Google Drive API** enabled.
2. Go to **APIs & Services → Credentials** and open your **OAuth 2.0 Client ID** (type: Web application).
3. Under **Authorized JavaScript origins**, add `https://<username>.github.io` and save.
4. If the OAuth consent screen is in *Testing*, make sure your Google account is listed as a test user.
5. For calendar events, also enable the **Google Calendar API** in the same project (APIs & Services → Library). If the consent screen lists scopes, add `calendar.readonly`.
6. Copy the client ID. Either paste it into `GOOGLE_CLIENT_ID` near the top of the Drive sync section in `index.html` (then every device has it), or enter it in **Settings → Sync & backup** on each device.
7. Tap **Connect Google Drive** and sign in. For calendar events, turn on **Settings → Google Calendar** and choose your calendars.

The app only asks for the `drive.file` permission, which means it can see only the files it created itself, not the rest of your Drive.

## Tech

`index.html` plus icon files (`icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`) and `manifest.webmanifest`, so the home-screen app gets its name and pixel hourglass icon. The app itself is plain HTML, CSS and JavaScript, with no build step and no dependencies. The only outside resource is the Archivo font from Google Fonts.

## Deploy

1. Upload `index.html`, the icon files, `manifest.webmanifest` and this README to a public repo.
2. Go to **Settings → Pages → Branch: main, / (root) → Save**.
3. The app will be live at `https://<username>.github.io/<repo>/`.
