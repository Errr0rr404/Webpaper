---
format: 1920x1080
duration: 10s
message: "Put any website on your Mac desktop — it stays behind your windows."
arc: BAB
audience: Mac users who want a live desktop
mode: autonomous
music: none
---

## Video direction

Palette from `frame.md`: cream `#F4EFE6` paper for the lockup; ink `#101020` for type; coral `#E07050` as the one voltage (menu-bar icon, Add highlight, calendar accent). The demo frame is a reconstructed macOS dark desktop — system chrome uses native greys (`#1d1d1f` menu bar, `#2c2c2e` menus) so it reads as a real Mac, not a SaaS mock. Captions use display role, sentence case, cream on a hairline ink chip.

Motion grammar: cursor-as-actor. Every UI change is a click. Long-tail `power3` eases. Reveals follow the three on-screen cues ("Click the menu bar" → "Add a website" → "It stays behind your windows") — never dump the whole flow at t=0. Holds use stillness, not breathing.

Rhythm: Frame 1 is the busy mechanic; Frame 2 is the allocated still lockup.

Never: browser chrome, fake purple-blue AI gradients, generic stock wallpaper photos, a feature list, idle screensaver drift, or a real OS cursor (use the custom coral-tinted pointer).

## Frame 1 — Add a site

- scene: Mac desktop; click the menu bar icon, add a URL, the wallpaper becomes a live calendar behind a Finder window
- voiceover: "Click the menu bar. Add a website. It stays behind your windows."
- duration: 7.8s
- poster: 6.4s
- transition_in: cut
- status: animated
- src: compositions/frames/01-add-a-site.html
- type: feature_showcase
- persuasion: Show-don't-tell proof
- beat: curiosity → ease
- blueprint: cursor-ui-demo
- asset_candidates: assets/webpaper-icon.png — Webpaper app icon for the menu bar

narrativeRole: Prove the product's one mechanic end-to-end so the message is visible, not claimed.
keyMessage: A website you pick becomes the desktop, behind your windows.

- blueprint: cursor-ui-demo (Adapt)
- focal: assets/webpaper-icon.png
- roles: webpaper-icon.png = supporting (menu-bar glyph; the reconstructed desktop is the surface)
- sfx:

Adapt: keep the cursor-as-actor signature and live UI responses; lock the camera (static-stage tour) on a full-bleed Mac desktop instead of chasing; three clicks, not a four-beat settings tour. No title-card Scene 0.

Scene 1 (0.0–1.8s): full-bleed Mac desktop, layered-depth. Background is a calm default wallpaper (soft navy-to-ink gradient, faint hills echoing the icon, not a photo). Menu bar across the top with the Webpaper icon at the right cluster. A kinetic caption chip in the upper-third: "Click the menu bar." Custom coral-tinted pointer glides to the icon. Centered? No — the desktop is full-bleed; caption is upper-third keep-out of the bottom 17%.

Scene 2 (1.8–4.4s): cursor-click-ripple on the icon → native dark menu pops (Add Website… highlighted). Caption swaps hard-cut to "Add a website." → `discrete-text-sequence`. Cursor clicks Add Website…; a compact dark Add Website sheet springs from center → `spring-pop-entrance`. URL field type-on with caret: `https://calendar.example` → `discrete-text-sequence`. Click Add. Sheet dismisses.

Scene 3 (4.4–7.8s): wallpaper scale-swaps into a live month calendar website (coral today chip, cream paper cells, SF-like type) — the page is the desktop. Caption swaps to "It stays behind your windows." A Finder window (dark, a few files) slides in from the lower-right and sits ON TOP of the calendar; the calendar remains fully visible around it. Cursor rests. Hold still. → `scale-swap-transition` + `card-morph-anchor` for the Finder arrival.

handoff_out: calendar wallpaper at full-bleed (x: 0, y: 0, scale: 1, opacity: 1); Finder window lower-right; caption chip upper-third. Motion: still.

## Frame 2 — Webpaper

- scene: Cream paper lockup — icon, wordmark Webpaper, one-line promise
- voiceover: ""
- duration: 2.2s
- poster: 1.4s
- transition_in: blur-crossfade
- status: animated
- src: compositions/frames/02-webpaper.html
- type: branding
- persuasion: Brand lockup
- beat: peace of mind
- blueprint: titlecard-reveal
- asset_candidates: assets/webpaper-icon.png — official app icon for the lockup

narrativeRole: Name the product after the proof so the viewer can find it.
keyMessage: Webpaper.

- blueprint: titlecard-reveal (Adapt)
- focal: assets/webpaper-icon.png
- roles: webpaper-icon.png = cutout
- sfx:

Adapt: keep one restrained reveal + still hold; shorten to 2.2s; skip the social-proof line. Cream canvas, icon then wordmark.

Scene 1 (0.0–0.3s): cream paper full-bleed, Centered. Empty.

Scene 2 (0.3–1.0s): icon fades in + subtle scale-up settle (~96%→100%) dead-center, then wordmark "Webpaper" (display role, ink) sits below it. One move. → `scale-swap-transition`

Scene 3 (1.0–2.2s): tagline "Put any website on your desktop." (body, ink@70%) fades under the wordmark. Hold still. No breathing.

handoff_in: new world — cream paper. Deliberate cut/dissolve from the desktop; no shared element to match.
