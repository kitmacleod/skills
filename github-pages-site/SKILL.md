---
name: github-pages-site
description: Use when setting up, publishing, checking or standardising a GitHub Pages site (Quarto or plain HTML), or when a Pages site is not live, out of date, or set up differently from the others.
---

# GitHub Pages site

One setup for every site, so that they are all maintained the same way. GitHub Actions builds the site and publishes it. Built files are never committed. Quarto and HTML sites use the same workflow and differ only in the build step.

Pick the job:

- **New site, or a site not live yet:** "Set up a site".
- **Several existing sites, or "which ones differ?":** "Audit". Changes nothing.
- **Bring an existing site into line:** "Migrate". Only for sites the person has named or agreed to.

## The standard

| Part | Standard |
|---|---|
| Pages source | GitHub Actions |
| Workflow | `.github/workflows/publish.yml`, with a `build` and a `deploy` job |
| Built site | `_site/`, listed in `.gitignore` |
| Quarto | pinned to `1.11.10` in the workflow |
| Actions | `checkout@v7`, `quarto-actions/setup@v2`, `upload-pages-artifact@v5`, `deploy-pages@v5` |
| Address | `https://OWNER.github.io/REPO/`, the same in `site-url` or the canonical link, and in the README |
| Publishing switches | none: no `PUBLISH` variable, no `gh-pages` branch, no committed `docs/` build |
| Visitor counts, if wanted | one `goatcounter.html` file, and a footer line saying visits are counted with GoatCounter, without cookies |

Use these versions even if a newer one exists. Moving to a newer version is a separate job: change this skill, then every site. If a version here no longer works, tell the person and propose the change to this skill.

## The workflow

Copy it whole. Change only the parts marked `SITE`.

```yaml
name: Publish site

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      # SITE: this site's own tests and dependencies go here, if it has any.

      # SITE: keep one of the two build steps.
      # Quarto:
      - uses: quarto-dev/quarto-actions/setup@v2
        with:
          version: 1.11.10
      - run: quarto render
      # Plain HTML: list every file and folder the pages use, and nothing else.
      - run: |
          mkdir _site
          cp -r index.html styles src images _site/

      - name: Check that there is a home page
        run: test -f _site/index.html
      - uses: actions/upload-pages-artifact@v5
        with:
          path: _site

  deploy:
    needs: build
    if: github.ref == 'refs/heads/main' && github.event_name != 'pull_request' && github.event.repository.has_pages
    runs-on: ubuntu-latest
    permissions:
      pages: write
      id-token: write
    concurrency:
      group: pages
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v5
```

The `has_pages` test skips `deploy` until Pages is switched on, so a green run does not prove that the site is live.

**Quarto sites** set `output-dir: _site` and `site-url` in `_quarto.yml`. If pages run R or Python, set `freeze: auto`, render locally and commit `_freeze/`, so that the workflow needs no R or Python.

**GoatCounter:** `goatcounter.html` holds the line below. Quarto sites load it with `include-after-body: goatcounter.html`. HTML sites paste the line before `</body>` on each page. The code is the repository name unless the person gives another.

```html
<script data-goatcounter="https://CODE.goatcounter.com/count" async src="https://gc.zgo.at/count.js"></script>
```

## Set up a site

1. **Settle the repository name first.** It is part of the address, and renaming later breaks links.
2. Add the site, the workflow, `.gitignore`, and a README saying that a push to `main` publishes the site.
3. Build it locally if you can, then push. Check that the `build` job passes.
4. Send the person the message below, with real links. Leave out lines that don't apply. Don't add steps or reword button names, because the steps should look the same for every site.
5. When they say it's done, start the workflow yourself: `gh api -X POST repos/OWNER/REPO/actions/workflows/publish.yml/dispatches -f ref=main`.
6. Verify (below), then send the live link.

> The site is built. To put it live:
> 1. **Make it public** (skip if it already is): open `https://github.com/OWNER/REPO/settings`, scroll to **Danger Zone**, and click **Change visibility**.
> 2. **Switch on Pages:** open `https://github.com/OWNER/REPO/settings/pages`. Under **Build and deployment**, set **Source** to **GitHub Actions**. There is no save button.
> 3. **Visitor counts:** register the code `CODE` at `https://www.goatcounter.com/signup`, or add it to your existing GoatCounter account.
>
> Tell me when that's done. I'll publish it and check that it loads.

If you can't start the workflow, add: open `https://github.com/OWNER/REPO/actions/workflows/publish.yml`, click **Run workflow**, then the green **Run workflow** button. Don't suggest **Re-run all jobs** here: a re-run reuses the details of the original event, from before Pages was switched on, and can skip `deploy` again.

## Verify

Say that a site is live only after all of these:

- The newest run's `deploy` job succeeded, not skipped.
- The address returns 200 and shows the change just made.
- One inner page, one image and the stylesheet load.
- `site-url` or the canonical link matches the real address.

| Symptom | Cause |
|---|---|
| Green run, 404 | `deploy` was skipped: Pages is off. Do step 2 of the message, then a new run |
| "not allowed to deploy to github-pages due to environment protection rules" | The site used to publish from another branch. Send the "Allow `main` to publish" step in Migrate, then start a new run |
| Site is live but old | Pages still serves a branch: check **Source** |
| A scheduled job commits, but nothing publishes | Pushes made with `GITHUB_TOKEN` don't start workflows. Have the job start `publish.yml` with `workflow_dispatch` |

## Audit

Read-only. List the person's repositories, leave out forks and archived ones, and clone the rest into an empty folder (`git clone --depth 1 --no-single-branch`). From that folder run this with `bash`, changing `OWNER`:

```bash
OWNER=owner
for r in */; do r=${r%/}; (
  cd "$r" || exit
  code=$(curl -s -o /dev/null -w '%{http_code}' -L -m 20 "https://$OWNER.github.io/$r/")
  q=$(git ls-files | grep -E '(^|/)_quarto\.yml$' | head -1)
  html=$(git ls-files | grep -E '^(docs/)?index\.html$' | head -1)
  [ "$code" = 200 ] || [ -n "$q" ] || exit      # not a site
  w=$(grep -lE 'deploy-pages|target: gh-pages' .github/workflows/*.y*ml 2>/dev/null | head -1)
  if [ -n "$w" ] && grep -q deploy-pages "$w"; then route=actions
  elif [ -n "$w" ]; then route=gh-pages-branch
  else route=committed-files; fi
  diff=
  [ $route = actions ] || diff="$diff route;"
  if [ -n "$w" ]; then
    [ "${w##*/}" = publish.yml ] || diff="$diff workflow is ${w##*/};"
    grep -q 'vars\.' "$w" && diff="$diff needs a variable;"
    grep -q workflow_dispatch "$w" || diff="$diff no manual run;"
    old=$(grep -oE '(checkout@v[1-6]|upload-pages-artifact@v[1-4]|deploy-pages@v[1-4])\b' "$w" | sort -u | tr '\n' ' ')
    [ -z "$old" ] || diff="$diff old $old;"
    if [ -n "$q" ]; then
      v=$(grep -A3 'quarto-actions/setup' "$w" | grep -oE '[0-9]+\.[0-9]+\.[0-9]+' | head -1)
      [ "$v" = 1.11.10 ] || diff="$diff quarto ${v:-not pinned};"
    fi
  fi
  if [ -n "$q" ]; then
    u=$(grep -oE 'site-url: *[^ ]+' "$q" | sed 's/site-url: *//; s/"//g; s:/$::')
    [ "$u" = "https://$OWNER.github.io/$r" ] || diff="$diff site-url ${u:-missing};"
  fi
  grep -rqE 'gc\.zgo\.at|goatcounter\.com/count' --exclude-dir=.git . || diff="$diff no visitor counts;"
  echo "$r | $([ -n "$q" ] && echo Quarto || echo HTML) | $code | $route |${diff:- matches}"
) & done; wait
```

The Pages **Source** setting isn't in the files, so `route` is inferred from them. Where a result is odd, compare the live page with the repository. A missing counter may be deliberate: report it, don't add it.

Report one table: site, type, route, what differs. Order it by what causes the most upkeep: sites with committed builds or a `gh-pages` branch first, then variables and unpinned Quarto, then old action versions and names. Then ask which sites to migrate, and suggest one simple site to go first.

## Migrate

One site at a time, each on a branch with a pull request.

1. Record the address of the home page and two inner pages. **These addresses must still work afterwards.** If the site lives at `/REPO/docs/`, build into `_site/docs` and copy the root redirect page to `_site/index.html`.
2. Read all the workflows. Keep tests, data steps and scheduled jobs. If you rename the workflow or its file, search the other workflows for the old name (`workflow_run`, `gh workflow run`) and update them.
3. Put in the standard workflow, moving the site's own steps into the `SITE` slot. Set `output-dir: _site` and add it to `.gitignore`.
4. For a site that commits its build, first check that nothing in the built folder was written by hand, then remove it with `git rm -r` in the same pull request. Remove it from disk too, or Quarto can copy the old build into the new one. Delete a `.nojekyll` that is no longer used.
5. Build locally and compare the list of files with the live site's.
6. After the merge, if the source was a branch, send step 2 of the message above. A failed `deploy` before that change is harmless: the old site stays up. If the site used a `gh-pages` branch, send this step too, because GitHub lets only that branch publish until `main` is added:

   > **Allow `main` to publish:** open `https://github.com/OWNER/REPO/settings/environments` and click **github-pages**. Under **Deployment branches and tags**, click **Add deployment branch or tag rule**, type `main`, and click **Add rule**.

7. Start the workflow, then verify, including the addresses from step 1.
8. Delete an old `gh-pages` branch only after the new site is verified and the person agrees.
