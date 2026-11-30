# Putting the site on a domain of its own, on AWS

> **`DEPLOY_DOMAIN.md` is the recommended path.** It reaches the same printed URL on GitHub Pages,
> where the site already runs, for the price of the domain alone, and it keeps the existing
> github.io URLs working by redirect. Read this file only if you want the hosting inside your own
> AWS account.

How to register a domain, host `_site/` on AWS, and have every push to `main` publish itself. The
goal behind it: a short, permanent web address for the back page of the book, as a QR code to scan
and a line to type, so a family can open the read-aloud pages and take their parts.

The printed link is the thing that cannot be changed later. Everything here serves that.

## The judgment calls, before you start

**Is AWS the right answer?** For this site, honestly, it buys you control rather than capability.
GitHub Pages already serves `_site/`, and it supports a custom domain with free HTTPS, so you could
register the domain and point Pages at it for the price of the domain alone, with no new
infrastructure. AWS is worth doing if you want the hosting under your own account, the logs, and the
ability to grow past a static site. Both reach the same printed URL. You asked for AWS, so AWS is
what is written out below, and the domain registration in Part 1 is useful either way.

**Cost on AWS:** about $14 a year for a `.com`, plus $0.50 a month for the Route 53 hosted zone,
plus pennies for S3 and CloudFront. CloudFront's perpetual free tier covers 1TB out and 10M requests
a month, and this is a 6.3MB site. Call it $1 a month and the domain.

**Private bucket, not a public one.** There are two ways to host S3 behind CloudFront. The older one
turns on S3 "static website hosting" and leaves the bucket readable by the world. The current one
keeps the bucket private and lets only CloudFront read it, through Origin Access Control. The
private way needs ten lines of CloudFront Function to resolve `/read/01/` to `/read/01/index.html`,
which the public way does for free. That function is written out in Part 3 and is the whole of the
extra work, so take the private bucket.

**Keyless deploys.** The GitHub Action authenticates to AWS with OIDC, assuming a role scoped to
this one repository. No AWS access keys are stored in GitHub, so there is nothing to rotate and
nothing to leak.

**Leave GitHub Pages running until AWS is verified.** Two live copies for an afternoon is fine. Do
not point the canonical URL at the new domain until the new domain actually serves the site.

## Part 0: tools

The AWS CLI is not installed on this machine. On openSUSE Tumbleweed:

```sh
sudo zypper install aws-cli
```

If that package is missing or old, use Amazon's own bundle:

```sh
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o /tmp/awscliv2.zip
unzip -d /tmp /tmp/awscliv2.zip
sudo /tmp/aws/install
aws --version
```

You will also want an AWS account. Sign up at <https://aws.amazon.com/>. Do this with a card you
intend to keep, because the domain renews against it, and a lapsed domain is a dead link in a
printed book.

Once the account exists, turn on MFA for the root user, then make yourself an IAM user or use IAM
Identity Center for day to day work. Do not use root credentials for the CLI.

```sh
aws configure
```

Give it the access key for your IAM user, region `us-east-1`, output `json`.

## Part 1: register the domain

This is the part to take slowly. The rest is replaceable; the domain is printed.

### The name

**`christmastowerstory.com`**, settled. It was unregistered as of 30 November 2026. Confirm it still
is before checking out:

```sh
aws route53domains check-domain-availability --region us-east-1 --domain-name christmastowerstory.com
```

`AVAILABLE` means you can register it here and now. `UNAVAILABLE` means somebody took it in the
meantime, and Route 53 does not broker transfers of a name someone else owns, so the name would have
to be reconsidered.

### Registering it

Console path, which is clearer than the CLI for this one step:

1. Sign in, go to **Route 53**, then **Domains**, then **Registered domains**, then
   **Register domains**.
2. Type the name, **Search**, **Select** when it shows as available, **Proceed to checkout**.
3. **Duration: set this to the longest term you are willing to commit to, and at least 3 years.**
   A printed link outlives a one year registration, and a multi-year term is the cheapest insurance
   that exists against the book pointing at a parked-domain advert.
4. **Auto-renew: on.** Non-negotiable for a printed link.
5. Fill in registrant contact. **Privacy protection: on** (free at Route 53). This keeps your home
   address out of public WHOIS, which matters more than usual for a children's book with your name
   on it.
6. Accept the terms and submit.

Registration usually completes in a few minutes and can take up to a day. You get an email asking
you to **verify the registrant email address**. Click it. ICANN suspends domains whose contact email
was never verified, and that suspension would take the printed link down.

Route 53 creates a **hosted zone** for the domain automatically. That zone is where the DNS records
in Part 4 go, and it is the $0.50 a month.

### What goes on the back page of the book

See the section of the same name in `DEPLOY_DOMAIN.md`. The printed form, the QR command, and the
question about the existing Amazon QR on the series page are identical whichever way the site is
hosted.

## Part 2: the code change the move requires

`src/build.mjs` has the old host and path baked in:

```js
const BASE = process.env.SITE_BASE ?? '/ChristmasTower/';
const ORIGIN = 'https://ireaneus.github.io';
const SITE_URL = ORIGIN + '/ChristmasTower/';
```

Three problems for a root domain. `BASE` has to become `/`, which `SITE_BASE` already allows.
`ORIGIN` is hardcoded, so every `<link rel="canonical">` and every `<loc>` in `sitemap.xml` would
keep naming github.io. And `SITE_URL` re-appends `/ChristmasTower/` literally, ignoring `BASE`
altogether, so setting `SITE_BASE` alone leaves the canonicals wrong.

The fix is to let the environment supply both, keeping today's values as the defaults so the existing
Pages build is untouched:

```js
const BASE = process.env.SITE_BASE ?? '/ChristmasTower/';
const ORIGIN = process.env.SITE_ORIGIN ?? 'https://ireaneus.github.io';
const SITE_URL = ORIGIN + BASE;
```

Then the AWS build is:

```sh
SITE_ORIGIN=https://christmastowerstory.com SITE_BASE=/ npm run build
```

Build it, then confirm the canonicals and the sitemap moved, and that no `/ChristmasTower/` survives
in the output:

```sh
grep -r "ireaneus.github.io" _site | head
grep -r "/ChristmasTower/" _site | head
head -5 _site/sitemap.xml
```

Both greps should come back empty.

## Part 3: the AWS side

Names used below. Substitute your own.

- Bucket: `christmastower-site`
- Domain: `christmastowerstory.com`
- Region: `us-east-1`

### 3a. The bucket

```sh
aws s3api create-bucket --bucket christmastower-site --region us-east-1
```

Outside `us-east-1` you must add
`--create-bucket-configuration LocationConstraint=<region>`. Keep the bucket in `us-east-1` unless
you have a reason; it keeps every piece of this in one place.

Leave Block Public Access fully on, which is the default. Do not enable static website hosting. The
bucket stays private and CloudFront is the only reader.

### 3b. The certificate

**The certificate must be in `us-east-1`.** CloudFront reads certificates from that region only,
whatever region your bucket is in. This is the single most common way this setup goes wrong.

```sh
aws acm request-certificate \
  --region us-east-1 \
  --domain-name christmastowerstory.com \
  --subject-alternative-names www.christmastowerstory.com \
  --validation-method DNS
```

Then go to **ACM** in the console, in **N. Virginia**, open the certificate, and press
**Create records in Route 53**. That writes the validation CNAMEs into your hosted zone for you.
Status goes to **Issued** within a few minutes. Wait for it before making the distribution.

### 3c. The subfolder rewrite function

A private S3 origin hands CloudFront the key it asks for and nothing more. A request for `/read/01/`
asks for a key that does not exist, so without this the chapter pages all fail. The site is built
entirely out of `dir/index.html`, so this function is what makes the clean URLs work.

In the console: **CloudFront**, then **Functions**, then **Create function**. Name it
`rewrite-index`. Paste this as the code:

```js
function handler(event) {
  var request = event.request;
  var uri = request.uri;
  if (uri.charAt(uri.length - 1) === '/') {
    request.uri = uri + 'index.html';
  } else if (uri.lastIndexOf('.') < uri.lastIndexOf('/')) {
    request.uri = uri + '/index.html';
  }
  return request;
}
```

It appends `index.html` to anything ending in a slash, and to anything whose last path segment has
no dot in it, so `/read/01` and `/read/01/` both land and `/assets/art/tower.jpg` passes through.
It is written in plain ES5 on purpose, because the CloudFront Functions runtime is not Node.

**Save changes**, then **Publish** on the Publish tab. An unpublished function is not live.

### 3d. The distribution

**CloudFront**, then **Create distribution**.

- **Origin domain**: pick `christmastower-site.s3.us-east-1.amazonaws.com` from the dropdown. Take
  the plain bucket entry. If the dropdown offers an S3 *website endpoint*, that is the other
  approach, so do not take it.
- **Origin access**: **Origin access control settings (recommended)**, then **Create new OAC** and
  accept the defaults. CloudFront then shows you a bucket policy and a **Copy policy** button.
  Copy it, go to **S3**, your bucket, **Permissions**, **Bucket policy**, **Edit**, paste, save.
  That policy is what lets this one distribution read the private bucket.
- **Viewer protocol policy**: **Redirect HTTP to HTTPS**.
- **Allowed HTTP methods**: `GET, HEAD`.
- **Cache policy**: `CachingOptimized`.
- **Function associations**, **Viewer request**: `CloudFront Functions`, then `rewrite-index`.
- **Alternate domain names (CNAMEs)**: add both `christmastowerstory.com` and `www.christmastowerstory.com`.
- **Custom SSL certificate**: the certificate from 3b.
- **Default root object**: `index.html`.
- **Price class**: `Use all edge locations` is the default. Dropping to North America and Europe
  shaves cents and is fine if the audience is there.

Create it, and note the distribution's own domain, something like `d111abcdef8.cloudfront.net`, and
its ID.

Then add the 404 page. Open the distribution, **Error pages**, **Create custom error response**,
twice:

| HTTP error code | Response page path | HTTP response code |
| --- | --- | --- |
| 403 Forbidden | `/404.html` | 404 |
| 404 Not Found | `/404.html` | 404 |

Both, not just the 404. A private S3 origin answers a missing key with **403**, so the 403 row is
the one that actually catches your typos. Returning 404 as the response code matters too: a "not
found" page served with a 200 gets indexed as a real page.

### 3e. First upload

```sh
cd /home/david/Public/ChristmasTower
SITE_ORIGIN=https://christmastowerstory.com SITE_BASE=/ npm run build
npm run check
aws s3 sync _site/ s3://christmastower-site/ --delete
```

Before touching DNS, test through the CloudFront domain:

```sh
curl -sI https://d111abcdef8.cloudfront.net/            # expect 200
curl -sI https://d111abcdef8.cloudfront.net/read/01/    # expect 200, the function working
curl -sI https://d111abcdef8.cloudfront.net/read/01     # expect 200, no trailing slash
curl -sI https://d111abcdef8.cloudfront.net/nonsense    # expect 404, not 403
```

Fix anything wrong here. Debugging is far easier before the domain is involved.

## Part 4: pointing the domain at it

**Route 53**, **Hosted zones**, your domain, **Create record**. Two records, four if you want IPv6:

| Name | Type | Alias | Target |
| --- | --- | --- | --- |
| (empty) | A | yes | Alias to CloudFront distribution, your distribution |
| `www` | A | yes | Alias to CloudFront distribution, your distribution |
| (empty) | AAAA | yes | Alias to CloudFront distribution, your distribution |
| `www` | AAAA | yes | Alias to CloudFront distribution, your distribution |

Use **Alias**, not a CNAME. A CNAME cannot sit on the bare domain, and the alias is free where a
query against a normal record is not.

Propagation is usually a minute or two. Then:

```sh
curl -sI https://christmastowerstory.com/
curl -sI https://www.christmastowerstory.com/
curl -sI https://christmastowerstory.com/read/01/
```

If you want `www` to redirect to the bare domain rather than serve a duplicate, the tidy way is a
second CloudFront distribution with a CloudFront Function returning a 301. Serving both, as
configured above, is fine as long as the canonical tags name one of them, which they do: whatever
you set `SITE_ORIGIN` to. Print the same form you put in `SITE_ORIGIN`.

## Part 5: syncing GitHub to AWS automatically

### 5a. Let GitHub assume an AWS role

One-time, in IAM. **IAM**, **Identity providers**, **Add provider**, **OpenID Connect**:

- Provider URL: `https://token.actions.githubusercontent.com`
- Audience: `sts.amazonaws.com`

Then **Roles**, **Create role**, **Web identity**, choosing that provider and audience, and
restricting it to your repository. Finish the role, name it `github-christmastower-deploy`, then
open its **Trust relationships** and confirm the condition pins the repo and branch:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": { "token.actions.githubusercontent.com:aud": "sts.amazonaws.com" },
      "StringLike": { "token.actions.githubusercontent.com:sub": "repo:ireaneus/ChristmasTower:ref:refs/heads/main" }
    }
  }]
}
```

That `sub` condition is the security of the whole arrangement. Without it, any repository on GitHub
could assume this role. Keep it pinned to `refs/heads/main`.

Attach an inline policy giving it exactly what a deploy needs and nothing else:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::christmastower-site"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::christmastower-site/*"
    },
    {
      "Effect": "Allow",
      "Action": ["cloudfront:CreateInvalidation"],
      "Resource": "arn:aws:cloudfront::ACCOUNT_ID:distribution/DISTRIBUTION_ID"
    }
  ]
}
```

### 5b. The workflow

Add these three repository variables under **Settings**, **Secrets and variables**, **Actions**,
**Variables**: `AWS_ROLE_ARN`, `S3_BUCKET`, `CLOUDFRONT_DISTRIBUTION_ID`. They are not secrets, and
variables keep them out of the YAML without pretending otherwise.

`.github/workflows/aws.yml`:

```yaml
name: Deploy to AWS
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: read
  id-token: write
concurrency:
  group: aws-deploy
  cancel-in-progress: true
jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      SITE_ORIGIN: https://christmastowerstory.com
      SITE_BASE: /
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run build
      - run: npm run check
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: us-east-1
      - name: Upload hashed and static assets
        run: |
          aws s3 sync _site/ s3://${{ vars.S3_BUCKET }}/ \
            --delete \
            --exclude "*.html" \
            --exclude "sitemap.xml" \
            --cache-control "public, max-age=31536000, immutable"
      - name: Upload pages
        run: |
          aws s3 sync _site/ s3://${{ vars.S3_BUCKET }}/ \
            --delete \
            --exclude "*" \
            --include "*.html" \
            --include "sitemap.xml" \
            --cache-control "public, max-age=0, must-revalidate"
      - name: Invalidate CloudFront
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ vars.CLOUDFRONT_DISTRIBUTION_ID }} \
            --paths "/*"
```

Why it is two sync steps. The paintings and `site.js` can cache for a year, so a returning reader
downloads nothing. The HTML must not, or a reader's browser serves last week's chapter from disk
after you have fixed a sentence. `npm run check` runs before any upload, so a build that fails its
own checks never reaches the bucket.

The `--delete` on the first step is doing the real pruning. The second step's `--delete` is scoped by
its excludes and is harmless.

One `/*` invalidation per deploy. AWS gives 1,000 invalidation paths a month free, so a deploy a day
costs nothing.

### 5c. Retiring GitHub Pages

Only once the domain serves the site correctly:

```sh
git rm .github/workflows/pages.yml
```

and in **Settings**, **Pages**, set the source to **None**. Leaving both live means two indexed
copies of the book competing with each other, and the canonical tags will now be naming the AWS one.

## Before the book goes to print

- [ ] Domain registered, auto-renew on, registrant email verified, term of 3 years or more.
- [ ] `https://christmastowerstory.com/` serves the homepage.
- [ ] `https://christmastowerstory.com/read/01/` serves Chapter 1, and so does `/read/01`.
- [ ] A nonsense path returns the 404 page with a 404 status.
- [ ] `grep -r "ireaneus.github.io" _site` is empty.
- [ ] A push to `main` lands on the live site within a few minutes.
- [ ] The printed URL is the bare homepage, matching `SITE_ORIGIN` exactly, `www` or not.
- [ ] The QR scans from a printed proof, not just from the screen, and clears 300 DPI.
- [ ] Pages disabled, so only one copy is live.

## Things that will go wrong, and what they mean

| Symptom | Cause |
| --- | --- |
| Certificate cannot be selected when creating the distribution | It is not in `us-east-1`. Request it again there. |
| Homepage works, `/read/01/` gives 403 or 404 | The function is not published, or not attached to **Viewer request**. |
| Everything gives 403 | The bucket policy from the OAC step was never pasted into the bucket. |
| `AccessDenied` in the Action | The role's `sub` condition does not match the repo or branch. |
| The site is stale after a deploy | The invalidation step failed, or you are reading a browser cache. Check with `curl -sI` for `x-cache`. |
| Links and images 404 but pages load | Built without `SITE_BASE=/`, so everything points at `/ChristmasTower/`. |
| Canonicals name github.io | Built without `SITE_ORIGIN`, or the Part 2 change was not applied. |
