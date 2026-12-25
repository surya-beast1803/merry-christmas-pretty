# Merry Christmas Doodle Website — Shareable Starter Kit

A cozy, mobile-friendly, single-file Christmas gift website in a hand-drawn **doodle scrapbook** style. Built with pure HTML, CSS, Tailwind CDN, SVG doodles, and vanilla JavaScript — no build step or backend required!

---

## What’s Inside

- `index.html` — The complete interactive website (everything in one file).
- `README.md` — This guide covering every feature, customization spot, and free hosting steps.

### Sections Included
1. **Opening Gift Box Screen** — Full-screen wiggling wrapped gift box. Tapping pops the lid off with a heart confetti burst, reveals the main page, and starts the YouTube Christmas music.
2. **Hero Header & Live Counter** — Twinkling fairy lights garland, hand-drawn Christmas tree, custom greeting, and a live **Years / Months / Days / Hours / Mins / Secs** counter ticking from your relationship start date.
3. **Section 01 — Interactive Love Letter** — A blush envelope with a pulsing wax heart seal. Tapping opens the letter in matching handwritten doodle font, with *Send more hearts* and *Fold envelope* buttons.
4. **Section 02 — 8 Doodle Gift Boxes (*Little Things I Love About You*)** — Tap each wrapped doodle gift box to unwrap a short personal reason, with a live progress counter.
5. **Section 03 — *Fix the Heart* Puzzle + Apology Form**
   - A 4-piece broken-heart jigsaw puzzle (*Warmth*, *Sorry*, *Hugs*, *Forever*). Tap a piece from the tray, then tap its matching quadrant on the cracked heart. Solving fades the cracks, triggers a heartbeat animation, and shows a celebration card.
   - Directly below it is a playful **“I’m Sorry” Form** with **Send on WhatsApp** (opens directly to your WhatsApp chat with the typed message pre-filled!) and **Copy Letter** buttons.
6. **Section 04 — Press-and-Hold Love Detector** — A mobile-friendly thumbprint scanner (`pointerdown`/`pointerup` with touch callout disabled).
   - **1st full hold:** Prank result **`13%`** (*“Only 13%?! 😱 — Kidding! 😂 Let’s do the real test”*).
   - **2nd full hold:** Real result **`95%`** with heart confetti burst (*“Saving the last 5% for when we’re married 💍”*).
7. **Closing Card & Virtual Hug Button** — Cycles through cute hug messages and showers the screen with falling heart confetti.
8. **Background Atmosphere** — Rotating 6-pointed hand-drawn snowflakes across the entire page and looping YouTube instrumental Christmas music triggered when the gift box opens.

---

## Quick Customization Guide

Open `index.html` in any code editor (VS Code, Notepad++, etc.) and search (`Ctrl+F` / `Cmd+F`) for these items to make it your own:

| What to Change | What to Search For in `index.html` |
| --- | --- |
| **Page Title** | `<title>Merry Christmas, Pretty — From Harish</title>` |
| **Opening Gift Box Name** | `For <span class="text-[#c0394d]">Pretty</span>` |
| **Hero Badge & Subtitle** | `For Pretty, from Harish` and `It’s our 4th Christmas together` |
| **Relationship Start Date** | `const startDate = new Date("2023-02-04T00:00:00");` *(format: `YYYY-MM-DDT00:00:00`)* |
| **Counter Label Text** | `Loving you since February 4, 2023` |
| **Love Letter Greeting & Body** | `id="love-letter"` (edit the envelope front, `My Dearest Pretty,`, paragraphs, and sign-off) |
| **8 Gift Box Reasons** | `const gifts = [` (edit each `reason: "..."` string — short lines look best!) |
| **Heart Puzzle Labels & Messages** | `const puzzlePieces = [` (edit `label` and `line`), plus `id="puzzle-complete-box"` for the solved message |
| **Apology Form Heading** | `Official “I’m Sorry, Harish” Form` |
| **WhatsApp Number** | `const harishPhone = "918220736025";` *(use country code + number, digits only — no `+`, spaces, or dashes!)* |
| **Love Detector Percentages** | Search `13%` (1st prank hold) and `95%` (2nd real hold) inside `finishLoveScan()` |
| **YouTube Background Song** | `const ytId = "vQi3o5v2Izg";` *(replace with any YouTube video ID — the part after `v=` in the URL)* |
| **Closing Card & Hug Replies** | `You’re my favorite gift,` and `const hugMessages = [` |

> **Privacy Tip:** Before publishing your own copy, be sure to replace the WhatsApp phone number (`harishPhone`) and personal letter text with your own details!

### Changing the Colors / Fonts
- All theme colors are defined at the top inside `:root { ... }`:
  - `--paper`: warm cream background (`#fff8ee`)
  - `--blush`: soft pink envelope/card tint (`#fbe6e4`)
  - `--berry`: crimson accent (`#c0394d`)
  - `--pine`: cozy Christmas green (`#2f5d46`)
  - `--gold`: warm gold accent (`#d99b26`)
  - `--ink`: dark espresso doodle stroke (`#3b2820`)
- Typography uses Google Font **Patrick Hand** with handwritten system fallbacks so it renders nicely on both Android and iPhone.

---

## How to Preview Locally

Just double-click `index.html` to open it in Chrome, Safari, or Edge.

> **Note on YouTube Audio:** Some browsers block `youtube.com/embed` inside `file://` URLs. Once hosted on HTTPS (GitHub Pages or Vercel), the YouTube song will play automatically when the gift box is tapped.

---

## How to Host Online for Free (2 Minutes)

### Option 1: GitHub Pages
1. Create a new **public** repository on [github.com/new](https://github.com/new) (e.g., `christmas-gift`).
2. Upload `index.html` to the root of the repository and commit it.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, pick **Deploy from a branch**, select **`main`** and folder **`/ (root)`**, and click **Save**.
5. Wait ~1–2 minutes. Your live link will be `https://<your-username>.github.io/<repo-name>/`.

### Option 2: Vercel
1. Push `index.html` to a GitHub repo.
2. Go to [vercel.com/new](https://vercel.com/new) and sign in with GitHub.
3. Import your repo and click **Deploy** (no build command needed).
4. Share your live `.vercel.app` link!

---

## Copy-Paste AI Prompt (For Friends Who Want AI to Customize It)

> *“I have an `index.html` doodle-styled Christmas gift website. Please customize it for me with these details:*
> - *My name: [Your Name]*
> - *Partner’s name / nickname: [Partner Name]*
> - *Relationship start date: [YYYY-MM-DD]*
> - *My WhatsApp number (with country code): [e.g., 91XXXXXXXXXX]*
> - *Hero subtitle: [Short message]*
> - *Love letter message: [Your own words]*
> - *8 short reasons I love them: [List 1–8]*
> - *Heart puzzle solved message: [Optional custom line]*
> - *Love Detector prank % and real %: [e.g., 13% then 95%]*
> - *YouTube song URL or video ID: [URL or ID]*
> *Keep the exact doodle design, falling snowflakes, gift box intro, and mobile-friendly touch scanner.”*

---

Made with love — Merry Christmas! 🎄❤️
