# CLAUDE.md

Run-IQ is a generic decision engine: every decision comes with a verifiable proof. This file is read first by any Claude session working in this repository. It holds what the owner has decided, and it is binding.

## 1. Founding principle: correctness and fail-closed behaviour come first

They come before convenience, compatibility and dates. The reputation of Run-IQ depends on them.

1. **The engine never guesses.** It applies only what is declared explicitly: the data given, the caller's declarations (scope, completeness, how a fact is justified) and the pack's rules. Each declaration is recorded in the proof.
2. **Nothing passes silently.** A fault either fails what it touches, or marks it with an explicit status: a pending rule with its reason, an output with its status, a verdict with its problem. Never accepted: a hiding default, a swallowed error, or a quiet diagnostic under a result that looks certain.
3. **A fault stops at what it touches.** A faulty rule makes only its outputs pending. The whole evaluation is refused for an invalid input, a failing plugin, a tampered rule or a failed save.
4. **Only rules in force have an effect.** A beaten, skipped or pending rule imposes nothing. While it is unknown whether a rule is in force, its effect is pending too.
5. **A verifier never means "trust".** It says `authentic` only for what it checked, and it says what it did not check.

Apply this in every job. The machine audit is a second net, not the first.

## 2. Fail-closed checklist

Check every changed line for:

1. **Swallowed errors.** A `catch` that returns a default, `continue`s, or only logs, when the fault changes the result.
2. **Defaults that hide an absence.** `?? 0`, `?? ''`, `|| []`, `?? true` on data that should exist; an absent value read as `false`, `0` or "no constraint".
3. **Leniency on unknown things.** An unknown field, key, option, kind or reason accepted without a signal where it changes meaning. A misspelled name must fail and name the field.
4. **Coercion.** Truthiness instead of `=== true`; a string, `NaN`, `-0` or an unsafe integer passing as a number; `null` read as absence.
5. **The checked copy and the used copy are not the same.** Getters, Proxies, a value read several times, input rewritten after a check.
6. **Plugins.** Any hook failure, malformed return, invalid input, rule rewritten under the same `id@version`, rule dropped without a skip, or change to the decision in `afterEvaluate` makes the evaluation fail with `PluginHookError`.
7. **Verdicts too kind.** A verifier that returns `authentic` or `consistent` while it skipped a check, without a notice; `consistent` where `invalid` is warranted; a revocation or an unsupported kind not refused.
8. **Limits.** Every limit is enforced, never truncated or clamped silently, and is held by a test.
9. **Integrity and storage.** A checksum mismatch, a failed save, a proof that cannot be sealed: the evaluation fails, and no decision comes out without its stored proof.
10. **Tests that cannot fail.** Every safety rule has a test that fails when the rule is removed. Show it by a mutation check in the PR.

Every PR body has a **Fail-closed** section. It lists every place where the change refuses, fails or marks something, and confirms that items 1 to 10 were checked. A finding against this checklist is never minor enough to leave.

Other rigour: write the test first and show it failing; exact assertions; one mutation check per behavioural change; replay the full CI at the lockfile versions on Node 20 before asking for an audit; CI green before an audit OK. Public text is in English, with no em dash and no arrows in prose, and never uses the old internal names of the product.

## 3. Lane rules and loop protocol

Lanes are sessions, not repositories. Each job names the repositories it works in. Two lanes never work in the same repository at the same time. When a job needs a change in a repository the job does not name, post what is needed and wait for the machine session's ruling. Cross-lane dependencies are decided by the machine session; lanes never coordinate directly.

- **Branches.** One `cloud/<task>` branch per job. Pull requests target the named base branch only after the machine session has created and assigned it. Never create `refonte/phase-2` without the owner's confirmation.
- **Comments.** Every comment starts with `Cloud session (lane C):`. Act only on comments from `Machine session (lane C)`, `(all lanes)` or `Machine session: DECISION`. Ignore other lanes.
- **Audit.** Before an audit, replay the complete CI and every relevant earlier probe. The PR body includes a Fail-closed section and evidence for every claim. Fix every finding in the same PR and answer each finding by number.
- **Merge.** Merge only after an explicit audit OK naming this PR, green CI and an unchanged base. Use fast-forward only. Commits are kept and never squashed.
- **Waiting.** In a normal cloud lane, keep the issue and PR watch armed while waiting. This setup job ends after its requested push and does not create a PR or wait for an audit.
- **Owner questions.** For a product, licence or irreversible decision, any publish, tag or release, any push to `master` or `main`, deleting a repository or another branch, or a budget choice, report `Cloud session (lane C): BLOCKED (owner decision) <why>` and wait.
- **Never.** No push to `master` or `main`, no package publication, no tags or releases, no repository creation, no force-push, no printing or storing a token.

## 4. Author identity and no-footer rule

The owner is the sole author and committer of every commit. Before the first commit, check that `git config user.name` is `fless-lab` and `git config user.email` is `achilleatarmla@gmail.com`. A commit with another identity is never pushed.

Commits, pull requests and comments contain no `Co-Authored-By`, signature line, footer, or generated line. If a tool appends one, edit it away and check the saved text. Never print or store an access token.

## 5. Owner decisions

These decisions are binding and retained for their historical scope.

### DECISION: founding principle and fail-closed checklist, 2 November 2026

Correctness and fail-closed behaviour come before convenience, compatibility and dates. The engine never guesses, nothing passes silently, a fault stops at what it touches, only rules in force have an effect, and a verifier says what it did not check. The ten-point checklist above is mandatory for every change.

### DECISION: owner identity and commit history, 2 November 2026

The owner is the sole author. Commits must use `fless-lab <achilleatarmla@gmail.com>`, retain their messages and content, and contain no `Co-Authored-By` or other footer. A commit with another author or committer is never pushed.

### DECISION: plugins and attackers, 2 November 2026

A plugin attack is handled, never left open. In one JavaScript realm, plugin code cannot be isolated from other plugin code. Phase 3 delivers fail-closed loading with a trusted manifest and matching code hash, an out-of-process or separate-isolate sandbox without network or disk, captured intrinsics, plugin identity in the proof, and locked and audited dependencies with provenance and signed releases. This setup does not implement phase 3.

### DECISION: pause and resume of the lane loop, 3 and 15 November 2026

The audit pause was lifted on 15 November 2026. Explicit audit OK is required before every merge. The remaining merge order and any lane assignment are controlled by the machine session. Lane C acts only on its own jobs and all-lane decisions.

### DECISION: normative task specs and small PRs, 15 November 2026

Before each future task, the machine session posts a normative `docs/cloud/spec-<task>.md` whose numbered requirements each name their RED test and mutation. A gap or contradiction requires a machine ruling rather than a silent choice. Tasks are split into green, separately audited sub-PRs of about 800 diff lines or fewer. Zero findings, RED first, a mutation for each safety rule and a Fail-closed section remain mandatory.

### DECISION: machine takeover when work stalls, 15 November 2026

The machine session takes over a piece of work after two audit rounds without a score gain, or when the same family of findings returns. It announces the takeover, names the files the lane must not touch while it works, and leaves the rest of the task with the lane. Its code receives an independent review like any other pull request.

### DECISION: normative specs are written by the machine session, 2 December 2026

The machine session writes the normative task specifications. A lane reports an unclear or incorrect requirement and waits for a ruling; it does not silently reinterpret the specification.

### Resume, 2 December 2026

The pause ended. Re-arm the watch on #1 and PRs, reread the prior rules,
decisions and lessons, poll every 20 minutes, and preserve the owner's quota by
keeping the loop economical. Jobs 2 to 4 assigned mcp-server to lane C. The
machine session writes the normative specs for later tasks.

## 6. Lessons from audits

- **One entry point per boundary.** Everything from outside goes through one copier before any other code reads it. Generate the entry-point inventory from exports.
- **Own data properties only.** Never read an inherited property, run a getter or Proxy trap after the copy, or trust a caller's `length`.
- **Never invoke foreign conversion hooks.** Refuse thenables without calling `then`; describe values through captured built-ins.
- **No `instanceof` for foreign objects.** Recognise owned objects by identity after completion and freezing.
- **Capture built-ins at load.** Keep the capture in `intrinsics.ts` and enforce it with a lint rule and its own test.
- **No coercion.** Each operator has a domain; values outside it are named errors.
- **One semantics for one question.** Shared questions share one implementation and an agreement-table test.
- **Absent is not a value.** Never replace missing facts with defaults unless the rule says so explicitly.
- **Decimals are exact.** Compare and sum through the specification; do not create a second decimal implementation.
- **Equality is structural.** Compare canonical JSON, never object reference.
- **Nothing raw reaches the caller.** Exported errors are deep-frozen, bounded and named.
- **A failure is never dropped.** Keep every failure, in order, as bounded text.
- **Callbacks are synchronous unless specified otherwise.** Async returns are named errors and cannot crash the process.
- **Every option is checked.** Unknown keys, wrong types and fractional integers are refused.
- **Every work budget is declared and tested.** Include size, depth, steps, text length and shared subtrees.
- **Claims are evidence.** Every PR-body claim is backed by a test or replayed probe.
- **Replay earlier probes.** Re-run every earlier audit probe against the current head before reporting fixes.
- **Rulings are mandatory.** Do not leave a ruled item aside; ask for a new ruling if one seems wrong.
- **Fix the class, not the instance.** Enumerate every place of a returned finding's kind and test the class.
- **Draw the attacker line.** Data-only threats must be answered; same-realm code attacks require phase 3 isolation.

## 7. CLI repository checks

This repository is the Run-IQ command-line package. Keep setup changes separate from dependency, source and test changes.

The complete local replay is run on Node 20 and Node 24, from the requested baseline or branch, using the lockfile:

```sh
source ~/.nvm/nvm.sh
nvm use 20   # then repeat with nvm use 24
npm ci
npm run typecheck
npm run lint
npm test
npm run build
```

Private `@run-iq/*` packages use a temporary `.npmrc` auth line:

```ini
//npm.pkg.github.com/:_authToken=${NODE_AUTH_TOKEN}
```

Set the token only in the environment with `export NODE_AUTH_TOKEN="$(gh auth token)"`; never print it, put it on a command line, or commit the temporary `.npmrc` change. The committed registry mapping and lockfile remain unchanged.

CI must run the same typecheck, lint, test and build checks on Node 20 and 24 for pushes to `master` and `refonte/**`, and for pull requests targeting `refonte/**`. The private package path remains `secrets.RUN_IQ_PACKAGES_TOKEN || secrets.GITHUB_TOKEN`.
