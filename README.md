# Sonndr Cafe website

A static site: one `index.html`, plus `assets/`, `fonts/` and `content/`. No build step.

## What the team edits (through Pages CMS)

| Screen in Pages CMS | File | What it changes |
|---|---|---|
| Events | `content/events.json` | The upcoming event and the 5 most recent ones on the Events page |
| Menu | `content/menu.json` | Everything on the Menu page |
| Café info and Good to know | `content/site.json` | Address, hours, email and links in the sidebar; the Q&A on the Story page |

Event thumbnails upload to `assets/events/`. Portrait 4:5 works best (about 800×1000).

Everything else (page layout, the Story text, home page rows, Shop) is edited in `index.html`.

## Setting it up

1. Put this folder in a GitHub repository (`.gitignore` already leaves out local working files).
2. Connect the repo to Netlify. There is no build command, and the publish directory is the repo root.
   The Get Involved form uses Netlify Forms, so Netlify is the simplest host. Elsewhere the form falls back to opening an email.
3. Sign in at https://app.pagescms.org with GitHub and open the repo. `.pages.yml` sets up the three screens.
4. Invite whoever needs to edit (Pages CMS → Settings → Collaborators). They don't need a GitHub account.

Every save in Pages CMS is a commit, and Netlify redeploys within a minute or so.

## Before it goes public

- **Fonts.** Neue Haas Grotesk (in `fonts/`) is on a desktop licence. It needs a web licence from Commercial Type, or a swap for another typeface.
- **Previewing locally.** Opening `index.html` straight from disk blocks the content files and the drawings. Run `python3 -m http.server` in this folder and open http://localhost:8000.
