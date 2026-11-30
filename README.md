# EINSTEIN Terminal — Blogger Edition

Fullscreen EINSTEIN trading terminal for Blogger pages.

## Method 1 (RECOMMENDED): Embed snippet — cannot be corrupted

Do NOT paste the big HTML file into Blogger anymore. Blogger's page editor
can silently alter long scripts/styles, which breaks icons, clicks and layout.
Instead paste this small snippet (Blogger cannot damage it):

1. Copy the full content of [`Blogger_Embed_Snippet.html`](./Blogger_Embed_Snippet.html).
2. Blogger → **Pages** → open your terminal page → switch to **HTML view**
   → delete EVERYTHING that is already in the editor → paste the snippet → **Update**.
3. Open the page: the terminal loads fullscreen from your GitHub repo via CDN.
   It always looks and behaves exactly like the real standalone tool.

Optional (better long-term): enable GitHub Pages so the terminal loads from your
own domain instead of the CDN mirror:
Repo **Settings → Pages → Source: Deploy from a branch → Branch: main → Save**,
then in the snippet replace the iframe `src` with:
`https://pubgmobileseason45-eng.github.io/Einstein/EINSTEIN_Terminal_Blogger_Page.html`

## Method 2 (advanced): Full inline paste

Only if you prefer everything inline: paste all of
[`EINSTEIN_Terminal_Blogger_Page.html`](./EINSTEIN_Terminal_Blogger_Page.html)
in **HTML view** (never Compose view, and don't switch back to Compose before saving).
If the icons or buttons ever look wrong again, the editor corrupted the code —
use Method 1 instead.

## Live (real-time) data

The terminal starts OFFLINE by design. Click **Connect API** and enter your
Capital.com API key, account identifier and API password (start with **Demo**).
If your browser blocks the direct connection (CORS), put a relay prefix in the
last field of the Connect dialog. Only verified Capital.com data is displayed.

## Files

| File | Purpose |
|---|---|
| `Blogger_Embed_Snippet.html` | Tiny snippet to paste into the Blogger page (recommended) |
| `EINSTEIN_Terminal_Blogger_Page.html` | Full terminal code (loaded by the snippet / inline paste) |
