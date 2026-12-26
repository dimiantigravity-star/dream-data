# dream-data

Data packs for the Dream launcher's Online tab. Not hand-edited: built by `node scripts/parse-doodle.mjs` in the Dream project.

- `manifest.json`: `v` goes up every time the pack changes; the app downloads the files only when its stored copy is older or after an app update.
- `doodle-games.json`: `[{slug, name, id}]`, the game list (`id` = the public embed page of each game).
- `doodle-covers.json`: `{slug: base64 WebP 144x144}`.
- `featured/`: full-size art used by the app's update reel.
- `html/<slug>.html`: each game's own page (the HTML inside its Apps Script embed). The app runs it with the ads switched off and loads one only when that game is opened; the Apps Script page stays the fallback.
- `offline/cookie-clicker.html`: Cookie Clicker (newest web build) as one offline page, built by `node scripts/build-cookieclicker.mjs <clone>` in the Dream project; the app downloads it into its offline games.
- `offline/gpu-pack-sim-rebirth-2.html`: GeForce Pack Sim 3D (a GPU card pack simulator) as one offline page, its fonts inside.
- `offline/ai-race-tycoon-2.html`: AI Race Tycoon (Godot) as one offline page; what it reported about its players to supabase.co is switched off in its head.
- `covers/<id>.webp`: the offline games' covers (their key art, 384×384), built by `node scripts/build-covers.mjs` in the Dream project from Poki, GameDistribution, CrazyGames, Coolmath, the App Store and Steam.
- `themes/<set>/*.webp`: pictures of the app's themes (wallpapers, stickers, textures, sprites, logos), loaded only while their theme is on.
- `avatars/*.webp`: the built-in avatars (200x200) shown to everyone without a picture of their own.
