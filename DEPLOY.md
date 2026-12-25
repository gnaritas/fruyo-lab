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

## RE-CHECK 2026-12-18 (wake 07:30 CST) — photos still EMPTY → re-park +7d
Hunt results (all fail-closed; zero own photos):
- shop_photos.py rc=0 BUT receipt detail_name "Any Lab Test Now" ≠ "Fruyo Lab" (generic-token "Lab" overlap only — back-home-thrift class). Vision-checked all 6 photos: Any Lab Test Now storefront (unit 201-L), a video frame, promo graphics — zero Fruyo Lab. Receipt renamed photos_receipt.anylabtestnow-mismatch.json (evidence kept; clears the script's SKIP guard for the next hunt).
- GBP: shop's own listing STILL absent. Only "Fruyo Lab" place on Maps = Forks WA homonym (fid 0x548e75b02e41ebf1:0xd15cf0eac5e342b1, detail resolves "Lefor Labs", software company). City-suffixed search ("Fruyo Lab Amarillo TX") returns lab-type candidates only.
- FB page id 61596109436317 (press-verified: kisselpaso + thebullamarillo both link it as Fruyo Lab) does NOT resolve in the browser lane — desktop + mobile renders both show the logged-in user profile; the press share link (facebook.com/share/1ECdQwwsVF/) is the "Fruyo Lab Grand Opening!" EVENT page. No album harvestable.
- Press image (townsquare attachment-img_6527): 3 drinks on a table, no signage/storefront — not gallery-grade.
- No-site re-verify HOLDS: fruyo.net/.org unregistered (Verisign/PIR RDAP 404; rdap.org 302s were redirects), fruyo.com = CSC corporate homonym (unchanged since 12-11), brand SERP = press pieces + our own demo repo only. Shop active: Santa Ken fundraiser Sun 2026-12-20 11am-10pm (thebullamarillo). No owner site launched.
- Demo hosts: fruyo-lab-demo.up.railway.app → 200 ✓. fruyo-lab.onsmalltalk.com IS in the wildcard map (208 entries) but curls 000 — wildcard cert not issued: edge serves fallback CN=*.up.railway.app (salty-jax 200 = legacy exact-cert route; fenton/tortugas same 000 class on shared edge vmilj3kj). Cert issuance is owned by the cert waker (t_0294f820 lineage); PITCH requires subdomain-200 proof first.
- Gallery card created: see comment (blocked, owner-sourced) per doctrine + Wedgewood precedent t_c841e9c3.

## WAKE CONTRACT v2 (parked SCHEDULED_UNTIL=2026-12-25T07:30:00-06:00)
1. Re-run shop_photos.py --slug fruyo-lab (receipt slot is clean). ≥3 own photos → shop_photos_inject.py gallery + pixel, re-verify, registry re-clear (lemongrassamarillo@gmail.com, email+name both sides), v7 pitch "Website demo for Fruyo Lab", tz gate America/Chicago fail-closed.
2. Pitch link MUST be https://fruyo-lab.onsmalltalk.com — prove 200 + branded title before send (wildcard-cert gate). If still 000, check cert-waker state; hold the send; never substitute *.up.railway.app in owner mail.
3. Still empty → gallery card (blocked, owner-sourced) is already open: comment tally + state-card flag to Ramon; pitch stays parked — owner-sourced resolution rides the gallery card, no auto-need.