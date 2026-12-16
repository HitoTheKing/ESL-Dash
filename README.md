# Gate Dash (installable web app)

An English practice runner. Read the question, then run through the gate with the right answer.

## Put it online

The app must be served over HTTPS for phones to install it. Upload this whole folder (all files, including `icons`) to any static host. Free options include GitHub Pages, Netlify and Cloudflare Pages.

## Install it on a phone

- **Android (Chrome):** open the link, tap the Install button inside the game, or use the browser menu and choose Install app.
- **iPhone and iPad (Safari):** open the link, tap Share, then Add to Home Screen.

After the first visit the game works without internet. The very first load needs internet once, to fetch the fonts.

## Try it on your computer first

Open a terminal in this folder and run `python3 -m http.server 8000`, then visit http://localhost:8000 in Chrome.

## Change the questions

Open `index.html` and find the `LEVELS` list. Each question is one line:

    Q('Grammar', 'She ___ to school every day.', 'goes', 'go', "With he, she and it, the verb takes -s or -es."),

The order is: category, sentence (`___` marks the blank), right answer, wrong answer, short explanation. Keep the same format when you add your own.

## Update the app after changing files

Re-upload the changed files, and change `VERSION` at the top of `sw.js` (for example `gate-dash-v2`). Phones then pick up the new version the next time they open the game online.

## Files

- `index.html`: the game
- `manifest.webmanifest`: name, colours and icons for installing
- `sw.js`: saves the game on the phone for offline play
- `icons/`: app icons
