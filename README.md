# Capture — your own Drafts-style inbox

Capture is a Home Screen web app. It opens on a blank page, you type or dictate, and one tap sends the text through **Shortcuts** into Apple Notes, Reminders or Calendar. iCloud then syncs it to all your devices.

Think of it as the baggage hall at the airport. Everything arrives on one belt (Capture), and the Shortcuts carry each bag to its home (Notes, Reminders). The belt should be empty at the end of the day.

**What syncs and what doesn't**

| Where | Syncs across devices? |
|---|---|
| Drafts you **sent** (→ Task, → Expense, …) or **archived** | ✅ Yes, they are in Apple Notes / Reminders (your iCloud) |
| Drafts still in the **Inbox** | ❌ No, only on the device where you wrote them |
| The Capture app itself (code) | Hosted on GitHub Pages, with no personal data in it |

---

## Part 1: Put Capture online (about 10 minutes, once)

1. On github.com, tap **+ › New repository**. Name it `capture`. Make it **Public**, because GitHub Pages is free for public repos. Only the code is public, never your notes. Create it.
2. Tap **Add file › Upload files**. Upload these 7 files, all at the top level with no folders:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `README.md`.
   Then tap **Commit changes**.
3. Go to **Settings › Pages**. Under "Branch" choose `main` and `/ (root)`, then tap **Save**.
4. Wait 1–2 minutes. Your app is now at `https://<your-github-name>.github.io/capture/`

## Part 2: Install it on iPad and iPhone

1. Open that address in **Safari**.
2. Tap **Share › Add to Home Screen › Add**.
3. From now on, **always open Capture from the Home Screen icon**. A Home Screen app keeps its own storage, separate from a normal Safari tab.

Do this on each device. Each device gets its own Inbox, and everything you send ends up in the same Apple Notes.

---

## Part 3: The five Shortcuts

Capture runs each Shortcut by its **exact name** and passes it the draft text. You can rename the buttons and Shortcuts later in Capture › ⚙︎.

> Before starting: in **Notes**, create these notes (empty is fine): **Travel Expenses 2026** and **Drafts Archive**. Also create a folder called **Meetings**.
> Labels below match recent Shortcuts versions. On iPadOS 26 the wording may differ slightly.

For **every** Shortcut, the first action is the same:
**Receive input**, set to **Text**, with "If there's no input" set to **Ask For Text**.
This lets Capture hand over the text, and also lets the Shortcut run on its own.

### 1. `Claudebox Task` → Reminders
1. Receive Text input (as above)
2. **Split Text**: `Shortcut Input` by **New Lines**
3. **Get Item from List**: **First Item** of `Split Text`
4. **Add New Reminder**: title = `Item from List`. Tap **Show More**, set the list you want, and set **Notes** = `Shortcut Input`

Result: the first line becomes the reminder title, and the full text goes in its notes.

### 2. `Claudebox Expense` → expenses note
(If you already built this one, keep it.)
1. Receive Text input
2. **Current Date**, then **Format Date**: Custom `yyyy-MM-dd`
3. **Text**: `Formatted Date · Shortcut Input`
4. **Append to Note**: `Text` to **Travel Expenses 2026**

Type in Capture: `84 CHF taxi ZRH`

### 3. `Claudebox Meeting` → new note in "Meetings"
1. Receive Text input
2. **Current Date**, then **Format Date**: Custom `yyyy-MM-dd`
3. **Split Text** by New Lines, then **Get Item from List**: First Item
4. **Text** (two lines):
   `Formatted Date – Item from List`
   `Shortcut Input`
5. **Create Note** with `Text`. Tap **Show More** and set the Folder to **Meetings**

The first line of a note is its title, so you get e.g. "2026-12-05 – Supplier call".

### 4. `Claudebox Project` → append to the project's note
Write the **project name on the first line** of the draft.
1. Receive Text input
2. **Split Text** by New Lines, then **Get Item from List**: First Item
3. **Current Date**, then **Format Date**: Custom `yyyy-MM-dd`
4. **Find Notes**: Add Filter **Name** › **is** › `Item from List`. Turn on Limit, set to 1
5. **If** `Notes` **has any value**
   - **Text**: `— Formatted Date —` then a new line, then `Shortcut Input`
   - **Append to Note**: `Text` to `Notes`
6. **Otherwise**
   - **Create Note** with `Shortcut Input`

So the first time, it creates the project note. After that, it adds to it.

### 5. `Claudebox Archive` → "Drafts Archive" note (synced backup)
1. Receive Text input
2. **Current Date**, then **Format Date**: Custom `yyyy-MM-dd HH:mm`
3. **Text**: `—— Formatted Date ——` then a new line, then `Shortcut Input`
4. **Append to Note**: `Text` to **Drafts Archive**

You can switch this off in Capture › ⚙︎ › Archive if you only want a local archive.

---

## Part 4: Test (5 minutes)

1. Open Capture. It shows a blank page.
2. Type `84 CHF taxi ZRH` and tap **→ Expense**. Shortcuts opens and runs.
   ✔ Check that **Travel Expenses 2026** has a new dated line.
3. Swipe back to Capture (or use "◀ Capture" in the top-left corner). The draft is now in **Archive**, tagged "→ Expense".
4. Write something, add tag `review`, and tap **Archive**. ✔ Check **Drafts Archive** in Notes.
5. Tap **Inbox** and search a word. Tap a tag chip to filter.
6. Tap **🎙 Dictate**. If Safari doesn't support it on your device, use the 🎤 key on the keyboard instead, which always works.

If a Shortcut doesn't run: the name in Capture › ⚙︎ must match the Shortcut name **exactly** (spaces and capitals). The first time, iOS may ask "Allow Capture to open Shortcuts?". Tap Allow.

---

## Daily use

- **Capture first, decide later.** If it takes more than 2 seconds to decide where something goes, just type it.
- **Triage twice a day** (with your Today dashboard in the morning, and in the evening). Goal: Inbox zero.
- **Undo** appears for about 10 seconds after Send, Archive or Trash.
- **Unsure items:** tag `review` and clear them in the Sunday evening review.
- After 10 minutes away, Capture opens on a fresh blank page. The previous draft stays in the Inbox.

## Backup

Inbox drafts live only on the device. Every few weeks: ⚙︎ › **Export backup**, and save the file to iCloud Drive › Claudebox. **Import backup** merges a file back in, keeping the newer version of each draft.

## Limits to know

- Inbox drafts don't sync between devices. That's by design, since sent and archived drafts do sync via Apple Notes.
- Very long drafts (several pages) may be cut off when passed to Shortcuts, because the text travels inside a link.
- If you clear Safari website data, or delete the Home Screen icon, the local Inbox is deleted. Export first.
- Voice dictation inside the app depends on Safari support. The keyboard microphone is the reliable fallback.

## Updating Capture

To change the app, upload the new `index.html` to the repo (replace the old one). For a guaranteed refresh, also change `capture-v1` to `capture-v2` in `sw.js`. Your drafts are not touched by updates.
