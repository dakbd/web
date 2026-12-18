# dakmail.app website

The public site for dak at dakmail.app, in `site/`: plain HTML and CSS, no framework, no build step, no JavaScript, no cookies, no third-party requests.

| Path | File | What it is |
|---|---|---|
| `/` | `index.html` | Home: what dak is, who it's for, what works today, beta invite link |
| `/pricing` | `pricing.html` | Pay-per-use note; no prices yet |
| `/sending-practices` | `sending-practices.html` | Address checks, bounces, complaints, suppression list, abuse reports |
| `/acceptable-use` | `acceptable-use.html` | Acceptable use policy (no spam, no bought lists) **DRAFT** |
| `/privacy` | `privacy.html` | Privacy policy **DRAFT** |
| `/terms` | `terms.html` | Terms of service **DRAFT** |
| any other | `404.html` | Not found page |

Also: `styles.css`, `logo.svg` and `favicon.svg` (the D1c "@ seal on the tip" mark from [branding 0001](https://github.com/dakbd/docs/blob/main/branding/0001-brand-kit.md)), `_headers` (security headers for Cloudflare Pages), `robots.txt`.

## Before going live

The legal pages are drafts written by Claude, **not legal advice**. They describe what dak does today (dakbd/core on 2026-12-18); have them checked before relying on them.

Every value still to fill is highlighted yellow on the page and marked `class="todo"` in the HTML. This must print nothing before you deploy:

```sh
grep -rn 'class="todo"' site/
```

To fill: legal name, address and country of whoever runs dak (footer, privacy, terms), server hosting provider and region, payment provider, retention periods, the liability cap period, payment and refund terms, and governing law. The contact address `hello@dakmail.app` is used everywhere; make sure that mailbox exists (Cloudflare Email Routing can forward it).

## Deploy on Cloudflare Pages

1. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git → pick `dakbd/web`.
2. Production branch: `main`. Framework preset: None. Build command: leave empty. Build output directory: `site`.
3. Custom domains → add `dakmail.app` (and `www.dakmail.app` if wanted). The domain is already on Cloudflare, so the DNS record is added for you.

Clean URLs work out of the box: Cloudflare Pages serves `pricing.html` at `/pricing` and `404.html` for unknown paths.

To preview locally: `python3 -m http.server -d site 8000`, then open http://localhost:8000 (clean URLs need the `.html` there).

## Docs

The reasoning and open questions are in [dakbd/docs design/0003](https://github.com/dakbd/docs/blob/main/design/0003-landing-page.md). The repo name `web` can be changed in GitHub settings; rename it before connecting Cloudflare Pages.
