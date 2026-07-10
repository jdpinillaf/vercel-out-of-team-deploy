# vercel-out-of-team-deploy

A [Claude Code](https://claude.com/claude-code) skill that sets up **automatic Vercel deploys
from GitHub Actions so pushes by collaborators outside the Vercel team still deploy.**

## The problem it solves

Vercel's native Git integration and Deploy Hooks **refuse to deploy a commit whose author is not
a member of the Vercel team.** Add an external collaborator to your repo, they push, and… nothing
deploys. This blocks agencies, contractors, and open-source contributors who have GitHub access
but no paid Vercel team seat.

## The fix

Deploy with the **Vercel CLI inside GitHub Actions** instead. The CLI authenticates with a token
owned by a team member, so every deploy is attributed to that team member — not to the commit
author — and the membership check never applies. Every push deploys, no matter who authored it.

The skill walks you through the one-time setup (link, token, secret), ships a ready-to-copy
`.github/workflows/deploy.yml`, and explains how this changes your deployment URLs (and the one
`vercel alias set` step you'll want for stable preview URLs).

## Install

Copy the skill into your Claude Code skills directory:

```bash
# user-level (available in every project)
cp -r skills/vercel-out-of-team-deploy ~/.claude/skills/

# or project-level (checked into one repo)
cp -r skills/vercel-out-of-team-deploy .claude/skills/
```

Then invoke it in Claude Code:

```
/vercel-out-of-team-deploy
```

Claude reads `SKILL.md`, runs the setup steps with you, and drops the example workflow into your
project.

## What's inside

```
skills/vercel-out-of-team-deploy/
├── SKILL.md                 # the skill: problem, fix, step-by-step, URL implications, gotchas
└── assets/
    └── deploy.yml           # generic, parameterized GitHub Actions workflow (copy → .github/workflows/)
```

See [`skills/vercel-out-of-team-deploy/assets/deploy.yml`](skills/vercel-out-of-team-deploy/assets/deploy.yml)
for the example workflow.

## License

MIT — see [LICENSE](LICENSE).
