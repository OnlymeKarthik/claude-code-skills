# Claude Code Skills

Custom [Claude Code](https://claude.com/claude-code) skills I wrote to automate how I publish my own work.

| Skill | What it does |
|---|---|
| [`portfolio-article`](skills/portfolio-article/SKILL.md) | Turns a pasted write-up into a new article page on my portfolio site, with two themed layouts (Comic/day and Cinematic/night), navigation cards, a command-palette entry and a build that's ready to deploy. |
| [`safe-to-publish-review`](skills/safe-to-publish-review/SKILL.md) | Reviews a write-up before it goes public and flags anything that shouldn't be shared yet, such as unpublished results, review-status leaks, real people's data or claims the evidence doesn't support, then proposes a safer version. |

## How they work together

`portfolio-article` runs `safe-to-publish-review` first whenever an article covers research, unreleased work or real people. Only the version I approve gets built, which makes publishing a multi-step workflow:

```
paste article ─▶ safe-to-publish-review ─▶ I approve ─▶ portfolio-article
                 (flags + safer version)                (two themed pages, wiring,
                                                         lint + build, mobile checks)
```

`portfolio-article` also sets its own quality bar. It checks for no sideways scroll at 390 px, that the article text matches the source word for word, and that `npm run lint` and `npm run build` pass. It commits locally and never pushes or deploys unless asked.

**Result:** the articles on [karthikeya-ai.web.app](https://karthikeya-ai.web.app) were built with these skills.

## Install

Copy a skill folder into your Claude Code skills directory:

```bash
cp -r skills/safe-to-publish-review ~/.claude/skills/
```

`safe-to-publish-review` works in any project. `portfolio-article` is written for my portfolio's React + Vite structure, so treat it as an example to adapt.
