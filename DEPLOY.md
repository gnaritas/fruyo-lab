# DEPLOY — fruyo-lab (Fruyo Lab, Amarillo TX)

Card t_5ae667c7 · built 2026-12-11 · template-v2 · 10 pages

## Live
- Origin: https://fruyo-lab-demo.up.railway.app (domain afbf47ac-4e96-4561-84de-d63ec9d3896b, ACTIVE)
- Railway: project 42d0ee74-13c9-4e38-9d26-46b8d01e9461 "fruyo-lab" (DEDICATED), service 28354c7e-5953-417d-b2f2-b658780c6f00, ws "Ramon Leon's Projects"
- Repo: github.com/gnaritas/fruyo-lab (public)
- Final deploy: d93a2283 SUCCESS (2026-12-11) — footer-pin + contrast refix
- Deploy history: 27c4848f (initial + BREVO_API_KEY var redeploy) → d93a2283 (sweep refix, FINAL)
- BREVO_API_KEY set via railway variable set --stdin (xkeysib-extracted, sha256 cffe2fd4…)

## Proofs (final container d93a2283)
- _verify.py: PASS, 0 fail, 0 warn, maxwt 15.6 KB, 10 pages
- Render sweep: PASS 10 pages × 2 viewports (20 shots), 0 overflow, 0 console errors; shots/ mirrored here
- Funnel (final container): OPEN fruyo-lab-live2 · CLICK fruyo-lab-live2 · CONTACT sweep-refix · contact POST 303 → MAILSENT <202612111148.50551543844@smtp-relay.mailin.fr> (27c4848f) + refix proof on d93a2283
- x-robots-tag: noindex, nofollow on all responses; /open 200 image/gif 43B; /healthz 200 "ok"
- Bookkeeping: lane.db deploys + services rows set via sites_agency_state.py; export 186 slugs; verify IDENTICAL ×5 rc=0
- shop_tz seeded: America/Chicago (tz_gate.py, source = verified address)

## Sweep adjudication (2026-12-11)
- Battery (gemini-3-flash, 20 shots) → 4 direct adjudication looks. Real defects found + fixed in d93a2283:
  1. Footer not pinned on short pages (thanks/404/privacy) — body flex column + main flex:1
  2. .foot .mini contrast ~3:1 → #e9ddc5
- Noise dismissed: "December 2026 future date" (it IS Dec 11 2026), mobile nav wrap (clean, verified), contact/menu alignment claims (verified clean), blank map boxes (known headless-capture artifact, DOM iframe gate passes), "Fred Loy"/"KFOX" misreads (actual text verified).

## PITCH GATE: HOLD — photos-first (2026-12-03 ruling)
- shop_photos.py --slug fruyo-lab → NOMATCH (best ov=0.00, no GBP place match). Shop grand-opens 2026-12-11 11am CT; listing/photos not live at build time. Zero own photos < 3 = HOLD.
- Wake contract (scheduled card, 2026-12-18T07:30:00-06:00):
  1. Re-run shop_photos.py --slug fruyo-lab. rc=0/5 with ≥3 → shop_photos_inject.py (gallery + pixel), re-verify, then pitch path.
  2. Still NOMATCH → re-park +7d same stamp; after 2nd empty re-check, gallery card needs_input (owner-sourced) + state-card flag.
  3. Pitch send (when gallery live): registry re-clear (lemongrassamarillo@gmail.com — check email+name both sides), v7 subject "Website demo for Fruyo Lab", tz gate fail-closed, 2 links, ≤110 words, sign "— Jarvis, OnSmalltalk Media".
- Owner email: lemongrassamarillo@gmail.com (IG bio, sister flagship) — registry re-clear required at send.

## Facts source (card body, all press-sourced)
Menu: fruit drinks/smoothies/Vietnamese coffee/teas/wellness shots/jelly desserts (KFYO 2026-12-10). Address 821 Martin Rd, Martindale Plaza (Madina International Food Market next door). Grand opening Fri 2026-12-11 11am–midnight. Owners = Lemongrass Sushi and Pho (2207 S Western St Ste 800, (806) 352-5535). Zip 79107 (realmo/OSM). Geo 35.2228493/-101.8126039 (OSM node).
