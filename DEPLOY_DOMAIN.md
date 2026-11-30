# Putting the site on a domain of its own

How to register a domain and serve this site from it on GitHub Pages, where it already runs. The
goal behind it: a short, permanent web address for the back page of the book, as a QR code to scan
and a line to type, so a family can open the read-aloud pages and take their parts.

The printed link is the only thing here that cannot be changed later. Everything else serves that.

`DEPLOY_AWS.md` covers the same goal on S3 and CloudFront. This is the recommended path. Read that
one only if you want the hosting inside your own AWS account.

## Why this way

- **It is already running.** `.github/workflows/pages.yml` builds `_site/` and publishes it on
  every push to `main`. Adding a domain changes no infrastructure, only where it answers.
- **The old URL keeps working.** Once a custom domain is set, GitHub redirects
  `ireaneus.github.io/ChristmasTower/` to it. Every blog URL you have given out stays good. On AWS
  you would either leave a competing copy indexed or break those links.
- **HTTPS is free and automatic.** GitHub provisions and renews the certificate.
- **Cost is the domain and nothing else.** No hosted zone, no distribution, no bill to watch.
- **The site fits easily.** Pages allows 1GB per site and a soft 100GB a month of bandwidth. This
  site is 6.3MB, so a heavy Christmas week is not close to a limit.

The repo is public, so Pages costs nothing. That matters: Pages on private repos needs a paid plan.

## Part 1: the domain

Take this part slowly. The rest is reversible; the domain is printed.

### The name

**`christmastowerstory.com`**, settled. It was unregistered as of 30 November 2026, confirmed with:

```sh
whois christmastowerstory.com | head -5
```

`No match for domain "CHRISTMASTOWERSTORY.COM"` means unregistered. Nothing reserves it, so register
it before doing anything else on this list. If the search at the registrar disagrees with the
`whois` above, somebody took it in the meantime and the name has to be reconsidered.

It carries no hyphens or digits, says itself out loud without spelling, takes the `.com` a family
audience types by reflex, and names the series rather than this one book, which matters because the
back page already promises more books.

### Where to register

**Skip Route 53 now.** It is the right registrar when AWS is hosting, because the DNS lives there
anyway. With Pages hosting, its hosted zone is $0.50 a month for nothing.

**Recommended: Cloudflare Registrar.** It sells domains at wholesale cost with no renewal markup,
which is the thing that matters on a name you intend to hold for a decade. Most registrars advertise
a cheap first year and raise the renewal; Cloudflare does not mark up either. DNS and WHOIS privacy
are free. One condition, in Part 2: leave the proxy off.

**Simpler alternative: Porkbun.** Slightly more expensive, free privacy, a plainer control panel if
you would rather not think about DNS settings at all.

### Registering it

Wherever you register:

1. **Term: at least 3 years.** A printed link outlives a one-year registration, and a multi-year
   term is the cheapest insurance that exists against the back page of the book pointing at a
   parked-domain advert.
2. **Auto-renew: on.** Non-negotiable for a printed link.
3. **WHOIS privacy: on.** Keeps your home address out of public records, which matters more than
   usual for a children's book with your name on it.
4. **Verify the registrant email when the confirmation arrives.** ICANN suspends domains whose
   contact address was never confirmed, and that suspension would take the printed link down. This
   is the most common way a domain dies quietly.

## Part 2: DNS

Two decisions first. Print the **apex** (`christmastowerstory.com`, no `www`), because it is shorter and
reads better off a page. Set `www` up anyway and let GitHub redirect it, because a fair number of
people will type it from habit.

Add these at your registrar's DNS panel. All eight apex records, not a selection:

| Name | Type | Value |
| --- | --- | --- |
| `@` | A | `185.199.108.153` |
| `@` | A | `185.199.109.153` |
| `@` | A | `185.199.110.153` |
| `@` | A | `185.199.111.153` |
| `@` | AAAA | `2606:50c0:8000::153` |
| `@` | AAAA | `2606:50c0:8001::153` |
| `@` | AAAA | `2606:50c0:8002::153` |
| `@` | AAAA | `2606:50c0:8003::153` |
| `www` | CNAME | `ireaneus.github.io` |

The `www` CNAME target is your account's Pages domain with no repository path on the end. Not
`ireaneus.github.io/ChristmasTower`. A CNAME holds a hostname and nothing more.

GitHub asks for all four A records so a dead edge does not take the site down, and recommends
keeping the A records alongside the AAAA ones rather than going IPv6 only.

**On Cloudflare, set every one of these to "DNS only", the grey cloud, not the orange one.** With
the proxy on, Cloudflare terminates TLS itself and GitHub cannot complete the challenge that issues
your certificate. Grey cloud, and Pages handles HTTPS.

### Why that CNAME does not disturb the other sites

The account serves five project sites: ChristmasTower, LivingWaters, joseph-journals, CDI and
SolaDeo. Pointing `www` at `ireaneus.github.io` looks like it aims the name at all of them. It does
not.

That record is a pointer to GitHub's Pages edge servers, not to a site. It gets the request as far
as GitHub's front door and no further. GitHub then reads the **Host header**, looks up which
repository has claimed `christmastowerstory.com` as its custom domain, finds this one, and serves it. The
repository name never travels in DNS at all.

The four A records make the same point more plainly: `185.199.108-111.153` are shared by every
GitHub Pages site on the internet. The CNAME is no different in kind. Routing is by domain claim,
never by DNS target. The other four sites keep answering at `ireaneus.github.io/<repo>/`, and the
automatic redirect in Part 4 covers only the `/ChristmasTower/` path.

Each of those projects can take a domain of its own later, with no interference between them.

### The one thing that would break the other sites

Set the custom domain on the **ChristmasTower repository only**. Never on a user-site repository.

There is no `ireaneus/ireaneus.github.io` repository today, which is what keeps this safe. If one is
ever created and given a custom domain, the docs are blunt about the consequence: "if you set a
custom domain for a user site or organization site, that same custom domain will be used for all
project sites owned by the same account." LivingWaters would begin answering at
`christmastowerstory.com/LivingWaters`.

So if you later want a personal landing page at `ireaneus.github.io`, create the repository but
leave its custom domain blank.

### Confirm DNS before touching GitHub

```sh
dig +short christmastowerstory.com A
dig +short christmastowerstory.com AAAA
dig www.christmastowerstory.com +noall +answer
```

Wait for the four addresses and the CNAME to come back. Usually a minute or two, occasionally an
hour. Do not go on until they do, because adding the domain to Pages before DNS resolves is what
leaves the certificate stuck.

The `www` line is written out in full rather than as `dig +short ... CNAME` because an empty answer
from the short form is ambiguous: it looks the same whether the record is missing or merely has not
propagated to the resolver you asked. The full form shows the whole chain:

```
www.christmastowerstory.com. 299 IN CNAME ireaneus.github.io.
ireaneus.github.io.         3599 IN A     185.199.108.153
```

Seeing the CNAME resolve on to GitHub's A records, rather than to Cloudflare's own `104.x`
addresses, is also how you confirm the proxy is off.

The surer check is GitHub's. Repository **Settings**, **Pages**, under the custom domain box:
**DNS check successful** means GitHub is satisfied, whatever your local resolver says.

## Part 3: verify the domain

**This is optional, and it lives in your account settings, not the repository's.** Those are two
different pages both called "Pages", which is easy to trip over. Repository settings is where Part 4
happens, and it has no **Add a domain** button. Go straight to:

<https://github.com/settings/pages>

1. **Add a domain**, type `christmastowerstory.com`, **Add domain**.
2. GitHub shows a TXT record, named something like `_github-pages-challenge-ireaneus`. Add it at
   Cloudflare exactly as given, on **DNS only** like the rest.
3. Back on GitHub, **Verify**.

Skipping it changes nothing about whether the site works. What it buys: if the domain's DNS ever
lapsed and pointed somewhere else, nobody could claim the name for their own Pages site. Worth the
two minutes for a name printed in a book, but it can be done any time, including after Part 5.

## Part 4: point Pages at it

Repository **Settings**, then **Pages**:

1. Under **Custom domain**, enter `christmastowerstory.com`, the apex, and **Save**.
2. GitHub rechecks DNS and begins issuing the certificate. This is usually a few minutes and can
   take up to an hour.
3. **Enforce HTTPS** stays greyed out until the certificate is issued. Come back and tick it. Do not
   skip it.

No CNAME file in the repo. The docs are explicit that with a custom Actions workflow, which is what
this repo uses, no CNAME file is created, any existing one is ignored, and none is required. Most
tutorials say otherwise because they assume branch-based publishing.

**Expect a few minutes of broken links here.** Pages now serves the site at the root of the domain,
but the build still writes every internal link as `/ChristmasTower/...`. The homepage will load with
its pictures and navigation broken until Part 5. Have Part 5 ready to push before you save the
custom domain, and the window is about two minutes.

## Part 5: flip the build to the new address

`src/build.mjs` reads both the host and the path prefix from the environment, defaulting to today's
GitHub Pages values:

```js
const BASE = process.env.SITE_BASE ?? '/ChristmasTower/';
const ORIGIN = process.env.SITE_ORIGIN ?? 'https://ireaneus.github.io';
const SITE_URL = ORIGIN + BASE;
```

`BASE` has to become `/`, and `ORIGIN` the new domain, or every `<link rel="canonical">` and every
`<loc>` in `sitemap.xml` keeps telling Google the real copy lives on github.io.

`.github/workflows/pages.yml` has the two lines ready, commented out. Set the host and uncomment:

```yaml
  build:
    runs-on: ubuntu-latest
    env:
      SITE_ORIGIN: https://christmastowerstory.com
      SITE_BASE: /
```

Check it locally first:

```sh
SITE_ORIGIN=https://christmastowerstory.com SITE_BASE=/ npm run build
SITE_ORIGIN=https://christmastowerstory.com SITE_BASE=/ npm run check
grep -r "ireaneus.github.io" _site | head
grep -r "/ChristmasTower/" _site | head
head -4 _site/sitemap.xml
```

Both greps should come back empty. Then commit and push, and the workflow publishes it.

Afterwards, put your local tree back to the Pages default so a later `npm run preview` is not
confusing:

```sh
npm run build
```

## Part 6: check it

```sh
curl -sI https://christmastowerstory.com/            # 200
curl -sI https://www.christmastowerstory.com/        # 301 to the apex
curl -sI https://christmastowerstory.com/read/01/    # 200
curl -sI http://christmastowerstory.com/             # 301 to https
curl -sI https://ireaneus.github.io/ChristmasTower/   # 301 to the new domain
```

Then open the site and click through a chapter, because a 200 on the homepage says nothing about
whether the paintings loaded.

## What goes on the back page of the book

A QR code to scan, and the bare domain to type for anyone without a phone to hand:

```
christmastowerstory.com
```

Nothing after it. Not `christmastowerstory.com/read`, because `_site/read/` has no `index.html` and
that URL 404s today. Not a deep link of any kind. The homepage is the one address that survives you
reorganising the site once a second book exists, and reorganising is exactly what you will want to
do then. Print it without `https://` and without `www`, because neither helps a reader typing it and
both make the line longer.

The QR encodes the full URL even though the printed text does not:

```sh
qrencode -o assets/series/site-qr.png -s 36 -m 2 -l H "https://christmastowerstory.com/"
```

`-l H` is the highest error correction, which is what you want for something printed small, on
uncoated paper, scanned in a lamplit living room. The code can be generated now, before the domain
resolves, because the URL is already settled and the QR does not care whether it answers yet.

### The back page already has a QR

`print/build-print.mjs` draws the closing series page from `series` in `print/book.json`, and that
layout carries exactly one QR and one URL line. Today both point at Amazon:

| Field | Current value |
| --- | --- |
| `url` | `https://www.amazon.com/dp/B0FWX3T8SM` |
| `urlText` | `amazon.com/dp/B0FWX3T8SM` |
| `qr` | `assets/series/christmas-tower-qr.png` |
| `linkLabel` | "Scan the code, or visit" |

So the website cannot simply be added there. Either it replaces the Amazon link, or
`drawSeriesPage()` grows a second code. That is a decision about the printed book, not about
hosting, and it is Dave's to settle. The Spanish edition needs the same decision made for
`print/book-es.json`, pointing at whatever Spanish landing page exists.

## Before the book goes to print

- [ ] Domain registered, auto-renew on, registrant email verified, term of 3 years or more.
- [ ] Domain verified in GitHub account settings, so the name cannot be taken over.
- [ ] Custom domain set on the ChristmasTower repository only, and the other four project sites
      still answer at `ireaneus.github.io/<repo>/`.
- [ ] **Enforce HTTPS** ticked in the repository's Pages settings.
- [ ] `https://christmastowerstory.com/` serves the homepage with its pictures.
- [ ] `https://christmastowerstory.com/read/01/` serves Chapter 1.
- [ ] `www` and the old github.io URL both redirect to the printed form.
- [ ] `grep -r "ireaneus.github.io" _site` is empty after a production build.
- [ ] A push to `main` reaches the live site within a few minutes.
- [ ] The printed URL reads `christmastowerstory.com`, with no scheme and no `www`.
- [ ] `SITE_ORIGIN` is the apex, matching what the QR encodes.
- [ ] `assets/series/site-qr.png` is 1332px square, which is 784 DPI at the 1.7in the series page
      draws it, so it clears the build's 300 DPI floor.
- [ ] The QR scans from a printed proof, not just from a screen, and lands on the homepage.
- [ ] The back page question below is settled, and `print/book-es.json` too.

## Things that will go wrong, and what they mean

| Symptom | Cause |
| --- | --- |
| Pages says the domain is improperly configured | DNS has not propagated, or an A record is missing. Recheck with `dig` and re-save the domain. |
| **Enforce HTTPS** stays greyed out for hours | On Cloudflare, the proxy is on. Set every record to DNS only. Otherwise a CAA record on the domain is refusing Let's Encrypt. |
| Homepage loads, pictures and links 404 | Part 5 was not done, so the build still writes `/ChristmasTower/` paths. |
| Canonicals name github.io | `SITE_ORIGIN` is not set in the workflow. |
| `www` does not work | The CNAME points at `ireaneus.github.io/ChristmasTower` instead of `ireaneus.github.io`. |
| Custom domain keeps emptying itself | A CNAME file in the artifact fighting the setting. This repo publishes by workflow, so delete the file; it is ignored anyway. |
| The site is stale after a push | Check the Actions tab. `npm run check` fails the build before publishing, which is deliberate. |
| Another project site starts answering under this domain | A custom domain was set on an `ireaneus.github.io` user-site repository. Clear it there and set it on ChristmasTower instead. |

Sources for the DNS values and the CNAME file behaviour:
[Managing a custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site),
[Verifying your custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages),
[Securing your site with HTTPS](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https).
