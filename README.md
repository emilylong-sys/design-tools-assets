# Design Tools assets

This repo holds the images used by Springpod's **Design Tools** app on Replit
(Springpod Studio: https://replit.com/t/springpod/repls/Design-Tools).

The app reads files straight from here, so anything you add shows up in the
tools' "Choose from library" pickers. Nobody needs to know where things live
in Drive.

## What's in here

```
logos/                      University and partner logos, shared by every tool
  university-of-chester.svg
spotlights/                 Subject Spotlight Builder
  university-of-chester/
    law/
      title.svg             Title graphic
      cover-1.jpg           Cover photo (add cover-2.jpg, cover-3.jpg... for alternatives)
```

Other tools can get their own top-level folder (for example `posters/`)
alongside `spotlights/`.

## Finding a spotlight's design files in Drive

`spotlights/index.json` lists every Subject Spotlight by uni, with a link to
its **Design assets > Titles > Assets** folder in Google Drive (SVG = title
graphic, Images = cover photos). The Spotlight Builder uses it for its
"Open design assets folder" button. It was made by reading folder names only;
nothing in Drive was changed.

When a new spotlight is set up in Drive, add an entry to the uni's
`spotlights` list (copy an existing one and change the subject and link).

## Adding a new spotlight

1. On GitHub, open `spotlights/`, then the uni's folder. If the uni is new,
   type the new folder name when you upload, e.g. `university-of-hull/`.
2. Click **Add file > Upload files**.
3. In the file name box at the top, type the subject folder, e.g.
   `marine-biology/`, then drag in the files.
4. Name them `title.svg` (or `title.png`) and `cover-1.jpg`, `cover-2.jpg`
   and so on.
5. Click **Commit changes**.

## Adding a logo

Upload it to `logos/` named after the uni folder, e.g.
`logos/university-of-hull.svg`. Use a white or transparent-background
PNG or SVG.

## Naming rules

- Lowercase, words joined with hyphens: `finance-and-accounting`, not
  `Finance & Accounting`.
- Keep cover photos under about 1 MB (2400px wide is plenty).
