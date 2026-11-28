# Launcher — project context for Claude

Static single-page "My Apps" launcher. One bookmark on the phone home screen → tiles for every PWA the user has built (notes, workout, etc.). Source on HGFS via symlink: `~/projects/launcher/`.

## Files
- `index.html` — the entire app. The `const APPS = [ ... ]` array near the top defines every tile.
- `sw.js` — minimal service worker for offline.
- `manifest.json` — PWA manifest.
- `icon.svg` — app icon.

## Adding / editing an app tile
Edit `APPS` in `index.html`. Each entry:
```js
{ name, icon, desc, url, status: 'live' | 'wip' | 'soon', tint, retired? }
```
- `live` → clickable, opens `url`
- `wip` / `soon` → shown but disabled
- No build step.

## Mac Studio tiles (generated, do not hand-edit)
The block between `// @@MAC-STUDIO-START@@` and `// @@MAC-STUDIO-END@@` at the top of `APPS` is
written by `~/scripts/launcher-mac-sync.sh` (user timer `launcher-mac-sync.timer`, every 10 min) from the
Mac Studio's `~/Development/HOME/launcher-apps.json`. To change a Mac tile, change that JSON on the Mac.
The sync commits `index.html` itself and deploys only when the live site equals this repo outside its
block; it refuses while `index.html` has uncommitted edits. Log: `~/.local/state/launcher-mac-sync/sync.log`.
Feedback for the Mac: `~/Development/HOME/launcher-apps.status.txt` on the Mac.

## Tabs: Active / Retired
Two views, switched by the top segmented control (the sort seg below it applies
within whichever view is showing).

**To retire an app, add `retired: true` to its entry** — that is the only change
needed. It leaves the Active grid, appears under Retired (greyed out, RETIRED
chip, still openable if the URL is still up) and bumps the count badge on the
tab. Un-retiring is just removing the flag; nothing is ever deleted.

Retired tiles are deliberately **not pinnable** — the pin badge and the status
chip share the same top-left slot, so rendering both would overlap. Pins only
drive the Active "Top" order, which is why retired tiles skip the pin button and
the long-press/right-click handler.

The view is **not persisted**: the launcher always opens on Active, so the
graveyard is never what you land on. The sort choice *is* persisted, as before.

## Deploy
Cloudflare Pages project `launcher` (https://launcher-79q.pages.dev/). **Never deploy this folder (`.`)**:
Pages ignores `.assetsignore` and would publish `info.md`, `CLAUDE.md` and `.factory/` (it did until
2026-11-28). Deploy a clean copy of the public files only, from this folder:
```bash
P=$(mktemp -d /tmp/launcher-pub.XXXXXX) && cp -r --parents index.html sw.js manifest.json icon.svg cosmic-hud.css cosmic-hud.js _headers fonts "$P/" && cd "$P" && CLOUDFLARE_ACCOUNT_ID=b56c54a445fb611a390dc0b86a8122a2 ~/scripts/with-secret.sh cloudflare-token --as CLOUDFLARE_API_TOKEN -- "/home/saucedah/projects/31 launcher/node_modules/.bin/wrangler" pages deploy . --project-name launcher --branch main --commit-dirty=true
```
A new public file (image, script) must be added to that list and to `PUBLIC` in `~/scripts/launcher-mac-sync.sh`.

## Constraints
- Single-file PWA, no frameworks.
- Don't add a backend; the launcher is intentionally just a static page.
