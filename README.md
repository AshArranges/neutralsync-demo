# NeutralSync · Clickable prototype (v2)

A click-through of the v2 design: Homepage → choose a service → booking type → dates → length → search → choose neutrals and times → review & invite → sign in → proposal sent → 1 of 2 responded, plus the law firm portal.

## Put it on GitHub Pages

1. Create a new repository on GitHub (for example `neutralsync-prototype`). Public, or private if your plan supports Pages on private repos.
2. Upload everything in this folder (`index.html`, `frames.js`, `images/`) to the repository root. Drag-and-drop on github.com works ("Add file" → "Upload files").
3. In the repository, go to **Settings → Pages**. Under "Build and deployment", set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, then Save.
4. After a minute your link appears at the top of that page, like `https://<your-username>.github.io/neutralsync-prototype/`.

## Using it

- Click around just like the Figma prototype. Clicking somewhere that isn't clickable briefly highlights what is.
- Bottom bar: **Booking flow** restarts at the Homepage, **Law firm portal** starts at Sign in, **← Back** goes back, **Show clickable areas** outlines every clickable spot (or press `H`).
- Each screen has its own link (the part after `#`), so you can share a specific screen.

## Updating after design changes

The screens are images exported from Figma. When the design changes, re-export the changed screens into `images/` with the same file names (and update `frames.js` if links moved).
