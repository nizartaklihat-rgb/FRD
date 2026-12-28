FRD — portfolio site · build frd61
==================================

WHAT THIS IS
  Static build (no server code). Drop the contents of this folder on any static
  host (Cloudflare Pages, Vercel, Netlify). No build command, no framework.

  Cloudflare Pages:  Build command = (empty)   Build output = /   Root = (empty)
  Vercel:            Framework "Other", Build = none, Output = .

  He drops this folder's contents into the GitHub repo and Cloudflare redeploys
  by itself. No settings change needed.

WHAT'S IN frd61  (everything reported from the iPhone test)
  1. THE "EMOJI" BUTTONS — View project, Get early access, Message the studio,
     and the Start a project button inside a project preview.
     They ended with an arrow glyph, U+2197 "↗". That codepoint has an emoji
     presentation, and neither Unbounded nor Manrope contains an arrow, so iOS
     falls back to Apple Color Emoji and paints the blue emoji arrow inside the
     button — the "it shows as an iPhone emoji" report. Desktop was fine because
     the fallback font there is a text font.
     Fixed: every one of them is now a two-line inline SVG (never a glyph, so no
     font can turn it into an emoji), mirrored automatically in Arabic.
  2. THE FRD AGENT FILM WAS BLACK ON THE iPHONE.
     Three separate causes, all fixed:
       a) the 10 MB film had its index (moov) AFTER the media data (mdat), so
          Safari had to pull the whole file before it could show a single frame.
          The file is re-muxed "faststart" — the index is at the front now, so
          playback starts from the first bytes. Same picture, same quality.
       b) the fold copies the film into two <video> elements (one per half).
          A phone will accept play() on the second one and never present a
          frame of it — the black panel. Now only ONE element decodes, and the
          other half is painted from its frames on a canvas that matches the
          panel pixel for pixel. One decoder instead of three.
       c) the fold used to swap the poster for the film on an 8-second timer,
          so a slow phone was handed a film that had not arrived = black.
          The swap now waits until the film is genuinely playable
          (readyState 3), and if the film still cannot present a frame it puts
          the working cover loop back instead of leaving black.
  3. THE INTRO REPLAYED when scrolling the other way.
     iOS reloads the page on a pull-to-refresh, and a reload replays the whole
     boot + intro. Two fixes:  html/body now use overscroll-behavior-y: none
     (no pull-to-refresh reload mid-scroll), and a session flag remembers that
     the intro already played in this tab — a reload now opens straight on the
     finished hero. A fresh visit still gets the full intro, and there is still
     only ever the one FRD loading screen.
  4. THE SECOND PAGE BACKGROUND did not react to a finger.
     The liquid listens for pointermove, and iOS stops sending pointer events
     as soon as it decides the gesture is a scroll — so only a stationary tap
     stirred it. Touch events are now fed into the same handler (passive, so
     scrolling is never blocked). The hero background is unchanged.

  Unchanged on purpose: the hero 3D quality work from frd60 (2× CSS buffers,
  PBR materials on iPhone), the ribbon fix, the desktop layout, and the
  ?hq=1 / ?tier=0|1|2 / ?lowperf=1 escape hatches.

HOW TO DEPLOY
  1. Take the contents of THIS folder (index.html, assets/, images/, vendor/,
     vercel.json — vercel.json is harmless on Cloudflare).
  2. Replace the same files in the GitHub repo the Cloudflare Pages project is
     connected to. Keep the folder structure: assets/ and vendor/ must stay at
     the top level.
  3. Commit. Cloudflare Pages rebuilds and redeploys on the push.
  4. Hard-reload the phone (or open a fresh tab) — the API of the page did not
     change, but the browser may hold the old JS.

  If you host on Vercel instead: framework "Other", build command empty,
  output directory ".".

NOTES
  - The film is 9.5 MB. It only starts downloading when the visitor is about one
    screen away from the FRD Agent section, and it streams from the front now.
  - The iPhone 15 Pro Max model attribution (CC BY 4.0) stays in the hero.
