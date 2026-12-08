# The architecture of tehas-polyfill

Kind: explanation

The repository's architecture description, after arc42 (tehas-standard
std4, repository conventions section 2.1). Sections 2, 4, 6, 7 and 12 are
left out; section 11 lists the counts above zero.

## 1. Introduction and goals

tehas-polyfill holds pi extensions that give tehas a pi-rukas feature
before a pi-rukas release ships it. Each one is a package under
`packages/`, loads into the child sessions pi-rukas spawns through pi's
public hooks, and is removed once pi-rukas has the feature natively.
Two packages ship today:

- `packages/issue-comments`: injects the issue's and its pull requests'
  comments into each child session, from the host's `comments.json`.
  Upstream `trail-openers/pi-rukas#2020`, feature `issueComments`, state
  `released` (shipped in pi-rukas v0.14.100).
- `packages/project-knowledge`: asks a project knowledge source the host
  names for a short block of hypotheses, once per child session, and
  injects it as one message. Upstream pending, feature
  `projectKnowledge`, state `active`.

Beside them, `scripts/` holds the two tools that keep the polyfills from
going quietly permanent: the capability probe (`capability_probe.ts`) and
the upstream tracker (`track.ts` with its libs).

Stakeholders: the people who run a tehas cycle and read what a child
session sees; the pi-rukas maintainers (trail-openers/pi-rukas), whose
issue is each polyfill's specification; tehas, whose capability check
accepts the image label `tehas.rukas.polyfills` as an alternative to the
native feature; and the operator, who builds a polyfill into an image and
names it in that label. tehas installs none of this itself.

Quality goals:

1. **True to upstream.** A polyfill does what its upstream issue
   specifies and no more, built only on pi's public hooks. What it
   cannot match is written in its README, never patched around.
2. **Never quietly permanent.** Each `polyfill.json` carries a state
   (`active`, `merged`, `released`, `declined`) kept true by the tracker
   and its pull requests; the probe fails a run when a pi-rukas release
   lists a feature a record still calls active.
3. **Deterministic per pull request.** The tests and the probe run
   offline through seams and fixtures; the live `gh` calls stay in the
   scheduled `track.yml`.
4. **One change, one place.** Each piece of knowledge has one owner, and
   the architecture test holds it there.

## 3. Context and scope

The repository has no external API in the contract sense: no
`docs/contract.md`, no `api/`, nothing outside it reads its files or
calls its programs. The two scripts' flags and exit statuses are written
in `scripts/README.md` and are used today only by this repository's CI
and by people following `PROCESS.md`; a script takes its contract
document when some other part starts calling it.

It reads surfaces other parts own:

| Surface | Owner | What this repository takes from it |
| --- | --- | --- |
| The pi extension API (`@earendil-works/pi-coding-agent`: `ExtensionAPI`, `BeforeAgentStartEvent`; a types-only devDependency, provided at runtime by the host) | pi-rukas | the `before_agent_start` hook both polyfills register on, and the custom message they return |
| The run's environment (`PI_ENSEMBLE_EXTRA_IMAGE_DIRS`, `PI_ENSEMBLE_KNOWLEDGE_ISSUE`, `PI_ENSEMBLE_WORKSPACE_ROOT`, `PI_ENSEMBLE_ROLE`) | tehas, the runner | where the comments blob sits, the issue number, the child's role |
| `manifest.json` and `comments.json` in the image directories | tehas writes them; this repository only reads | the comments to inject (issue-comments) |
| The driver's work-state file `.pi/work-state/<N>.json` | the pi-rukas driver | the issue number and the step (project-knowledge) |
| A project knowledge source named by the host (HTTP, bearer token from the environment) | the operator's host | the block of hypotheses (project-knowledge) |
| pi-rukas releases, the upstream issue, open titles, via the `gh` CLI | GitHub | what the tracker decides on and what the probe reads (`extension/src/headless/capabilities.ts` at each tag) |

Context, at the C4 context level:

```mermaid
flowchart LR
  tehas[tehas] -->|writes| blob[comments.json + manifest.json]
  tehas -->|exports| env[the run's environment]
  operator([the operator]) -->|builds in, names in the label| image[sandbox image]
  image -->|pi loads| ext[polyfill extensions]
  blob --> ext
  env --> ext
  ext -->|one injected message| child[pi-rukas child session]
  ext -->|one request| source[project knowledge source]
  sched[the scheduled tracker] -->|gh| gh[GitHub: releases, issue, PRs]
  sched -->|proposal PRs| repo[this repository]
```

## 5. Building block view

### 5.1 Modules

| Module | What it knows |
| --- | --- |
| `packages/issue-comments/index.ts` | the extension shell: register `before_agent_start`, latch once per session, the only writer of the two stderr lines, the injected custom message |
| `packages/issue-comments/read.ts` | the blob reader: the `PI_ENSEMBLE_EXTRA_IMAGE_DIRS` name, the manifest and blob rules, the integrity checks; every failure is a reason string, nothing throws (spec S3, S9) |
| `packages/issue-comments/render.ts` | pure: the message shape, the labels, the 4,000-character cut, the 64 KB cap (spec S4, S9) |
| `packages/issue-comments/types.ts` | every shared shape of the package (spec S9) |
| `packages/issue-comments/test/*` | the tests on fakes: a fake `ExtensionAPI`, real scratch directories |
| `packages/project-knowledge/index.ts` | the extension shell: ask once per session, hold the time limit, never throw, one line on stderr |
| `packages/project-knowledge/fetch.ts` | the one request: `fetch` with an `AbortSignal` and a racing timer, one try |
| `packages/project-knowledge/inputs.ts` | the environment inputs: endpoint, bearer token, timeout bounds, loopback hosts |
| `packages/project-knowledge/issue.ts` | finding the issue number: the env name, the driver's work-state file, git as the last resort |
| `packages/project-knowledge/render.ts` | pure: the answer's check, the cleaning and the cut, the block; a source's text never reaches a line |
| `packages/project-knowledge/request.ts` | pure: the request body, exactly the issue's fields and its title as search words |
| `packages/project-knowledge/roles.ts` | pure: the per-step table of the upstream issue, and how a role reaches its row |
| `packages/project-knowledge/types.ts` | every shared shape of the package |
| `scripts/lib/decide.ts` | the tracker's decision core: one record plus the upstream state names the PRs and issues to file; it files nothing and never repeats an open title (spec S7) |
| `scripts/lib/state.ts` | the tracker's own state: reading `packages/*/polyfill.json`, the patch proposal, the open-title idempotence, the record's age from git |
| `scripts/lib/forge.ts` | the tracker's calls out: the `gh` and `git` argument lists, their runners, and the seams `runTrack` takes; it decides nothing and never merges |
| `scripts/lib/releases.ts` | pi-rukas release tags: which tags are releases, the newest, the from-to window |
| `scripts/lib/types.ts` | every shared shape of the tracking scripts (spec S9) |
| `scripts/track.ts` | the entry: records, then `decide.ts`, then `forge.ts`; the exit statuses |
| `scripts/capability_probe.ts` | one line per (polyfill, release), `gh` or fixtures; exits 1 when a release lists a feature a record still calls active (spec S6) |
| `scripts/fixtures/` | real upstream capability snapshots; one synthetic file used only by tests |

Component view, at the C4 component level, the two runtimes apart: inside
a child session each `index.ts` drives its pure modules; on the
schedule `track.ts` drives `decide.ts` and `forge.ts`, and on every pull
request the probe drives `releases.ts`.

### 5.2 The knowledge map

Each piece of knowledge, its owner, where else it is known, and the
check that holds it there (counts from `.tehas/architecture.toml`).

| Knowledge | Owner | Also known in | Check, count |
| --- | --- | --- | --- |
| The env name `PI_ENSEMBLE_EXTRA_IMAGE_DIRS` and the blob's file names | `packages/issue-comments/read.ts` | the spec S2, S3 (the specification, not code) | no check counts it |
| The comment item shape and its six sources | `packages/issue-comments/types.ts` | the spec S2, S9 | `model-pure`, 0 |
| The injected message: block shape, cut, cap | `packages/issue-comments/render.ts` | the spec S4, S9 | `model-pure`, 0 |
| The failure reason strings | `packages/issue-comments/read.ts`; `index.ts` alone prints them | the spec S9; the plan's ruling | no check counts it |
| The knowledge request body and the answer's check | `request.ts`, `render.ts` (project-knowledge) | the upstream issue, once filed | `model-pure`, 0 |
| The role-to-step table | `packages/project-knowledge/roles.ts` | the upstream issue, once filed | `model-pure`, 0 |
| The release tag grammar and the window | `scripts/lib/releases.ts` | `scripts/README.md` (the probe's flag help) | no check counts it |
| The capability file's location upstream | `scripts/capability_probe.ts` | `scripts/README.md`; the plan's ruling | no check counts it |
| The `gh` and `git` argument lists | `scripts/lib/forge.ts` | nowhere else | no check counts it |
| The tracking decision rules | `scripts/lib/decide.ts` | `track.ts` only calls it | `model-pure`, 0 |
| The pi hooks used (`before_agent_start`) | the two `index.ts` | the READMEs, `PROCESS.md` step 3 | no check counts it |
| The polyfill state set (`active`, `merged`, `released`, `declined`) | `AGENTS.md` rule 3, the `polyfill.json` files, the tracker | `PROCESS.md` | no check counts it |
| Escape hatches in test fakes | `packages/issue-comments/test/extension.test.ts` | the ratchet's why | `ts-escape`, 2 (section 11) |
| The kit | nothing here draws a page | `scripts/architecture_test.py`'s fixture data | `kit-copy`, 1 (section 11) |

### 5.3 Ports, adapters and fakes

The pi host surfaces each polyfill hooks, and the tracker's suppliers,
each behind one module with its fake:

| Port | Adapter | Fake |
| --- | --- | --- |
| The pi extension API (injected at runtime; typed by the types-only devDependency) | each package's `index.ts`, through `pi.on("before_agent_start", ...)` | the fake `ExtensionAPI` in `packages/issue-comments/test/extension.test.ts` and `packages/project-knowledge/test/extension.test.ts`: records handlers, fires events |
| The comments blob (the host writes, the reader reads) | `packages/issue-comments/read.ts` (`node:fs`, `node:crypto`) | real scratch directories with fixture manifests and blobs, in the reader's and the integration's tests |
| The run's environment | `imageDirs(env)`; `inputs.ts`; `issue.ts` | tests pass a plain object |
| The driver's work-state file | `packages/project-knowledge/issue.ts` | scratch repositories from `packages/project-knowledge/test/helpers.ts` |
| The project knowledge source (HTTP) | `packages/project-knowledge/fetch.ts` (`fetch`, `AbortSignal`, timer) | a `Bun.serve` on loopback in `test/integration.test.ts`, including a server that never answers and one that stalls the body |
| GitHub (releases, issues, PRs, branches) through the `gh` CLI | `scripts/lib/forge.ts` (`execFileSync`), `scripts/lib/releases.ts` | `ForgeSeams` (`listTags`, `openPr`, `openIssue`, ...) in `track.test.ts`; `--fixtures` with `scripts/fixtures/` for the probe |

## 8. Crosscutting concepts

### 8.1 Departures

Each departure from a std4 rule, with its reason and what ends it.

| | Rule | Departure | Reason | Ends when |
| --- | --- | --- | --- | --- |
| D1 | R12 | no CI job is named `types`: the pinned checker runs inside the `polyfills` job of `.github/workflows/polyfill-tests.yml` (`bunx tsc --noEmit`), which also runs the tests and the fixture probe, and from `.pi/verify-cmd` | the job predates the std4 move and is green as it stands: the pinned checker runs on every pull request, only not under the name `types`, and splitting it out would run the install twice for one pull request | the next reshuffle of the workflows, or the standard settling how a bun repository names its checker job |
| D2 | R12, repository conventions section 1.1 | `.tehas/tehas.toml`'s `[platform]` names no typescript: the code is checked with TypeScript 5 (`typescript` `^5.4.0` in `package.json`, run by `bunx tsc`), and std4 admits only 7.x | the bun toolchain this repository builds on ships no TypeScript 7 that checks these packages; the gap is written in the pointer's own comment so the run states it | a TypeScript 7 that checks these packages under bun, or a standard minor that admits the version the bun ecosystem carries |
| D3 | R12 | test files are outside `tsconfig.json`'s `include`, so `bunx tsc --noEmit` does not check them; both escape hatches in the `ts-escape` ratchet live there (a fake of pi's event-handler argument typed `any`, section 11) | pi's published hook signature is not imported in the fake, and the tests run under `bun test`, which needs no build | the fake takes pi's published event types and the test files join the checked set |
| D4 | R13 | no property tests exist yet. The pure modules predate the repository taking std4 and have example tests only: `packages/issue-comments/render.ts`, `packages/issue-comments/types.ts` (the item checks), `packages/project-knowledge/render.ts`, `packages/project-knowledge/request.ts`, `packages/project-knowledge/roles.ts`, `scripts/lib/decide.ts`, and the tag grammar in `scripts/lib/releases.ts` | std4's R13 departure clause covers exactly these modules: they existed before the move, and this change adds no property-test library | a later change pins `fast-check` exactly and gives these modules their properties, starting with the cut and cap bounds in `render.ts` and the never-repeat-titles property in `decide.ts`; a new pure module carries its property test from its first commit |
| D5 | repository conventions section 2 | `docs/adr/` holds no decision records yet: the decisions live in the dated spec and its rulings file (section 9) | the std4 move has not made any of them contested; writing a record now would retell the spec | the first decision someone disputes gets its MADR record |

### 8.2 Fail closed

Nothing in a polyfill throws at a session: `read.ts` returns a reason
for every failure and `index.ts` is the only stderr writer; a failed
knowledge request gives no block and one line. The probe exits 1 when a
release lists a feature a still-active record provides and 2 when it
cannot run at all. The tracker exits 2 on a bad flag or a failed call and
leaves every `polyfill.json` byte-identical; it files from
`GITHUB_REPOSITORY` or the checkout's origin, and names neither means it
files nothing. `decide.ts` files nothing, `forge.ts` merges nothing, and
the tracker never labels.

## 9. Architecture decisions

`docs/adr/` holds no decision records (departure D5). Until it does, the
recorded decisions live in the dated records:

- the spec: [2026-11-04-issue-comments-polyfill.md](specs/2026-11-04-issue-comments-polyfill.md)
  (S1..S9, the contract of the extension and the tracker);
- its rulings: [2026-11-04-issue-comments-polyfill.rulings.md](plans/2026-11-04-issue-comments-polyfill.rulings.md);
- `PROCESS.md`: when to polyfill, and the retirement path;
- the register: [tehas-stand-ins.md](tehas-stand-ins.md) and
  [tehas-pin-reality.md](tehas-pin-reality.md).

## 10. Quality requirements

The grades, appended, never rewritten (repository conventions section 6).
Each band names its evidence.

### No grade stands yet (2026-12-08, at the std4 documentation round)

| Rule | Band | Evidence |
| --- | --- | --- |
| all | (none) | no grade stands yet: a grading round is pending (repository conventions section 6). Following the std4 line is not conformance, and `AGENTS.md` says so too. |

## 11. Risks and technical debt

The architecture test's counts above zero, each with its `why` from
`.tehas/architecture.toml`.

- **`ts-escape`, max 2** (R12): "2, both in
  `packages/issue-comments/test/extension.test.ts`: its fake of pi types
  an event handler's argument as any, as pi's own hook signature is not
  imported there. Test files are outside tsconfig.json's include, so tsc
  does not check them either. Falls to 0 when the fake takes pi's
  published event types." Departure D3 carries the same reason.
- **`kit-copy`, max 1** (R11): "std4, 2026-12-08: the vendored
  `scripts/architecture_test.py`, taken byte for byte from the standard
  at the std4 move, holds one fixture line that imports `./kit/k.js`; it
  is the standard's test data, not a copy of the kit."

Risks no check counts:

- the register in `docs/tehas-stand-ins.md` is held by hand: no gate,
  reminder or expiry reaches a row of it (the file says so itself);
- the probe reads `extension/src/headless/capabilities.ts` at each
  upstream tag, so it breaks if upstream moves that file (the plan's
  ruling records the cost);
- `packages/project-knowledge` runs with its upstream issue not yet
  filed (`upstream.issue: "pending"`), so its specification is the
  package, not an upstream issue, until PROCESS.md step 1 catches up;
- the retirement of `issue-comments` (upstream shipped in pi-rukas
  v0.14.100) awaits the operator dropping it from the image label; the
  tracker proposes the record change, and tehas needs no change to
  retire it (PROCESS.md step 2).
