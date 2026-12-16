# Glassy Widgets wallpapers

Static wallpaper catalog for the Glassy Widgets Android app. These files are served from the `main` branch through jsDelivr.

Catalog:

https://cdn.jsdelivr.net/gh/aftabahmad-Designer/glassy-wallpapers@main/wallpapers.json

`image` and `thumb` are absolute URLs under that same base, so the app can load each file directly.

## JSON format

`wallpapers.json` is one object:

- `categories` — category names, in display order. Every wallpaper `category` must be listed here.
- `wallpapers` — wallpaper objects:
  - `id` — unique string
  - `title` — name shown in the app
  - `category` — one of the names in `categories`
  - `image` — absolute URL of the full-size JPEG (1080×1920)
  - `thumb` — absolute URL of the thumbnail JPEG
  - `premium` — `true` for a premium wallpaper, otherwise `false`

## Adding a wallpaper

1. Put a full-size JPEG and a thumbnail in `images/`. Name them from the id, for example `images/dusk.jpg` and `images/dusk_thumb.jpg`.
2. Add an object to `wallpapers`. Point `image` and `thumb` at the jsDelivr URLs:

   `https://cdn.jsdelivr.net/gh/aftabahmad-Designer/glassy-wallpapers@main/images/dusk.jpg`

   `https://cdn.jsdelivr.net/gh/aftabahmad-Designer/glassy-wallpapers@main/images/dusk_thumb.jpg`

3. If the category is new, add it to `categories`.
4. Merge to `main`. jsDelivr caches files, so a new commit can take a few minutes to show up. A URL pinned to that commit hash updates immediately.
