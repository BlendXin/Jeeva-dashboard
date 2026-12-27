# Jeeva dashboard

Project management, CRM, habits and money in one page.

- `index.html` is the whole working dashboard.
- `BUILD-PROMPT.md` is the prompt for Claude Code to turn it into a full app with sign-in.

## Where the data is

This repository holds code only, never client names or money records.

- Opened inside Claude, entries save to the owner's private Claude storage.
- Opened as a plain file or on another host, entries save only in that browser. There is no sign-in or syncing yet, and Ask AI and Google Calendar do not work there.

## Next step

Add sign-in and a database (Supabase) before putting this on a public web address. Never commit keys or client data.
