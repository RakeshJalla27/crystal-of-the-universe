# Crystals of the Universe - by Srijan Jalla

A space adventure for iPad. Fly a jet from Earth through the Solar System, real star constellations and four imaginary universes, collect a crystal at every stop (24 in all), beat the Crystal Guardian, then fly home.

It is a web app: no App Store, no Xcode, no Apple developer account. Once it is on the iPad's Home Screen it opens full screen and works offline.

## Put it online with GitHub Pages (one time, about 5 minutes)

1. On github.com, click **New repository**, name it `crystal-of-the-universe`, choose **Public**, then **Create repository**.
2. On the new repo page, click **uploading an existing file**. Drag in everything from this folder: `index.html`, `sw.js`, `manifest.webmanifest`, `README.md`, and the `fonts` and `icons` folders. Click **Commit changes**.
3. Open **Settings → Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, pick **main** and **/ (root)**, then **Save**.
4. After a minute or two, the site is live at `https://YOUR-USERNAME.github.io/crystal-of-the-universe/`.

Or, from Terminal on the Mac with the GitHub CLI (`gh`) installed and logged in:

```bash
cd crystal-of-the-universe
git init && git add . && git commit -m "Crystals of the Universe"
gh repo create crystal-of-the-universe --public --source=. --push
gh api -X POST "repos/{owner}/crystal-of-the-universe/pages" -f "source[branch]=main" -f "source[path]=/"
```

## Install it on the iPad

1. Open the GitHub Pages link in **Safari** on the iPad.
2. Tap **Share**, then **Add to Home Screen**. If you see **Open as Web App**, keep it switched on. Then tap **Add**.
3. Start the game from the new **Crystals** icon. Open it once while online so it is saved for offline play.

## Updating the game

Upload the changed files to the repo again. The iPad picks up the new version the next time the game is opened while online (sometimes it takes two launches).

## How to play

- **Steer:** drag a finger anywhere on the screen. The jet follows your finger's movement.
- **Bullets:** fire automatically and never run out. Turn off *Auto-fire* in Settings to get a Fire button.
- **Missiles:** the red button. They chase the biggest enemy (monsters, enemy jets, the boss).
- **More missiles:** rocket pickups while flying, gifts from planet people, or the Star shop (8 stars).
- **Healing:** heart pickups while flying, gifts from planet people, or the Star shop (10 stars).
- **Shield and lightning** pickups: a few seconds of protection, or double bullets.
- **Difficulty:** pick Easy, Medium or Hard on the map right before each flight. Each pilot keeps their own choice. Hard gives double stars.
- **Hangar:** spend stars on weapons (Triple Shot, Flame Thrower, Laser Beam), upgrades (Armor, Star Magnet, Missile Rack) and jet paint jobs.
- **Switching weapons:** every weapon you own appears as a round button along the bottom while flying. Tap one to switch (keys 1-4 on a keyboard).
- Each player creates their own pilot (character, name, suit color). Progress is saved per pilot on the iPad.
- **Settings:** language (English, Telugu, Swedish), auto-fire, sound and music.

## Changing text or game balance

Everything is in `index.html`, in plain readable JavaScript:

- **All text in the three languages** is near the top of the script, in `STR` (search for `TEXT IN THREE LANGUAGES`).
- **Planet facts, gifts and names:** `PLANETS` (search for `GAME DATA`).
- **Difficulty:** `DIFF`. Star shop prices: `COST_MISSILES`, `COST_REPAIR`. Hangar items and prices: `WEAPONS`, `UPGRADES`, `PAINTS`.

## Credits

Font: Baloo Tammudu 2, under the SIL Open Font License (see `fonts/OFL.txt`). All game art and sound is generated in code.
