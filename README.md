# Personal website (GitHub Pages)

## Deploy in 5 minutes
1. On GitHub, create a **public** repo named exactly `<your-username>.github.io`.
2. Upload these files to the repo root:
   ```
   index.html
   images/profile.jpg      ← your photo (square works best)
   images/pub1.png ...     ← paper thumbnails (16:10 looks best)
   images/proj1.png ...    ← project thumbnails
   files/CV.pdf            ← your CV (or link to Google Drive instead)
   ```
3. Repo → **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
4. After ~1 minute your site is live at `https://<your-username>.github.io/`.

## Editing
Everything is in `index.html`. Search for `✏️` to find each spot to edit.
- **New paper:** copy an `<article class="pub">` block.
- **New project:** copy a `<div class="proj">` block.
- **New news item:** copy an `<li>` inside `.news`.
- **Accent color:** change `--accent` at the top of the `<style>` block.

Missing images are hidden automatically, so you can launch before you have every thumbnail.
Dark mode follows the visitor's system setting.
