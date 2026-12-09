# www.ganttscope.com

The website for GanttScope Schedule Viewer: plain HTML and CSS, no build step, hosted on GitHub Pages from the
`main` branch.

| Page | File |
|---|---|
| Home | `index.html` |
| Privacy policy (the Microsoft Store listing links here) | `privacy/index.html` |
| Support (the Store listing links here) | `support/index.html` |

The logo, icons and screenshots come from the app's repository: `branding/` (regenerated with `wkschd lockup`) and
the opt-in `WebsiteShots` test (`GANTTSCOPE_SITE_SHOTS=1`, written to `out/site`). The Inter font is served from
`assets/fonts` under the SIL Open Font Licence (`assets/fonts/OFL.txt`). The site loads nothing from other services
and has no cookies or analytics; keep it that way, or update the privacy policy.

## When the app is live in the Microsoft Store

In `index.html`, the line

```html
<span class="button" aria-disabled="true">Coming soon to the Microsoft Store</span>
```

appears twice (in the hero and in the "Get GanttScope" section, each under a comment pointing here). Replace both
with a link to the listing, using the Store ID from Partner Center (Product identity, a 12-character ID such as
`9NXXXXXXXXXX`):

```html
<a class="button" href="https://apps.microsoft.com/detail/9NXXXXXXXXXX">Get it from the Microsoft Store</a>
```

The same goes for the "Mac: coming soon" button in the "Get GanttScope" section once the Mac version ships.

The small script at the end of `index.html` underlines the header link for the section on screen.
It runs in the page and loads nothing.

## Domain

`CNAME` holds `www.ganttscope.com`. DNS at the registrar:

| Type | Host | Value |
|---|---|---|
| CNAME | `www` | `johnnyqqian.github.io` |
| A | `@` | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |

With both, `ganttscope.com` redirects to `www.ganttscope.com`. Then tick **Enforce HTTPS** in the repository's
Settings › Pages once GitHub has issued the certificate.
