# Batch Notes Hub

A simple website where students can find subject-wise notes, PYQs, videos and voice notes in one place, and track their own study progress.

**Live site:** [add your GitHub Pages link here]

**Built by:** Pankaj Singh, B.Tech CSE, UPES Bidholi, Dehradun

## Why I built this

Notes and PYQs are scattered across WhatsApp groups, Drive folders and random chats. This puts everything subject-wise on one page that works on a phone, and lets each student see how much of a subject they have finished.

## What it does

- **Subjects and topics:** browse subjects, tick topics as you finish them
- **Material:** notes, PYQs, videos, images and voice notes, with filters by type
- **Add your own:** any user can add their own subjects, topics and material
- **Read aloud:** notes can be read out using the browser's built-in voice
- **Progress report:** a progress bar per subject, an overall percentage, and a copy button to share the report
- **Private by default:** your progress and anything you add are saved in your own browser (localStorage), nothing is uploaded

## What I did

- Picked a problem students in my batch actually face and planned a small first version
- Built the whole site as one `index.html` file using HTML, CSS and JavaScript, with no frameworks and no backend
- Made it responsive so it works on mobile, and added dark mode
- Used only links for shared files (Google Drive, YouTube), which keeps hosting free
- Deployed it on GitHub Pages
- Used AI (Claude) to help write and plan the code, and went through it to understand how it works

## Tech used

HTML, CSS, JavaScript, localStorage, Web Speech API (for read aloud), GitHub Pages

## How to add shared content

1. Open `index.html` and find the `SHARED` list at the top of the script.
2. Add a subject, its topics, and items. Notes use `text`. Other types use a `url` starting with `https://`.
3. Commit the change. The live site updates in about a minute.

## Run it locally

Download `index.html` and open it in any browser. No install needed.

## Limitations

- Progress is saved per browser, so it does not sync between a phone and a laptop
- Shared content can only be added by editing the file

## Planned next

- Real file uploads and login (Firebase or Supabase)
- Progress that syncs across devices
- Letting classmates contribute material

## Feedback

Found a bug or want a feature? Open an issue in this repo.
