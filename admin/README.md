# Modern School Jemmel CMS prototype

## Files
- `index.html`: bilingual CMS, French default, language switch to Arabic.
- `index-fr.html`: French default.
- `index-ar.html`: Arabic default (RTL).

## GitHub Pages installation
Upload these three files into your existing repository's `admin/` folder. Keep the public website files outside `admin/` unchanged.

## Prototype limitations — important
This is a front-end prototype. It stores data in the current browser's localStorage. Role selection is only a demonstration and is not authentication or security. Different devices/users do not share data. Approval status does not publish changes to the public website. Real multi-user accounts, secure Director-only approval, media uploads, and automatic GitHub Pages publishing require a backend and a secure server-side publishing workflow. Never put a GitHub personal access token in browser JavaScript.
