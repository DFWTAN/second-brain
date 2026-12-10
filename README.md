# Second brain

A personal notes app shown as a 3D galaxy. Each note is a planet orbiting the star of its type (Inbox, Projects, Areas, Resources, Archive), and links between notes are glowing arcs. Click the bright core for a guide.

Plain static files with no build step: `index.html`, plus `manifest.webmanifest`, `sw.js` and icons so it installs as an app and works offline.

Notes are saved in the browser. Use **Import · export** to download a zip backup and restore it on any device, or set up optional sync with a free Supabase project (instructions are in the app under Search → "Sync across devices").

When opened as a Claude artifact, it also offers Claude features (ask your notes, suggested links, weekly briefing, inbox sorting), voice capture, read aloud, Google Drive import and Claude sync. These hide themselves on the plain website.
