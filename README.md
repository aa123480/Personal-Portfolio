# Personal-Portfolio
 A website that is a compilation of academic and professional materials that exemplifies your beliefs, skills, qualifications, education, training, and experiences. It provides insight into your personality and work ethic. (Clark University)

## What's on it

- **The mountains.** The top of the page is a 3D blue mountain range. Scrolling flies you down a valley toward the big peak while the night sky turns into a blue dawn. If your browser can't do 3D it shows a flat drawing of the mountains instead.
- **About me.** One sentence that lights up word by word as you scroll, with small screenshots of my projects inside it, then a few numbers that roll up.
- **Featured project**: Wayfound right now. The screenshot grows from a card to the full screen as you scroll, then the details come in. To feature something else, edit the block marked `Featured project` in `index.html` (name, text, numbers, links and screenshots). Nothing else needs to change.
- **All projects**: a numbered list. Hover one to see what it looks like.
- **Hackathons**: ONHacks 2026 and Terminal X26.
- **Experience**: a timeline where the year rolls over as you scroll past each entry, then the tools I use.
- **Contact**, with my email, LinkedIn and GitHub.

## The QR button

There's a QR button in the bottom corner of every page. Tap it (or press Q) and my LinkedIn QR code fills the screen, so I can show it to someone without scrolling to the bottom. A link ending in `#qr` opens it straight away.

## Music

Audio: ["Mention Me" (Rema x Drake)](https://soundcloud.com/lucky-peters-petzy/mention-me-tunezjam-com), uploaded by Peters on SoundCloud. It plays through SoundCloud's embed player, so the song itself isn't stored in this repo. Browsers block sound until you've interacted with a page, so the site opens with a "Tap to enter" screen once per visit. That tap starts the song. It's skipped for links ending in `#qr` and for anyone who has turned the music off. It plays from 0:05 to the end, then loops. The sound button next to the QR button turns it off, and the site remembers that.

## Built with

HTML, CSS and JavaScript, plus three.js for the mountains. No frameworks or build step.

## Run it

Open `index.html` in a browser, or serve the folder:

```
python -m http.server
```
