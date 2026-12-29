# VoyageX — Travel India by TJ SPARK

A travel package website for exploring India: **22 states, 164 destinations,
1,134 surrounding spots and 19 tour packages** — famous places around each
destination, where to eat, the specific recommended hotel to stay in, and
tour packages including the Arupadai Veedu Murugan circuit (all six temples).
Tamil Nadu is covered deepest (46 places, all 38 districts) and Goa has
9 famous spots.

## Complete image set — nothing skipped

This pack contains **ALL 235 photos** from the full VoyageX website:

- every destination photo (all 164 destinations),
- every surrounding-spot / attraction photo that has its own photo
  (for example `rameswaram-pamban-bridge.jpg`,
  `madurai-meenakshi-amman-temple.jpg`, `ooty-ooty-lake-boating.jpg`),
- the TJ SPARK emblem and logo (`tj-spark-emblem.jpg`, `tj-spark-logo.jpg`).

No image is skipped, reduced in count, or replaced by another place's
photo. Each place loads its own photo file by its plain filename.

## File structure — everything flat, no folders

Every file sits in **one single root folder**. There are **no subfolders
at all**, so uploading from a phone cannot lose the images:

```
index.html      <- Root file. Full website page code (header, TJ SPARK logo,
                   hero, search, states, popular destinations, Arupadai
                   Veedu, packages, destination guide, enquiry form,
                   contact, admin screen, footer).
style.css       <- All CSS styling. Linked from index.html with
                   <link rel="stylesheet" href="style.css">
script.js       <- All JavaScript: the full catalog data (22 states,
                   164 destinations, 1,134 surrounding spots,
                   19 tour packages, all details) plus the interactivity
                   that renders every screen.
                   Linked from index.html with
                   <script src="script.js" defer></script>
*.jpg           <- All 235 photos, in this same root folder. Image paths
                   in the code are plain filenames, e.g.
                   src="rameswaram.jpg".
README.md       <- This file.
```

Total: **239 files** (index.html + style.css + script.js + README.md +
235 photos). No build step, no dependencies.

## Host it from your phone (GitHub + Vercel or Netlify)

Because there are 239 files, upload them to GitHub **in batches of under
100 files at a time**. Every batch goes to the **same repo root** — there
are no folders, so nothing can get lost.

1. Download the zip and **extract** it on your phone.
2. On GitHub, create a **new repository** (for example `VoyageX-Website`),
   or open your existing VoyageX repo if you want to replace its files.
3. **Batch 1:** In the repo tap **Add file → Upload files** and select
   `index.html`, `style.css`, `script.js`, `README.md` plus the first
   **90 photos** (94 files total). Tap **Commit changes**.
4. **Batch 2:** Tap **Add file → Upload files** again and select the next
   **90 photos**. Tap **Commit changes**.
5. **Batch 3:** Tap **Add file → Upload files** again and select the
   remaining **55 photos**. Tap **Commit changes**.

   That is 94 + 90 + 55 = **239 files**, all at the repo root. If your
   phone browser selects fewer files at a time, use smaller batches
   (for example 40–50 files) — just keep uploading to the same root
   until every file is in the repo. Do not create any folder.
6. Deploy:
   - **Vercel:** vercel.com → Add New → Project → import the GitHub repo →
     Framework Preset: **Other**, Root Directory: `./`,
     Build Command: **leave empty** → Deploy.
   - **Netlify:** app.netlify.com → Add new site → Import an existing
     project → GitHub → select the repo → Build command: **leave empty**,
     Publish directory: **root** → Deploy.
7. Open the link Vercel/Netlify gives you — the website, design and all
   235 photos will load.

**Important:** upload every file, not only `index.html`. If `style.css`
is missing the design will not load, and if any `.jpg` photos are missing
those images will show as broken. Upload all 3 batches before deploying,
or redeploy after the last batch.

## Admin dashboard password

Open **Admin** on the website and type the admin password you set
(no Gmail / email login). Letters are not case-sensitive in this static
pack. The password itself is **not written in any file** in this pack —
the website checks it against a secure hash (SHA-256) in `script.js`.

## Notes

- This is the static hosting version: browsing, search, destination
  guides, packages and the enquiry form screen all work, with the same
  output/preview as the full VoyageX website. Admin additions and
  enquiry saving need the full-stack version with its database, so they
  do not persist in this static pack.
- Prices shown are indicative starting prices — confirm on enquiry.
- Recommended hotels are named real properties presented as VoyageX's
  recommendation; availability is confirmed on enquiry.
