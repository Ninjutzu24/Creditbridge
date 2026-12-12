# Deploying CreditBridge with the Amplify skill

The hackathon requires proof that the **aws-amplify skill from the Agent Toolkit for AWS** was installed and used to build the app. Do every step below through your coding agent (Claude Code, Kiro, Codex or Cursor) with the skill installed, and save the evidence in `docs/agent-toolkit-proof/` as you go.

## 0. Prerequisites

- An AWS account you can sign in to (the Amplify Basic plan is free; Bedrock is billed per request).
- The **latest** AWS CLI v2 (`aws amplifygen3 help` must list `create` and `deploy`).
- Node.js 24 (22.12 at least), Docker running, Git.
- This repository pushed to your GitHub account.

**Region:** the app runs in **eu-west-1 (Ireland)**, because Amplify Gen 3 is not available in eu-central-1 (Frankfurt). Make it your CLI default before deploying:

```bash
aws configure set region eu-west-1
```

## 1. Install the skill, and record it

```bash
aws login
aws agent-toolkit add-skill --skill-name aws-amplify
```

Restart your agent. Save the evidence:

- `docs/agent-toolkit-proof/01-install-skill.png`: the terminal with the command and its output.
- `docs/agent-toolkit-proof/02-skill-loaded.png`: your agent listing the `aws-amplify` skill (in Claude Code, `/skills`; in Kiro, the skills panel).

## 2. Local backend: ask your agent

Open the agent in the repository folder and send:

```text
Use the aws-amplify skill. This is a Next.js 16 app that will run on Amplify Gen 3.
amplify.jsonc already has the deploy block and backend.auth, and migrations/ holds three
migrations with grants, RLS and policies. Initialise the local backend without overwriting
those (aws amplifygen3 local init --type fullstack, no --force), start it with
aws amplifygen3 local run, confirm all three migrations are applied with
local migration list, and run local db lint. Then run scripts/check-backend.mjs against
the local stack as the README describes, show me the result, and delete the two test
users it prints.
```

Save `03-local-run.png` (migrations applied) and `04-check-backend-local.png` (all checks passed).

If `local init` changed `amplify.jsonc` (it rewrites comments), keep its version as long as `deploy` and `backend.auth` are unchanged.

## 3. Deploy to preview

```text
Use the aws-amplify skill. Check my credentials, then deploy this app to the preview
environment in eu-west-1 (Ireland). Wait for the backend to be created, give me the Visit URL, and
confirm the deployed page's scripts contain the backend URL.
```

The first deployment with a backend can wait in `Queued` while the database is created. Save `05-deploy-preview.png`.

Open the Visit URL in a browser: the sample plan, sign-up, "Save to my account", a review link opened in a private window, a decision recorded there and visible in the plan.

## 4. Turn on AI help (Amazon Bedrock)

Pick a small, cheap model: Amazon Nova Micro or Nova Lite are enough for outcome extraction. First open the model once in the Bedrock console playground in your region, so the account has access.

```text
Use the aws-amplify skill. Connect a bedrock integration to this app for the preview and
production environments, pinned with --arn to the system-defined inference profile for
Amazon Nova Lite in my region (list them with aws bedrock list-inference-profiles). The
app reads BEDROCK_REGION and BEDROCK_MODEL_ID in src/lib/ai.server.ts. Then deploy to
preview again and test POST /api/ai/extract while signed in.
```

The AI routes refuse anonymous callers and stop each user at 60 requests a day (`migrations/20261212100200_create_ai_usage.sql`), so the public URL cannot run up the bill. Save `06-bedrock.png`.

## 5. Production

Ask your agent to deploy to production. The skill makes it wait for your yes:

```text
Use the aws-amplify skill. Deploy to the production environment and give me the URL.
```

Save `07-deploy-production.png`. Put the production URL at the top of `README.md` and in `LIVE_URL` below.

## 6. Keep it live through judging (until late February)

On the free plan, a backend unused for 7 days is **paused** and serves nothing until `aws amplifygen3 backend resume`. Judges must find it live.

- In GitHub, add the repository variable `APP_URL` with the production URL (Settings, Secrets and variables, Actions, Variables). The workflow `.github/workflows/keep-alive.yml` calls `/api/health` every two days, which queries the database. Run it once by hand to check it.
- Once a week, open the app yourself.
- The page still works if the backend is ever paused: the sample plan, matching and the Learning Agreement run in the browser.

## 7. Before submitting

- `docs/agent-toolkit-proof/` holds screenshots 01 to 07, and `BUILD_LOG.md` lists, in your words, what you asked the agent and what the skill did.
- Export the agent conversation if your agent can (Claude Code: `/export`), and add it there.
- The footer link "Source code" in `src/app/layout.tsx` points at your repository.
- The repository is public, `.secrets/` and `amplify.local.json` are not committed.
