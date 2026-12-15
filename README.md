# Cookie Crush

Cookie Crush is an original, installable match-3 puzzle game for mobile browsers and Android.

## Features

- 150 levels across colorful bakery worlds
- Match-three gameplay with jelly, chocolate blocks, goo, and timer bombs
- Hammer and shuffle boosters
- Daily rewards and weekly quests
- Eight original cookie characters
- Local progress and offline support
- Portrait layout with sound and music controls

## Run locally

From this directory, serve the project with any static web server:

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173`.

## Android publishing

The app is a Progressive Web App and can be packaged for Google Play.

1. Host this directory over HTTPS.
2. Verify that the app installs in Chrome with `Add to Home screen`.
3. Create a package with [PWABuilder](https://www.pwabuilder.com/) or use a Trusted Web Activity.
4. Upload the Android App Bundle to Google Play Console.
5. Add screenshots, a store description, an age rating, and a privacy policy.

See `HOW-TO-PUBLISH.txt` for the original publishing notes.