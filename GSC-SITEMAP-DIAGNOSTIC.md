# ST69 — final GSC sitemap diagnostic

Date: 9 November 2026. Classification: **Technically healthy but GSC unresolved**.

No reproducible implementation fault was identified. No application/configuration/DNS/firewall changes, commit, deployment, or paid-service action was performed. This report is the only repository file added by this investigation.

## Tests and results

| Test | Exact result |
| --- | --- |
| Canonical GET `https://st69.lol/sitemap.xml` | HTTP/2 200, application/xml, 152 bytes, zero redirects, verified TLS. |
| Canonical HEAD | 200, same MIME type, Content-Length 152, ETag and Last-Modified as GET. HEAD has no response entity, as expected. |
| Browser user agent | GET 200, identical XML. |
| Googlebot-style UA | GET and HEAD 200; GET XML identical. This does not establish Google network origin. |
| Google-InspectionTool-style UA | GET 200, identical XML. |
| `Cache-Control: no-cache` request | GET 200, identical XML; Vercel still reports a CDN HIT, so this is not claimed as an origin bypass. |
| Identity vs curl-supported compressed transfer | Both GETs 200 and identical XML. Sitemap has no Content-Encoding, avoiding a compressed-sitemap decoding discrepancy. |
| Conditional `If-None-Match` using observed ETag | 304, no entity body. Correct cache validation behaviour. |
| Conditional `If-Modified-Since` using observed Last-Modified | 304, no entity body. |
| HTTP sitemap URL | 308 to exact canonical HTTPS sitemap, then 200. |
| HTTPS www sitemap URL | 301 to exact canonical apex sitemap, then 200. |
| Vercel project hostname `/sitemap.xml` | 200 application/xml, same XML bytes as custom domain. |
| robots.txt | 200 text/plain; charset=utf-8. Permits all paths and references exact canonical sitemap. Bytes match repository. |
| Homepage | 200 HTML, no redirect at canonical URL; bytes match committed main. Canonical and og:url both `https://st69.lol/`. |
| DNS | System resolver, 1.1.1.1 and 8.8.8.8 resolve successfully (public resolvers NOERROR). Nameservers are Vercel DNS. Apex/www have A records and no published AAAA. No advertised broken IPv6 route identified. |
| DNS address comparison | Four distinct apex CDN IPs returned across resolvers: 216.150.16.193, 216.150.1.65, 216.150.16.65, 216.150.16.129. Each was pinned using curl --resolve with the real HTTPS hostname; all returned 200, verified TLS and identical XML. Different CDN resolver answers are not by themselves a DNS fault. |
| TLS certificate | Subject/SAN st69.lol; issuer Let's Encrypt YR2; valid 29 October 2026–27 January 2027. curl certificate/hostname verification succeeded. |
| Authentication/challenge/security | No 401/403/429, authentication redirect, WWW-Authenticate, Vercel challenge marker or X-Robots-Tag observed. CSP, nosniff and no-referrer do not interfere with fetching this static XML. No proxy/CDN HTML substituted for the XML. |
| Deployment/source | Local main and GitHub status SHA 23103dafdfcb7685c4a55a1b7f1f666b7bf6cae6; Vercel reports successful deployment. Production homepage and sitemap match committed main; local sitemap and robots match production. |
| Route/configuration audit | One root sitemap.xml and robots.txt; static HTML app, no package.json, Next.js runtime, middleware, sitemap generator, rewrites or duplicate sitemap route. Existing redirects concern six favicon/Apple/Android paths only. |
| Code checks | JavaScript syntax checks pass for beacon.js, cnm-terminal.js and analytics.js; two regression tests pass; git diff --check passes. No build pipeline is needed for this static deployment. |

### Encoding/body validation

UTF-8 decode and XML parser succeed. XML declaration explicitly states UTF-8; no BOM or leading non-XML bytes. Root is `{http://www.sitemaps.org/schemas/sitemap/0.9}urlset`; one URL entry contains `https://st69.lol/`. No sitemap index recursion, cross-host URLs or oversized content. No optional lastmod/changefreq/priority fields are required to make this file valid.

Sitemap SHA-256 across successful comparable responses:

`5847684303f5d83c5a905df4a931117e6691ab3b87356285a16ac35aea0d2f35`

Observed cache headers: `public, max-age=0, must-revalidate`; ETag `"2d10ec5affffd634e33d107a144d3547"`; Last-Modified `Mon, 09 Nov 2026 15:58:45 GMT`; sampled CDN Age around 1717–1718 seconds, HIT. Validators and 304 responses are consistent; no stale alternative body was found.

## Root cause and limits

**Confirmed root cause: not established.** The reported GSC failure cannot be reproduced from this environment. The owner's evidence of three CDN 200 requests and a firewall overview without blocks is consistent with healthy delivery, but does not identify those clients as Google. Previous successful Google live inspection and current GSC status are owner-provided evidence; no authenticated GSC action or private firewall-log inspection was performed here.

A historical transient failure, low crawl demand or Google-side processing/reporting issue remains plausible. A genuine verified-Google-IP-specific access failure cannot be excluded with anonymous user-agent tests. None is confirmed; do not label this conclusively a Google bug or promise it will disappear after a fixed delay. Crawling the homepage successfully is distinct from successful processing by the sitemap service.

## Official Google guidance and follow-up

Google documents Unknown as either an unrecognised type or an unprocessed sitemap; zero discovered pages counts parsed sitemap URLs, not indexed pages. It lists robots blocking, wrong URLs, manual actions, transient failures and low crawl demand as possible fetch causes. Its recommended diagnostic is the sitemap detail error plus a live inspection showing Crawl allowed = Yes and Page fetch = Successful.

1. Open the existing report's sitemap row, expand its error and record the exact detail, submission date and Last read value. Confirm the submitted URL is exactly `https://st69.lol/sitemap.xml`, not a redirecting HTTP/www variant.
2. Check GSC **Security & Manual Actions → Manual actions**. This account-only possibility has not yet been ruled out.
3. Run Test live URL on that exact sitemap and retain the result. If not already done after the previous failed submission, resubmit the same URL once. Repeated deployments or filename changes are not justified.
4. If it fails persistently while live testing succeeds and Manual actions is clear, use Search Console's feedback/help channel with the paired results and this diagnostic. Separately inspect the homepage's indexing status; don't request indexing of the XML as a webpage.

Sources:
- https://support.google.com/webmasters/answer/7451001?hl=en
- https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap

## Further engineering work

Not technically justified without new evidence: a concrete GSC sub-error, new non-200/challenge response, verified crawler failure, or configuration change. Do not upgrade Vercel logging. Do not change working DNS, security, routing, sitemap filename or XML to induce another deployment. For this single-page site, sitemap report failure alone does not demonstrate homepage indexing failure or block maintenance mode.

Final classification: **Technically healthy but GSC unresolved**. Keep the site in maintenance mode with a bounded manual GSC follow-up.

Raw request headers/bodies, JSON summaries and certificate data are retained locally at `/private/tmp/st69-final-sitemap/` for this session; temporary storage is not a permanent evidence archive.
