# Github Repo link : "https://github.com/hamza-riaz-29/fine-print-dungeon"
# Vercel link : "fine-print-dungeon.vercel.app"

# Fine Print Dungeon

**Boring thing:** reading Terms & Conditions.
**Unboring version:** a pixel-art dungeon crawl where every sneaky clause is a monster.

> "I dread doing this." → "Wait, I actually want to try this."

## How it works

1. **Paste** the terms from any app, website or sign-up page (or pick a sample).
2. **Scan:** the app splits the text into clauses and checks them against 13 trap patterns: auto-renewal, forced arbitration, data sharing, tracking, perpetual content licences, "we can change the terms anytime", account bans, no liability, no refunds, hidden fees, indemnity, data retention after deletion, and far-away courts.
3. **Battle:** each trap found becomes a monster (Auto-Renewal Hydra, Arbitration Wraith, Data Goblin…). You see the real clause and pick what it *actually* means from three plain-English options.
   - Right answer: the monster dies and you get XP.
   - Wrong answer, or "Just click I agree": you lose a heart.
   - "Squint at it" highlights the trigger words, for half XP.
   - Keys 1–3 answer quickly.
4. **Loot:** a **Gotcha level** score and a plain-English scroll of everything you agreed to, worst first, each with a "Do this" tip. One click copies it.

## Features

- Procedurally generated pixel monsters (seeded, symmetric 12×12 sprites, so each monster type always looks the same)
- Boss room, health hearts, XP, best score saved locally, confetti on a full clear
- Three sample documents for fictional companies, for an instant demo
- 100% client-side: no server and no API key, and the pasted text never leaves the browser
- Responsive (phone to desktop), keyboard friendly, respects reduced motion

## Tech

A single `index.html` with vanilla HTML, CSS and JavaScript. It has no build step and no dependencies apart from Google Fonts (Pixelify Sans and Rubik).

## Run it

Open `index.html` in a browser. To deploy, drag the folder onto Netlify Drop, or import the repo into Vercel or GitHub Pages. No configuration is needed.

## Disclaimer

The clause detection uses pattern matching. It's a fun way into the fine print and is not legal advice.

Built for **Aenox Challenge #02: Boring Is Dead**.
