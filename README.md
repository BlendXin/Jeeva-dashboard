# Jeeva dashboard

Project management, CRM, habits and money in one page.

- `index.html` is the whole working dashboard.
- `BUILD-PROMPT.md` is the prompt for Claude Code to turn it into a full app with sign-in.

## Where the data is

This repository holds code and one locked file, `data.enc.json` (AES-256-GCM, key made from the owner's password). Client names and money records are never stored here in readable form. Never commit the password or an unlocked copy.

- Opened inside Claude, entries save to the owner's private Claude storage.
- Opened as a website, entries save only in that browser. **My data** copies them to another device by copy and paste. Ask AI and Google Calendar work only inside Claude.

## Launch with GitHub Pages

Settings > Pages > Deploy from a branch > `main`, `/ (root)` > Save.

## Next step

Add sign-in and a shared database so phone and Mac stay in sync by themselves. Never commit keys or client data.
