# CreditBridge

**Will your Erasmus courses count back home?** CreditBridge compares the courses you plan to take abroad with the ones they must replace at home, learning outcome by learning outcome, before you sign the Learning Agreement.

- **Live app:** https://preview-exof--creditbridge.amplify.app (preview environment for now)
- **Demo video:** _add the link here_
- **Article:** _add the Builder Center link here_
- Built for the AWS **Amplify Your Ideas** hackathon, category `#social-good`, on **AWS Amplify Gen 3** with the **aws-amplify skill** from the Agent Toolkit for AWS ([proof](docs/agent-toolkit-proof/)).

![The outcome bridge](docs/screenshots/bridge.png)

## The problem

Every Erasmus+ student signs a Learning Agreement: the courses they will take abroad (Table A) and the home courses those replace (Table B). It is supposed to guarantee recognition. In practice the match is made from course titles, under a deadline, and approved by a coordinator who has not read the host syllabus.

The Erasmus Student Network has measured the result for years. In its 2010 survey of almost 9,000 students, about one in five had to retake courses or exams after returning ([Times Higher Education](https://www.timeshighereducation.com/news/its-better-to-travel-but-erasmus-credits-can-get-lost-in-translation/417775.article)); its PRIME research found that only 66% of students with a valid Learning Agreement had their studies fully recognised ([ESN](https://esn.org/node/111)). In 2023 ESN was still asking for automatic recognition across Europe ([policy brief](https://www.esn.org/sites/default/files/news/automatic_mutual_recognition_of_learning_periods_abroad.pdf)).

Most of these failures are visible in the syllabi before departure. CreditBridge makes them visible.

## What it does

1. **Courses.** Paste the syllabus of each home course and each host course, in Romanian, Italian, Spanish, French, German or English. Exam rules and book lists are skipped automatically.
2. **Matches.** For every home course, the planner proposes the host course, or pair of host courses, that covers it best, and shows the **outcome bridge**: each home learning outcome linked to the host outcome that covers it, or marked as missing. Every match gets a verdict (likely recognised, needs a closer look, at risk) with plain reasons: outcomes not covered, credit gaps, level gaps.
3. **Trade-offs.** The planner chooses the combination that recognises the most home credits within your ECTS limit abroad, never using one host course twice, and tells you what it had to leave out and why ("over your 36 ECTS limit", "already used for Databases"), with one-click fixes. You can override any match; the rest is re-planned around your choice.
4. **Learning Agreement.** Tables A and B in the shape of the Online Learning Agreement, ready to copy, plus an evidence appendix to print or save as PDF.
5. **Coordinator review.** A private link lets the coordinator read the plan and approve each match or ask for changes, without an account. The student sees every decision next to the course.
6. **AI help (signed-in users).** Amazon Bedrock rewrites a syllabus in any language as clean English learning outcomes, and drafts the justification paragraph a coordinator needs. AI is optional: the matching engine is deterministic and runs in the browser.

No account is needed to try it: a plan lives in your browser until you save it to an account.

## Architecture

```mermaid
flowchart LR
  B["Browser<br/>Next.js pages<br/>matching engine (TypeScript)"] -->|HTTPS| H["Amplify Hosting<br/>(Gen 3, Basic plan)"]
  H --> R["Next.js route handlers<br/>/api/ai/*, /api/health"]
  B -->|"Data API + sign-in<br/>publishable key + user JWT"| D["Amplify Gen 3 backend<br/>managed PostgreSQL"]
  R -->|"user's JWT:<br/>consume_ai_credit()"| D
  R -->|"bedrock integration<br/>(scoped IAM)"| M["Amazon Bedrock"]
  C["Coordinator<br/>(no account)"] -->|"rpc get_shared_plan /<br/>submit_review + token"| D
```

| Layer | Choice |
| --- | --- |
| Web app | Next.js 16 (App Router), React 19, TypeScript, plain CSS modules |
| Hosting | AWS Amplify Gen 3, Next.js adapter, Basic (free) plan |
| Sign-in and data | Amplify Gen 3 backend: managed PostgreSQL, email and password sign-in, Data API |
| Authorisation | Row level security on every table, written in [`migrations/`](migrations/) |
| AI | Amazon Bedrock through the Amplify `bedrock` integration and the Vercel AI SDK |
| Matching | Deterministic engine in [`src/lib/engine`](src/lib/engine): multilingual concept lexicon, TF-IDF, outcome-level coverage, branch-and-bound optimiser |

### The matching engine

- **Multilingual without translation.** A lexicon of about 85 academic concepts maps surface forms in six languages to one id, so "basi di dati", "baze de date" and "databases" meet on the same feature. Remaining words are stemmed and weighted by TF-IDF across every outcome in the plan.
- **Outcome-level coverage.** Each home outcome is compared with every outcome of the candidate host course(s): covered, partly covered or missing. Coverage is the share of outcomes covered (partial counts half).
- **Groups.** Pairs of host courses are considered when together they cover a home course that neither covers alone.
- **Optimiser.** A branch-and-bound search picks one option per home course to maximise recognised credits, weighted by coverage, within the host ECTS budget and without reusing a host course. Student overrides are fixed first; the rest is planned around them.
- **Risk.** Coverage, missing outcomes, the ECTS ratio (configurable, 80% by default) and a level check (introductory abroad for an advanced course at home) give a verdict and a list of reasons.

Because the engine runs in the browser, the coordinator's page recomputes exactly what the student saw from the same data.

### Security

- Every table has row level security: students read and write only their own plans; nobody writes coordinator decisions through the Data API.
- Review links carry a 256-bit random token made in the student's browser; only its SHA-256 hash is stored. Coordinators reach the plan through two functions in a `private` schema that check the token; the Data API serves only thin wrappers in `public`.
- AI routes require a signed-in user: the route calls `consume_ai_credit()` with the user's own JWT before calling Bedrock, which also enforces a daily allowance, so a public URL cannot run up the bill.
- The syllabus text sent to the model is treated as data; prompts tell the model to ignore instructions inside it.
- Content-Security-Policy, HSTS, `X-Frame-Options: DENY` and related headers are set in `next.config.ts`.

## Run it locally

Requirements: Node.js 22.12 or later. For the backend: the latest AWS CLI v2 and Docker.

```bash
npm install
npm test            # engine tests + RLS tests on a real Postgres (PGlite)
npm run dev         # the app without a backend: guest mode, everything but accounts and AI
```

With the full local backend (sign-in, Postgres, the migrations):

```bash
aws amplifygen3 local run
```

Then check the backend end to end (it creates two test users; delete them afterwards):

```bash
AMPLIFY_BACKEND_URL=<local endpoint> AMPLIFY_BACKEND_PUBLISHABLE_KEY=hpk_v1.local \
CHECK_PASSWORD="$(openssl rand -base64 18)" node scripts/check-backend.mjs
```

## Deploy

See [docs/DEPLOY.md](docs/DEPLOY.md). In short: `aws amplifygen3 deploy` to `preview`, connect the `bedrock` integration, check, then `aws amplifygen3 deploy --env production`.

## Tests

- `tests/engine.test.ts`: multilingual features, syllabus parsing, the sample plan, the optimiser's budget and reuse rules, overrides.
- `tests/rls.test.ts`: applies `migrations/` to PostgreSQL (PGlite) with a stand-in `auth` schema and checks every policy as `anon` and `authenticated`, the review-link functions and the AI allowance.
- `scripts/check-backend.mjs`: the same checks through the real SDK against a local or preview backend.

## Running costs

See the article. The Amplify Basic plan is $0 per month; Bedrock is billed per request.

## Sample data

The sample plan uses syllabi written for this demo in the style of real course sheets. They are not official documents of any university.

## License

MIT
