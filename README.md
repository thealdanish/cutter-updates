# Cutter — Update Channel

This public repository is the update channel for the **Cutter** Premiere Pro extension.
Every time the panel opens, it reads the two files here:

- **`version.json`** — the latest version number, release notes, and the download link.
- **`panel-update.zip`** — the small package the panel downloads and installs itself (panel files only, not the engine).

The extension's source code is **not** here. It stays in the private `Cutter` repository.

---

## How to push an update to everyone

Whenever you change the panel (name, buttons, features, bug fixes) and want all users to get it,
do these two things in **this** repository. It takes about two minutes, and no one re-downloads the installer.

### Step 1 — Get the new `panel-update.zip`
Open the private **Cutter** repo → **Actions** → run **Build ZXP and Installers**.
When it finishes, download the **cutter-win-x64** artifact. Inside it is `panel-update.zip`.
(Or, on your own PC, run `build\make-update-zip.bat`.)

### Step 2 — Replace the two files here
1. In this repo, click **`panel-update.zip` → the pencil / "Upload files"** and replace it with the new one.
2. Open **`version.json`** (pencil / edit) and change:
   - `"version"` to the new number, e.g. `"1.2.0"`
   - `"notes"` to a short line about what's new
   - leave `"url"` as it is.
3. Commit both.

Done. The next time any user opens the Cutter panel, it shows **"Update available"**.
They click **Update now**, then restart Premiere Pro. That's it.

> Always bump the version number in `version.json` **and** replace `panel-update.zip` together.
> If the number here is not higher than what the user already has, no update shows.

---

## What auto-updates and what does not

- **Updates automatically:** everything in the panel — the interface, buttons, logic, name, fixes.
- **Does not auto-update:** the engine (Python + FFmpeg). It is large and rarely changes.
  If you ever change the engine, users install that version once from the full installer `.exe`.
