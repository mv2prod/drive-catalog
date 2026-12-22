# Drive Catalog — the "brain" (+ native build blueprint)

Two prompts in one file:

1. **Web remix** — rebuild this offline web catalog or make your own flavor.
2. **Native blueprint** — build the *real* thing: a menu-bar app that auto-scans your drives, indexes every file, searches instantly (even for unplugged drives), and syncs. Hand this to a capable coding AI.

---

## 1 · Web remix prompt

> Build a single self-contained `index.html` **drive catalog** — no frameworks, no build step, works offline, vanilla HTML/CSS/JS. It logs storage media so a filmmaker can find footage without plugging in.
>
> **Data model:** an array of drives, each `{ id, label, type, status, capacity, used, location, contents, notes, files?, indexed? }`. Types: SSD, HDD, CFexpress, SD card, RAID, NAS, LTO. Statuses: On hand, With client, Archived, Off-site. Sizes in GB; store in `localStorage`.
>
> **UI:** a landing with "Open the catalog" / "Load sample data" (ship ~7 realistic drives). Then: four stat tiles (drive count, total capacity, free space, "with a client" count as the accent); a toolbar (**Add drive**, **Scan a folder**, and a **More ▾** menu with Sort A→Z / Sort by fullest / Export .json / Import .json / Print / Reset); status filter chips; a search box; and a responsive grid of drive cards. Each card: label + type pill + status pill (tap to cycle), a used/capacity line with a usage bar (red ≥90%), and Where / On it / Note fields — all `contenteditable`.
>
> **Folder scan (Chrome/Edge):** a "Scan a folder" button using `window.showDirectoryPicker()`; recursively walk the directory with `for await (const entry of handle.values())`, collecting `{name, path, size}` (cap ~15k entries), **all in the browser — nothing uploaded**. Store the file list on a new drive and let search match filenames, showing "N files: …" on the card. Add a **Folders / Files / All** search toggle (a segmented control by the search box) so video editors can search by **folder path** or by **filename** independently: folder search matches the directory portion of indexed paths (show "N folders: …"), file search matches filenames, All matches both plus the drive's own fields.
>
> **Behavior:** recompute stats live; wall-clock revision + tab id so two tabs don't clobber each other; Reset writes a cleared tombstone other tabs honor. Import/export the catalog as JSON. Print rule hides controls.
>
> **Style:** warm paper bg, near-black ink, ONE accent (red) for the key status + near-full bars, serif italic title accent, system sans elsewhere, flat (no shadows).

---

## 2 · Native build blueprint — a menu-bar, auto-scanning drive indexer

Give this to an expert AI/engineer to build a true NeoFinder-class tool for yourself. It intentionally goes beyond anything a web page can do.

> Build a **native, menu-bar (status-bar) application** that catalogs every storage volume and indexes it at the **file level**, so I can instantly find which drive any file lives on — even when that drive is unplugged. Prioritize: runs quietly in the background, zero-friction search, works fully offline, data stays local, optional sync across my machines.
>
> **Platform & stack**
> - macOS-first: **Swift + SwiftUI/AppKit**, a menu-bar `NSStatusItem` with a popover, packaged as a `.app`. (Cross-platform alternative: **Tauri** or **Electron** with a tray icon; use Rust/Node for the scanner.)
> - Ship a **LaunchAgent** (`~/Library/LaunchAgents/*.plist`, `RunAtLoad` + `KeepAlive`) so the background indexer starts at login and stays running. Provide an `install.sh` that loads the agent and (if you self-sign) re-signs with the local machine's key.
>
> **Menu-bar UX**
> - A status-item icon; clicking opens a popover with a single search field and results.
> - A **global keyboard shortcut** (e.g. ⌥⌘Space) registered system-wide (Carbon `RegisterEventHotKey` or a hotkey lib) that brings the search popover to the front from anywhere — type, get results instantly.
> - Results: filename → which **volume** it's on, full path, size/date, and whether that volume is **online now or offline** (cataloged). Enter reveals in Finder if mounted; otherwise shows where the drive physically lives (your shelf label/note).
>
> **Background auto-scanning**
> - Watch for volumes mounting/unmounting with **DiskArbitration** (`DADiskRegister…Callback`) and **NSWorkspace** mount notifications. On mount, kick off an index of that volume; on unmount, keep its catalog as an **offline** catalog.
> - Use **FSEvents** to watch mounted volumes for changes and keep their index fresh incrementally. Add a scheduled full re-scan (e.g., hourly for a NAS, on-mount for removable media).
> - Walk efficiently (`FileManager.enumerator` / `getattrlistbulk`); capture name, path, size, mtime, UTI/kind, and per-volume identity (the volume UUID, not just the mount name — two drives can share a label).
>
> **Index & search**
> - Store in **SQLite with FTS5** for fast filename full-text/fuzzy search over the whole library (hundreds of thousands of rows). Tables: `volumes(uuid, label, type, capacity, used, last_seen, online, shelf_location, notes)` and `files(volume_uuid, path, name, size, mtime, kind)` with an FTS index on `name`/`path`.
> - Keep catalogs for **offline** volumes so search spans drives that aren't plugged in (the whole point).
> - Filters: by volume, type, size range, date, kind (video/image/audio), online/offline.
> - Optional **thumbnails** for media via QuickLook (`QLThumbnailGenerator`), cached on disk.
>
> **Sync (optional, multi-machine)**
> - A sync folder (iCloud Drive / Dropbox): write a per-host export (`probes/<host>.json` or a copy of the db) and merge others' on launch; one host "owns" seed catalogs to avoid loops. Last-writer-wins per volume UUID, with a visible conflict note. Never sync secrets.
>
> **Housekeeping**
> - Import existing catalogs if migrating from another tool. Export the whole index. A small status CLI (`status`, `rescan <volume>`, `import`) is handy.
> - Keep everything **local and private**: no telemetry, no uploads; the only network use is your own chosen sync folder.
>
> **Deliver:** the app, the LaunchAgent + `install.sh`, a short README with the hotkey and how background scanning works, and the SQLite schema. Make first-run ask for Full Disk Access / Files-and-Folders permission so it can read volumes.

*(This blueprint describes the general architecture of a background drive indexer; build your own clean-room implementation.)*

Built with Claude by [MV2 Productions](https://mv2prod.co).
