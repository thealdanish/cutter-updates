# Cutter — Update Channel

This public repository is the update channel for the **Cutter** Premiere Pro extension.
The extension checks the file below every time its panel opens:

- **`version.json`** — the latest version number, release notes, and the download link.
- **Releases** — each release holds one file, `panel-update.zip`, which the panel downloads and installs itself.

The extension's source code is **not** here. It stays in the private `Cutter` repository.

---

## How to push an update to everyone

Whenever you change the panel (name, buttons, features, bug fixes) and want all users to get it,
do these two things. It takes about two minutes and no one needs to re-download the installer.

### Step 1 — Get the new `panel-update.zip`
Open the private **Cutter** repo → **Actions** → run **Build ZXP and Installers**.
When it finishes, download the **cutter-win-x64** artifact. Inside it is `panel-update.zip`.
(Or, on your own PC, run `build\make-update-zip.bat` to make it.)

### Step 2 — Publish it here
1. In **this** repo, click **Releases → Draft a new release**.
2. Set the tag to the new version, e.g. `v1.2.0`, and publish.
3. Drag `panel-update.zip` into the release's files and save.
4. Open **`version.json`** (pencil / edit) and change:
   - `"version"` to the new number, e.g. `"1.2.0"`
   - `"notes"` to a short line about what's new
   - leave `"url"` as it is — it always points to the newest release.
5. Commit.

Done. The next time any user opens the Cutter panel, it shows **"Update available"**.
They click **Update now**, then restart Premiere Pro. That's it.

> Always bump the version number in `version.json` **and** upload the matching `panel-update.zip`.
> If the number here is not higher than what the user has, no update shows.

---

## What auto-updates and what does not

- **Updates automatically:** everything in the panel — the interface, buttons, logic, name, fixes.
- **Does not auto-update:** the engine (Python + Whisper + FFmpeg). It is large and rarely changes.
  If you ever change the engine, users install that version once from the full installer `.exe`.
