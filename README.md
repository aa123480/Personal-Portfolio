# Personal-Portfolio
 A website that is a compilation of academic and professional materials that exemplifies your beliefs, skills, qualifications, education, training, and experiences. It provides insight into your personality and work ethic. (Clark University)

## What's on it

- **Landing intro** that plays once per visit, then lifts away.
- **Hero**: a 3D blue mountain range built with three.js. The terrain is generated with ridged Perlin noise, and the page pins while you scroll so the scroll flies the camera down a valley toward the big peak while night turns into a blue dawn. Text chapters and an altitude/heading readout change along the way. If WebGL isn't available it falls back to a flat SVG mountain scene.
- **About** and a few stats that roll up like an odometer.
- **Work**: a swipeable gallery of my projects (Conduit, Wayfound, Axion AI, ATLAS, Gearhead Bot, Climate Control, Mastermind, Tic-Tac-Toe) that opens up as it scrolls in.
- **Build / Ship**: two big words that drift apart while you scroll.
- **Hackathons**: ONHacks 2026 and Terminal X26 by CANtutor.
- **Inside Conduit**: a sticky picture of the fleet that changes as each step scrolls past.
- **Experience** and **Skills**.
- **Contact** with a QR code that goes to my LinkedIn.

## Built with

Plain HTML, CSS and JavaScript, plus three.js (from cdnjs) for the mountains. No frameworks or build step. Fonts are Inter Tight and JetBrains Mono from Google Fonts.

## Run it

Open `index.html` in a browser, or serve the folder:

```
python -m http.server
```

## Files

```
index.html               the whole site
assets/
  wayfound.jpg           Wayfound screenshot
  wayfound-crop.jpg      cropped version for the hackathon card
  climate-control.jpg    Climate Control menu screen
  linkedin-qr.svg        QR code for my LinkedIn
```
