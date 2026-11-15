# princelundgren — GitHub profile README

`README.md` is rendered on github.com/princelundgren for anyone visiting the profile. It is
hand-written and curated; nothing generates it.

## This repo is public

Write nothing private: no private repo names or links, accounts, machines or internal tooling. A
private repo's link is a 404 for visitors, so a closed-source product links to its public site or
store page instead.

## What goes where

- **Apps & projects**: the work the owner chose to feature, open or closed source. Only the owner
  adds or removes an entry here. One line each: name linked to where to get it (a store, plugin
  directory, marketplace, website, or the repo when that is the only place), what it does, and a
  `Source` link when the code is public, released and the name links elsewhere. Lead with the
  project's own icon, copied into `assets/` (SVG, or WebP for raster) and shown at 16×16; with no
  icon of its own, an emoji that fits. A ⭐ count is kept by hand: round it down to the ten.
- **More open source**: every other public, non-fork repo of this account, in the group that
  fits. A new repo goes here.
- Each repo appears once. Forks, `.github` and this repo stay out, and so does a public repo for
  something not released yet: `princetronics-site`, the PrinceTronics rebuild, which becomes its
  `Source` link at launch. Keep this list and the check's `grep -vxE` pattern the same.
- Describe a repo from its README, or from its description and files when it has none; its name
  doesn't say what it is.

## Keeping it current

Public repos the README doesn't mention yet, repos it lists twice, and images it points to that
don't exist; each should print nothing:

```sh
gh repo list princelundgren --visibility public --source --limit 500 --json name --jq '.[].name' \
  | grep -vxE '\.github|princelundgren|princetronics-site' \
  | while read -r repo; do grep -qF "github.com/princelundgren/$repo)" README.md || echo "$repo"; done
grep -oE 'github\.com/princelundgren/[^)/]+\)' README.md | sort | uniq -d
grep -oE 'src="[^"]+"' README.md | cut -d'"' -f2 | while read -r p; do [ -f "$p" ] || echo "$p"; done
```

Links that don't resolve; every line should start with `200`:

```sh
grep -oE 'https?://[^) ]+' README.md | sort -u | while read -r u; do
  printf '%s %s\n' "$(curl -s -o /dev/null -w '%{http_code}' -L -m 10 "$u")" "$u"; done
```

LinkedIn answers scripted requests with `999`; that line is expected. The Obsidian plugin
directory answers `200` even for a missing plugin, so open the PrinceLists link to check it.

Commit straight to `main` after `git pull --ff-only`. Check the rendered page after pushing.
