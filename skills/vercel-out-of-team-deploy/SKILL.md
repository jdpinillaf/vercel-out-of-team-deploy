---
name: vercel-out-of-team-deploy
description: >-
  Set up automatic Vercel deploys from GitHub Actions so pushes by collaborators
  OUTSIDE the Vercel team still deploy. Vercel's Git integration and Deploy Hooks
  block deploys whose commit author isn't a team member; this skill scaffolds a
  CLI-based workflow attributed to a team token instead, so every push deploys
  regardless of who authored the commit. Use when asked to "deploy to Vercel from
  outside the team", "vercel out of team", "auto deploy for collaborators",
  "vercel github actions deploy", "vercel not deploying external commits", or
  "commits from non-team members don't trigger a Vercel deploy".
user-invocable: true
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - AskUserQuestion
---

# Vercel out-of-team auto-deploy

Scaffold a GitHub Actions workflow that auto-deploys a project to Vercel **on every
push — even when the commit author is not a member of the Vercel team.**

## 1. The problem (when to use this)

Vercel's native **Git integration** and **Deploy Hooks** refuse to deploy a commit whose
author is not a member of the Vercel team that owns the project. Practical symptom:

- You add an external collaborator to the GitHub repo.
- They push to `main` (or open a PR).
- **No deployment fires** — Vercel silently skips it because the commit author isn't on the team.

This blocks agencies, contractors, open-source contributors, and any teammate who has GitHub
access but not a paid Vercel team seat.

## 2. How the fix works

Instead of letting Vercel's Git integration watch the repo, we run the **Vercel CLI inside
GitHub Actions**. The CLI authenticates with a `VERCEL_TOKEN` that belongs to a **team member**.
Every deploy is therefore attributed to that token's owner — not to the commit author — so the
author-membership check never applies. The commit author becomes irrelevant; the push just
triggers the workflow.

> Turn OFF (or ignore) Vercel's Git integration for this project so you don't get double deploys.
> The GitHub Actions workflow becomes the single source of deploys.

## 3. Step-by-step setup

1. **Link the project locally** (once), from the project root:
   ```bash
   vercel link
   ```
   This creates `.vercel/project.json` containing `orgId` and `projectId`. You need both values.
   (You can `cat .vercel/project.json` to read them. `.vercel/` is gitignored — that's fine.)

2. **Create a Vercel token scoped to the team:**
   Vercel → **Account Settings → Tokens → Create Token** → set the scope to the **team** that owns
   the project → copy the token (shown once).

3. **Add the token as a GitHub Actions secret:**
   GitHub repo → **Settings → Secrets and variables → Actions → New repository secret**
   - Name: `VERCEL_TOKEN`
   - Value: the token from step 2.

4. **Fill the org/project IDs into the workflow** `env` block (from step 1's `.vercel/project.json`).
   These are not secret; committing them is fine. (If you prefer, add them as secrets too and
   reference `${{ secrets.VERCEL_ORG_ID }}` / `${{ secrets.VERCEL_PROJECT_ID }}` instead.)

5. **Drop the workflow file** at `.github/workflows/deploy.yml` (copy `assets/deploy.yml` from this
   skill). Adjust the branch → environment mapping (`main` → production, `stg` → preview by default).

6. **Make sure the Vercel project has env vars per environment.** In the Vercel dashboard, set your
   build/runtime env vars for **Production**, **Preview**, and — if a branch needs its own values —
   scope them to that **branch** (e.g. `stg`). `vercel pull` downloads them at build time; missing
   ones produce `undefined` in the bundle.

7. **Commit and push.** Open the repo's **Actions** tab and watch the run build and deploy. Test the
   whole point: have an **out-of-team collaborator** push a commit and confirm the deploy still fires.

## 4. What this does to your URLs

Deploying via the CLI changes how deployment URLs behave versus the native Git integration —
read this before you wire anything to a URL.

- **Every `vercel deploy` returns a brand-new, unique deployment URL** of the form
  `<project>-<random-hash>-<team>.vercel.app`. It is different on every push. Don't hardcode it.
- **`--prod` promotes the deploy to your stable production domain automatically** — your custom
  domain (e.g. `app.example.com`) and/or `<project>.vercel.app`. So production always lives at the
  same URL; only the underlying deployment hash changes.
- **Preview deploys do NOT get a stable URL by themselves.** The per-push hash URL is the only way
  to reach that build unless you pin a stable alias yourself:
  ```bash
  vercel alias set <deployment-url> <your-stable-domain> --scope=<team> --token=$VERCEL_TOKEN
  ```
  The example workflow does exactly this for the `stg` branch so testers always hit e.g.
  `myapp-stg.vercel.app` instead of a URL that changes every push.
- **Trade-off vs Git integration:** native Git integration would give you predictable per-branch
  URLs like `myapp-git-<branch>-<team>.vercel.app` for free — but that's precisely the mechanism
  that's blocked for out-of-team authors. The CLI approach trades that automatic branch URL for one
  explicit `vercel alias set` step. Production URLs are unaffected either way.

## 5. Gotchas (field-tested — these will bite you)

- **`--git-branch` is only valid with `--environment=preview`.** Vercel rejects it for production
  with `Error: Invalid request: 'target' must be "preview" when specifying a 'gitBranch'`. So the
  workflow uses `--git-branch` only on the preview path. Without it on preview, **branch-scoped**
  env vars aren't downloaded and your build gets the wrong (or missing) values.
- **Alias the preview domain AFTER every deploy.** Until `vercel alias set` runs, the stable preview
  domain keeps serving the *previous* build — you'll swear your change didn't deploy when it did.
  Always run the alias step after the preview deploy.
- **`concurrency` prevents overlapping deploys from clobbering each other.** Group by git ref with
  `cancel-in-progress: false` so two quick pushes queue instead of racing.
- **`vercel build` needs the right Node version.** Pin `setup-node` to the version your project
  builds with (the example uses 20).

## 6. Customize the example workflow

Open `assets/deploy.yml` and replace the four placeholders:

| Placeholder | Replace with | Source |
|-------------|-------------|--------|
| `<VERCEL_ORG_ID>` | your team/org id | `.vercel/project.json` → `orgId` |
| `<VERCEL_PROJECT_ID>` | your project id | `.vercel/project.json` → `projectId` |
| `[main, stg]` | your deploy branches | your branch strategy |
| `<STABLE_PREVIEW_DOMAIN>` + `<TEAM_SLUG>` | stable preview alias + team scope | Vercel dashboard |

Then confirm `VERCEL_TOKEN` exists as a GitHub Actions secret and push.
