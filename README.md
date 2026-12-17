# YaHuy1525.github.io

Developer site root. Google Play wants two kinds of document to answer at the **root** of the website
declared on the developer profile, so they live here rather than under a project path:

| File | What it is |
|---|---|
| `app-ads.txt` | The AdMob ads.txt every monetised app must serve. Google crawls `<developer website>/app-ads.txt`. |
| `privacy-policy.html` | The privacy policy named in the Anime Pixel store listing, the Data Safety form and the app itself. |
| `index.html` | The landing page for the domain root. |

`.nojekyll` is here so GitHub serves these files exactly as written instead of running them through a Jekyll
build. That matters for `app-ads.txt`: a build step can drop or rewrite a plain text file, and this one has to
be byte-exact.

## How the policy page is made

`privacy-policy.html` is **generated**, not hand-written. Its source is `publishing/privacy-policy.md` in the
Anime Pixel repository, transformed by `tools/build_privacy_page.py`, which also strips the owner-only notes
that do not belong on a public policy page. Editing the HTML here by hand creates a second version of the
policy that can drift from the one filed in the Play Console.

```
npm run privacy:page          # regenerate publishing/hosting/ from the policy source
npm run privacy:page:check    # fail if the folder no longer matches its source
```

## Adding another app

Give it its own page name (`privacy-policy-<app>.html`), link it from `index.html`, and keep one `app-ads.txt`
at the root: the file is per developer website, and a second one anywhere else is invisible to the crawler.
