# Slit-scan painter

A phone slit-scan camera for city texture scans, and a brush that paints with
whatever the camera sees.

Two switches choose what happens:

| | Slit | Stitch |
|---|---|---|
| **Scan** | One thin line from every moment, laid side by side. Moving things smear and stretch. | Width follows the camera, so a steady pass along a wall joins into one flat strip. It works out the direction by itself. |
| **Paint** | Drag to pull the line into a ribbon; each part of the stroke is a later moment. Tap to fill the brush from another spot. | Rub in what the camera sees. The painting stays fixed to the world, so move the phone to reach more. |
| **Area** | Circle a shape and the line sweeps across it, filling it moment by moment. It starts from the side where your finger started. | Circle a shape and it fills with what the camera sees there. Move the phone while circling to take in more than one screen. |

Paint and Area work on the same painting. Undo takes back one stroke or shape, Done
finishes the picture, and Continue goes back to painting.

## Files

- `index.html` – the app. Live camera, video import, scan, paint, area, save to Photos.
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
3. Open it from the icon, tap "Open camera", allow the camera.

The camera only works over https, so open it from the GitHub Pages address,
not as a local file.

## Shooting tips

- Face the surface squarely and walk along it at a steady distance.
- To paint a wall with Stitch, move slowly and keep the same distance.
- For the ground, point the phone straight down and use Stitch, or Slit with Turn.
