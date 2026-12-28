# Drive Catalog: build it yourself

Find any project on any drive, even when the drive is in a drawer. This file is the full set of rules for building that with your own AI:

| Build | What you get | Read |
|---|---|---|
| **Desktop app** | Lives in your menu bar, lists every drive the moment you plug it in, and searches all of them from one keyboard shortcut | Parts 1 and 2 |
| **Phone app** | Your whole catalog on your phone, private, searchable with no signal | Parts 1 and 3 |
| **Web tool** | The simple one-page version in this repo, kept by hand | Part 4 |

Build the desktop app first if you want both. It makes the catalog, and the phone app shows a copy of it. No desktop app? Part 3 also works from an export of the [free web tool](https://mv2prod.github.io/drive-catalog/).

## How to use this file

1. Download this file: on its GitHub page, click the download button at the top right of the file ("Download raw file"). Put it in a new, empty folder.
2. Open that folder in a coding AI that can write files and run commands, such as Claude Code.
3. Paste one of these:

**Desktop**

> Read PROMPT.md. Build the desktop app in Part 2, following every rule in Part 1. Work one stage at a time. After each stage run its check, show me the result, and fix it before moving on. Ask me for the app's name first. Tell me exactly what to click whenever macOS needs my permission. Never write to, rename or delete anything on my drives.

**Phone**

> Read PROMPT.md. Build the phone app in Part 3, following every rule in Part 1. First ask me where my catalog comes from: the desktop app I built, and which folder it is in, or a file exported from the free web tool. Work one stage at a time. After each stage run its check, show me the result, and fix it before moving on. Get everything working on this computer with made-up drives first. Ask me before you create any online account or service, before you put anything online, and before you upload my real catalog.

**Web tool:** paste the prompt in Part 4.

Building both apps? Use a separate folder for each, with a copy of this file in both.

These are real apps, not one-page toys. Expect to go through them in stages, and to test with your own drives.

**Keep your catalog private.** Folder names give away clients and projects. Never put your catalog, passwords or keys in a public GitHub repo or on a public web page.

---

# Part 1: Rules for both apps

These are the decisions that make the tool good. Do not swap them for your own defaults.

## 1.1 What it must never do

- Never change, move, rename or delete anything on a drive. Reading only.
- Never stop a drive from ejecting.
- Never throw away a good list because a drive was unplugged, a scan failed or a file went missing. A drive only leaves the catalog when the user says so.
- Never show something as current when it is not. Every drive says how fresh its list is.
- Never collect usage data. Never send the catalog anywhere except the places the user sets up: their own synced folder (2.8) and their own private phone copy (Part 3).

## 1.2 Search finds projects first

This is the most important rule. A library has hundreds of thousands of files, and searching "wedding" through all of them gives thousands of useless rows. People look for a **project**.

- There are two levels, shown as one switch: **Folders** and **Files**. It always opens on **Folders**.
- **Folders** returns only folders in the first **3 levels** of a drive (a folder at the top of the drive is level 1) whose **own name** contains at least one of the typed words. That finds projects and leaves out camera, card and proxy folders. Make the depth a setting, from 1 to 10.
- **Files** returns every file and folder that matches. It is for clip numbers and exact names.
- Every typed word must be found somewhere in the item's name, its path or its drive's name. So `ssd 12 smith` finds the Smith project on SSD 12.
- Words match anywhere inside a name, not only at the start.
- Ignore capitals and accents: `amelie` finds `Amélie`. Fold both sides the same way: Unicode NFC, then remove accents, full-width forms to normal, then lowercase. Keep the original name for display and for opening the file.
- Split the query on spaces and `/`. Drop repeated words. Treat all other punctuation as plain text.
- Leave out proxies (see 1.3). Only the Proxies checkbox when browsing brings them back. Leave out drives marked erased or retired.

**Order of results**

1. Folders whose own name contains at least one of the words, shallowest first
2. Files whose own name contains at least one of the words
3. Items that match only through their path or drive name

Inside each group, newest first. If still tied, by path, then by drive name. Show 200, then a "Show all" link that stops at 5,000, so a common word cannot freeze the screen.

On **Files**, put the three groups under small headings ("Folders", "Files", "In matching folders") and start each row with a short type label such as `DIR` or `MOV`. On **Folders**, show neither.

**Each result is one line:** the name, the short drive name, and a mark. A solid dot means plugged in now. A ring means not. In the desktop search, a drive plugged into your other Mac gets a ring and the words "on Mac mini", because you cannot open it from here. If several results share a name, such as "Footage" in every project, add the parent folder in lighter text. Only the selected row opens up to show its folder, how fresh it is, its size and date, other copies, and the action button.

**Nothing found:** one line, plus a "Search files" link when the user is on Folders.

**Results open after a pause.** Start with just the search bar. Show results half a second after the last key, or right away on Return. After that, update them about 80 ms after each key. Ignore an answer that arrives after a newer search has started.

## 1.3 What goes in the catalog

For every file and folder: name, path from the top of the drive, whether it is a folder, size, and date changed. **Never the contents.**

The name rules in this table ignore capitals.

| Rule | Names |
|---|---|
| **Skip completely** | Anything starting with `.`, `Icon\r`, `#recycle`, `#snapshot`, `@eaDir`, `$RECYCLE.BIN`, `System Volume Information`, `lost+found`, `Thumbs.db`, `desktop.ini` |
| **Skip these cache folders and what is in them** | `CacheClip`, `Resolve Disk Cache`, `Resolve Render Cache`, `Render Cache`, `.gallery` |
| **Keep, but mark as proxy** | Folders called `Proxy`, `Proxies`, `ProxyMedia`, `Proxy Media`, `OptimizedMedia`, `Optimized Media`, and everything in them. Files ending `.lrf`, `.thm`, `.sidecar` or `_P.MXF` |
| **Keep as one item, do not look inside** | Folders with one of these extensions, dot included: `.app`, `.fcpbundle`, `.fcpxmld`, `.photoslibrary`, `.imovielibrary`, `.tvlibrary`, `.musiclibrary`, `.logicx`, `.band`, `.bundle`, `.framework`, `.plugin`, `.kext`, `.key`, `.pages`, `.numbers`, `.rtfd`, `.lrlibrary`, `.lrdata`, `.cosessiondb`. So `Edit.fcpbundle` counts, and a folder called `Wedding Band` or `Landing Pages` is a normal folder |

**Which drives to list:** every external drive and every mounted network share. Leave out the startup disk, other internal disks, disk images, Time Machine disks, system volumes and **camera cards**.

A drive looks like a camera card when one of these is true. Test local drives only, never network shares. Match these names exactly as written, in capitals, because that is how cameras write them. A folder called `Private` or `Contents` is just a folder.

- Its name is one letter and three digits (`A001`), or a stock name such as `NO NAME`, `Untitled`, `EOS_DIGITAL`
- Its top level has `DCIM`, `PRIVATE`, `CLIP`, `XDROOT`, `CONTENTS`, `AVCHD` or `BPAV`
- It has fewer than 20 visible items at the top level, with loose camera originals among them (`.braw`, `.r3d`, `.ari`, `.mxf`, `.crm`, `.rdm`)

Let the user list name beginnings that are always their own drives, such as a studio tag, and never treat those as cards. Show every skipped drive with the reason and an "Index it anyway" choice, so a miss is never silent.

## 1.4 Which drive is which

- Know a drive by its **volume UUID**, never by its name or mount folder. Two drives can both be called "SSD 4", and a mount folder can turn into "SSD 4 1".
- Some FAT and exFAT drives report no UUID, all zeros, or `A97C9EAF-E18F-3BE3-80CD-8A8C6FB6E8E7`, which many drives share. For those, use a hash of format, name, capacity and creation date.
- Know a network share by server and share name, so it is one entry however it was mounted.
- When two drives have the same name, show the size: `SSD 4 · 1 TB` and `SSD 4 · 4 TB`.
- Shorten drive names in result rows when that is not confusing: drop a studio tag that every drive starts with.
- Each drive has a status: **active**, **with client**, **erased** or **retired**. Erased and retired drives stay out of search but can be shown and brought back.

## 1.5 How fresh it is, in words

Show this with a mark and plain words, never with color alone.

| Mark | Meaning | Example |
|---|---|---|
| Solid dot | Plugged in now | plugged in |
| Heavy ring | Scanned in the last 30 days | 2 h ago |
| Thin ring | Scanned longer ago | 14 mo ago |
| Dashed ring | Only known from an imported list, never scanned | imported list, Aug 2025 |

When a drive is not connected, say which one to get: `SSD 4 · unplugged · seen Nov 21, MacBook`.

A **Drives to check** group lists drives on the shelf that were never scanned, or not in 6 months. Leave out network shares, and drives that are plugged in, with a client, erased or retired. A "Clear" button takes them off the list until they have been scanned again and gone another 6 months without a scan.

## 1.6 Numbers

- Free space first, then size: `240 GB free · 2 TB`.
- Use decimal units (1 TB = 1,000,000,000,000 bytes). From 1,000 GB up, show TB with at most one decimal: `8.7 TB`, but `2 TB`, not `2.0 TB`. Under 10 GB, show one decimal: `4.2 GB`.
- **Round free space down, never up.** Show the drive's size the way the box does, so 999.8 GB reads `1 TB`.
- If free space is not known, say `2 TB · free unknown`. Do not guess.

## 1.7 Copies

For **files only**, the same name and the same size on another drive is a likely copy: "also on SSD 6". The same name with a different size is "same name, different size". Leave out erased and retired drives. Do not do this for folders, because every project has a "Footage". Never call a match a verified backup, because only the name and size were compared.

## 1.8 Look

- Warm paper background, near-black ink, and **one** accent color that is used only on things you act on. Everything else is ink. No shadows.
- One huge thing on each screen: the typed words in search, the drive's name when browsing. Everything else is small, with no middle sizes except the result rows, which must stay easy to scan.
- A clean sans for words. A monospaced font for small labels, sizes and dates.
- Short words. `Locate`, not `Where is this drive?`
- Both apps use the same words, order and defaults. The phone is the desktop app in your pocket, not a new design.

---

# Part 2: The desktop app

A native Mac menu bar app that keeps the catalog up to date by itself. These rules are written for macOS 15 or later. For Windows, see 2.10.

**You need:** a Mac, Apple's free Command Line Tools (`xcode-select --install`), and a drive to test with. No paid developer account is needed for your own Macs. To share the finished app without a security warning, you need Apple's paid signing and notarization.

On newer versions of macOS, the Command Line Tools alone may not build SwiftUI. If the build says `SwiftUIMacros` was not found, install the free Xcode from the App Store and build with it. Do not use `#Preview` or `@Entry`, which need Xcode.

## 2.1 The pieces

| Piece | Job |
|---|---|
| **Agent** | One background app that starts at login. Watches drives, scans, keeps the index, draws the menu bar icon |
| **Search panel** | Opens over anything with a keyboard shortcut |
| **Browse window** | Every drive and folder, like Finder, even when unplugged |
| **Command-line tool** | `find`, `drives`, `status`, `doctor`, `scan`. Lets your AI check and fix things. It reads the index and asks the agent to do everything else |

Use Swift with SwiftUI and AppKit, built with Swift Package Manager. Use the SQLite that comes with macOS. Put scanning, rules, search and formatting in a separate library that has no interface, so it can be tested. Keep all data in `~/Library/Application Support/<App>/` and logs in `~/Library/Logs/<App>/`.

## 2.2 Watching drives

- List mounts with `getfsstat(MNT_NOWAIT)`, which does not hang on a dead network share.
- Hear about changes from DiskArbitration and `NSWorkspace`, with a slow safety check every 60 seconds.
- **Plug in:** decide whether to index it (1.3), work out which drive it is (1.4), then scan.
- **While plugged in:** use FSEvents on local drives and list again only the folders that changed, 2 to 5 seconds after the last change, and at least every 30 seconds during a long copy. When a listing shows a folder that is new or has a new date, scan everything inside it, because moving a folder reports only its parent. If FSEvents says it lost track, scan the whole drive again. Drop events from skipped and cache folders first, or editing will trigger scans all day.
- **Network shares:** FSEvents does not report changes made by other computers. Ask the user which server is their own NAS. Scan each of its shares about once an hour from 8 am to midnight and once at 3 am, so its disks can sleep. Scan any other server, such as a client's, only once each time it is connected, with 2 threads. If you have more than one Mac, only one of them scans the NAS. Another Mac steps in only when that one has been quiet for 6 hours, or a share has not been checked for 24 hours.
- Do not read drives on a timer for any other reason, so they can sleep.

## 2.3 Scanning

- Walk folders with `getattrlistbulk`, which returns names, sizes and dates in one call. Open folders with `O_EVTONLY` and never follow links, so a scan does not hold the drive.
- Run at background disk priority. Use 2 threads for a local disk, and about 16 for your own NAS.
- **Eject:** answer DiskArbitration's unmount approval right away and cancel the scan. Finder must never say the drive is in use.
- **A scan counts only if it finished.** It must reach the end with the drive still connected. If it stopped early, keep the last good list and try again after 1 minute, 5 minutes, 30 minutes, then every 3 hours.
- **Folders that cannot be read:** if a top-level folder, or more than 1% of all folders, gives a read error, keep the last good list and scan again a minute later. After 3 such tries with the drive still connected, accept the list, because those folders are damaged. Do not count folders inside the drive that simply refuse permission.
- **A list that shrank by more than 30%** is checked again 2 minutes later before it replaces the old one.
- Update only the rows that changed.
- **Erased drives:** record the device's serial number, model and full size too. Mark the old entry erased, and offer "Bring back", only when all of these are true: serial, model and full size are the same, the volume UUID is new, and the old volume is no longer on the device, mounted or not. Never use the serial of a card reader, or a placeholder such as `000000000000`, because many cases and docks share those. Wait 10 seconds first, because a second partition may still be mounting.

## 2.4 The index

One local SQLite file in WAL mode. Write through one connection and read through another, so search keeps working during a scan. It is only a cache: also save each drive's last good list as its own compressed file, so the index can be deleted and rebuilt.

```sql
CREATE TABLE drives(
  id INTEGER PRIMARY KEY, key TEXT NOT NULL UNIQUE,   -- uuid:... , fs:... or nas:...
  volume_name TEXT NOT NULL, display_name TEXT NOT NULL, folded_name TEXT NOT NULL,
  kind TEXT NOT NULL,                                 -- external | nas
  status TEXT NOT NULL DEFAULT 'active',              -- active | withClient | erased | retired
  model TEXT, serial TEXT, capacity INTEGER, free_bytes INTEGER,
  last_seen INTEGER, last_seen_on TEXT, last_scanned INTEGER, imported_at INTEGER,
  connected_to TEXT                                   -- the computer it is plugged into now, or NULL
);
CREATE TABLE meta(key TEXT PRIMARY KEY, value TEXT);  -- depth, last_ok
CREATE TABLE entries(
  id INTEGER PRIMARY KEY, drive_id INTEGER NOT NULL REFERENCES drives(id),
  path TEXT NOT NULL, name TEXT NOT NULL, parent TEXT NOT NULL,   -- exactly as read from the disk
  depth INTEGER NOT NULL,                                         -- 1 = top of the drive
  is_dir INTEGER NOT NULL, size INTEGER NOT NULL, mtime INTEGER NOT NULL,
  flags INTEGER NOT NULL DEFAULT 0,                               -- 1 proxy, 2 package
  fname TEXT NOT NULL, fpath TEXT NOT NULL                        -- folded, for search only
);
CREATE INDEX entries_drive  ON entries(drive_id);
CREATE INDEX entries_parent ON entries(drive_id, parent);
CREATE INDEX entries_name   ON entries(fname, size);
CREATE VIRTUAL TABLE entries_fts USING fts5(
  fpath, content='entries', content_rowid='id', tokenize='trigram case_sensitive 1'
);
```

- The agent sets `connected_to` when a drive comes or goes, and sets `last_ok` to the time at every 60-second check. The phone export needs both.
- Keep `entries_fts` in step with `entries` in the same transaction.
- The **trigram** tokenizer is what lets words match in the middle of a name. It needs 3 letters or more, so use `instr()` for shorter words.
- A word may also match the drive's name. Work out which drives match each word first, then allow "in the path **or** on one of those drives".
- Put each word in quotes in the FTS query, with any quote marks inside it doubled, so punctuation is plain text. Use bound values for everything the user types.
- Aim for under 100 ms on 200,000 rows.

## 2.5 Search panel

- A global shortcut, Command-Shift-Space by default, that can be changed. Register it with Carbon `RegisterEventHotKey`, which needs no permission. Warn if registering fails. macOS lets two apps share a shortcut without an error, so also offer a "press your shortcut now" test, and make it easy to choose another.
- A floating panel that opens over full-screen apps and does not take over the app you are in. Escape or a click outside closes it.
- It opens as the search bar alone, on Folders, with the last search selected. It grows downward when results open. The top edge never moves.
- Keys: Up and Down to move, **Tab** to switch Folders and Files, **Command-C** to copy the path, **Command-B** to open it in the browse window.
- **Return** on a result shows it in Finder when the drive is connected. When it is not, it shows which drive to get and where it was last seen. If results opened by themselves less than half a second ago, Return only keeps them open, because the user has not read them yet.
- Check that a file still exists off the main thread, so a sleeping network drive cannot freeze the panel.

## 2.6 Browse window

- Left: every drive, in the first group that fits: Plugged in, On the other Mac, Network, With client, Drives to check, On the shelf. Erased and retired are behind a checkbox. Each drive shows its name large, its mark, its free space and size, and a thin bar for how full it is.
- Right: that drive's folders and files, even when it is unplugged. Folders first, sorted by name, size or date. Folders show their total size and item count. Proxies are hidden behind a checkbox.
- Its search has the same Folders and Files switch, plus **This drive** and **All drives**.
- Right-click a drive: With client, Retire, Bring back, Rescan, Forget. Forget asks first and says that nothing on the drive changes. A forgotten drive is listed again the next time it is plugged in.
- The app shows in the Dock only while this window is open. Closing the window, or quitting from the Dock, leaves the agent running. A logout, restart or shutdown must still quit it at once.

## 2.7 Menu bar, startup and permissions

- The menu lists connected drives with plain states: "up to date, 781 items", "indexing", "skipped: camera card". Add pause for an hour, open logs, and quit. Put a badge on the icon only when something needs the user.
- Start at login with a LaunchAgent: `RunAtLoad` on, `KeepAlive` with `SuccessfulExit` false so a normal quit stays quit, and `LimitLoadToSessionType` set to `Aqua`. Allow only one running copy.
- Set `LSUIElement` in Info.plist so there is no Dock icon. Add `NSRemovableVolumesUsageDescription` and `NSNetworkVolumesUsageDescription` with a plain reason.
- **Sign every build with the same identity.** macOS ties drive access to the signature, so an unsigned or newly signed build asks for permission again every time. Create one self-signed code signing certificate on each Mac and reuse it. Never copy its key anywhere.
- Ask only for removable volumes, network volumes, and the sync folder if you use one. Test each by really reading a drive. When one is off, name the exact switch in System Settings. Use Full Disk Access only if those are not enough.
- Include `install.sh`, which can be run again to update, and `uninstall.sh`.

## 2.8 Two Macs (optional, do it last)

- Share through a folder that already syncs, such as iCloud Drive. **Never put the live SQLite file in it.** That corrupts it.
- Write one compressed file per drive **per Mac**, so no two Macs ever write the same file. Give each file a header, an item count and a checksum. Ignore a file that fails the check.
- Write to a temporary file, then rename. Publish only when something changed, at most every 10 minutes for each drive while it is plugged in, and right away when it is unplugged or the app quits.
- For each drive, use the newest complete list from either Mac. A file that disappears removes nothing. Only "Forget" does, and it writes its own marker file so the other Mac hears about it.
- Each Mac also writes a small "I am here" file every 10 minutes, and soon after a drive comes or goes, that says what is plugged in. Ignore one that is more than 20 minutes old.
- For iCloud Drive, add `NSFileProviderDomainUsageDescription` to Info.plist with a plain reason.

## 2.9 Build order and checks

Use a throwaway folder or a small disk image for tests, never a real drive, until stage 3. Add a test setting that moves all the app's data into a temporary folder. In that mode the app sees only disk images mounted inside that folder, ignores every other drive, and adds no menu bar icon or shortcut. In normal use, disk images stay left out (1.3).

| Stage | Build | It is done when |
|---|---|---|
| 1 | Rules, folding, scanner, index, search and the command-line tool | On a made-up library, every rule in 1.2 and 1.3 has a passing test, and search takes under 100 ms on 200,000 rows |
| 2 | The agent: drive watching, scanning, eject, live changes | With a test disk image: it is indexed after mounting, a new file is found within a minute, it ejects in under 2 seconds in the middle of a scan, and it can still be searched after |
| 3 | App bundle, signing, install, login start, permissions | It survives a logout, and a rebuild does not ask for permission again. Now try a real drive |
| 4 | Search panel | Every line of 1.2 and 2.5 works by keyboard alone |
| 5 | Browse window and menu | You can browse an unplugged drive, and every skipped drive shows a reason |
| 6 | Two Macs, if wanted | A drive scanned on one Mac is found on the other, and turning off Wi-Fi breaks nothing |
| 7 | The phone export in Part 3 | Its own check passes |

The Command Line Tools do not include XCTest. Without Xcode, use Swift Testing and point `swift test` at `/Library/Developer/CommandLineTools/Library/Developer/Frameworks`, or make the tests a small command-line program that stops with an error when a check fails.

## 2.10 On Windows

The rules in Part 1 stay the same. These replacements are a starting point and have not been built by us: a tray icon (Tauri, or .NET with WPF), `WM_DEVICECHANGE` for drives arriving and leaving, the volume GUID from `GetVolumeNameForVolumeMountPoint` for identity (it is not the same ID a Mac sees), `ReadDirectoryChangesW` for live changes (it holds the drive open, so let go when Windows sends `DBT_DEVICEQUERYREMOVE`, or the drive will not eject), `RegisterHotKey` for the shortcut, and Task Scheduler to start at login. The SQLite index and the phone export need no changes.

---

# Part 3: The phone app

Your whole catalog on your phone, for when you are on set, at a client's, or on a plane. It holds names, sizes and dates, plus any notes you typed in the web tool. It never holds the files themselves, so it cannot open them, and it never connects to your drives or your computer.

It is a web app you add to your home screen, so it works on iPhone and Android and needs no app store.

**You need:** a phone, a catalog (from the desktop app, or exported from the free web tool), a computer that is on when the catalog updates, and your own Cloudflare account. You need your own domain only if you want sign-in codes by email.

## 3.1 How it fits together

```
Your computer                    Online (private)              Your phone
catalog -> export -> upload ---> storage behind sign-in ---> saved copy, searched on the phone
           every 15 minutes      nobody else can read it     works with no signal
```

These rules use Cloudflare: a Worker for the site and sign-in, R2 for the catalog files, and D1 for sign-in codes. Another host works if it can keep files private behind a sign-in. **A plain static host such as GitHub Pages cannot, so do not use one for this.** One person's catalog fits inside Cloudflare's free limits, but R2 asks for a payment method before you can turn it on. Check the current limits before you start.

## 3.2 The export

A small script on the computer reads the catalog, **read only**, and writes one file per drive plus one `manifest.json`. Leave out drives the user removed with Forget (2.6). Include erased and retired drives with their status.

**`manifest.json`**

```json
{ "v": 1, "depth": 3, "generatedAt": 1767200000, "from": "MacBook",
  "drives": [ {
    "k": "uuid:1B2C...", "name": "Studio SSD 12", "match": "studio ssd 12", "vol": "Studio SSD 12",
    "kind": "external", "status": "active", "model": "Samsung T7",
    "cap": 2000000000000, "free": 240000000000,
    "at": "MacBook", "checked": 1767199000, "imported": null,
    "seen": 1767199000, "seenOn": "MacBook",
    "items": 812, "h": "9f2c...", "bytes": 9120
  } ] }
```

- Times are whole seconds since 1970. Sizes are bytes. Use `null` when something is not known.
- `k` is the drive's permanent key. `match` is its name folded for search. `vol` is the volume name used in paths. `depth` is the Folders setting from 1.2.
- `at` is the computer it is plugged into right now, or `null`. `checked` is the last complete scan. `imported` is the date of a list that was never scanned.
- `generatedAt` is when the catalog was last known to be right, not when the script ran. If the desktop app stops, the phone must show that the list is getting old.

**One file per drive:** `shards/<h>.gz`, gzipped JSON made of five lists of the same length. Row `i` of every list describes the same item.

```json
{ "v": 1,
  "n": ["Smith Wedding", "Exports", "Footage", "A001.mov"],
  "p": [0, 1, 2, 1],
  "f": [1, 1, 1, 0],
  "s": [0, 0, 0, 734003200],
  "m": [1766000000, 900, -900, 500] }
```

- Sort rows by path, compared one folder name at a time, so a parent always comes before what is in it.
- `n` is the name. Paths are not stored, because the parent gives them.
- `p` is how many rows back the parent is. `0` means the top of the drive.
- `f` adds up: 1 folder, 2 proxy, 4 package, 8 a folder that was not in the list and was added only so a child has a parent.
- `s` is the size: 0 for folders.
- `m` is the date changed, stored as the difference from the row before. This makes the files far smaller.
- `h` is the first 32 characters of the SHA-256 of the gzipped file. **An unchanged drive must give exactly the same file**, so set the gzip timestamp to 0. The phone then downloads only the drives that changed.

Counting rows from 0, row 1 is `Smith Wedding/Exports`, changed at 1766000900. Row 3 is `Smith Wedding/Footage/A001.mov`, changed at 1766000500.

As a guide, a real catalog of 43 drives and 228,000 items comes to about 2.4 MB.

**No desktop app? Use the free web tool.** Choose More, then Export catalog. The file is `{ "drives": [ ... ] }`, where each drive has `id`, `label`, `type`, `status`, `capacity`, `used`, `location`, `contents`, `notes` and maybe `files`, a list of `{ n: name, p: full path, s: bytes }`.

- `capacity` and `used` are in GB. Capacity 0 means not known, so `cap` and `free` are both `null`. Otherwise free is capacity minus used, never below 0.
- Use `web:` plus `id` as `k`. Type NAS is kind `nas`, everything else is `external`.
- Status "With client" becomes `withClient`. Everything else is `active`.
- There are no folders or dates in that list. Build the folders from the paths with flag 1, not 8, so that Folders search can find them. Use date 0 for everything, and show no date when it is 0.
- Run all the rules in 1.3 over it: skip, proxy, and packages kept as one item. Set `at` and `checked` to `null`. Set `imported` and `generatedAt` to the export file's own modified date.
- The scanned folder's own name is the drive's label. It is not part of the paths.
- Add `location`, `contents` and `notes` to the manifest under those names, and show them on the drive's page. Many of these drives have no file list, so Find must search these fields too: when every typed word is in a drive's name or these fields, show the drive itself above the folders.
- Never put these drives under Drives to check. They have no scan date.
- The web tool cannot export by itself, so skip the 15-minute schedule in 3.3. When your drives change, export again and run the upload by hand.

## 3.3 The upload

- Runs every 15 minutes on the computer: a LaunchAgent on a Mac, Task Scheduler on Windows. Only one at a time.
- Ask the server which files it has, send only what is missing, and send the **manifest last**. The phone must never be pointed at a file that is not there.
- It signs in with an **upload key** that can add files but can never read one back. Keep it in the Keychain or Credential Manager, never in a file in the project.
- **Guards:** if the catalog has less than 60% of the items it had last time, stop and say so. If a drive is suddenly missing, wait one run, and upload only if it is still missing. Add a switch to override both.
- The server checks that each file matches the hash in its name, and refuses a manifest that points to a file it does not have.
- The server keeps the files from the previous manifest for one more round, for a phone that is halfway through a download. It deletes older ones.

## 3.4 The server

| Address | Who | What |
|---|---|---|
| `GET /`, scripts, styles, icons | Anyone | The empty app. It contains no catalog data |
| `POST /api/auth/verify`, `POST /api/auth/out` | Same site only | Sign in and out |
| `POST /api/auth/start` | Same site only | Ask for a code, if you use email |
| `GET /api/manifest`, `GET /api/shard/<hash>` | Signed-in phone | The catalog |
| `GET /api/up/have`, `PUT /api/up/shard/<hash>`, `PUT /api/up/manifest` | Upload key | The computer's uploads |
| `PUT /api/up/pair` | Pairing key only | A new sign-in code, if you use codes from your computer |

- Everything under `/api/` that returns catalog data answers **401** without a valid session. Set `run_worker_first` for static files so the Worker sees every request. Keep the storage bucket private.
- Send `Cache-Control: no-store` on every `/api/` answer, and `no-transform` as well on the drive files, which stay gzipped until the phone opens them.
- Send a strict Content-Security-Policy (`default-src 'none'`, then only `'self'` for scripts, workers, styles, fonts, images, connections and the manifest), plus `nosniff`, no framing, `no-referrer` and `noindex`.
- Never log names, codes or keys.

**Signing in.** Use an 8-digit code that works once. Pick how the code reaches you:

- **Code from your computer.** Needs no domain and no email. A command on the computer makes the code, shows it, and sends it to the server through `PUT /api/up/pair`. Use a **separate pairing key** for this, because it can let a phone in. You need to be at the computer to sign in.
- **Code by email.** Needs your own domain, on Cloudflare and set up for sending mail. On the free plan, each address that gets a code must first be verified in your Cloudflare account. Only addresses on your list get an email. Everyone else gets the same answer and no email. Allow one code every 30 seconds and 6 in 15 minutes.

Rules for both:

- Make the code with a secure random source, without favoring any digits. Store only an HMAC of it, never the code.
- It lasts 10 minutes and allows 5 tries. Count the try **before** checking the code, in a single database statement, so guesses sent at the same moment cannot share a try. Compare in constant time. A used code is gone.
- After signing in, set a signed cookie: `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`, no `Domain`, name starting `__Host-`, good for 90 days and renewed after a week of use. With codes by email, check on every request that the address is still on your list.
- Refuse a `POST` whose `Origin` is not your own site.
- Changing the signing secret signs out every phone. That is what to do for a lost phone. The lost one erases its copy the next time the app opens online. Write these steps in the README.

## 3.5 On the phone

- **It opens from the saved copy first**, then checks for a newer one in the background. It must never wait for a weak signal. Check again when the user comes back to the app and the catalog is more than 10 minutes old, and when the signal returns.
- Search runs on the phone, in a Web Worker, so typing never stutters. The search words are never sent anywhere.
- Save the drive files in IndexedDB still gzipped, and unpack them into memory with `DecompressionStream`. Save new files and the new manifest in **one transaction**, so a dropped download leaves the old catalog whole.
- Download only files with a new hash, about 6 at a time.
- Signing out erases the saved catalog. With no signal, erase it anyway, remember that the sign-out is unfinished, and call `/api/auth/out` before anything else at the next connection.
- A **401** from the server erases the saved catalog too. A download that is still running must not bring it back.
- A service worker saves the app itself, meaning only the listed app files and nothing from `/api/`. Give its cache a version number. **Raise that number on every change**, delete old caches when the new one takes over, and reload open windows, or phones will keep showing the old version.
- **Add it to the home screen first, then open it from the icon and sign in there.** On iPhone, the home screen app keeps its own storage and never gets a catalog saved in Safari. Show this step on the sign-in screen when the app is open in a normal browser tab.
- Call `navigator.storage.persist()` each time the app opens signed in.
- Put names on the page as text, never as HTML. A folder name can contain anything.

**Fast search.** Load each drive into arrays, with names folded once. For every row, work out which words are in its own name as bits. Then `found = own | found[parent]`. Parents come first, so one pass is enough and you never build a path. This is safe because words are split on `/`, so a word can never span two folders.

```js
for (let i = 0; i < count; i++) {
  let own = 0;
  for (let w = 0; w < words.length; w++) if (folded[i].includes(words[w])) own |= 1 << w;   // 30 words at most
  found[i] = own | (parent[i] < 0 ? 0 : found[parent[i]]);
  if ((found[i] | foundInDriveName) !== allWords) continue;
  // then apply the Folders or Files rules and the order from 1.2
}
```

Skip rows with flag 8 in results. Keep only the best few hundred while searching, and count the rest.

## 3.6 The screens

Same words, order and defaults as Part 1. Two tabs at the bottom: **Find** and **Drives**.

- **Find:** one big search field that says "Find a folder", with the Folders and Files switch under it. The first result is selected and open. Tapping a row selects it. A selected folder has **Open**, and a selected file has **Show in folder**. Both have **Copy path**.
- **Drives:** each drive goes in the first group that fits: network, on a computer now, with client, drives to check, on the shelf. Erased and retired are behind a switch. Each shows its name, mark, free space and size, and a thin bar.
- **One drive:** its name huge, then free space, item count and when it was checked. Under that a "Search this drive" button and its folders. Inside a folder: the path as links, sort by name, size or date, and a Proxies switch when there are any.
- Searching inside a drive adds a **This drive** and **All drives** switch.
- Show "Updated 12 min ago" on the Drives tab. If the catalog is more than **2 hours** old, stop showing any drive as plugged in, because nobody knows any more.
- The phone's own back button and gesture work everywhere, and going back returns to the same place in the list.
- Make every button at least 44 px tall. Use 16 px text or larger in fields, or iPhones zoom in. Respect the notch and the home bar (`viewport-fit=cover` and the safe-area insets). Nothing scrolls sideways at 320 px.
- Long file names lose their **middle**, not their end, because the version number is at the end. Folder names wrap.
- It does not rescan, retire or forget drives. Those stay on the computer.

## 3.7 Build order and checks

| Stage | Build | It is done when |
|---|---|---|
| 1 | A made-up catalog of 5 drives, the export and the search | The same searches give the same results in the same order as the desktop app, or as the rules in 1.2 if you do not have it. Running the export twice gives identical files |
| 2 | The server, running only on this computer | Every catalog address answers 401 when signed out. The upload key cannot read. A code fails after 5 wrong tries, after 10 minutes and after it has been used. Someone else's `Origin` is refused |
| 3 | The phone screens | They work at 320 and 390 px wide in both Chrome and Safari's engine, for example with Playwright. Run the local server on https with a test certificate for Safari's engine, because it drops `Secure` cookies on plain http. Never weaken the cookie to make a test pass |
| 4 | Offline and updates | With the network off, the app opens and searches. A dropped download keeps the old catalog. Signing out leaves nothing in IndexedDB. A new version replaces the old one without signing out |
| 5 | Going online, only after the user says yes | Check the live address signed out first: the app loads and the catalog answers 401. Then upload the real catalog, add the app to the phone's home screen, and sign in there |
| 6 | The upload every 15 minutes | Add a file to a drive. After the next scan and upload, it is found on the phone. With the web tool, add a drive, export, upload by hand, and find it |

Then try the real thing: airplane mode on, open it from the home screen, and find a project.

---

# Part 4: The web tool

The one-page version in this repo, for remixing.

> Build a single self-contained `index.html` **drive catalog**: no frameworks, no build step, works offline, plain HTML, CSS and JavaScript. It logs storage so a filmmaker can find footage without plugging in.
>
> **Data:** a list of drives, each `{ id, label, type, status, capacity, used, location, contents, notes, files?, indexed? }`. Types: SSD, HDD, CFexpress, SD card, RAID, NAS, LTO. Statuses: On hand, With client, Archived, Off-site. Sizes in GB. Store it in `localStorage`.
>
> **Screens:** a landing with "Open the catalog" and "Load sample data" (about 7 realistic drives). Then four tiles (drives, total capacity, free space, with a client), a toolbar (**Add drive**, **Scan a folder**, and a **More** menu with Sort A to Z, Sort by fullest, Export, Import, Print, Reset), status filters, a search box, and a grid of drive cards. Each card has a label, a type, a status you tap to change, used and capacity with a bar (red at 90% or more), and Where, On it and Note fields. Everything is edited in place.
>
> **Folder scan (Chrome and Edge on a computer):** use `window.showDirectoryPicker()`, walk the folder, and collect `{ n: name, p: path, s: size }` for up to 15,000 files, all in the browser with nothing uploaded. Save the list on a new drive. Add a **Folders / Files / All** switch by the search box: Folders matches only folder paths, Files matches only filenames, All matches both plus the drive's own fields.
>
> **Behavior:** totals update as you type. Two open tabs never overwrite each other: save a time and a tab id with every change, and take the newer one. Reset clears every tab. Export and import use JSON, and a bad file changes nothing. Printing hides the controls.
>
> **Look:** warm paper background, near-black ink, one accent color, an italic serif title, a system sans for the rest, no shadows.

---

These rules describe how to build your own version from scratch. Free to use, change and share under the [MIT License](LICENSE).

Built with Claude by [MV2 Productions](https://mv2prod.co).
