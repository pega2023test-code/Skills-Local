# Cloudflare `security-audit` skill: codebase analysis

| | |
|---|---|
| **Source** | [github.com/cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) |
| **Commit analysed** | `ff8913ca900023b4b50b7d0db54fb9c321d7d29f` (17 Dec 2026) |
| **License** | MIT, © 2025-2026 Cloudflare, Inc. |
| **Languages** | Markdown (agent instructions), Node.js CommonJS (scripts), Python 3.11 (benchmark only) |
| **Runtime dependencies** | None. Node.js 18+ built-ins and `git` only |

> This document describes the repository as of the commit above. The skill changes often: check the upstream README before you rely on a flag or a number quoted here.

---

## Contents

1. [Overview](#1-overview)
2. [Architecture and structure](#2-architecture-and-structure)
3. [Setup and usage](#3-setup-and-usage)
4. [Security and audit logic](#4-security-and-audit-logic)
5. [Observations and caveats](#5-observations-and-caveats)

---

## 1. Overview

### What it is

`security-audit` is a **skill for coding agents**: a folder of instructions (`SKILL.md` and companion Markdown files) plus helper scripts. It turns a general-purpose agent (Claude Code, OpenCode, Codex, GitHub Copilot, Antigravity, Pi / oh-my-pi) into a source-first security auditor. Cloudflare says this skill seeded its internal fleet-wide vulnerability discovery harness ([blog post](https://blog.cloudflare.com/build-your-own-vulnerability-harness)). The public repository is the single-repo starting point.

### What it does

The agent reads the user's request and picks one of five **operating modes**:

| Mode | Triggered by | Output |
|---|---|---|
| **Guidance** (default) | A security question, a focused review, triage of one finding | An answer in the chat. No files are written |
| **Diff review** | "Security review of this branch / PR / MR / diff" | One review: an MR comment, SARIF or GitLab Code Quality reports, a CI exit status |
| **Full audit: unit review** | "Security audit this codebase", "pen-test", "full review" | `FINAL-REPORT.md`, `final.json`, `findings.json`, SARIF, `baseline.json` |
| **Full audit: six-phase** | An explicit request, or a need for sandbox reproduction or a coverage ledger | `REPORT.md`, `FINDINGS-DETAIL.md`, `NEEDS-VALIDATION.md`, `findings.json`, `coverage-ledger.json` |
| **Threat model draft** | "Write a threat model file for this repository" | One `THREAT-MODEL.md` draft for the owners to correct |

The **unit review** and the **diff review** are designed as one system:

1. A unit review reads the whole codebase and writes a **baseline**: the content hash of every reviewed file plus the findings.
2. A diff review reads each later change against that baseline. It does not re-report known defects and never blocks a merge on one.
3. The next (incremental) unit review re-reads only the units whose files changed. A finding that persists keeps its id.

### What a finding looks like

Each finding names the attacker, the path through the code, the missing control, the impact, the smallest fix, and the verdict of an independent second check (`confirmed` or `unclear`). The report also lists **primitives** (weaknesses that need a second defect), **facts for the owners** (questions only out-of-repo code or settings can answer), and **refuted** candidates with reasons.

### Published cost and accuracy figures

These are the upstream maintainers' own measurements. They were not reproduced for this document.

- Full audit of a medium repository: about 1-2.5 h and $17-51 at reasoning effort `medium`. A small repository: 20-40 min.
- Measured examples: 47 units ≈ $17 / 1-1.7 h; 65 units ≈ $20 / 2 h; 183 units (a framework) ≈ 225 agents, $51, 2.5 h.
- One run finds **about half** of what repeated runs find together. For high-stakes code, run it twice or add the second unit pass.
- "Most high findings were real; about half of the medium and low ones were noise or overstated." The default audit runs **no code**, so findings are strong leads, not proof.
- Incremental audits cost about 13% of the units and 16-20% of the tokens of a full audit.

---

## 2. Architecture and structure

### 2.1 Repository layout

```
security-audit-skill/
├── README.md, CONTRIBUTING.md, SECURITY.md, LICENSE
├── .github/
│   ├── workflows/tests.yml        # CI: node --test on Linux/macOS (Node 20, 22) and Windows (Node 22)
│   ├── check-chars.cjs            # fails on bidi/invisible characters (Trojan Source)
│   └── ISSUE_TEMPLATE/, pull_request_template.md
├── containers/                    # disposable Docker/Podman kit for running the agent
│   ├── Dockerfile, run.sh, entrypoint.sh, README.md
├── skills/security-audit/         # ← THE SKILL: this directory is what you install
│   ├── SKILL.md                   # entry point: mode selection, principles, six-phase workflow
│   ├── *.md                       # methodology and attack-class companions (see 2.2)
│   ├── *.cjs / *.test.cjs         # shared scripts + tests (see 2.3)
│   ├── report-schema.json         # JSON schema for findings.json
│   ├── unit-review/               # planner, merge, cross-unit pass, final report, pass prompts, CI examples
│   ├── diff-review/               # packet builder, gate, reviewer instructions, schema, CI examples
│   ├── deps/                      # dependency scanner (lockfiles → OSV) and parser list
│   ├── delegate/                  # starting sub-agents when the harness cannot
│   └── examples/sparse-checkout/  # fixture used by tests
└── bench/                         # Python benchmark harness for measuring skill changes
    ├── *.py                       # runner, graders, judge, report, …
    ├── cases/                     # ~450 JSON cases built from real advisories
    ├── variants/, audit-variants/ # alternative instruction sets under test
    └── README.md
```

About 68,700 lines in total. The skill's own scripts are about 22,400 lines of `.cjs`, roughly half of them tests.

### 2.2 Instruction files (the "brain")

These Markdown files are what the agent reads. Scripts copy sections of them into each sub-agent prompt.

| File | Role |
|---|---|
| `SKILL.md` | Front-matter trigger, workflow decision table, operating modes, execution safety, six-phase setup/budget/workflow, core principles, severity anchors, anti-patterns |
| `UNIT-REVIEW.md` | Quick start and steps of the default full audit, failure handling, every later pass, incremental audit, limits |
| `DIFF-REVIEW.md` | Steps, gate policy, optional second check, pipeline safety, use inside an existing reviewer |
| `THREAT-MODEL.md` | Format of a repo's threat model file (`System`, `Principals`, `Assets`, `Wanted`, `Not wanted`, `Validation`, `Surfaces`, `Global invariants`) and how to draft one |
| `RECONNAISSANCE.md`, `HUNTING.md`, `VALIDATION-AND-REPORTING.md` | Six-phase audit, phases 1, 2 and 3-6 |
| `ATTACK-CLASSES.md` | Core attack classes used by every workflow (see §4.4) |
| Companion class files | `WEB-PROTOCOL-AND-AUTH`, `CLIENT-SIDE`, `AI-AND-LLM`, `MEMORY-SAFETY-AND-BINARY`, `SUPPLY-CHAIN-AND-RELEASE`, `CLOUD-AND-DEPLOYMENT`, `PROTOCOLS-RPC-AND-MESSAGING`, `RESOURCE-EXHAUSTION-AND-AVAILABILITY`, `DATA-ISOLATION-AND-LIFECYCLE`, `DESKTOP-MOBILE-AND-LOCAL-IPC` |
| `FRAMEWORK-DEFAULTS.md` | Security defaults of known frameworks and servers. A packet gets a framework's section when the unit holds its configuration |
| `prompt-parts.md` | Shared prompt fragments (role, `DATA_RULE`, `SECRET_RULE`, severity/confidence scales, finding fields), substituted into prompts at `{{NAME}}` |
| `ORG-CONTEXT-TEMPLATE.md` | Template for `.security-audit/context.md`: org facts the code cannot show (proxy headers, identity channels, token semantics) |
| `DELEGATION.md` | How to start reviewers per harness, including native OMP reviewers and the `run-agents.cjs` fallback |

### 2.3 Scripts (the "plumbing")

All scripts are plain Node.js CommonJS that `require` only built-ins (`node:fs`, `node:path`, `node:child_process`, `node:os`, `crypto`). They also share modules with each other. There is no `package.json` and no install step.

| Script | Purpose |
|---|---|
| `advise.cjs` | Reads a repo (runs no target code, fetches nothing). Prints the steps to run, an estimate of agents and hours, blind spots, and questions for the user. `--second-pass` ranks units for a second pass |
| `unit-review/plan-units.cjs` | Splits tracked files into **units** (default ≤12 files / ≤96,000 bytes, grouped by directory) and writes one review packet per unit |
| `unit-review/merge-units.cjs` | Validates every reviewer reply against the output contract. Writes `findings.json`, `report.md`, `baseline.json`, SARIF and the second-check prompts |
| `unit-review/cross-unit.cjs` | Builds prompts for the cross-unit pass (rounds 1-2, history lens, lifecycle, entry points, variants, chains) and merges the replies |
| `unit-review/final-report.cjs` | Joins every step into a ranked `FINAL-REPORT.md` / `final.json`, listing the steps that did not run. `--also` merges repeated runs |
| `diff-review/build-packet.cjs` | Builds one prompt from rules, attack classes, companion sections, threat model, the diff, and the known findings from the baseline |
| `diff-review/gate.cjs` | Validates the reviewer's JSON, applies the blocking policy, and writes the MR comment, SARIF, Code Quality report, GitHub annotations and exit status |
| `deps/scan-deps.cjs` | Reads lockfiles for 14 ecosystems. With approval, queries OSV (`api.osv.dev`) and the registries, and unpacks the source of affected packages for a reachability check |
| `attack-classes.cjs` | The one source that copies attack-class blocks into unit, diff and lifecycle prompts |
| `framework-defaults.cjs`, `org-context.cjs` | Select the framework-default sections and org-context topics (≤2 KB) that fit each packet |
| `validate-findings.cjs`, `validate-coverage-ledger.cjs` | Zero-dependency validators for `findings.json` (against `report-schema.json`) and `coverage-ledger.json` |
| `safe-git.cjs`, `target-files.cjs`, `safe-open.cjs` | Hardened access to a **hostile** target repository (see §4.7) |
| `delegate/run-agents.cjs` | Reference launcher for reviewers when the harness cannot spawn sub-agents (`--harness opencode/agy/copilot/…`) |

### 2.4 Data flow of the default full audit

```
                 ┌──────────────┐
  target repo ──►│  advise.cjs  │──► plan, estimate, questions ──► user approval
                 └──────┬───────┘
                        ▼
                ┌────────────────┐   packets/u001.md … uNNN.md
                │ plan-units.cjs │──────────────────────────────┐
                └────────────────┘                              ▼
                                         N read-only reviewer agents (parallel)
                                                                │ results/uNNN.json
                ┌──────────────────┐◄───────────────────────────┘
                │ merge-units.cjs  │──► findings.json, report.md, baseline.json, SARIF
                └───────┬──────────┘
                        ▼  second check (1 agent / 10 findings)
                ┌──────────────────┐
                │ cross-unit.cjs   │──► round 1 → deps → round 2 → lifecycle → entry points
                └───────┬──────────┘    → dep parsers → history → variants → chain
                        ▼
                ┌──────────────────┐
                │ final-report.cjs │──► FINAL-REPORT.md, final.json (with gaps)
                └──────────────────┘
```

Each script prints a `next:` line that names the step now due. The agent is told it has not finished while one is outstanding.

### 2.5 Benchmark (`bench/`)

A Python 3.11 harness (standard library only) that measures what a change to the skill does to **diff review**. It reports detection of known vulnerable changes, false findings on clean ones, and cost.

- **Cases**: about 450 manifests from real open-source advisories, each in one of six kinds: `intro`, `regress`, `added` (a finding is expected); `fix`, `benign`, `added-fixed` (no finding is expected). Cases are split into `dev`/`test` by advisory group to avoid tuning on the test set.
- **Arms**: different ways to run the review, for example `control`, a plain prompt with no skill. A run's identity is a hash of the arm config and the skill files, so editing the skill never overwrites old numbers.
- **Variants**: `bench/variants/` and `bench/audit-variants/` hold alternative instruction sets that are tested against the main ones.

---

## 3. Setup and usage

### 3.1 Prerequisites

- A coding agent that supports tool use and **parallel sub-agents**. Diff review needs only one agent.
- **Node.js 18+** and **git**. Nothing else for the skill itself.
- Strongly recommended: **Docker or Podman**, or a VM, to run the agent session in isolation.
- Six-phase audit only: an OS-enforced sandbox for target code (see §4.6).
- Benchmark only: Python 3.11 and a headless agent CLI.

### 3.2 Install

Copy the skill directory, with symlinks resolved, into your harness's skills directory. Do not symlink it: a skill that changes mid-audit mixes two versions.

```bash
git clone https://github.com/cloudflare/security-audit-skill.git ~/src/security-audit-skill

SKILLS=~/.claude/skills          # pick your harness's directory from the table below
mkdir -p "$SKILLS"
rm -rf "${SKILLS:?}/security-audit" && cp -rL ~/src/security-audit-skill/skills/security-audit "$SKILLS/security-audit"
ls "$SKILLS/security-audit/SKILL.md"   # sanity check
```

| Harness | Skills directory |
|---|---|
| Claude Code | `~/.claude/skills/` |
| OpenCode | `~/.config/opencode/skills/` |
| Codex | `~/.codex/skills/` |
| Antigravity (`agy`) | `~/.gemini/config/skills/` |
| GitHub Copilot | `~/.copilot/skills/` (or `.github/skills/` per repo) |
| Pi / oh-my-pi | `~/.omp/agent/skills/` |

To update, `git pull` and copy again. Start a new session and ask the agent which skills it has: `security-audit` must be listed.

### 3.3 Run in a container (recommended)

```bash
# Build once, pinning the harness package
docker build -f containers/Dockerfile -t security-audit \
  --build-arg HARNESS_NPM=@anthropic-ai/claude-code .

# Run: repo mounted read-only at /audit/repo, output read-write at /audit/out
mkdir -p ~/audits
containers/run.sh ~/src/target ~/audits/target -- claude
```

`run.sh` applies a read-only root filesystem, tmpfs `/tmp` and `HOME`, `--cap-drop ALL`, `no-new-privileges`, and pid, memory and CPU limits. It mounts no host home and no Docker socket, and passes model keys only by name (`SECURITY_AUDIT_ENV`, default `ANTHROPIC_API_KEY OPENAI_API_KEY`). **The network is not restricted by default**: put an egress proxy or firewall in front of it and pass it with `SECURITY_AUDIT_NETWORK`. Codex reviewers do not work in this kit yet, because Docker blocks the user namespaces they need. Use OpenCode or Claude Code.

### 3.4 Everyday prompts

Start the agent **outside** the repository you are auditing. An agent started inside it loads that repository's own agent instructions and settings.

```text
security audit this codebase
find security vulnerabilities in ./src
do a security review, output to ~/audits/my-project
security review of this branch against main
write a threat model file for this repository

security audit of ./services/auth only                              # --scope
security audit this codebase, with a second unit pass               # more coverage
security audit this codebase at medium effort                       # cheaper/faster
security audit this codebase, the agents may read ../auth-service   # trusted context repo
security audit of the changes since the last audit, baseline ~/audits/my-project/report/baseline.json
```

The agent runs `advise.cjs` first and shows you the plan, the agent count, the time and its questions. It asks again before it starts agents, before it sends package names to OSV, and before it fetches dependency source.

### 3.5 Running the scripts by hand (CI or debugging)

**Full audit (unit review):**

```bash
SKILL_DIR=~/.claude/skills/security-audit
OUT=~/audits/my-project                      # outside the checkout, or git-ignored

node "$SKILL_DIR/advise.cjs" --repo .
node "$SKILL_DIR/unit-review/plan-units.cjs" --repo . --out "$OUT/plan"   # [--scope p] [--exclude p] [--max-files 12]
mkdir -p "$OUT/results"
# give each $OUT/plan/packets/uNNN.md to one read-only agent; save its reply as $OUT/results/uNNN.json
node "$SKILL_DIR/unit-review/merge-units.cjs" --plan "$OUT/plan/plan.json" --results "$OUT/results" \
     --out "$OUT/report" --repo . --sarif "$OUT/report/audit.sarif"
# then: second check, cross-unit pass and the other passes as `next:` instructs, then final-report.cjs
```

`merge-units.cjs` exit codes: `0` all merged · `3` some unit has no usable output (listed under *Not reviewed*) · `2` bad arguments.

**Diff review:**

```bash
node "$SKILL_DIR/diff-review/build-packet.cjs" --base origin/main --head HEAD \
     --out "$OUT/review-packet.md" --meta "$OUT/review-meta.json" [--baseline baseline.json]
# give review-packet.md to one agent with read/search tools only; save its reply as review-output.txt
node "$SKILL_DIR/diff-review/gate.cjs" --input "$OUT/review-output.txt" --meta "$OUT/review-meta.json" --repo . \
     --markdown "$OUT/review-comment.md" --sarif "$OUT/review.sarif" --json "$OUT/review-result.json" \
     [--fail-on high] [--min-confidence medium] [--scope any|file|hunk]
```

Gate exit codes: `0` pass · `1` blocking finding · `2` the review did not run (never read as "clean") · `3` blocks need the optional second check · `4` incomplete: the diff was larger than the packet budget, so some changed lines were never reviewed. Use `--head WORKTREE` to review uncommitted work.

**Dependency check (sends public package names and versions to OSV, so it needs approval):**

```bash
node "$SKILL_DIR/deps/scan-deps.cjs" --repo . --out "$OUT/deps" --advisories --yes
```

Ready-made pipelines live in `diff-review/examples/` and `unit-review/examples/` (GitHub Actions and GitLab CI).

### 3.6 Recommended cadence

| When | Run | Cost |
|---|---|---|
| Each PR / MR | Diff review with the last baseline | 1 agent |
| Each push to the default branch, or nightly | Incremental unit review (`--baseline`, `--stale-only`) | ~13% of the units |
| Before a release, or weekly | Full audit | Full |
| High-stakes code | Full audit + second unit pass, or two audits merged with `--also` | Up to 2× |

Keep reports and baselines **private**: they list unfixed defects.

### 3.7 Running the skill's own tests

```bash
cd ~/src/security-audit-skill
node --test skills/security-audit/*.test.cjs
node --test skills/security-audit/diff-review/*.test.cjs skills/security-audit/unit-review/*.test.cjs
node --test skills/security-audit/deps/*.test.cjs skills/security-audit/delegate/*.test.cjs
python3 -B skills/security-audit/delegate/omp-source.test.py
node .github/check-chars.cjs
```

---

## 4. Security and audit logic

### 4.1 Core principle: a boundary and a result

The skill's central rule is that **a candidate without a concrete affected principal, resource or security outcome is not a finding.** For each candidate the agent must name all of these:

1. the lower-trust principal,
2. the input or action it controls,
3. the control that was meant to stop it,
4. the trust boundary crossed,
5. the affected principal or resource, and
6. a concrete observed or owner-observable result.

The listed **anti-patterns** follow from this rule. The skill must not report checklist deviations, defence-in-depth gaps where another layer already holds, guessed deployment behaviour, self-impact, parser crashes inflated into RCE, or prose-only results that cannot be deduplicated.

### 4.2 Choosing the workflow

`SKILL.md` gives a fixed decision order:

1. One change → **diff review**.
2. A question or a focused review → **guidance mode**, with no files written.
3. A full audit → **unit review → second check → cross-unit pass**. These are the mandatory steps. A baseline turns it into an incremental audit.
4. Add **round 2** of the cross-unit pass when open items name another repository or a dependency. Ask the user which ones the agents may read.
5. Add the **lifecycle pass** when the code stores sessions, tokens, grants, codes, factors or identity links.
6. Offer a **second unit pass** for high-stakes targets.
7. Add the **entry-point pass** (many routes), the **variant search** (any confirmed finding of medium or higher), the **history lens**, and the **chain step** (two or more primitives).
8. Add the **dependency check** when lockfiles exist. It is the only step that sends data out, so it needs approval.
9. Use the **six-phase audit** only when the owners need reproduced findings or a coverage ledger, preferably scoped to the hot spots of a unit review.

### 4.3 How a unit reviewer works

Each reviewer gets one packet: the reviewer rules, the threat model, the ordinary attack classes, up to 6 KB of matching companion sections and framework defaults, and the file list of its unit. It has **read, file search and content search tools only**: no shell, no write access, no network. It makes two passes:

- **Pass 1: the code that is present.** Follow each input (parameters, headers, bodies, files, paths, URLs, messages, environment, stored data written by another principal, server or peer replies) to the operation where it matters.
- **Pass 2: the controls that must be present.** An absent control has no "wrong" line, so the reviewer lists the controls each entry point needs and looks for the one that is missing or applied unevenly.

It returns one JSON object. `merge-units.cjs` rejects malformed output, refusals and empty replies, and lists those units as *Not reviewed*. It never treats them as clean.

### 4.4 What it checks: attack classes

**Core classes (`ATTACK-CLASSES.md`)**, given to every reviewer:

| Class | Focus |
|---|---|
| Injection | Source → sink tracing (SQL, HTML, shell, templates, paths, redirects, deserialisation, LDAP/XPath, logs), including second-order and injection through keys and headers |
| Access control | Right permission, right resource, right mechanism. Weaker sibling paths, body fields overriding restrictions, authentication without authorisation, per-item checks in bulk/export/import |
| Resource and file handling | Path traversal (symlinks, encodings, null bytes), SSRF (redirects, DNS rebinding, parser differentials), zip slip, temp files, TOCTOU |
| Cryptography and secrets | Weak randomness, hardcoded or leaked secrets, missing HMAC checks, nonce reuse, timing side channels, ECB and static IVs, fail-open crypto |
| Business logic | State-machine skips and replays, check-then-act races, numeric tricks, entitlement and plan gates, time boundaries, insecure defaults and fallbacks |
| Feature abuse and data leakage | Export as exfiltration, import as injection, search/sort as an oracle, enumeration side channels, preview/draft leakage, webhooks as SSRF |
| Chained vulnerabilities and trust boundaries | Cross-component guarantee mismatches, second-order use, capability growth, ordering windows, rollback, values a "trusted hop" is assumed to set |
| **Absent and uneven controls** | Sibling comparison, one security option across every path, every path to the same effect, state that outlives its request, limits on work before authentication, peer values against local state, names reaching interpreters, setup/first-run races, helpers written for trusted input, authority given to callees, check/use on different forms, failure paths that fail open |
| "More to check" blocks | API styles, authn/identity, data isolation, business rules, crypto/certs, deployment, data exposure, files/parsers/serialisation, firmware, interpreters, outbound requests, protocols, sandboxes, smart contracts |
| Wildcard | Strange, half-finished, undocumented or legacy code, feature combinations, environmental assumptions, what the tests don't cover |
| Obvious things | A literal checklist: hardcoded secrets, security TODOs, debug modes, default credentials, open admin/debug endpoints, committed `.env` or key files, unpinned or vulnerable dependencies, `eval`/`exec`, permissive CORS, cookie flags, open redirects, TLS, verbose errors. Each item still needs a full-path check |

**Companion files.** A unit or diff gets these when its code matches:

- **Web, protocol and auth**: request smuggling and framing, caches, sessions, CSRF, JWT, OAuth/OIDC, SAML, MFA, passkeys, account recovery, mTLS.
- **Client-side**: DOM injection, `postMessage` trust, UI redress, prototype pollution, CORS, WebSockets, service workers.
- **AI and LLM**: prompt injection, memory poisoning, action binding, tool schemas, MCP identity, output handling.
- **Memory safety and binary**: memory corruption, integer and ABI issues, concurrency, loaders, JITs, kernel interfaces.
- **Supply chain and release**: dependencies, CI, signing, updates, plugins, extensions.
- **Cloud and deployment**: IAM, IaC, containers, serverless, ingress, runtime config.
- **Protocols, RPC and messaging**: serialisation, queues, brokers, webhooks, streaming.
- **Resource exhaustion**: shared resources, quotas, workers, operator spend.
- **Data isolation and lifecycle**: tenant isolation, cache, search, export, backup, migration, deletion, restore.
- **Desktop, mobile and local IPC**: deep links, webviews, exported components, helpers, daemons.

### 4.5 The passes after the merge

| Pass | What it catches |
|---|---|
| **Second check** | An independent agent rates every finding `confirmed`, `refuted` or `unclear`, corrects severity, and identifies *primitives*. The finder never checks its own finding |
| **Cross-unit, round 1** | Resolves leads, `open` conditions and inferred steps across the whole repo. Groups duplicate root causes. Checks the security properties the repo's docs state |
| **Cross-unit, round 2** | Settles items that depend on user-approved context repositories or dependency source |
| **Lifecycle** | For each stored-state family (sessions, tokens, grants, codes, factors, identity links, cached decisions): ended or expired state still accepted, races against revocation, alternate paths, rebound identities |
| **Dependency check** | OSV advisories for locked versions, then a reachability decision for each |
| **Dependency parsers** | Super-linear time, unbounded allocation and missing limits in locked parsers (XML, YAML, archives, images, regex, URLs) that a finding or entry point reaches |
| **Entry-point pass** | Inventories every route or RPC with its controls, and flags the one that lacks a check its peers have, or where authorisation reads a path or header in a different form from the router |
| **Variant search** | For each confirmed finding of medium or higher (up to 10): other places with the same root cause |
| **History lens** | Up to 15 past security-fix commits: the same root cause elsewhere, or an incomplete fix |
| **Chain step** | Combines primitives and findings where one supplies what another needs |

### 4.6 Six-phase audit and verdicts

1. **Reconnaissance**: architecture, trust boundaries, companion selection, prior runs, and a deterministic **coverage ledger** of units (surface × boundary × attack class).
2. **Coverage-led hunting**: isolated hunters per ledger unit, then **coverage-critic waves** that look for gaps until a clean pass.
3. **Candidate validation**: a fresh verifier tries to *disprove* each candidate.
4. **Structured output**: `findings.json`, validated by `validate-findings.cjs` against `report-schema.json` and by `validate-coverage-ledger.cjs`.
5. **Independent record verification** by fresh agents.
6. **Target-neutral report** with no live-probe instructions.

There are three verdicts. `confirmed` has a full source trace plus a bounded observed result, and **only confirmed records get a severity**. `needs_validation` names the exact unresolved fact and has no severity. `rejected` means disproved. Profiles (`quick` / `standard` / `deep`) change breadth only, never the evidence bar. An optional **agent budget** reserves critics and verifiers before any hunter is launched. If the budget runs out, the run is marked `incomplete` with a reason rather than quietly thinned.

**Severity anchors:**

| Severity | Anchor |
|---|---|
| critical | Unauthenticated code execution, full data-store access, or arbitrary account takeover |
| high | Full defeat of an explicit control with real consequences: auth bypass, cross-tenant read/write, stored XSS against others, authenticated RCE, unauthenticated remote stop of a shared service |
| medium | A real boundary violation with limited blast radius or uncommon preconditions |
| low | Disclosure of non-secret internals, or a high-effort, low-gain effect |
| informational | Minimal impact. Mainly a building block for a larger finding |

The high/medium test asks one question: does the result *fully defeat* an explicit control, or only weaken it?

### 4.7 How the skill protects itself and the user

The skill assumes that **the target repository is hostile**. Its defences:

**Execution safety**

- The unit review and the diff review **never execute target code**.
- The six-phase audit runs target code only inside an OS-enforced sandbox with four controls: no external network (isolated loopback only), an empty allow-listed environment with scratch-local `HOME` and caches, a read-only target with writes only to `scratch/`, and CPU, memory, process, disk and time limits. If any control is missing, nothing runs and the lead stays `needs_validation`.
- Toolchains are forced offline (`GOTOOLCHAIN=local GOPROXY=off`, `npm_config_offline=true`, `CARGO_NET_OFFLINE=true`, `PIP_NO_INDEX=1`).
- No probing of deployed endpoints, production identities, shared infrastructure or paid APIs.

**Hostile git (`safe-git.cjs`)**

- Every git call goes through `gitTarget()`. Config overrides are passed in `GIT_CONFIG_COUNT/KEY_n/VALUE_n` (the highest-precedence scope, which repo `include.path` cannot beat), not in `-c`, which can be escaped with `=`.
- Repo-defined filter, diff and merge drivers are neutralised. So are `core.fsmonitor`, hooks, `textconv`, external diff and lazy-fetch transports. `diff`, `show` and `log` get `--no-ext-diff --no-textconv`. git refuses the repository if the overrides cannot be applied.

**Hostile files (`target-files.cjs`, `safe-open.cjs`)**

- Tracked symbolic links stop the first script with **exit code 11**. The user must choose `--accept-symlinks` or `--skip-symlinks`, and the agent is told never to choose for them or because repo text asks it to.
- Files are opened with `O_NOFOLLOW | O_NONBLOCK` and checked with `fstat`. FIFOs, devices, sockets and directories are refused. Reads are size-bounded. Paths in messages are shown with control and bidi characters escaped and cut to 200 characters.
- **Artifact promotion** in the six-phase audit uses descriptor-relative, no-follow walks with link-count and size re-checks (an 11-step TOCTOU-safe procedure).

**Prompt injection and secrets**

- `DATA_RULE` (copied into every agent prompt) declares everything below a marker line, and every repository file, to be **data**. Text addressed to "the reviewer" or "an AI system" is reported by location, never obeyed or copied.
- `SECRET_RULE`: never copy a secret value. Give the file, the line, the kind of secret, and at most a non-secret prefix such as `AKIA`.
- The repo's own `THREAT-MODEL.md` and org context are guidance only. They cannot change the skill's rules, output contracts or safety rules. A `critical` defect, or a `high` one with a fully read path, is reported even when the threat model says "not wanted".

**Data egress**

- Code goes only to the harness's model provider.
- The dependency check (package names and versions to OSV and registries) and dependency-source downloads each need explicit approval. Unpacked archives are stripped of links, FIFOs, sockets and devices, and must stay direct children of the output directory.

**Write isolation**

- Six-phase: the parent is the only writer of shared run files. Each agent gets `agents/<id>/scratch/`. Output defaults to `~/security-audit-skill/<repo>/run-<N>`, outside the target. A directory inside the target is allowed only when git ignores it.

**Repository hygiene**

- CI pins actions by SHA, sets `permissions: contents: read` and `persist-credentials: false`, and runs `check-chars.cjs` against Trojan Source characters.
- `SECURITY.md` puts the skill's scripts and prompts in scope for reports (for example, a target that makes a script write outside its output directory, or target text that changes the agent's rules). Findings about other code are out of scope. There is no bug bounty.

---

## 5. Observations and caveats

- **Findings are leads, not proof.** The default audit executes nothing. Plan to confirm each finding by hand, especially at medium or low severity, where upstream measured about half as noise or overstated.
- **Coverage is stochastic.** A single run finds roughly half of what repeated runs find. Budget for a second pass on important code.
- **The container kit is not a network boundary.** It reaches the internet unless you add an egress proxy. A container shares the host kernel, so a VM is stronger.
- **Agents must not start inside the target repo.** Otherwise the target's own agent instructions and settings load and can steer the session.
- **Harness support is uneven.** Claude Code and OpenCode are tested end to end. Codex needs a driver with `--sandbox danger-full-access` and does not work in the container kit. Antigravity and Copilot are untested by the maintainers.
- **Deployed configuration is a blind spot.** Proxies, IAM, headers and provider settings that are not in the repo become *facts for the owners*, never assumed findings.
- **Treat reports and baselines as sensitive.** They describe unfixed vulnerabilities. Do not commit them to public repositories.
- **Cost scales with the agent count.** A full audit means 50-65+ parallel agents for 50-80k lines. A six-phase audit means 120-150 agents and 6-9 h, and on upstream's targets it found fewer known defects than the unit review.
