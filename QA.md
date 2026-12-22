# Drive Catalog — QA / flaw-hunt script

You are reviewing a free, offline, single-file web tool before launch. Open it, work through every case, and report what's broken. **Goal: find flaws** — wrong capacity math, lost catalog, broken search/scan, layout breaks.

- **Live tool:** https://mv2prod.github.io/drive-catalog/
- **Source:** https://github.com/mv2prod/drive-catalog/blob/main/index.html

For each issue: **Input / steps → Expected → Actual**, plus source line if you can. Rank most-severe first; say clearly whether to **hold launch**. Test in a real browser (use Chrome/Edge so the folder scan works). Note console errors.

## How it works
Click **Load sample data**. Each card is a drive: label, type pill, status pill (tap to cycle), used/capacity bar, and Where / On it / Note (all tap-to-edit). Toolbar: **Add drive**, **Scan a folder**, **More ▾** (sort / export / import / print / reset). Search covers drive fields and — after a scan — individual filenames. Everything is in `localStorage`.

## 1 · Capacity & stat math
- **Total capacity** = sum of each drive's capacity; **Free space** = sum of (capacity − used); **With a client** = count of that status. Verify against the cards.
- Edit a capacity and a used value (try `2 TB`, `2000`, `500 GB`) — do the number parse, the % and bar, and the tiles all update? Does used clamp at capacity for the bar?
- A drive at ≥90% used should show a red bar.

## 2 · Folder scan (Chrome/Edge)
- Click **Scan a folder**, pick a folder with some files. Expected: a new card "indexed N files · X GB", nothing uploaded (check the Network tab — there should be **no upload**), and a clear status message. Try a big folder (thousands of files) — does it stay responsive and cap sensibly? In Safari/Firefox (no API), does it show a friendly "needs Chrome/Edge" message instead of failing silently?

## 3 · Search + the Folders / Files toggle
- A segmented **All / Folders / Files** control sits next to the search box (for editors who think in folders vs. filenames).
- **Files**: searching a clip/filename surfaces the drive and shows "N files: …"; a folder name should NOT match in this mode.
- **Folders**: searching a folder/project name surfaces the drive and shows "N folders: …" (the directory paths); a bare filename should NOT match in this mode.
- **All**: matches drive fields, folder paths and filenames together.
- Clear search — all drives return. Case-insensitive, partial. (Folder/file results need an indexed drive — the sample seeds a couple, or use Scan a folder.)

## 4 · Toolbar menu
- **Sort A→Z** and **Sort by fullest** reorder correctly and persist.
- **Export catalog (.json)** downloads a file; **Import** that file back (after a Reset) restores the drives. Importing junk shows a friendly error, no crash.
- **Print / Save PDF** hides the toolbar/search/filter/add/delete for a clean list.
- **Reset** (two taps) clears everything.

## 5 · Editing, add, delete
- Tap-edit each field and the type/status pills (cycle through all options); reload — persists? Add a drive (blank card, focus label). Delete a drive — stats update; reload confirms.

## 6 · Two tabs & reset
- Two tabs open; edit in A — B shouldn't silently revert it. Reset in A — B should clear too, not resurrect old data. A stale tab must not overwrite a newer catalog.

## 7 · Mobile & volume
- At 320 and 390 px: no horizontal scroll; tiles stack 2-up; cards go one column; the toolbar menu is reachable. Add ~40 drives (and one scanned folder) — anything slow or misaligned?

## 8 · Empty / junk
- Reset, then **Open the catalog** — stats read 0 with no crash; empty state guides the user. Odd capacity/used (text, negative, huge) handled gracefully.

Report everything you find.
