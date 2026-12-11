# tsubaki-metadata-extensions

Metadata extensions for [Tsubaki](https://github.com/ghero101/Tsubaki) — providers that
supply series metadata, tracking, and ID resolution (AniList, Kitsu, MyAnimeList,
MangaUpdates, …).

This is one of three type-split extension repositories:

- **tsubaki-metadata-extensions** — metadata providers (this repo)
- [tsubaki-scraper-extensions](https://github.com/ghero101/tsubaki-scraper-extensions) — source/scanlation scrapers
- [tsubaki-art-extensions](https://github.com/ghero101/tsubaki-art-extensions) — artwork / image-board sources

## Layout

```
sources/<addon>/     # addon source (manifest.json, plugin.rhai, icon.png)
dist/<addon>/        # built .zip packages consumed by the marketplace
templates/           # scaffolding for new addons of this type
docs/                # links to the API + manifest docs in the main repo
index.json           # marketplace index for this repo
```

## Marketplace index

The app consumes `index.json` at the repo root (raw GitHub URL). Each entry's
`icon_url` / `manifest_url` / `download_url` point back into this repo.

## Adding / updating an addon

1. Edit files under `sources/<addon>/` and bump the `version` in `manifest.json`.
2. Run `tsubaki-ext build`: it validates every source, zips new versions into
   `dist/<addon>/` and updates `index.json`. (CI runs the same on push.)
3. Commit and push; update via the app UI to test.
