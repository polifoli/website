# Polifoli

Polifoli is an app for documents, PDFs, spreadsheets and presentations, for Mac, Windows and Android. It works fully offline, keeps files on your device as ordinary Word, Excel, PowerPoint and PDF files, and can open and save the Google Drive files you choose to add to it.

- **Website:** https://polifoli.com/
- **Privacy policy:** https://polifoli.com/privacy.html

## Its four parts

- **Prose**: documents
- **Pages**: PDFs
- **Pivot**: spreadsheets
- **Pitch**: presentations

## What it does

- **Offline first.** Edits are saved on the device at once, and Drive files upload when it's back online. If a file changed elsewhere meanwhile, both sets of edits are kept.
- **Files on your device**, saved as real .docx, .xlsx, .pptx and .pdf files.
- **Google Drive, files you choose.** Files are added with Google's own picker, and Polifoli only sees those and the ones it makes.
- **Presentations** with transitions, animations, videos (YouTube ones in YouTube's own player), timers, a presenter view and a phone remote.
- **PDF editing:** mark up, forms and signatures, page changes, redaction, text recognition, and scanning with a phone.
- **Share, send and collaborate:** share Drive files with people, send files straight to other Polifoli devices nearby, and edit a file together on the same network.
- **Casting** to a Chromecast or AirPlay TV over the local network.
- **Secure files** locked with a fingerprint, Touch ID or a PIN and encrypted on disk, plus dark mode, version history and autocorrect.

## Google account access

Polifoli asks for the `openid`, `email`, `profile` and `https://www.googleapis.com/auth/drive.file` scopes. `drive.file` gives it access only to files the person picks in Google's file picker or creates in Polifoli, never the rest of their Drive. It has no server of its own and collects no analytics; see the [privacy policy](https://polifoli.com/privacy.html) for everything it does with your data.

## This repository

This repository holds the app's public website, served by GitHub Pages:

- `index.html`: goes straight to `app/`
- `about.html`: what Polifoli is, at https://polifoli.com/about
- `privacy.html`: the privacy policy
- `app/`: Polifoli in a browser
- `404.html`: opens invite links, which are this address and two words
- `style.css`, `icon.svg`: shared styling and the app icon
