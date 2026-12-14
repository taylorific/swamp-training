# Why swamp works the way it does

A register of swamp's design decisions and the reasons for them. It covers the
reasons the swamp team has stated and the ones nobody has written down yet.

Started 2026-12-14 against swamp 20261214.174607.0 (`~/.swamp/source/design`)
and the swamp Discord export up to 2026-12-14.

## Why this exists

On 2026-11-20, after Stack72 fixed swamp-club#4766 (a nested workflow ran on
the orchestrator instead of the worker), SvenDowideit asked for something the
docs don't have:

> if i find something similar, i don't have a way to know what the long term
> intent/philosophy is

The design docs say what swamp does, and a few say why one mechanism has the
shape it has. They rarely say which promise swamp keeps when two of them
conflict. The design README explains why: "There are no `decisions/`,
`proposals/` or `archive/` folders; git history and the internal dossier hold
those. Rationale that matters goes in a short _Why_ section inside the doc it
explains." About 30 of the 51 design docs have no Why section, including
`behaviors.md`, `workflows.md`, `vaults.md`, `architecture.md` and
`access-control.md`.

## How to read it

Every reason carries one of three marks:

- **Docs**: stated in swamp's design docs. The file is named.
- **Team**: stated by someone on the swamp team outside the docs, usually in the
  Discord. The person and date are named. These are working statements, not
  policy, until the docs adopt them.
- **Not stated**: no reason found. Where a reason seems likely, it is labelled
  _inferred_ and needs the team to confirm or correct it. The question to ask is
  in [Open questions](#open-questions-for-the-swamp-team).

Nothing here is a reason the swamp team has not given, unless it is labelled
_inferred_. Sergey's eight rules (2026-11-21) were inferred from the docs by an
agent, and one of them turned out to be wrong (see P2 below). Treat every
_inferred_ line the same way.

---

## Part 1: the promises

Sergey's test for a report: "Breaks a rule = bug. Keeps a higher rule over a
lower one = design choice. No rule covers it = question." The test only works if
the rules are written down. These are the candidate rules, checked against the
docs.

| # | Candidate rule | Status | Evidence |
| --- | --- | --- | --- |
| P1 | A workflow that works locally gives the same result on serve and on workers | **Partly docs** | Stated for the environment only: "To keep remote runs the same as local ones, the orchestrator snapshots its full environment and ships it with every dispatch" (`enablers/remote-execution.md`). Nested runs inherit the caller's placement since #4766 (same file). No general promise |
| P2 | The closest placement field wins, with no merging across levels | **Contradicted by docs** | "job-level overrides workflow, step-level overrides job, and an omitted field inherits from the parent" (`enablers/remote-execution.md`). Fields merge |
| P3 | Data is written once and never changed | **Docs** | "It never changes once written; a new write adds a new version" (`architecture.md`). Why: `primitives/data.md` §Why |
| P4 | A secret lives only in a vault | **Docs** | "Secrets resolved at run time, never frozen into YAML" (`design/README.md`); sensitive fields are moved to a vault before data is written (`primitives/data.md` §Why) |
| P5 | Definitions live in git, runtime data in the datastore | **Docs** | "Definitions are tracked in git; data lives in the datastore and never is" (`architecture.md`) |
| P6 | Anything swamp produces can be queried through swamp | **Not stated** | Sergey marked it "proposed" |
| P7 | If `validate` passes, the run doesn't fail for a reason `validate` could have found | **Not stated** | Sergey marked it "stated for expressions, proposed for all"; no such sentence found in `expressions.md` or `workflows.md` |
| P8 | Swamp hosts no agent and calls no LLM | **Docs** | "It never calls an LLM API and knows nothing about CI platforms. Agents drive swamp; swamp does not host one" (`architecture.md`, "What swamp deliberately does not do") |

### Compatibility: what is promised across releases?

This is the gap behind the #4766 argument. What exists:

- **Team**, Stack72, 2026-09-25, on a new datastore API: "we won't break existing
  BUT at the same time we won't be tied to the existing".
- **Team**, Stack72, 2026-03-13, release notes for container drivers: "**No
  Breaking Changes** The default driver remains raw. Existing models, workflows,
  and extensions work unchanged."
- **Team**, Stack72, 2026-03-18, on community extensions that broke when CLI
  bundling changed: "which we need to be better about backwards compatibility
  for".
- **Team**, Stack72, 2026-07-29: "we go for CalVer not semver". A version is a
  date, so it says when a release was made, not whether it breaks anything.
- **Docs**, an example of the practice: the model-to-behavior rename changed
  only the words people read. "The code and every stored format keep the model
  name" (`primitives/behaviors.md`, Glossary).
- **Team**, Stack72, 2026-11-21: "This is not a programming language
  specification. We have an api and it's documented."

**Not stated:** what counts as a breaking change, how long a deprecated name or
format keeps working, and whether "worked locally, fails on a worker" is a bug by
definition. See questions 1–3.

### When promises conflict

**Not stated** anywhere. Sergey's proposed order was "secrets > data integrity >
frozen API > P1 > throughput". The #4766 discussion was exactly this conflict:
Sven read it as compatibility (P1) against scalability; Stack72's answer was
that "placement was declarative and would chose a worker unless you chose
differently" (2026-11-20). See question 2.

---

## Part 2: decisions by primitive

### Swamp as a whole

| Decision | Status | Reason |
| --- | --- | --- |
| Swamp is for reusable automation built by agents, not a general workflow engine | **Team** | Adam, 2026-03-03, comparing Temporal: "swamp on the other hand is targeted more directly at the idea of building re-usable automation from agents. that's why the extension system works like it does, why models are static and re-usable, why workflows compose like they do, why validation exists, etc." |
| Swamp never calls an LLM | **Docs** for the fact; **Team** for one reason | `architecture.md` states it. Adam, 2026-10-22: "no tools and no LLM in the control flow == no prompt injection risk". Keeping the LLM out of swamp is what lets a workflow break "the lethal trifecta" |
| Local first; the hosted service stays small | **Team** | keeb, 2026-09-04: "1) swamp was built local first, 2) i do not want to ever erode people customizing swamp to fit their exact requirements, 3) i don't want your data, really, ever, unless i absolutely have to do it, 4) i don't want to confuse the business models/create perverse incentives here". It's "why ultimately i abandoned the hosted vault idea" |
| Swamp doesn't host your workloads | **Team** | keeb, 2026-06-13, on dropping a hosted runner prototype: "there are other services dedicated to hosting workloads and the world doesn't need yet another one. better to just integrate with all of them via extensions" |
| No root daemon | **Team** | keeb, 2026-03-26: "we very intentionally dont have `the docker model` where there's a daemon running as root that can do anything, mostly because we haven't needed it, and then upon reflection - because it would be good if we could hold onto that principle" |
| Determinism where it matters | **Team** | Stack72, 2026-02-17: "the workflows themselves SHOULD be deterministic - it will always evaluate the steps in the specific order". Adam, 2026-04-08: some processes "couldn't have been built to be 100% deterministic. we need the agent to evaluate the context and make decisions." keeb, 2026-12-08: "Determinism where it matters, the magic black box where it doesn't." |
| Not a multiplayer canvas like System Initiative | **Team** | Adam, 2026-01-27: SI put the right design "on an engine designed for multiplayer visual composition. That engine ... makes things just too 'weird' for most folks." |
| Built on Deno | **Team**, partly | keeb, 2026-08-13: "we use deno because of the bundling story". Why bundling matters so much is **not stated**; _inferred_: extensions ship as self-contained bundles that workers can run with nothing pre-installed |

### Behaviors

| Decision | Status | Reason |
| --- | --- | --- |
| "Model" renamed to "behavior" in what people read | **Team** | Stack72, 2026-10-14: "it'll help people understand it better". Stored formats kept `model` (**Docs**, `behaviors.md`) |
| A type in TypeScript with Zod schemas; a definition in YAML | **Not stated** | _Inferred_: code where logic is needed, data where an agent or person only fills in arguments, and schemas that `validate` can check before a run. See question 4 |
| Data a behavior writes can only be rewritten by the same definition | **Docs**, fact only | `behaviors.md` states the rule; no reason given. See question 5 |
| Lifecycles: the state machine sits in the behavior type | **Docs** and **Team** | `enablers/lifecycles.md` §Why covers the mechanism. Stack72, 2026-12-13: "It's no longer controlled by the agent, it's controlled directly in swamp", so flows can be locked down "for SOC2 processes" |

### Data

| Decision | Status | Reason |
| --- | --- | --- |
| Immutable and versioned | **Docs** | `primitives/data.md` §Why: workers can cache bytes forever, `data.latest()` is a cheap pointer read, re-runs have a history to reconcile against |
| A SQLite catalog beside the files | **Docs** | `primitives/data.md` §Why: CEL predicates push down to SQL |
| Data outside git | **Docs**, fact only | `architecture.md` states it; the reason is **not stated**. _Inferred_: run history grows without bound and may hold sensitive output |
| One datastore per team, not one for everyone | **Team** | Stack72, 2026-11-25: "throwing everything into the same datastore will not end well - same as if you throw all your TF state into the same bucket" |
| Datastore v3 with one leader writing | **Team** | Stack72, 2026-12-02: "v3 is the right path that we can solidify different datastores on top of. there's too much variety between local and remote right now". Why a single leader rather than multiple writers is **not stated** in the excerpt read here; `enablers/datastores.md` is 13,800 lines and has two Why passages on its commit log |

### Workflows

| Decision | Status | Reason |
| --- | --- | --- |
| Workflows are YAML DAGs, not code | **Not stated** | Adam's Temporal comparison (above) implies it: Temporal "is always implemented by writing code". See question 4 |
| Expressions are CEL | **Not stated** | _Inferred_: CEL is side-effect free and type-checkable, so `validate` can check expressions before a run. See question 6 |
| Placement is declarative; an unplaced step may run on any matching worker | **Team** | Stack72, 2026-11-20: "we made an explicit design that placement was declarative and would chose a worker unless you chose differently". Why "any worker" rather than "where the parent ran" was the default is **not stated** |
| Nested workflows inherit the caller's placement | **Docs** for the rule | `enablers/remote-execution.md`; changed in #4766. The reason for the change is in the Discord, not the docs |

### Vaults and secrets

| Decision | Status | Reason |
| --- | --- | --- |
| Secrets are read through CEL at run time | **Team** | Stack72, 2026-07-29: "the reason why vaults are not bad is that the agent NEVER sees the secret directly - the swamp workflow evaluates the CEL expression to get it" |
| Vault backends are extensions | **Team** | Stack72, 2026-04-24, on open source surviving agents: "if you create a community around a product / framework / project then it doesn't need to die. I mean that's why we went for extension points for all things in Vault. if you need something, you add it" |
| Sensitive output is moved to a vault before data is written | **Docs** | `primitives/data.md` §Why |
| No hosted vault | **Team** | keeb, 2026-09-04 (see "Local first" above) |

### Extensions

| Decision | Status | Reason |
| --- | --- | --- |
| Extension-first file layout | **Docs** | `primitives/extensions.md` §Why extension-first: files from sibling extensions would otherwise collide and silently overwrite |
| An app shipped in an extension waits for an operator to enable it | **Team** | Adam, "Swamp Applications!" (4:11): it "doesn't automatically become available inside of a swamp serve ... for security reasons" |
| CalVer versions | **Team** | Stack72, 2026-07-29: a changed behavior "must regenerate the version otherwise there's going to be a stale bundle"; CalVer "basically means it's publishable without you needing to do anything specific" |

### Serve and workers

| Decision | Status | Reason |
| --- | --- | --- |
| One port for every transport | **Docs** | `primitives/serve.md` §Why: one TLS certificate, firewall rule and `--server` URL |
| Shared control store, no gossip | **Docs** | `primitives/serve.md` §Why |
| Workers connect out; the orchestrator holds all state | **Docs** | `enablers/remote-execution.md` §Why this shape: workers sit behind NAT and in CI; one point for authorization and audit |
| Grants apply only through serve; a local `swamp` run is never checked | **Docs**, fact only | `enablers/access-control.md` states it. **Not stated** why. See question 7 |
| MCP is off by default and refused under `--auth-mode none` | **Docs**, partly | `surfaces/mcp.md`: "since that mode checks no token" |

### The agent interface

| Decision | Status | Reason |
| --- | --- | --- |
| Skills teach the agent; the CLI is the interface | **Team** | Adam, 2026-07-29: SI's MCP server "is largely worse than a combination of skill + swamp extension, with the exception of being able to plug in as easily ... where worse is a combination of how much context gets loaded into the agent (made better with mcp tool search, but still awkward), ability to combine response payloads". Serve has answered MCP clients at `/mcp` since December (`surfaces/mcp.md`). The deck's skills-vs-MCP section has the full sources |
| Skills install globally, not per repo | **Docs** | `surfaces/agent-interface.md` Background: per-repo copies went stale, N repos held N copies, and generated files sat in version control |
| CLI aliases for the same command | **Team** | keeb, 2026-10-15: "the reason we have aliasing at the cli layer is exactly because llm's tend to prefer some verbiage over others" |
| Use swamp's vocabulary when you ask | **Team** | Adam, 2026-02-25: "the vocabulary words trigger things like skills, or make the link between examples and the outcome you're looking for" |
| Neutral documentation tone | **Team** | Adam, 2026-05-20: "the neutral tone is actually very intentional - it comes from https://diataxis.fr/ ... it's not engaging on purpose, because it's documentation" |

---

## Open questions for the swamp team

Each would turn a **Not stated** row into a rule that a user, or the user's
agent, can apply without asking.

1. **Local and remote parity.** Is "a workflow that works on local swamp gives
   the same result on serve and on workers" a promise? If so, is a difference
   a bug by definition? (P1; swamp-club#4766.)
2. **Conflict order.** When two promises conflict, which wins? Is Sergey's
   order ("secrets > data integrity > frozen API > P1 > throughput") right?
3. **Compatibility policy.** What is a breaking change for workflow YAML,
   definition YAML, the behavior API, the extension format and the datastore?
   How long does a deprecated name keep working? Where is a breaking change
   announced?
4. **YAML for definitions and workflows, TypeScript for types.** Why this
   split rather than all code (like Pulumi or Temporal) or all YAML?
5. **Definition-bound data.** Why can only the same definition rewrite a
   behavior's data?
6. **CEL.** Why CEL for expressions? Is "`validate` can check it" (P7) part of
   the reason, and is P7 a promise?
7. **Local runs skip grants.** Is this because the repo owner is trusted, or
   because a local run has no identity to check? What should a team do that
   wants every run checked (`swamp datastore claim`)?
8. **Default placement.** Why does an unplaced step run on any matching worker,
   rather than where its parent ran or on the orchestrator?
9. **P6 and P7.** Should "anything swamp produces can be queried through swamp"
   and "if validate passes, the run doesn't fail for a reason validate could
   find" become promises?
10. **Where reasons live.** Could the decisions in "the internal dossier" that
    still shape behavior today get a one-line public summary each? Or could each
    primitive doc get a Why section that states its promises?

## Sources

- swamp design docs, 20261214.174607.0: `design/README.md`,
  `design/architecture.md`, `design/primitives/*.md`, `design/enablers/*.md`,
  `design/surfaces/*.md`.
- swamp Discord export (`#discussion`, `#announcements`, `#meta`), quoted with
  the speaker and date.
- Adam, "Swamp Applications!", Swamp Club YouTube, 2026-11-24.
- The 2026-11-20/21 thread between SvenDowideit, Stack72, keeb and Sergey; see the
  deck's "Bug or design?" slide (`bug-test`).
