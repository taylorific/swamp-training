# Why swamp works the way it does

A register of swamp's design decisions and the reasons for them. It covers the
reasons the swamp team has stated and the ones nobody has written down yet.

Started 2026-12-14 against swamp 20261214.174607.0 (`~/.swamp/source/design`)
and the swamp Discord export up to 2026-12-14. Updated the same day with
Stack72's answer to swamp-club lab #5848.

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

## What the swamp team said

We filed the open questions as swamp-club lab #5848
(https://swamp-club.com/lab/5848). Stack72 answered on 2026-12-14 and closed
the issue as **not planned**:

- **Declined:** a list of project-wide promises, a ranking for when they
  conflict, and a Why section in every primitive doc.
- **Instead:** "a documentation change where we can identify a decision someone
  needs to make and show that our current guidance is missing, ambiguous or hard
  to find." Tell the team where you looked first and what you expected.
- **Filing bugs:** "You don't need to find a written rule that swamp broke
  before reporting a bug ... The burden is on us to explain why the behaviour is
  correct."
- **Kept open, separately:** compatibility. "How much notice will I get before a
  workflow that runs today needs editing?" is "a fair question", and the team has
  to decide what notice and migration support it will offer before publishing a
  commitment.
- **What the team will be held to, for #4766:** "If you target `web-1` and call
  that child without overriding placement, you shouldn't have to repeat `web-1`
  throughout the child ... If a future release silently sends that work to the
  orchestrator, I'd treat that as a regression."

So Part 1 below is the history of a proposal the team declined, not a list of
rules to test a report against. Part 2 and the answers at the end carry the
team's reasons where Stack72 gave them. Quotes marked **Team (#5848)** come
from that answer.

## How to read it

Every reason carries one of three marks:

- **Docs**: stated in swamp's design docs. The file is named.
- **Team**: stated by someone on the swamp team outside the docs, usually in the
  Discord. The person and date are named. These are working statements, not
  policy, until the docs adopt them.
- **Not stated**: no reason found. Where a reason seems likely, it is labelled
  _inferred_ and needs the team to confirm or correct it. The question to ask is
  in [The questions we asked](#the-questions-we-asked-and-the-answers).

Nothing here is a reason the swamp team has not given, unless it is labelled
_inferred_. Sergey's eight rules (2026-11-21) were inferred from the docs by an
agent, and one of them turned out to be wrong (see P2 below). Treat every
_inferred_ line the same way.

---

## Part 1: the promises

Sergey's test for a report: "Breaks a rule = bug. Keeps a higher rule over a
lower one = design choice. No rule covers it = question." The test only works if
the rules are written down. These are the candidate rules, checked against the
docs. **The swamp team declined both the test and the list (#5848)**: a bug
report needs no written rule, and a promise this broad wouldn't tell anyone what
to change. The last column gives the team's answer.

| # | Candidate rule | Status | Evidence | Team (#5848) |
| --- | --- | --- | --- | --- |
| P1 | A workflow that works locally gives the same result on serve and on workers | **Declined** | The environment is forwarded "to keep remote runs the same as local ones", but the worker keeps its own `HOME`, `PATH` and other host values (`enablers/remote-execution.md`) | "I'd expect the same placement rules to apply wherever the workflow runs. I wouldn't promise identical results across machines." A workflow can depend on a file, a tool, an account or a system that exists only on one host |
| P2 | The closest placement field wins, with no merging across levels | **Contradicted by docs** | "job-level overrides workflow, step-level overrides job, and an omitted field inherits from the parent" (`enablers/remote-execution.md`). Fields merge | Within one workflow, placement resolves field by field: job labels and a step's platform both apply. Across a workflow call, a child that sets its own placement for a step drops the caller's selectors and pin |
| P3 | Data is written once and never changed | **Docs** | "It never changes once written; a new write adds a new version" (`architecture.md`). Why: `primitives/data.md` §Why | Not disputed |
| P4 | A secret lives only in a vault | **Docs** | "Secrets resolved at run time, never frozen into YAML" (`design/README.md`); sensitive fields are moved to a vault before data is written (`primitives/data.md` §Why) | Not disputed |
| P5 | Definitions live in git, runtime data in the datastore | **Docs** | "Definitions are tracked in git; data lives in the datastore and never is" (`architecture.md`) | Not disputed |
| P6 | Anything swamp produces can be queried through swamp | **Declined** | `swamp data query` finds data artifacts by metadata and JSON content (`enablers/data-query.md`) | "Anything" would take in progress messages, diagnostics and transient events, which raises what to keep, for how long and who reads it. Report the information you tried to retrieve and couldn't |
| P7 | If `validate` passes, the run doesn't fail for a reason `validate` could have found | **Declined as a guarantee** | `validate` and `evaluate` deliberately leave `env` unresolved (`enablers/expressions.md`) | A guarantee "doesn't tell the person running the command which checks actually ran". But an invalid literal the validator had the schema for, found only after earlier steps changed things, is "a very useful report": send the smallest example |
| P8 | Swamp hosts no agent and calls no LLM | **Docs** | "It never calls an LLM API and knows nothing about CI platforms. Agents drive swamp; swamp does not host one" (`architecture.md`, "What swamp deliberately does not do") | Not disputed |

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
format keeps working, and where a breaking change is announced.

**Team (#5848):** this is the one question Stack72 kept open. The answer differs
for someone reading workflow YAML, an extension author compiling against an API
and an operator opening an existing datastore. "I wouldn't infer a support window
from a Discord conversation or from the way we handled a previous migration." He
would start from "a concrete upgrade decision someone needs to make" and the
interface it depends on. Until then, the Discord quotes above describe past
practice, not a commitment.

### When promises conflict

Sergey's proposed order was "secrets > data integrity > frozen API > P1 >
throughput". Sven read #4766 as compatibility (P1) against scalability.

**Declined (#5848).** Stack72 wouldn't want anyone to read "secrets > data
integrity" "as permission to silently lose data whenever a secret is involved":
swamp can often satisfy both by refusing an operation before writing anything and
saying what to correct. A useful decision names one operation, its constraints,
what swamp does when it can't satisfy them and the state the user is left in.
Bring a case where two documented behaviors really conflict; there's no
project-wide ranking.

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
| A type in TypeScript with Zod schemas; a definition in YAML | **Docs** and **Team (#5848)** | `architecture.md` ("The story, top down") describes the split. Stack72: the useful question is where to put a change. A second instance of an existing behavior, or composing existing methods, is YAML. Teaching swamp to talk to a new system needs an implementation, and that's TypeScript. He didn't reconstruct the original reason for choosing those languages |
| Data a behavior writes can only be rewritten by the same definition | **Docs** and **Team (#5848)** | Two properties: an existing version stays immutable, and swamp checks the owner before allocating a new one (`primitives/data.md`, write path step 2). Stack72: otherwise "the consumer could start reading a different producer's output without changing its reference". If you need to transfer ownership, tell the team the use case |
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
| Expressions are CEL | **Team (#5848)**, partly | CEL "gives us a common way to express references and conditions in YAML", and some expressions can be inspected before a run. Stack72 wouldn't claim static validation was the original reason "without evidence for that decision". Checking an expression differs from resolving it: `validate` and `evaluate` leave `env` unresolved, since a laptop can't know serve's environment (`enablers/expressions.md`) |
| A method with no effective placement runs on the orchestrator | **Team (#5848)**, correcting our question 8 | The premise "an unplaced step runs on any matching worker" was wrong. A step with no placement written on it may still inherit one. With no effective placement, a method runs locally on the orchestrator when allowed; in remote-only mode serve refuses an unplaced non-internal method (`method_execution_service.ts`). Swamp doesn't pick an arbitrary worker. A label selector can land on any matching worker; a pin names one |
| Nested workflows inherit the caller's placement, including its worker pin | **Docs** and **Team (#5848)** | `primitives/workflows.md` and `enablers/remote-execution.md`; changed in #4766 (swamp PR #3846), tested in `placement_test.ts`. The reason: a job targets `web-1`, installs Caddy, then calls a child to set capabilities on that binary. If the child ran on the orchestrator, "both steps could even succeed and leave the deployment wrong". Opt out with `placement: own` on the call, or placement in the child |
| A child's own placement drops the caller's selectors and pin | **Docs** (`primitives/workflows.md`) | "Otherwise a specific target from the caller could override the pool the child explicitly chose." Stack72 cites it as the kind of reason worth keeping beside the rule |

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
| Grants apply only through serve; a local `swamp` run is never checked | **Docs** and **Team (#5848)** | Serve enforces grants in its request handlers, and a direct local run doesn't pass through them (`enablers/access-control.md`). Stack72: don't read that as "every local user is trusted", nor think identifying the local user would enforce the policy. A team that wants grants checked must send the operation through serve. `swamp datastore claim` makes a v3 datastore refuse direct writes and route them through serve, which protects the shared datastore; "It doesn't turn every local invocation into a request authorised by serve" |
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

## The questions we asked, and the answers

Filed as swamp-club lab #5848. Stack72 answered each one on 2026-12-14; the
rows above carry the detail.

| # | Question | Answer |
| --- | --- | --- |
| 1 | Is "works locally, same result on serve and workers" a promise? | **No.** The same placement rules apply everywhere; results can differ because hosts differ. "If swamp ignores an explicit worker target, I'd investigate swamp" |
| 2 | Which promise wins in a conflict? | **No ranking.** Bring the specific operation and case |
| 3 | What is the compatibility policy? | **Open.** The one question kept for a separate discussion; start from a concrete upgrade decision |
| 4 | Why YAML for definitions and workflows, TypeScript for types? | Configure or compose in YAML; teach swamp a new system in TypeScript (`architecture.md`) |
| 5 | Why is data tied to its definition? | So "latest" can't silently switch to a different producer |
| 6 | Why CEL? Is P7 a promise? | A common expression language for YAML; static validation isn't claimed as the reason. P7 is not a guarantee |
| 7 | Why do local runs skip grants? | Grants live in serve's handlers. To have them checked, go through serve; `datastore claim` protects writes, not every local command |
| 8 | Why does an unplaced step run on any matching worker? | **It doesn't.** With no effective placement it runs on the orchestrator, or serve refuses it in remote-only mode |
| 9 | Should P6 and P7 become promises? | **No**, but report the data you couldn't retrieve and the invalid literal `validate` should have caught |
| 10 | Where should reasons live? | In the doc that owns the behavior, where the decision is made (`design/README.md`). Counting Why headings doesn't measure that |

Our premise in question 10 needs the same correction. "About 30 of the 51 design
docs have no Why section" counted headings, and `primitives/workflows.md` is one
of them. It still explains, beside the rule, why a child's own labels drop an
inherited target.

## Sources

- swamp design docs, 20261214.174607.0: `design/README.md`,
  `design/architecture.md`, `design/primitives/*.md`, `design/enablers/*.md`,
  `design/surfaces/*.md`.
- swamp Discord export (`#discussion`, `#announcements`, `#meta`), quoted with
  the speaker and date.
- Adam, "Swamp Applications!", Swamp Club YouTube, 2026-11-24.
- swamp-club lab #5848, "Document swamp's promises and the reasons behind its
  design choices", filed 2026-12-14; Stack72's answer the same day, closed as
  not planned.
- The 2026-11-20/21 thread between SvenDowideit, Stack72, keeb and Sergey; see the
  deck's "Bug or design?" slide (`bug-test`).
