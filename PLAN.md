# Playwright E2E plan

## Goal

One place for browser E2E against guest (`shortlet-frontend`) and admin (`shortlet-admin`).

## Layout (keep it small)

```
shortlet-webapp-automations/
  PLAN.md
  README.md
  package.json
  playwright.config.ts
  .env.example
  tests/
    customer/             # one spec per guest journey, steps live in the file
    admin/                # one spec per admin journey, steps live in the file
```

To run one journey, pass the file: `npx playwright test tests/customer/home.spec.ts`.

## Tools

- `@playwright/test` + TypeScript
- `dotenv` + `.env` (gitignored)
- `@faker-js/faker` when you need fake guest / E2E admin data
- Paystack test checkout for guest pay flows
- GitHub Actions for CI

## Environments

- `CUSTOMER_BASE_URL` — live guest: `https://shortlet-frontend-eta.vercel.app`
- `ADMIN_BASE_URL` — live admin: `https://shortlet-admin-lyart.vercel.app`
- Admin specs use `ADMIN_EMAIL` / `ADMIN_PASSWORD` from `.env`
- Tenant slug `sunmade` on the apps

## Flow backlog

**Customer:** home → search → property → book/pay (Paystack) → confirmation; auth; trips; review; contact; coming soon.

**Admin (covered):** login; dashboard; bookings; availability; properties (+ create/archive); units; facilities; calendar sync; customers; messages; reviews; payments; reports; staff (+ invite); settings; account.

**Cross-app (later):** guest books → admin sees it; staff invite → accept → login.
## Project Dawn – Experiment Findings

### Objective
Investigate Playwright admin test reliability under different worker configurations, focusing on authentication, shared browser sessions, and concurrency.

### Experiments and Results

| Test | Configuration | Result | Duration |
|---|---|---:|---:|
| Dashboard, 5 repetitions | 1 worker | 5 passed | 37.5s |
| Dashboard, 5 repetitions | 2 workers | 5 passed | 26.4s |
| Wider admin suite | 2 workers | 4 passed | 13.4s |
| Wider admin suite, 3 repetitions | 2 workers | 8 passed, 4 failed | 1.1m |

### Observations
- The dashboard test passed all five repetitions under both worker configurations.
- The two-worker dashboard run completed approximately 11 seconds faster than the one-worker run.
- The wider admin suite passed once with two workers.
- During the repeated wider-suite experiment, some tests failed during admin authentication setup.
- The test setup reported: `Admin sign-in rate limited. Stop the test run and wait before retrying.`
- This indicates that authentication rate limiting affected the experiment. It does not establish that the affected dashboard, payments, or settings features were defective.
- The evidence does not yet establish that two workers meet the target of at least 95% successful executions.

### Configuration Decision
The admin project has been returned to one worker to reduce repeated authentication pressure.

Current configuration:
- Global CI workers: 2
- Admin project workers: 1

### Limitations and Next Steps
- The repeated wider-suite run was affected by authentication rate limiting.
- More controlled runs are needed to establish a reliable success rate.
- Further investigation should distinguish authentication setup failures from actual test failures.
- Final worker settings should be selected using repeatability, execution time, and resource usage—not speed alone.
### GitHub Actions CI Verification

- Workflow branch: `main`
- Workflow status: Passed
- Playwright smoke tests: 4 passed
- Playwright test execution time: 6.8 seconds
- Overall workflow duration: 1 minute 22 seconds

The committed configuration completed the smoke test workflow successfully. This confirms a successful CI run, but additional runs are needed to establish sustained reliability.
