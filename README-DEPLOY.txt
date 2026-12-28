FRD — portfolio site · build frd63
==================================

WHAT THIS IS
  Static build (no server code). Drop the contents of this folder on any static
  host (Cloudflare Pages, Vercel, Netlify). No build command, no framework.

  Cloudflare Pages:  Build command = (empty)   Build output = /   Root = (empty)
  Vercel:            Framework "Other", Build = none, Output = "."

  Drop this folder's contents into the GitHub repo and Cloudflare redeploys by
  itself. No settings change needed.

WHAT'S IN frd63  (the iPhone Fold is back on the phone — same model, cheap render)

  1. The FRD Agent section uses the SAME iPhone Fold geometry on phones as on
     desktop (the unfold-duo MIT component in vendor/unfold). It is no longer
     swapped for a plain card.
     What changed is the cost, not the look:
       - the fold is mounted ALREADY OPEN and left still: fold=180, landscape,
         no intro tween, no closed round, no outer cover film, no flip on tap.
         Nothing animates, so the compositor does no work after first paint.
       - only ONE video decodes. The second panel is painted from the first
         panel's frames on a canvas that matches it pixel for pixel (this is the
         fix for "half the screen is black").
       - phones stream a 960x540 copy of the film (4.7 MB) instead of the 1080p
         master (9.5 MB) — four times fewer pixels decoded per second, which is
         where the heat came from.
       - the film pauses when the section leaves the viewport and resumes when it
         comes back.
       - no backdrop-blur on the sound button, no big blurred glow behind the
         stage, no transition/will-change layers on the fold.
     Desktop keeps the full thing: closed cover screen, turn, open into
     landscape, lay back, then the film — and still only one decoder.

  2. Second page on phones: only the front work video decodes (was two), and the
     liquid background renders at 0.5 resolution / 1.5x DPR.

  Carried over from frd61/62: SVG arrow buttons instead of the U+2197 glyph iOS
  turned into an emoji, faststart film files, no intro replay after an iOS
  pull-to-refresh reload, liquid background reacts to finger touches.

HOW TO DEPLOY
  1. Take the contents of THIS folder (index.html, assets/, images/, vendor/,
     vercel.json — vercel.json is harmless on Cloudflare).
  2. Replace the same files in the GitHub repo the Cloudflare Pages project is
     connected to. Keep the structure: assets/ and vendor/ at the top level.
  3. Commit. Cloudflare Pages rebuilds and redeploys on the push.
  4. Open a fresh tab on the phone (an old tab can still run the old JS).

  On Vercel: framework "Other", build command empty, output directory ".".

NOTES
  - Both film files ship and both are needed: frd-agent.mp4 (1080p, desktop) and
    frd-agent-mobile.mp4 (540p, phones).
  - vendor/unfold/ must stay: that is the iPhone Fold model itself.
  - iPhone 15 Pro Max model attribution (CC BY 4.0) stays in the hero.
