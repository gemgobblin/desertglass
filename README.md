# Desert Glass

A one-tap time tracker and time audit for your phone. It shows where your day actually went, including the hours that seem to disappear.

Part of the gem app family, next to **Quartz** (command center) and **Citrine** (idea sandbox).

## Why

Time usually disappears in the gaps between tasks: the quick phone check, the half-started thing, the switch you never noticed. Desert Glass makes those gaps visible. Untracked time shows as gray **unaccounted** blocks, so nothing hides.

## Features

### Now
- **One-tap switching.** Tap a task and the previous one stops automatically. You never stop a timer by hand.
- **Big live clock** for the current block. When nothing is running, untracked time counts up in red.
- **Full focus or multitasking.** Mark each block, and note what else you're doing (e.g. "TV + email").
- **Why did you switch?** After each switch, tag it *Done*, *Interrupted* or *Drifted*. Undo is there if you mis-tap.
- **What pulled you away?** For interruptions and drifts, pick a cause (phone notification, bored, felt stuck…) or type your own, either right away or later.
- **"Still on it?" check-in** when a block runs long. The interval is adjustable or can be turned off.
- **Tasks grouped by category** (Work, Home, Self-care, Leisure, or your own).

### Day
- **Day strip** from when your day started until now, with lost time shown as hatched gray gaps.
- **Tap a gap to fill it in.** You can fill just the part you remember.
- **Tap any block to edit it:** task, times, focus mode, reason and cause.
- **Totals by task or by category**, plus switches per hour, longest focus stretch, and focus vs. multitasking time.
- **End-of-day review** lists every interruption or drift still missing a cause.

### Week
- Last 7 days side by side, showing unaccounted time and switch counts.
- Patterns: when you switch most, what you drift away from, your top causes, how your time splits between multitasking and focus, and average block length.

### Settings (⚙︎)
- Add, rename, recolor or remove tasks and categories. You can also do this right from any task picker with **+ New** and **✎ Edit**.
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

- **Hosted on GitHub Pages:** data is saved in your browser's local storage on **each device separately**. Clearing browser data erases it, so use **Settings → Copy my data** now and then to keep a backup.
- **Run inside Claude:** data syncs privately to your Claude account across devices.

## Tech

One self-contained `index.html` file: plain HTML, CSS and JavaScript, with no build step and no dependencies. The only outside resource is the Archivo font from Google Fonts.

## Deploy

1. Upload `index.html` (and this README) to a public repo.
2. Go to **Settings → Pages → Branch: main, / (root) → Save**.
3. The app will be live at `https://<username>.github.io/<repo>/`.
