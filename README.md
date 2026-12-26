# Particle Type

Type a word, press Enter, and 90,000 glowing dots explode like fireworks and swirl into it.
Move the pointer to push the dots. Hold to gather them, let go to blast.

Everything is in `index.html`: plain JavaScript and WebGL 2, with no libraries, build step or backend.
The settings are at the top of its script. `preview.jpg` is the picture shown when the link is shared.
The Geist font is built into the page under the SIL Open Font License 1.1.

## Run it

Open `index.html` in a browser.

## Host it on Vercel

1. In this folder, run `npx vercel --prod`, sign in and accept the defaults.
2. In the new Vercel project, open Settings, then Domains, and add `particle-type.aminbihamta.com`.
3. The domain already uses Vercel's DNS, so use the Vercel account that holds it and there is no DNS record to add by hand.
