# E2E Test Architecture

How the Playwright suite in `tooling/e2e` is meant to work, what is actually
true today, and the failure modes worth knowing before writing a spec.

The suite is one of three packages under `tooling/`, which between them own
everything that drives a browser:

| Package                               | What it is                                                                                                                                                     |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`@repo/harness`](../tooling/harness) | The world: the base Playwright config, the local Convex backend, port allocation, the seed, sign-in, and **every page object**. Registers no tests of its own. |
| [`e2e`](../tooling/e2e)               | The suite. `specs/` and a config that spreads the base and names the projects.                                                                                 |
| [`marketing`](../tooling/marketing)   | Demo clips for the pitch deck, built from the same world and the same page objects. Run on demand, never in CI. See [`demo-videos.md`](demo-videos.md).        |

The split exists so the captures cannot be run by accident. A `testDir`
pointing elsewhere would not be enough — someone eventually runs `playwright
test` from the repo root — but a package boundary is, and it also stops a
capture's assert-nothing style from being mistaken for a test.

Adapted from an external playbook written for a Next.js + Clerk + multi-tenant
app. The parts that assumed that stack have been dropped — see
[Deliberately out of scope](#deliberately-out-of-scope) for what was cut and
what would bring it back.

---

## 1. Scope

|                        |                                                                                                  |
| ---------------------- | ------------------------------------------------------------------------------------------------ |
| Runner                 | Playwright (`tooling/e2e`, package name `e2e`)                                                   |
| Project `app`          | `apps/app` — Vite + React — on a free port                                                       |
| Project `admin`        | `apps/admin` — Vite + React, the platform admin app — on a free port                             |
| Project `www`          | `apps/www` — Next.js — on a free port, `distDir` `.next-e2e`                                     |
| Project `app-convex`   | `apps/app` against a real, seeded Convex local backend                                           |
| Project `admin-convex` | `apps/admin` against the same backend (it also drives `apps/app` in a second context, see below) |
| Backend                | Convex (`packages/api/convex`), local deployment only                                            |
| Auth                   | Convex Auth, email + one-time code. Keys set per run, codes read from `emailOutbox` (§1d)        |
| Page objects           | `tooling/harness/page-objects/<app>/`                                                            |
| Specs                  | `tooling/e2e/specs/<app>/`                                                                       |

Each project pins its own `baseURL` and has its own `webServer` entry, rather
than sharing a single top-level one. That is deliberate: a shared `baseURL` is
what let defect (1) below happen — a spec asserting against the wrong app while
looking perfectly reasonable. **Put a spec in the directory of the app it
asserts against**; `testDir` is what routes it to the right server.

`apps/www` came under test on 2026-08-07, alongside the `motion` 12 → 13
upgrade. Before that it had no runtime coverage at all, which is why that
upgrade was held back from the routine dependency sweep — see §9.

Run it:

```bash
pnpm test:e2e                              # every project
pnpm --filter e2e exec playwright test --project=www
E2E_CONVEX=0 pnpm test:e2e                 # skip the backend
E2E_DOPPLER=0 pnpm test:e2e                # app servers without Doppler
pnpm --filter e2e convex:local             # just the backend, for poking at data
```

**You do not need to stop `pnpm dev`.** The suite is deliberately independent of
it — see §1b. That was not always true, and the three things that made it true
are easy to undo by accident.

---

## 1a. The Convex backend

The `app-convex` project runs against a **local** Convex deployment, never a
cloud one: global setup wipes the database to reseed it, and the local backend
is the only one that is disposable. It is also anonymous — no Convex account —
so anyone who clones this template can run the suite.

`E2E_CONVEX=0` drops the backend, its webServer and the `app-convex` project.
Use it when you only want the `app` and `www` projects, which assert on
statically-rendered chrome and client-side behaviour and never touch Convex.

### The port is chosen per run, never 3210 or the recorded one

Convex records a `(cloud, site)` port pair in each local deployment's own
`.convex/local/default/config.json` and retries it on every start. Whoever
boots first keeps 3210; the next gets 3212/3213, and so on. Neither 3210 nor
the recorded pair is safe to assume:

- **Hard-coding 3210 is a data-loss bug.** Playwright's `webServer.url` health
  check only asks _"is something answering here?"_. Another project's backend
  answers on 3210 → the app under test is handed that URL → global setup wipes
  the database to seed it. Every step succeeds and the run goes green.
- **The recorded pair goes stale once there are worktrees.** See §1c.

So `playwright.config.ts` allocates the pair fresh each run, alongside the app
ports, and passes it to `scripts/convex-local.mjs` as `E2E_CONVEX_PORT` /
`E2E_CONVEX_SITE_PORT`. `local-backend.ts` is the single place that turns it
into a URL; the recorded pair is only a fallback for tools run outside the
suite. `CONVEX_URL` overrides both but has **no default** — a default in a
`.env` is what let the right answer and the wrong one coexist in the project
this pattern came from.

### Two guards, because a name is not enough

`assertLocalBackendIdentity()` runs before anything writes:

1. **`/instance_name` vs `config.json`.** Fast and readable, and catches a
   _named_ deployment (`local-<team>-<project>`) on the wrong port.
2. **An admin-key `ping` against our own internal function.** This is the half
   that actually holds. The Convex CLI names _every_ anonymous agent-mode
   deployment `anonymous-agent`, so two projects built from this template would
   agree on the name while being different databases. Admin keys are
   per-deployment, so a foreign backend rejects ours.

Guard 2 retries for 45s, because `/version` answers as soon as the backend
process is up and before `convex dev` has finished pushing functions. That wait
is only ever paid on the error path.

### `convex dev` rewrites `packages/api/.env.local`

Configuring a local deployment rewrites `CONVEX_DEPLOYMENT` to the local one and
injects `CONVEX_URL` / `CONVEX_SITE_URL` — silently repointing an ordinary
`pnpm dev` at the disposable e2e backend. The file is gitignored, so nothing
flags it, and the failure it causes later (a dev app on an empty database) looks
unrelated. Observed here on 2026-08-07, not assumed.

`scripts/convex-local.mjs` snapshots the file, `fs.watchFile`s it and restores
on change, and restores again on exit. Restoring only on exit would leave it
wrong for the whole run — exactly when someone might restart `pnpm dev`.

### Verifying the guards

Do **not** verify by running the suite and seeing green — green is what the bug
produces. Test the guard directly with a stub standing in for a foreign backend
(one was used at `.scratch/convex-guard/` on 2026-08-07):

| Case | Setup                            | Expected                                 |
| ---- | -------------------------------- | ---------------------------------------- |
| A    | Stub reporting a foreign name    | refused, naming expected **and** found   |
| A2   | Stub reporting `anonymous-agent` | refused by the admin-key ping            |
| B    | Nothing listening                | refused, quoting **your** allocated port |
| C    | Your real backend                | passes, proceeds to seed                 |

Set `SKIP_SEED_IMPORT=true` while testing, as a second net: if the guard fails
to fire, nothing is seeded and no data is destroyed.

---

## 1b. Why the suite can run alongside `pnpm dev`

`pnpm dev` serves all three apps through portless, each on a port portless
assigns, and points `packages/api` at the **cloud** Convex deployment.
`pnpm dev:ports` serves them on free ports of its own. The suite has to avoid
all of that without asking you to shut anything down.

| Collision                  | How it is avoided                                              |
| -------------------------- | -------------------------------------------------------------- |
| Another dev server's port  | The suite asks the OS for free ports (`free-port.ts`)          |
| Next's dev lock            | Its own `distDir` (`.next-e2e`) — the lock is `<distDir>/lock` |
| Convex deployment          | Its own local, anonymous backend on its own port               |
| `convex/_generated/` churn | `convex dev --codegen disable` on the e2e backend              |
| `packages/api/.env.local`  | Snapshot + watch + restore, scoped to local repointing         |

Three of those repay a closer look:

- **The Next lock is per `distDir`, not per directory.** `next dev` acquires
  `<distDir>/lock`, so a second one on the same `.next` exits with _"Another
  next dev server is already running"_ — and a different **port does not help**,
  which is what makes it confusing. `NEXT_DIST_DIR=.next-e2e` gives the suite
  its own lock. Everything else (dev, CI, Docker, Vercel) still uses `.next`.

- **Free ports must be allocated once per run, not once per process.**
  Playwright evaluates `playwright.config.ts` in the runner _and again in every
  worker_. Allocating directly in the config gives each worker its own ports
  while the servers listen on the runner's, and every spec fails with
  `ERR_CONNECTION_REFUSED` at a _different_ high-numbered port. `stablePorts()`
  memoises through the environment, which workers inherit. This was hit for
  real on 2026-08-07 — the symptom is unmistakable afterwards and mystifying
  before.

- **The `.env.local` watcher must not be a blanket restore.** Now that a
  developer's own `convex dev` may be running and legitimately writing that
  file, the watcher only reverts a change that repoints it at a _local_ backend
  (`CONVEX_DEPLOYMENT=local:`/`anonymous`, or a `127.0.0.1` `CONVEX_URL`).
  Restoring on any difference would clobber a concurrent, correct write.

Verified on 2026-08-07 by running the full suite with `pnpm dev` up: 15/15
passed, Vite kept serving 200 on 5173, `packages/api/.env.local` was
byte-identical and still selected the cloud deployment, `convex dev` logged no
errors, and `convex/_generated/` had no uncommitted churn.

## 1c. Several worktrees at once

Parallel agents each work in their own git worktree and may all run the suite
at the same time, next to each worktree's `pnpm dev`. Each run brings up its own
Vite, Next and Convex backend, and none of them may collide.

| Shared thing                  | Per worktree?          | How collisions are avoided                                                 |
| ----------------------------- | ---------------------- | -------------------------------------------------------------------------- |
| Convex data (SQLite, storage) | Yes                    | `packages/api/.convex/local/default/` is inside the checkout               |
| Convex ports                  | No — machine-wide      | Fresh pair per run, pinned with `--local-cloud-port` / `--local-site-port` |
| Vite / Next ports             | No                     | Fresh per run, from outside the OS's ephemeral range                       |
| Next dev lock                 | Yes                    | `.next-e2e` is inside the checkout                                         |
| `packages/api/.env.local`     | Yes                    | Snapshot + watch + restore (§1a)                                           |
| Convex backend binary cache   | No — `~/.cache/convex` | Read-only once downloaded (see below)                                      |

Three things had to change for this, and each one was an observed failure:

- **The recorded Convex port is not trusted.** A worktree records whatever port
  was free when it last ran, and a sibling's backend may hold it now. Every
  anonymous agent-mode deployment is named `anonymous-agent`, so the Convex CLI
  cannot tell that sibling from its own backend. It waits for the port to free
  up and then exits with _"A local backend is still running on port …"_. So
  `convex-local.mjs` writes this run's pair into `config.json` before starting
  the CLI. That rewrite is safe because of the lock below.
- **Ports come from 20000–32000, not `listen(0)`.** Port 0 draws from the
  ephemeral range (49152+ on macOS), which is also where every outgoing
  connection gets its local port. When two suites ran at once, `next dev` hit
  `EADDRINUSE` on a port the allocator had just released. The OS never assigns
  ports in 20000–32000 on its own, so only another explicit bind could take
  one. `scripts/pick-ports.mjs` also checks each port on both `127.0.0.1` and
  `::`.
- **One backend per worktree, enforced.** `convex-local.mjs` holds
  `packages/api/.convex/e2e-backend.lock`. Two backends on one SQLite file would
  corrupt it, and a second suite in the _same_ worktree would reseed (wipe) the
  database mid-run. So a second run in one checkout fails straight away with
  _"This worktree's e2e backend is already running"_. Runs in other worktrees
  are unaffected. Playwright kills the webServer process group without letting
  it clean up, so a stale lock after a run is normal. The next run takes it over
  once the holder's pid is dead and no backend of ours still answers on the
  recorded port.

Verified 2026-09-19 with two worktrees, including one with no deployment yet:
three rounds of both suites at once, 21/21 each time. Also tested:

- **Both worktrees recording the same port (3210):** both passed.
- **Two runs in one worktree:** the second was refused with the message above
  while the first passed.
- **After each run:** no orphaned processes, and `packages/api/.env.local`
  still pointed at the cloud deployment.

**Not covered:** the first run after a Convex CLI upgrade downloads a new
backend binary into the shared `~/.cache/convex`. Two worktrees doing that at
the same moment could race on the download. If that happens, re-run.

---

## 1d. Signing in

Every page but sign-in requires an account, so most `app-convex` specs start by
signing in. Nothing about that touches a real inbox or a cloud deployment:

- **Keys, per run.** `fixtures/global-setup.ts` calls `configureAuthEnv`
  (`auth-env.ts`), which generates a fresh RS256 pair and sets `JWT_PRIVATE_KEY`,
  `JWKS` and `SITE_URL` on the local backend through its admin API. Old
  sessions die with the old key; the reseed wipes their users anyway.
- **Codes, from the outbox.** The local backend never has `RESEND_API_KEY`, so
  `convex/email/helpers.ts` writes each sign-in email to the internal
  `emailOutbox` table instead of sending it. `sign-in-codes.ts` reads it with the
  admin key. Capture `latestSignInEmail(email)` _before_ requesting a code and
  pass it to `waitForSignInCode`, so a previous code is never mistaken for the
  new one.
- **One seeded user per signing-in spec.** Requesting a code replaces the
  previous unused code for that address, so two specs signing in as the same
  seeded user in parallel break each other. Sign-up specs use an address unique
  to the run and test instead (see `specs/app-convex/sign-up.spec.ts`).
- **The OTP field's label** names both the slot group and the first slot. Locate
  the slot by role (`getByRole("textbox", { name: "Sign-in code" })`), as
  `SignInPage.getCodeInput` does.
- **Platform admins** are the `SEED_ADMINS` addresses, which `configureAuthEnv`
  puts in `PLATFORM_ADMIN_EMAILS`. One per signing-in spec, for the same reason
  as any other seeded user.
- **Account-deletion codes** go to the same outbox, so they are read the same
  way — but `latestSignInEmail` returns the latest email of _any_ kind, and
  `signInAs` has already put a sign-in code there. `deletion-codes.ts` matches
  on the subject instead (`waitForDeletionCode`). Typing the last digit submits
  on its own, so there is no button to click afterwards.
- **Notification emails arrive in the same outbox**, because the run turns the
  notification delays down to 0 s push / 3 s email (`auth-env.ts`). So "the
  latest email to this address" is no longer necessarily the one you asked for:
  every reader matches on the subject (`waitForSignInCode`,
  `waitForDeletionCode`, `waitForNotificationEmail`) rather than taking the
  newest. Keep it that way when adding another kind of email.
- **Deployment env vars are run-wide, so a spec must not set one.** Files run in
  parallel against one backend, so a spec that changed a delay would change it
  under every file beside it. Anything a spec needs from the environment belongs
  in `auth-env.ts`. The one exception is `push-keys.ts`: the VAPID keys, which
  only `notifications.spec.ts` reads, and which it puts back afterwards.
- **Push has no service to talk to**, so `notifications.spec.ts` points a seeded
  subscription at the deployment's own `/api/health`. The POST comes back 404,
  which is exactly what a real push service says about a browser that is gone,
  so the subscription is dropped — and the notification reaching any final state
  at all proves the deployment encrypted the payload and signed the VAPID JWT in
  its own runtime. That is the part unit tests cannot cover: they run on Node's
  Web Crypto, not Convex's.
  - `fakePushEndpoint()` is **unique per call**, because an endpoint is a seeded
    row like any other. `pushSubscriptions` is keyed by endpoint and read back
    with `.unique()`, so two rows sharing one URL make every lookup for it
    throw — including the one that drops it.
- **A notification's final status is not the end of its send.**
  `mutations.deliver` writes `sent` and _then_ schedules the action, so
  `waitForDelivery` returning means the send has _started_: the POST may still
  be in flight, and anything its answer causes — a 404 dropping the
  subscription — lands later still. Assert on that with the helper's `until`
  predicate, which is waited for in addition to the row settling. Never with a
  sleep: under a loaded machine it is a coin toss, which is how this was found.
- **Codes a platform admin issues** (`specs/admin-convex/sign-in-codes.spec.ts`)
  never reach the outbox: the admin app returns them instead of mailing them.
  Spend one through "I already have a code" on the app's sign-in page —
  requesting a fresh code would replace it.
- **Two apps in one spec.** A spec's `baseURL` is its project's app. To drive
  another app, open a context for it explicitly
  (`browser.newContext({ baseURL: http://127.0.0.1:${process.env.E2E_APP_PORT} })`),
  as the sign-in-codes spec does, and close it in a `finally`.

---

## 2. Known defects — all fixed 2026-07-28

Measured by running the suite on 2026-07-28, and fixed the same day. Kept here
rather than deleted: each entry records a trap that is easy to reintroduce, and
the fix only holds while the reasoning is visible.

1. ~~**The only spec is red.**~~ **Fixed 2026-07-28.** The spec asserted
   `"The Modern Monorepo"`, which lives in `apps/www` — the _other_ app.
   `specs/home.spec.ts` and `page-objects/page.ts` now assert against what
   `apps/app` actually renders (`<h1>TurboStack</h1>`, the tagline, and the
   message composer), verified by running them. See §4.

2. ~~**The suite hangs at teardown.**~~ **Fixed 2026-07-28.** `webServer.command`
   is now `pnpm exec vite --port 5173 --strictPort` with `cwd: "../app"`, so
   Vite is a direct child of Playwright rather than a grandchild behind
   pnpm → portless. A full run now exits on its own in ~2s leaving port 5173
   free. Cause in §3.

3. ~~**`reuseExistingServer: !process.env.CI`**~~ **Fixed 2026-07-28.** Now
   `false` unconditionally, paired with `--strictPort`. See §3.

4. ~~**`playwright-report/` is not gitignored.**~~ **Already resolved.** Both
   `test-results/` and `playwright-report/` are in `.gitignore`; this entry was
   stale when written. The reporter is additionally set to
   `[["html", { open: "never" }], ["list"]]` — the default `open: "on-failure"`
   serves the report and blocks the process, hanging any non-interactive run.

5. ~~**No execution path.**~~ **Fixed 2026-07-28.** Root now has
   `test:e2e` (`turbo test --filter=e2e`). `pnpm test` still excludes the
   suite, so the unit-test loop stays fast. The `e2e#test` turbo task is
   `cache: false` on purpose — `e2e` does not depend on `app` in the workspace
   graph, so apps/app's sources are absent from the task hash and a cached pass
   would survive a UI regression.

**The suite runs locally, not in GitHub Actions.** `.github/workflows/ci.yml`
is lint, typecheck and build only; it had a dedicated `e2e` job until
2026-09-19, removed because standing a browser suite up on a cold runner
against placeholder env was a recurring red build that told us nothing a local
run didn't. Run `pnpm test:e2e` before you push. Giving it a CI job again means
giving it a real deployment first — see §8 for the isolation rules that
prerequisite carries.

---

## 3. Web server lifecycle

Playwright's `webServer` config has two traps. This repo was in both; the
current config avoids them, and the reasoning is kept here so it is not undone.

### Orphaned process trees

If the dev command is a wrapper that spawns the real server, Playwright kills
the wrapper and the grandchild survives, keeps the port, and teardown hangs —
after every test has passed.

The config used to be exactly that shape:

```ts
command: "PORTLESS=0 pnpm --filter app dev",
```

`apps/app`'s `dev` script runs Vite under portless, so the chain was
**pnpm → portless → vite**. Verified at the time: after a run, a `vite.js`
process remained with `PPID 1`.

The server is now a **direct child**, on a port allocated for the run rather
than the fixed 5173 it used to claim (see §1b):

```ts
command: `pnpm exec vite --port ${APP_PORT} --strictPort`,
cwd: "../app",
```

Portless is a local-convenience proxy. The test environment should talk to Vite
on its raw port — fewer moving parts, no TLS trust, and the readiness check
points at the server rather than at a proxy in front of it.

### `reuseExistingServer` is a correctness setting, not a convenience one

If the reused server was started with different env — a different
`VITE_CONVEX_URL`, most importantly — the suite runs against a different backend
than the one it thinks it seeded, and a fully green run proves nothing. Prefer
`reuseExistingServer: false` plus `--strictPort`, so a developer's running
`pnpm dev` produces a loud "port in use" error instead of a quiet wrong answer.

Give the entry a generous `timeout` and point the health check at the raw port.
Both are applied: `reuseExistingServer: false` and `timeout: 120_000`.

---

## 4. Page Object Models drift silently

This repo's POM was written and never executed, and it was fiction: it asserted
against a page in a different app. It has since been rewritten against the real
DOM and is now executed on every push, which is the only thing that keeps it
honest.

- **An unexecuted POM is documentation of an intention, not of the app.** Treat
  any untested POM as unverified.
- **Verify against real DOM before writing locators.** Guessing costs a full
  test-run cycle per wrong guess. Reading the component source costs seconds.
- **Keep `page-objects/` mirroring the route tree** of `apps/app`, and fix it
  when routes move.
- **Prefer `data-testid`** over text or CSS classes for anything structural, per
  `CLAUDE.md` §5. Note there is currently **no `data-testid` anywhere in the
  repo** — adding them is part of the cost of the first real spec, not a
  freebie.

---

## 5. Reading the DOM efficiently

**Playwright's failure snapshots.** On failure Playwright writes
`test-results/<test>/error-context.md` containing an accessibility-tree snapshot
of the page. It is the fastest way to see what actually rendered — it is what
diagnosed defect (1) above in one read. Check it before changing a locator.

**The a11y tree collapses wrappers.** It omits non-semantic `div`s, so XPath
like `../..` derived from a snapshot may not match the real DOM. When structure
matters, query the real DOM.

**Throwaway probe specs.** For anything structural, write a temporary spec that
navigates and dumps what you need, run it once, then delete it. Put it in
`.scratch/` if it is worth keeping around for a session.

```ts
const info = await page.evaluate(() => {
  const label = [...document.querySelectorAll("*")].find(
    (el) => el.textContent?.trim() === "Send" && el.children.length === 0,
  );
  let node = label,
    chain = [];
  for (let i = 0; i < 6 && node; i++) {
    chain.push(`${i}: <${node.tagName}> children=${node.children.length}`);
    node = node.parentElement;
  }
  return chain.join("\n");
});
console.log("PROBE::" + info);
```

**Reading React state directly.** `apps/app` is React. When a control is
disabled and _no error is displayed anywhere_, stop guessing and read the state
off the fiber:

```ts
const key = Object.keys(btn).find((k) => k.startsWith("__reactFiber$"));
// walk fiber.return upward, searching memoizedProps/memoizedState for the
// state object you care about, then JSON.stringify it
```

A debugging tool, not something that ships in a test.

---

## 6. Locator pitfalls

- **Nested identical roles.** A card that renders a `<button>` inside a
  `<button>` double-counts when counted by role. Count by a **one-per-item
  anchor** — a checkbox, or content like a formatted ID — rather than by
  structure.

- **Labels not associated with inputs.** If a form renders labels as loose text
  beside nameless inputs, `getByLabel` matches nothing. Fallback:
  `getByText(label, { exact: true }).locator("xpath=following::input[1]")`.
  This is also a **real accessibility defect** — screen-reader users get the same
  unnamed fields. Fix the app rather than only working around it.

- **Visually-hidden inputs inside labels.** `.check()` fails on an `sr-only`
  input — a common shape in shadcn/Base UI radio and checkbox primitives. Click
  the wrapping label's text, which is what a user does anyway.

- **Prefer exact names over substring patterns**, especially for short generic
  words. `getByRole("link", { name: /send/i })` will find more than you meant.

- **Regex over-matching in bulk edits.** A find/replace that strips a path
  segment will also strip an identically-named directory in an import path.
  Re-run `pnpm typecheck` after any scripted rewrite.

---

## 7. Automation-hostile UI

When a UI affordance resists automation — drag-and-drop libraries that ignore
the HTML5 drag API, comboboxes with an overlaid input that swallows clicks —
**stop automating the affordance**. Look for a second supported path to the same
mutation (a detail page, a menu item, a keyboard route), drive that, and assert
the hostile UI merely _reflects_ the change. Same business coverage, without
testing whether your pointer simulation satisfies a third-party library.

Prefer this over `test.fixme`. Where `fixme` is genuinely necessary, write the
explanation in it so the gap stays visible.

---

## 8. Test data: baseline, scenarios, and parallel safety

The suite runs against **one** Convex deployment, so isolation is about
_whose rows_ a spec touches. There are two kinds of data, and a spec should
almost always want the second.

### The baseline seed — shared, read-only

`packages/api/convex/seed/e2e/fixture.ts` is rebuilt before every run
(`fixtures/global-setup.ts`). It holds the few accounts that exist for the
whole suite: the platform admins the `admin-convex` specs sign in as, and a
handful of matchmaker profiles. **Nothing may change it.** A spec that writes
to a baseline row breaks whichever other spec reads it next, and the failure
surfaces somewhere unrelated.

### Scenarios — one world per spec file

Everything else comes from `seedScenario()` (`tooling/harness/scenario.ts`), called
once in a file's `beforeAll`. It asks the backend
(`seed/e2e/mutations:scenario`) for accounts, profiles, candidates, threads
and invites under a **namespace unique to that file and run**, and hands back
a manifest of what it wrote:

```ts
let world: Scenario;

test.beforeAll(async () => {
  world = await seedScenario({
    users: [{ key: "maya" }, { key: "jane" }],
    matchmakers: [{ key: "book", ownerKey: "maya" }],
    candidates: [
      {
        key: "jane",
        matchmakerKey: "book",
        userKey: "jane",
        membership: "joined",
        messages: [{ author: "candidate", body: "hi" }],
      },
      {
        key: "lapsed",
        matchmakerKey: "book",
        membership: "left",
        membershipChangedDaysAgo: 30,
      },
    ],
  });
});

test("…", async ({ page }) => {
  await signInAs(page, world.email("maya"));
  await page.goto(`/app/mm/${world.username("book")}`);
});
```

Emails and usernames carry the namespace, so two files — and two runs of the
same file — can never write the same rows. Scenario rows are wiped by the
next run's reset, not after the file, so a failed run can be inspected.

It also reaches states the UI can't reach quickly, or at all: an invite that
has **expired** or been revoked (with a real, openable link token), a
candidate who **left** a month ago, an invitation already **emailed three
times today** (`invitesSentToday`, for the resend limit), private imported
history, notes. Seeded rows carry the audit events the product would have
written, so History reads the same as it would for real data.

### Scheduling

`fullyParallel: false`. Tests inside a file run **one at a time, in order**,
in one worker; different **files** run in parallel. So:

- Tests in a file may share what the file seeded — nothing else runs
  alongside them.
- A test that _changes_ something should still own its rows (its own
  candidate, or its own matchmaker). It keeps a failure from cascading into
  the next test in the file, and it keeps each test readable on its own.
- Files are independent by construction, so their order never matters.

**Keep a spec file under ~10 tests.** The file is the unit of parallelism, so
one long file sets the suite's floor; split by flow (`invitations`,
`invite-management`, `onboarding`), not by count.

### Watching a run

`pnpm test:e2e:observe` runs the suite headed, in one worker, with a 500 ms
pause between actions, so you can follow what a spec does. The timeouts are
stretched to match. Narrow it down the usual Playwright ways, and change the
pause with the environment variable:

```bash
pnpm test:e2e:observe specs/app-convex/invitations.spec.ts
pnpm test:e2e:observe --project app-convex -g "declining"
E2E_SLOW_MO=1000 pnpm test:e2e:observe
```

`pnpm --filter e2e test:ui` (Playwright's UI mode) is the other way in: no
pauses, but time-travel over each step.

### Signing in

`signInAs(page, email)` (`tooling/harness/session.ts`) runs the real Convex Auth
email-code flow over HTTP and writes the session into `localStorage` once,
before the page loads the app. It is about ten times faster than typing an
email and a code, and there is no inbox polling to flake.

Use the UI instead only where the sign-in screens are the subject
(`specs/app-convex/sign-up.spec.ts`, `specs/admin-convex/`), through
`signUp` / `signInToAdmin` in `tooling/harness/accounts.ts`.

**It arms the session; your next `goto` applies it.** `signInAs` deliberately
does not navigate — landing on the app as a candidate opens their first
conversation and marks it read, which is a thing several specs assert has _not_
happened yet. Every call is followed by a navigation already; one that is not
stays signed in as whoever the page was before.

**It writes before the app's own code runs, and only once.** Both halves are
there for a reason, and neither is stylistic:

- A document that boots with a session already in storage starts Convex's auth
  client on it, and that client confirms the token it found and then _rotates_
  it — `initialAuthTokenReuse` defaults to `false` — writing the new pair back.
  Writing the next person's tokens into such a live document is two writers
  over one pair of keys, and the loser is decided by which round trip finishes
  first. It lost rarely and only under load: `mobile.spec.ts` signs in twice on
  one page, and when the first person's refresh landed second the accept screen
  came back as _them_ — "You're already a member of this matchmaker." where the
  spec expected Accept and Decline. An init script lands before the document has
  run any app code, by which time the document holding the old session is gone,
  so there is no second writer to outrun.
- A script that re-ran on every navigation would silently sign the page back in
  after a sign-out, so **signing out really signs out** and a test can prove it.
  A per-call marker in `localStorage` confines each script to the first
  navigation after its own `signInAs`.

### Rules that still hold

- **Never assert on a global count or an empty table.** Another file's rows
  are in the same database.
- **Assert on rows you own** — from your scenario's manifest, never by
  guessing at a name another spec might also use.
- **Never sign in as an account another file also uses.** Requesting a
  sign-in code invalidates the previous one, so two files sharing an account
  race. Scenario accounts are unique by construction; baseline accounts are
  one per spec by hand.

---

## 9. Assertions worth having

- **Assert the business outcome, not just the UI transition.** A test named
  "sending a message persists it" that only checks the input clearing is
  overclaiming. Read your own test names back and ask whether the assertions
  justify them.
- **Assert contrasts, not just presence.** "the new row appears" is weak alone;
  "the new row appears **and** the previous one is still there" catches more.
- **Re-read from the backend.** After a mutation, reload so you are testing
  persisted state, not optimistic local state. This matters more with Convex
  than with a REST app: a reactive query updates the UI before you have any
  proof the write survived.
- **Prove the negative space.** Assert the empty state before creating a record
  — otherwise "record appears" can pass by matching pre-existing data.
- **Derive expected values from what the test created**, never hard-code names
  or IDs.

### Animation state (`apps/www`)

`apps/www` runs ~70 `motion` usages across nine landing components. Asserting
them needs care:

- **`toBeVisible()` ignores `opacity`.** It checks for a non-empty bounding box
  and `visibility`/`display`, so an element whose reveal never fired — still at
  `opacity: 0` — reads as visible. Assert `toHaveCSS("opacity", "1")` when the
  point of the test is that an animation ran.
- **Scroll with `page.mouse.wheel`, never `window.scrollTo`.** Lenis runs in
  root mode and eases the real document scroll; a programmatic `scrollTo` fights
  it, and a synthetic `WheelEvent` is untrusted and ignored outright. Use
  `LandingPage.wheel()`, which also waits for the easing to settle.
- **Never measure animation in a backgrounded tab.** A hidden page throttles
  `requestAnimationFrame` and suppresses IntersectionObserver, so every
  scroll-linked value freezes and every `whileInView` reveal stays hidden — which
  looks exactly like a broken animation library. This cost real time on
  2026-08-07 while verifying the `motion` upgrade.
- **Assert thresholds for springs, exact values only at rest.** The
  reading-progress bar settles asymptotically; `toBeGreaterThan` is honest where
  an equality assertion would be flaky.
- **A blocked dev origin looks like broken motion.** If every animation assertion
  fails at once, check the Next dev server output for `Blocked cross-origin
  request to Next.js dev resource` before suspecting the library — the page ships
  HTML and never hydrates. `allowedDevOrigins` in `apps/www/next.config.ts` must
  list whatever host the suite serves from.

---

## 10. When tests find app bugs

They will. Handle it like this:

1. **Report it precisely** — exact file/line, the measured evidence, a suggested
   fix.
2. **Keep the suite green in the meantime, but make the workaround loud.**
   Document _at the workaround_ what bug it is for and what to delete once
   fixed. Otherwise it becomes folklore nobody dares touch.
3. **Write the assertion so it fails on the specific defect.** A count-based
   test passes straight through a bug that silently drops a field.
4. **After the fix lands, verify by removing the workaround** and re-running.
   That is what proves the fix — not the suite merely still being green.

---

## 11. Working practices

- **Run headed while developing a spec** (`--headed --workers=1`). Watching it is
  how you notice a step that "passed" but did nothing.
- **Don't pipe a run's output through `tail`.** It buffers until EOF, so a
  running suite looks hung. Write to a file under `.scratch/` and read it — and
  note a pipeline's exit code is the _last_ command's, so `playwright | tail`
  always exits 0. Capture Playwright's own exit code or you will report a red
  run as green.
- **Check for orphaned servers at the end of a session.** The suite's ports
  change per run, so read them from the failure output rather than assuming
  5173 — that is now your _dev_ server and must be left alone.
- **Scratch files go in `.scratch/<task-name>/`**, per `CLAUDE.md` §2.

---

## 12. Order of work

1. Fix the web server command and `reuseExistingServer` (§3) — until teardown
   works, every run costs a manual process kill.
2. Point the POM and spec at what `apps/app` actually renders (§4).
3. Give the suite an execution path — `pnpm test:e2e` at the root, run
   locally before pushing. Without this, (2) rots again.
4. Add `data-testid` to `apps/app` as specs need them.
5. One read-only spec to shake out POM drift cheaply.
6. Namespaced write specs (§8), one flow at a time.

---

## Deliberately out of scope

Cut from the source playbook because this repo does not have the stack it
assumed. Listed with the trigger that would make each relevant again.

| Dropped                                                                  | Would matter once                                                                                                                                                                                             |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Two-tier seeding (shared read-only base + per-spec tenant fixtures)      | The schema grows a top-level tenant/org entity that specs can own                                                                                                                                             |
| Namespaced fixture manifests, accessors that throw on a miss             | There is a fixture large enough that hard-coded IDs hurt                                                                                                                                                      |
| A meta-test for the seeding mechanism                                    | A seeder exists at all                                                                                                                                                                                        |
| A `storageState` setup project that signs in once and reuses the session | Sign-in becomes the slow part of the suite. Today it's two HTTP round-trips, so each spec signs in itself (§1d)                                                                                               |
| `ConvexHttpClient.setAdminAuth` for HTTP-speed seeding                   | Per-spec seeding exists **and** is slow. Note this method is absent from Convex's public typings and would need a cast — which collides with `CLAUDE.md` §4 (no `any`). Decide deliberately, don't inherit it |
| Auth-provider redirect-URI allow-lists constraining `baseURL`            | The suite targets an app behind an OAuth provider                                                                                                                                                             |

---

## Quick reference: symptoms → causes

| Symptom                                                               | Likely cause                                                                           |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Suite hangs after the last test passes                                | Orphaned webServer process tree (§3)                                                   |
| `EADDRINUSE` on the suite's port                                      | Orphan from a previous run (§3), or a port picked from the ephemeral range (§1c)       |
| "This worktree's e2e backend is already running"                      | A second run in the same checkout — wait for the first (§1c)                           |
| "A local backend is still running on port …"                          | The Convex CLI was started on its _recorded_ port, held by a sibling worktree (§1c)    |
| Every spec fails `ERR_CONNECTION_REFUSED`, each on a _different_ port | Ports allocated per worker instead of per run (§1b)                                    |
| "Another next dev server is already running"                          | The suite lost its own `distDir`; the lock is `<distDir>/lock` (§1b)                   |
| Test passes alone, fails in parallel                                  | Two specs signing in as one seeded user, or asserting on rows they don't own (§1d, §8) |
| Everything green but proving nothing                                  | Reused dev server on a different `VITE_CONVEX_URL` (§3)                                |
| `getByLabel` finds nothing                                            | Labels not associated with inputs (§6)                                                 |
| Row counts are exactly double                                         | Nested identical roles (§6)                                                            |
| `.check()` fails on a visible control                                 | Visually-hidden input inside a label (§6)                                              |
| Locator matches one element too many                                  | Substring pattern where exact was meant (§6)                                           |
| Submit disabled, no error message anywhere                            | Read the React fiber (§5)                                                              |
