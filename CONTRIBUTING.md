# Keeping the Justified Posteriors site in sync

The site's source is on GitHub at `Asquidy/justifiedposteriors`, branch `main`. Pushing to `main` updates justifiedposteriors.com.

## One-time setup

```bash
git clone git@github.com:Asquidy/justifiedposteriors.git
cd justifiedposteriors
# Ruby 3.3.6 (see .ruby-version), then:
bundle install
```

## Every time you work on it

```bash
git pull --rebase origin main        # always start by getting the latest
# ...make your changes...
bundle exec jekyll serve             # preview at http://localhost:4000
bundle exec jekyll build             # regenerates _site/, which is what gets served
git add -A
git commit -m "Describe the change"
git pull --rebase origin main        # catch anything pushed while you worked
git push origin main
```

## Where things go

| Content | Location |
|---|---|
| Episode posts | `_posts/YYYY-MM-DD-title.md` |
| Transcripts | `_transcripts/` (helper scripts are in `scripts/`) |
| FAQ, concepts, beliefs, YouTube links | `_data/*.yml` |
| AI Buildout Lab | `ai-buildout/` |
| Belief-extraction pipeline docs | `docs/BELIEFS_PIPELINE.md` |

## Rules

1. Pull before you start and again before you push. Don't force-push to `main`.
2. Always run `jekyll build` and commit `_site/` along with your source changes. If you skip it, the live site won't change.
3. If a rebase conflicts in `_site/`, don't fix it by hand. Resolve the source files, run `bundle exec jekyll build` again, then `git add _site && git rebase --continue`.
4. If you use Claude Code or Codex, open it in the repo folder. `CLAUDE.md` there explains the site layout.
