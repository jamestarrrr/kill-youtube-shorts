# kill-youtube-shorts

A lightweight Chrome extension that **permanently removes YouTube Shorts** from every corner of the YouTube UI — no Shorts shelf, no Shorts sidebar icon, no Shorts tab on channel pages, nothing.

No account needed. No tracking. Just two files.

---

## What it hides

- **Sidebar** — Removes the Shorts entry from both the collapsed mini-sidebar and the expanded full sidebar
- - **Home feed** — Removes the entire Shorts shelf / row
  - - **Search results** — Hides Shorts video cards
    - - **Subscription feed** — Filters out Shorts from your sub feed
      - - **Channel pages** — Hides the Shorts tab
        - - **Thumbnails** — Removes the "Shorts" badge overlay
          - - **Filter chips** — Removes the "Shorts" category chip from the home feed
           
            - ---

            ## Installation

            ### Option A: Load as unpacked extension (manual, no store needed)

            1. Download or clone this repo
            2. 2. Open Chrome and go to `chrome://extensions`
               3. 3. Toggle **Developer mode** ON (top-right corner)
                  4. 4. Click **Load unpacked**
                     5. 5. Select the folder containing `manifest.json` and `kill-shorts.css`
                       
                        6. Done. Shorts will be gone on every YouTube page from now on.
                       
                        7. ### Option B: Quick install via PowerShell (Windows)
                       
                        8. Save the following as `install.ps1` and run it in an elevated PowerShell window:
                       
                        9. ```powershell
                           $ExtDir = "$env:USERPROFILE\kill-youtube-shorts"
                           New-Item -ItemType Directory -Force -Path $ExtDir | Out-Null

                           Invoke-WebRequest -Uri "https://raw.githubusercontent.com/jamestarrrr/kill-youtube-shorts/main/manifest.json" -OutFile "$ExtDir\manifest.json"
                           Invoke-WebRequest -Uri "https://raw.githubusercontent.com/jamestarrrr/kill-youtube-shorts/main/kill-shorts.css" -OutFile "$ExtDir\kill-shorts.css"

                           Write-Host "Files downloaded to $ExtDir"
                           Write-Host "Now go to chrome://extensions, enable Developer mode, click Load unpacked, and select: $ExtDir"
                           ```

                           ---

                           ## Files

                           | File | Purpose |
                           |------|---------|
                           | `manifest.json` | Chrome extension manifest (MV3) |
                           | `kill-shorts.css` | CSS rules that hide all Shorts elements |

                           ---

                           ## How it works

                           This is a Manifest V3 Chrome extension with a single content script — a CSS file injected at `document_start` on every `youtube.com` page. It uses CSS `:has()` selectors to target and hide Shorts elements before they render, so there's no flicker.

                           No JavaScript. No permissions beyond content script injection. No data collected.

                           ---

                           ## Contributing

                           PRs welcome. YouTube periodically updates its DOM structure, so if something slips through, open an issue or submit a fix to `kill-shorts.css`.

                           ---

                           ## License

                           MIT
