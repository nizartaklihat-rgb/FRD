FRD — portfolio site · build frd67
==================================

WHAT THIS IS
  Static build (no server code). Drop the contents of this folder on any static
  host (Cloudflare Pages, Vercel, Netlify). No build command, no framework.

  Cloudflare Pages:  Build command = (empty)   Build output = /   Root = (empty)
  Vercel:            Framework "Other", Build = none, Output = "."

  Drop this folder's contents into the GitHub repo and Cloudflare redeploys by
  itself. No settings change needed.

WHAT'S IN frd66
  1. The FRD Agent film on phones sits inside the supplied foldable photo
     EXACTLY as delivered — the photo is untouched. The video is placed behind
     it over the transparent opening (x 24.40191%, y 4.35707%,
     51.25598% x 72.26355% of the 1672x941 image) and clipped by a mask of that
     exact opening, so no part of the film can show outside the display — not at
     the fold dips in the middle of the top and bottom edge, and not through the
     semi-transparent rim. Bezel, hinge, glass reflections and hands stay above
     the video. One <video>, one decoder, 540p, paused when off-screen.
  2. Phones get the Services heading back: "Our services. / Pick what you need."
     above the story counter, with the gallery copy still at the bottom of the
     card. (It had been hidden by a mobile rule.)

  Desktop: unchanged, the 3D unfold fold still plays its intro.

HOW TO DEPLOY
  1. Take the contents of THIS folder (index.html, assets/, images/, vendor/,
     vercel.json — vercel.json is harmless on Cloudflare).
  2. Replace the same files in the GitHub repo the Cloudflare Pages project is
     connected to. Keep assets/ and vendor/ at the top level.
  3. Commit. Cloudflare Pages rebuilds and redeploys on the push.
  4. Open a fresh tab on the phone.

  On Vercel: framework "Other", build command empty, output directory ".".

NOTES
  - assets/agent-frame.webp is your photo (untouched, re-encoded as WebP with
    alpha). Replace it with the original PNG at any time and the layout follows,
    as long as the screen opening stays where it is.
  - Both film files ship: frd-agent.mp4 (1080p, desktop) and
    frd-agent-mobile.mp4 (540p, phones).
  - iPhone 15 Pro Max model attribution (CC BY 4.0) stays in the hero.
