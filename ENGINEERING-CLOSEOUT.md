# ST69 Signal Beacon — engineering closeout

Reviewed 8 November 2026. Recommendation: **GO WITH CAVEATS**. Publish the repaired asset references/icons, check those deployed URLs once, and retain GSC as a monitoring action. No redesign, dependency, tracker, DNS, or sitemap changes are needed on current evidence.

## 1. Production and sitemap findings

- Local branch and GitHub `origin/main`: `706ac02332386f7f857ec0831ef7ef1faa1c6e98`. GitHub's Vercel status for that SHA reports `success / Deployment has completed`. Production homepage bytes exactly match `origin/main:index.html`. Dashboard branch configuration was not directly inspected; the served content and deployment status establish the current main release.
- This repository remains plain HTML/CSS/JavaScript, not Next.js. There is no `package.json`, application build, or package install. `vercel.json` specifies framework null, buildCommand null, outputDirectory `.`. Checked an isolated archive of committed main as well as the edited working tree.
- `https://st69.lol/sitemap.xml`: **200 application/xml**, no redirect, TLS certificate verification successful. UTF-8 XML has the correct sitemaps.org namespace and one canonical URL, `https://st69.lol/`. Its bytes match the checked-in sitemap.
- Browser-style, Googlebot-style, Google-InspectionTool-style and IPv4 requests all returned the same usable sitemap. Both advertised IPv4 addresses were checked with the correct HTTPS hostname; both returned 200 and valid TLS.
- `https://st69.lol/robots.txt`: **200 text/plain; charset=utf-8**, permits crawling and references the correct sitemap.
- No robots `noindex` header, authentication gate, Vercel challenge response, blocked user agent, redirect loop, or incorrect MIME type was observed in these requests. The existing CSP applies to browser execution and does not prevent fetching/parsing the XML.
- DNS: apex A records `216.150.16.1` and `216.150.1.193`; authoritative nameservers `ns1.vercel-dns.com` / `ns2.vercel-dns.com`. No AAAA published, so there is no advertised broken IPv6 route. DNS resolved and HTTPS verified. No DNS changes made.
- HTTPS www returns **301** to the apex, preserving `/sitemap.xml`; apex HTTP returns **308** to HTTPS. HTTP www takes two healthy redirects (HTTP → HTTPS www → HTTPS apex). No redirect change needed.

**GSC conclusion:** no reproducible current engineering fault explains “Couldn't fetch”. A stale/queued report or an earlier transient failure is plausible, not proven. An actual Google crawler is identified by its network origin as well as its user agent: our spoofed user-agent tests do not prove Google's IPs can pass every private firewall rule. The previously successful GSC live fetch is owner-reported, not independently repeated in this session. Private Vercel firewall settings/logs and the GSC report were unavailable for direct inspection.

**Manual GSC follow-up:** in the verified `st69.lol` property, open the existing sitemap details and note the last-read timestamp and exact failure; submit/resubmit `https://st69.lol/sitemap.xml` once and allow processing. Use URL Inspection → Test live URL to confirm fetch access; use URL Inspection on the homepage for indexing status. Do not request indexing of the XML as a webpage. Unknown type/zero discovered pages in an unread sitemap report does not establish zero indexed pages. If a new failure is recorded after this audit, inspect Vercel firewall/request logs at that timestamp for verified Google crawler IPs and their HTTP status; escalate that evidence rather than rename the sitemap or loosen security blindly.

References:
- https://support.google.com/webmasters/answer/7451001?hl=en-GB
- https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap

## 2. Confirmed fault and minimal asset fixes

The owner moved icon files from root into `/assets`; HTML and manifest still referenced the deleted root files. Deploying that working tree would have broken favicon, Apple and Android icon references.

- `index.html`: points favicon/Apple links at `/assets/...`; adds the generated 48px PNG option. Patch display path remains `assets/st69-patch-display.jpg`; social paths remain absolute `https://st69.lol/assets/og_image.png`.
- `site.webmanifest`: Android icon URLs now `/assets/android-chrome-192x192.png` and `/assets/android-chrome-512x512.png`.
- `assets/`: regenerated 16px, 32px, 48px and 64px PNG favicon versions, multi-size ICO (16/32/48), 180px Apple icon and 192/512px Android icons from the owner's latest approved `assets/st69-patch.png`. Generation is deterministic resizing; no new artwork.
- `vercel.json`: permanent redirects from the six former root icon URLs to the corresponding `/assets` files, keeping existing bookmarks/cached consumers from hitting missing paths after the move.
- The supplied updated `st69-patch.png`, `st69-patch-display.jpg`, `og_image.png`, and owner's brightness edits in `style.css` were preserved. No audio, terminal, layout, tracking, or interaction changes.

Public paths for this static application are `/assets/filename`; no `public/` prefix and no Next.js image imports. If ST69 is migrated to Next.js in future, physical files would normally live under `public/assets` while these public URL paths stay `/assets/...`; no migration was performed here.

## 3. Verification

- Main archive and working tree: HTML/CSS/manifest asset references, unique IDs and label references, hosting JSON, canonical/social HTTPS URLs, XML namespace/loc, robots sitemap reference: pass.
- Open Graph/Twitter image: owner's updated 1200 × 630 PNG; declared dimensions and accessible image descriptions verified. Original and display patch both 1024 × 1024. All regenerated icon PNG/ICO dimensions verified.
- `node --check beacon.js`, `cnm-terminal.js`, `analytics.js`: pass. `node --test tests/beacon.test.cjs`: **2/2 pass**, including motion lifecycle and rapid audio-session race. `git diff --check`: pass.
- Local updated site: patch/sticker images decode; icon links point to the regenerated assets; terminal HELP, all commands, clear, Escape/focus return and sticker toggle exercised; no console warnings/errors during test. Mobile viewport requested 390 × 844 (375px content width after scrollbar), no horizontal overflow; design visually inspected.
- Production: seven commands individually returned responses; keyboard input/Enter and modal controls worked; Escape restored focus. Audio reached readyState 4, paused=false and advancing currentTime after a click, then paused=true when terminal opened. This verifies browser playback state, not sound quality on a physical device.
- Production desktop 1440 × 1000: no horizontal overflow or broken rendered images. Existing reduced-motion CSS and regression-tested timer handling remain. This is a smoke test, not exhaustive screen-reader/WCAG certification or physical-device testing.
- Existing security headers served: CSP, nosniff, no-referrer and HSTS. `/.git/config` and `/.env` return 404. Audio range request returns **206 audio/mp4**. No new dependencies or analytics integrations added; existing Vercel Analytics retained.
- Updated display JPEG is 1,185,642 bytes versus committed main's 562,079 bytes; social PNG is 1,630,698 bytes. This is an owner-provided asset-size increase, not a functional blocker; no extra recompression applied to approved artwork. No production performance score or real-device timing claimed.

## 4. Remaining actions / release boundary

1. Review and commit the closeout patch together with the owner's updated/moved assets and brightness settings. Changes are local and uncommitted; production remains the previously verified main release. No public deployment was performed in this closeout.
2. After deploying, verify `/assets/favicon.ico`, `/assets/favicon-48x48.png`, `/assets/apple-touch-icon.png`, both Android icons, manifest, updated patch and social image return 200; former root icon URLs should redirect. Hard-refresh the tab and re-add an iOS home-screen shortcut if validating cached Apple artwork. Refresh social-card caches if old art persists.
3. Complete the bounded GSC follow-up above. If it still reports an old failure but live fetch passes, maintain monitoring; a reported status alone is insufficient reason for infrastructure changes.
4. Keep the previously observed mobile browser-toolbar scroll hitch parked unless it materially affects use. No new scroll workaround was introduced.

**GO WITH CAVEATS:** no launch-blocking issue was reproduced on current production. The local asset-path fault is fixed but must be deployed and its hosted redirects checked before treating this updated release as fully closed. GSC's current report cannot be certified from this environment.

## Icon refresh — 9 November 2026

Regenerated every favicon, Apple touch icon and Android icon from the current `assets/st69-patch.png` (SHA-256 `9d93a96fb5e703805705c088d3b8a11d1a744ec57055a4c5eb6d4725c3859eca`). Verified PNG dimensions and rebuilt the 16/32/48 ICO. Existing local asset paths and redirects retained. No commit or deployment performed. Live sitemap rechecked: HTTP 200, application/xml, valid one-URL sitemap. The owner supplied a current GSC report showing the 31 October submission still marked Couldn’t fetch with no Last read date; the image establishes the report state, not a new fetch attempt.

## Latest approved icon source

All favicon, Apple touch and Android icon variants regenerated from the latest `assets/st69-patch.png`, SHA-256 `b8b1869056a8e3a526eae1c3fd9e83075d4e37414dbeebb791a68e4bed5689d5`. PNG sizes and embedded ICO images verified. No commit or push performed.
