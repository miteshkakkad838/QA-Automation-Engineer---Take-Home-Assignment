# QA Automation Assignment: Playwright + TypeScript

UI tests for **[SauceDemo](https://www.saucedemo.com)** and API tests for **[Restful-Booker](https://restful-booker.herokuapp.com)**. The repo also contains fixed versions of four flaky legacy tests and exploratory bug reports with evidence.

| Task | Where |
|---|---|
| 1. UI automation (POM, fixtures, storageState, tags) | `src/pages`, `src/fixtures`, `tests/ui` |
| 2. API automation (client layer, cleanup, negatives) | `src/api`, `tests/api`, [`docs/api-observations.md`](docs/api-observations.md) |
| 3. Debugging unreliable tests | `tests/legacy`, [`docs/legacy-tests-analysis.md`](docs/legacy-tests-analysis.md) |
| 4. Exploratory testing | `tests/exploratory`, [`docs/exploratory-notes.md`](docs/exploratory-notes.md), [`docs/bug-reports/`](docs/bug-reports/) |
| Bonus: CI + lint | `.github/workflows/playwright.yml`, `eslint.config.mjs` |

---

## 1. Setup

**Requirements:** Node.js 20+ (built with Node 22) and Git.

```bash
npm ci                                  # or: npm install
npx playwright install --with-deps chromium
cp .env.example .env                    # optional: every value has a public default
```

No secrets are needed. The default credentials are the public demo values given in the assignment (`secret_sauce`, `admin/password123`). You can override them with environment variables (see `.env.example`).

## 2. Running the tests

| What | Command |
|---|---|
| Everything | `npm test` |
| Smoke subset | `npm run test:smoke` (`npx playwright test --grep @smoke`) |
| Regression subset | `npm run test:regression` |
| UI only / API only | `npm run test:ui` / `npm run test:api` |
| Fixed legacy suite | `npm run test:legacy` |
| Legacy flakiness check | `npm run test:legacy:repeat` (`--repeat-each=10 --workers=4`) |
| Exploratory / defect tests | `npm run test:exploratory` |
| API observations (bonus) | `npx playwright test --grep @observation` |
| Exclude a tag | `npx playwright test --grep-invert @exploratory` |
| Headed / debug | `npm run test:headed`, `npx playwright test --debug` |
| HTML report | `npm run report` |
| Type-check + lint + list | `npm run check` |

Tags in use: `@smoke` (16 critical-path checks), `@regression` (full functional set), `@exploratory`, `@legacy`, `@observation`.

## 3. Project structure

```
.
├── .github/workflows/playwright.yml   # CI: typecheck + lint, then ui/api matrix, reports as artifacts
├── docs/
│   ├── api-observations.md            # Task 2 bonus: unusual API behaviour, assessed
│   ├── exploratory-notes.md           # Task 4 session notes and other observations
│   ├── legacy-tests-analysis.md       # Task 3 diagnosis, fixes, repeat-run results, practices
│   └── bug-reports/
│       ├── BUG-001-checkout-last-name.md
│       ├── BUG-002-add-to-cart-ignored.md
│       └── evidence/                  # screenshots from the exploratory session
├── src/
│   ├── api/                           # BookingClient, payload factory, response assertions, types
│   ├── config/env.ts                  # URLs + credentials (env-overridable)
│   ├── data/                          # users, product catalogue (test oracle), checkout data
│   ├── fixtures/                      # ui.fixtures.ts (page objects, shop, loginAs), api.fixtures.ts (client, token, auto-cleanup)
│   ├── pages/                         # Page Object Model + Header component
│   └── utils/money.ts
├── tests/
│   ├── auth.setup.ts                  # logs in once, saves storageState
│   ├── ui/                            # login, sorting, cart, cart-persistence, checkout, checkout-validation
│   ├── api/                           # booking-crud, booking-negative, booking-observations
│   ├── legacy/
│   │   ├── legacy.spec.ts             # corrected tests
│   │   └── original/legacy.original.ts# verbatim originals (not executed)
│   └── exploratory/                   # problem_user defects (test.fail), performance_glitch_user timings
├── eslint.config.mjs
├── playwright.config.ts
└── tsconfig.json
```

## 4. Design decisions

**Playwright projects.** `setup` logs in as `standard_user` once and saves `.auth/standard_user.json`. The `ui` project depends on it and starts each test signed in. The `api` project needs no browser. Setup dependencies run even when filtering by file or `--grep` (checked), so `npx playwright test tests/legacy` still works.

**Authentication (storageState).** Most UI tests start on the inventory page with the saved session, which is faster and keeps the focus of each test narrow. Tests that need to be signed out (login specs, other users, the legacy `login works`) use `test.use({ storageState: NO_SESSION })` and the `loginAs(user)` fixture.

**Independent tests.** Every test gets a fresh browser context, so the cart is empty at the start. The `shop` fixture asserts this, so leaked state fails fast. There is no module-level mutable state. API tests create their own uniquely named bookings.

**Page objects own locators and intent-level actions.** Examples: `addToCart(name)` waits for the button to switch to *Remove*, and `expectCartCount(n)` checks the cart. Tests read like scenarios, and a UI change means editing one file.

**Locators.** SauceDemo was **redesigned in 2026**. I mapped the live DOM during exploration, and the locators use **roles and accessible names** (`getByRole('button', { name: 'View details for …' })`, `combobox 'Sort products'`, `Cart, 2 items`). They don't rely on CSS classes or position. A product row is found by name (`BasePage.productRow`), never by index. These locators were run against a replica of the recorded DOM in local Chrome.

**Web-first assertions only.** `toHaveText([...])`, `toHaveURL`, `toHaveAccessibleName` and `toHaveCount` retry automatically. There are no `waitForTimeout` calls and no one-off `isVisible()` checks. ESLint enforces this.

**Independent oracles.** Expected sort orders and checkout totals are computed from `src/data/products.ts` (prices, 8% tax rounded to cents), never read back from the page. Checkout totals are checked two ways: against the oracle, and for internal consistency (sum of lines = item total, item total + tax = total).

**API client layer.** `BookingClient` returns raw `APIResponse`s, so each test decides what to assert. `createBookingOk` and `getTokenOk` are helpers for setup steps that must succeed. Response structure is validated by `expectBookingShape` (types plus ISO date format) without adding a schema library for such a small contract.

**API cleanup.** `createTrackedBooking` and `trackForCleanup` register IDs. A fixture teardown deletes them **even if the test fails**. A booking already deleted by the test (405) counts as clean.

**Unusual API responses.** Functional tests assert the client contract: the request is rejected and the data is unchanged. Where the status code is unconventional, the exact code is pinned in separate `@observation` characterisation tests with the raw response attached, and assessed in `docs/api-observations.md`. I don't assume these are defects.

**Known defects as `test.fail()`.** Tests describe the **correct** behaviour. While the bug exists, Playwright reports an expected failure. When it's fixed, the test "unexpectedly passes" and fails the run, which prompts removing the marker.

**Reporting.** Reporters are list, HTML and JUnit. Traces, screenshots and video are kept on failure. CI uploads the reports as artifacts.

## 5. Task 3: legacy test results

Full analysis: [`docs/legacy-tests-analysis.md`](docs/legacy-tests-analysis.md).

| Test | Root cause | Change |
|---|---|---|
| login works | Un-awaited `fill()` (race) + fixed 3 s wait + non-retrying `isVisible()` | Await everything; web-first `toHaveURL` / `toBeVisible` |
| add item to cart | Shared `cartCount` mutated by other tests; positional XPath | Local expectation, fresh context, locate by product name |
| cart has two items | `>= 0` can never fail; counted cart rows on the inventory page | Open the cart; assert exactly 2 named items |
| sort by price low to high | Only checked that prices exist, not their order | Expected order from test data; `toHaveText([...])` retries until correct |

**Repeat run:** `npx playwright test tests/legacy --repeat-each=10 --workers=4`

| Tests | Passed | Flaky | Failed | Duration |
|---|---|---|---|---|
| 41 (40 legacy + 1 setup) | _to fill in_ | _to fill in_ | _to fill in_ | _to fill in_ |

> ⚠️ **Fill this in before submitting.** The environment I built this in had no network access to saucedemo.com or restful-booker.herokuapp.com, so I couldn't run the suites against the live apps there. See *Known gaps*.

**Two practices to avoid these problems in future**
1. **Lint for the bug class.** `no-floating-promises`, `playwright/no-wait-for-timeout`, `missing-playwright-await` and `prefer-web-first-assertions` are set to *error* and run in CI before any test.
2. **Isolation plus assertions that can fail.** No shared mutable state, a fresh context or data per test, expected values from test data rather than the app, and a quick "break it to see it go red" check whenever a new assertion is written. Run new tests with `--repeat-each` before merging.

## 6. Task 4: exploratory findings

| ID | Finding | Severity | Automated |
|---|---|---|---|
| [BUG-001](docs/bug-reports/BUG-001-checkout-last-name.md) | problem_user: typing Last Name overwrites First Name, so checkout can't be completed | Critical | `test.fail()` |
| [BUG-002](docs/bug-reports/BUG-002-add-to-cart-ignored.md) | problem_user: "Add to cart" silently ignored for Bolt T-Shirt and Fleece Jacket | High | `test.fail()` |

Other observations (sorting ignored, identical product images, About link → 404) and the **performance_glitch_user** approach are in [`docs/exploratory-notes.md`](docs/exploratory-notes.md). I didn't confirm a performance defect myself, so the suite measures and attaches timings instead of claiming one. `PERF_BUDGET_MS` turns the timings into an assertion.

## 7. Known gaps and assumptions

- **Not executed against the live apps by me.** My build environment blocked outbound traffic to both demo sites. What *was* verified:
  - `tsc` (strict) and ESLint pass.
  - `playwright test --list` discovers all 78 tests (plus the auth setup step), and each tag selects the intended subset.
  - The UI locators were checked live in a browser session (DOM mapped manually) and run against a replica in local Chrome.
  - The bugs were reproduced manually with screenshots.

  Expect possible small locator or text adjustments on the first real run.
- **Login error copy not seen live:** the locked-out and wrong-password messages use the long-standing SauceDemo wording. The required-field and logged-out-guard messages were confirmed live.
- **API status codes** (observations #1–#6) are based on the documentation and known service behaviour. The characterisation tests will confirm or correct them.
- **Sort tie-break:** the two $15.99 items are expected in name order. This was observed for *low to high*; *high to low* assumes the same stable sort.
- **Restful-Booker is a shared public sandbox** that resets periodically. A reset during a run could remove a booking mid-test. Unique names and auto-cleanup keep our footprint small. The suite was not load-tested, as requested.
- **storageState expiry:** SauceDemo's session cookie is short-lived. Setup runs at the start of every run, so this only matters for very long runs.
- **Out of scope:** `error_user`, `visual_user`, the new *Dynamic Catalog* and *Generate PDF order* features, cross-browser projects (easy to add in `playwright.config.ts`), and visual regression.
- **Whitespace-only checkout input:** the spec doesn't define the expected behaviour, so I left it untested rather than writing an assertion that can't fail.

## 8. Git history

Commits are split by concern: scaffold → page objects and fixtures → UI tests → API layer and tests → legacy fixes → exploratory → CI and docs.



I used an AI assistant (Claude) to help scaffold the framework, draft tests and documentation, and map the redesigned SauceDemo DOM in a browser session. I reviewed every file and can explain the design decisions, the locator strategy, the fixture lifecycle and each legacy fix.
