# ParkReel — Website

Marketing site for the ParkReel app, served by GitHub Pages at
[parkreel.townsville.cc](https://parkreel.townsville.cc) (custom domain on the
`townsville.cc` Cloudflare zone, HTTPS enforced).

**ParkReel is [on the App Store](https://apps.apple.com/us/app/parkreel/id6838046247) for iPhone and iPad.** Apple TV is coming soon.

- `index.html` — landing page (also the App Store **Support URL**)
- `privacy.html` — privacy policy (the App Store **Privacy Policy URL**)
- `styles.css` — shared colours, header and footer
- `assets/` — app icon, screenshots exported from the app repo's `fastlane/screenshots/en-US/`,
  CarPlay captures, and the promo video (`promo.mp4` + `promo-poster.webp`)
- `CNAME` — pins the custom domain; don't delete unless you mean to detach it (see below)

Plain static HTML/CSS, no build step. Deploys automatically on merge to `main`
via GitHub Pages.

## Updating

Edit `index.html` / `privacy.html` on a branch and open a PR — direct pushes
to `main` are blocked by a repo ruleset. Once merged, Pages rebuilds in under
a minute. Screenshots must only show the demo library (Blender open films and
public-domain titles), never a real Plex library, and the footer credits must
match the films shown.

## If the HTTPS certificate ever gets stuck

GitHub Pages certificate provisioning can occasionally stall on the generic
`*.github.io` wildcard cert instead of issuing one for the custom domain. Fix:
remove the `CNAME` file (temporarily detaching the custom domain), let Pages
rebuild, then add it back — this re-triggers certificate issuance. Both steps
need to go through a PR since `main` requires one.
