# Arjun Sharma, portfolio

An interactive 3D machine. Open `index.html` to try it. No install needed.

## Put it online

Upload this folder to Vercel, Netlify or GitHub Pages. There is no build step: `index.html` is the home page. On Vercel, choose "Other" as the framework and leave the build command empty.

## Change something

- **Text, links and email:** `index.html`. Most text appears twice, once in the main page and once in Quick view near the bottom.
- **Email on the Copy button, skill notes and quiz questions:** `src/main.js`. Search for `SK=` (skills) or `Q=` (quiz).
- **After changing `src/main.js`:** run `npm install` once, then `npm run build`.
- **Real build photo:** replace `build.webp`.

## Good to know

- "Watch the real build" opens a video on flashforge-theta.vercel.app. If that site is taken down, copy the video here and change the link.
- The phone number is left out on purpose.
- On devices without 3D support, visitors see the Quick view page.

## Files

- `index.html`: page, text and styles
- `app.js`: built from `src/main.js`, do not edit by hand
- `ar.woff2`, `vt.woff2`: fonts (Archivo and VT323, SIL Open Font License)
