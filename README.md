# Drive Catalog

Catalog every hard drive, SSD and memory card: what's on it, how full it is, and where it lives on the shelf. Then search your whole library in seconds, even for drives that aren't plugged in.

**[→ Open the tool](https://mv2prod.github.io/drive-catalog/)** · Free · No sign-up · Your catalog stays on your device.

A free tool from [MV2 Productions](https://mv2prod.co). Built with Claude.

---

## Three ways to use it

| | What it is | Start here |
|---|---|---|
| **1. The web tool** | Ready now. Log your drives by hand, or scan a folder in Chrome or Edge | [Open the tool](https://mv2prod.github.io/drive-catalog/) |
| **2. The desktop app** | Build your own Mac menu bar app. It lists every drive when you plug it in and searches all of them from one shortcut | [`PROMPT.md`](PROMPT.md), Parts 1 and 2 |
| **3. The phone app** | Build your own private phone app, so you can search your drives on the go, even with no signal | [`PROMPT.md`](PROMPT.md), Parts 1 and 3 |

For 2 and 3, download [`PROMPT.md`](PROMPT.md), give it to a coding AI such as Claude Code, and paste the starter prompt at the top. It has the full rules: what to scan, what to skip, how search should work, how to keep it private, and a check for every stage. The desktop app needs a Mac. The phone app needs your own Cloudflare account, which keeps your catalog private.

Want both apps? Build the desktop app first. It makes the catalog that the phone app shows.

## What the web tool does

- **Log every drive:** label, type (SSD, HDD, CFexpress, SD, RAID, NAS, LTO), capacity and used, where it lives, status (on hand, with client, archived, off-site), what's on it, and notes.
- **Capacity at a glance:** total capacity, free space, drives out with a client, and a usage bar for each drive that turns red when it is nearly full.
- **Search everything:** drives, projects and, after a folder scan, individual filenames.
- **Scan a folder** *(Chrome or Edge on a computer)*: point it at a drive or folder and it lists the real files, up to 15,000 for each scan, **in the browser, with nothing uploaded**.
- **Import and export** your catalog as a `.json` file, to back it up or move it to another device.
- **Private:** everything is stored in your browser. No account, no server. Clearing your browser data deletes it, so export a backup now and then.

## See your drives on your phone today

No building needed. On your computer, choose **More**, then **Export catalog**. Send yourself the file, open the [tool](https://mv2prod.github.io/drive-catalog/) on your phone, tap **Open the catalog**, then **More** and **Import catalog**. Your drives and file lists are now searchable on the phone. It is a copy, so do it again when your drives change. You need a signal to open the page, which is what the phone app you can build fixes.

## What the web tool can't do

It is a **light catalog you keep by hand**. A web page can't sit in your menu bar, notice a drive being plugged in, or list hundreds of thousands of files by itself. The desktop app you can build from [`PROMPT.md`](PROMPT.md) does all of that.

## Keep your catalog private

Folder names give away clients and projects. If you build your own version, never put your catalog or your keys in a public repo or on a public page. The phone app rules in [`PROMPT.md`](PROMPT.md) keep it behind a sign-in.

## Part of a free toolkit for creatives

[Gear Packing Checklist](https://mv2prod.github.io/gear-packing-checklist/) · [Shot List Builder](https://mv2prod.github.io/shot-list-builder/) · [Call Sheet Builder](https://mv2prod.github.io/call-sheet-builder/) · [Studio Dashboard](https://mv2prod.github.io/studio-dashboard/)

## License

[MIT](LICENSE): free to use, modify and share.
