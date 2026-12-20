# somewhere-assets

Public image assets for the Somewhere app, served through jsDelivr.

## city/

Default trip photos, one per destination city. File names match the city IDs in the app's destination catalog (e.g. `kr_seoul.webp`).

- WebP, long edge 1920px, quality 90, metadata removed
- Served from a tag, e.g. `https://cdn.jsdelivr.net/gh/newpaperapp/somewhere-assets@city-v1/city/kr_seoul.webp`
- Adding or replacing a photo: commit it, push a new `city-vN` tag, then point the app at that tag

All photos © Newpaper. Not licensed for reuse.
