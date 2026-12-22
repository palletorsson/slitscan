# Slit-scan painter

A phone slit-scan camera for city texture scans. One thin line from every
moment is laid side by side into a long picture.

- **Time mode**: every moment gets the same width (smears and stretches).
- **Stitch mode**: width follows the camera movement, so a steady pass along
  a wall joins into one flat strip.

## Files

- `index.html` – the app. Live camera, video import, save to Photos.
  This is the only file GitHub Pages needs.
- `extras/clip-version.html` – the earlier version that scans a filmed clip
  only. Made for claude.ai; kept for reference, not needed on GitHub.

## Put it on GitHub Pages

1. Create a public repository on github.com, for example `slitscan`.
2. Upload `index.html` so it sits at the top level of the repository
   (not inside a folder).
3. Settings → Pages → Source: "Deploy from a branch" → `main`, `/ (root)` → Save.
4. Wait for the "pages build and deployment" run in the Actions tab to go green.
5. Open `https://<your-username>.github.io/<repository-name>/`

If you see a 404: check that Pages is switched on, the repository is public,
the file is named exactly `index.html` at the top level, and the address uses
the exact repository name.

## Put it on an iPhone

1. Open the address in Safari.
2. Share → Add to Home Screen.
3. Open it from the icon, tap "Scan with camera", allow the camera.

The camera only works over https, so open it from the GitHub Pages address,
not as a local file.

## Shooting tips

- Face the surface squarely and walk along it at a steady distance.
- Keep the slit in the middle for the flattest result.
- For the ground, point the phone straight down and use the flat slit.
