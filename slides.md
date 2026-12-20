---
# You can also start simply with 'default'
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
hideInToc: true
title: Swamp Training
author: Mischa Taylor
info: |
  ## Slidev Starter Template
  Presentation slides for developers.
# apply unocss classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# open graph
# seoMeta:
#  ogImage: https://cover.sli.dev
themeConfig:
  paginationX: r
  paginationY: t
  paginationPagesDisabled: [1]
---

# Swamp Training

##### Mischa Taylor | 📧 <taylor@linux.com>

<div @click="$slidev.nav.next" class="mt-12 py-1" hover:bg="white op-10">
  Press Space for next page <carbon-arrow-right />
</div>

<div class="abs-br m-6 text-xl">
  <button @click="$slidev.nav.openInEditor()" title="Open in Editor" class="slidev-icon-btn">
    <carbon-edit />
  </button>
  <a href="https://github.com/slidevjs/slidev" target="_blank" class="slidev-icon-btn">
    <carbon-logo-github />
  </a>
</div>

<!--
The last comment block of each slide will be treated as slide notes. It will be visible and editable in Presenter Mode along with the slide. [Read more in the docs](https://sli.dev/guide/syntax.html#notes)
-->

---
hideInToc: true
routeAlias: toc
---

# Table of Contents

<Toc columns="2"/>

---
hideInToc: true
routeAlias: quick-check
class: compact-table
---

# Quick check: true or false?

Before anything about swamp, three statements about the AI agent you already use (Claude, ChatGPT, etc.)

| | Statement | True or false? |
| --- | --- | --- |
| **1** | My agent got a task right last week, so the same request gets the same result this week | ? |
| **2** | A well-written instructions file (`AGENTS.md`, `CLAUDE.md`) or skill makes my agent follow my process | ? |
| **3** | When my agent says “done, I restarted the device,” the device restarted | ? |

Hold on to your answers. We'll come back to all three before the end of phase 1.

<!--
Show of hands for each statement. Don't give the answers yet.

This is a pre-test on purpose. If you explain swamp clearly to people who think they already
understand their agent, they nod along and learn nothing. If they first commit to an answer that
turns out to be wrong, they want to hear why. Most rooms say "true" to at least one.
-->

---
layout: section
routeAlias: journey
---

# The Swamp Journey

<!--
The framework for adopting swamp comes from keeb (Nick Stinemates) on the swamp Discord.
-->

---
hideInToc: true
---

# If your agent can already do the task, why add swamp?

- **Swamp is an automation framework built for AI agents:** your agent writes the automation,
  and swamp runs it, remembers what happened, and checks the agent's work.

<div class="text-sm opacity-70 mt-4">

Swamp will make your agent use better, more reliable and more cost effective.

</div>

---
hideInToc: true
routeAlias: what-problem
class: compact-table
---

# Which problem brings you to swamp?

R.I.Pienaar, new to swamp, watched the intro video: great, but *"not big on 'if you have this
problem to solve, swamp is the tool'"*. Which of these three people are you?

| You | What you bring | Start here |
| --- | --- | --- |
| *"a shortish prompt"* | An idea; good enough is fine | <Link to="first-prompt" title="Paul's status page"/> |
| *"a former IaC lover"* | Systems you already run | <Link to="platform-swamp-layout" title="The team's platform repo"/> |
| *"6 months in thinking about a thing"* | A detailed, long-term vision | <Link to="stagecraft" title="Stagecraft"/> |

<v-click>

Swamp doesn't choose for you. keeb: *"we ship a primitive which helps you solve problems."* Two days
later, R.I.Pienaar shared an explainer with the shortest answer yet:

> Use the model to write the automation, not to be the automation.

</v-click>

<!--
Misconception: swamp is a product for one kind of person, so a newcomer has to work out whether they
qualify. R.I.Pienaar laid out a spectrum and asked where swamp sits; keeb's answer was "I literally
think about this all day".

Source: swamp Discord #discussion, 2026-11-25. R.I.Pienaar: 'Do yous have a "what is swamp when
you're not on 15 cups of coffee a day like us?" guide'; "web site is a lot of do tech thing with tech
things and not a lot of why or to what desired outcome"; "get its lego and not flat pack furniture
and this is a good thing"; "I have invested 6 months in thinking about a thing and i know what I want
in minutiae". keeb compared the choice to IaaS vs. PaaS, and said of a customer: "they really wanted
a product to make a whole bunch of decisions so they didnt have to".
The third column is this deck's mapping, not the Discord's.

The closing line is from the explainer R.I.Pienaar posted on 2026-11-27 ("Got the slop machine to
explain it to me in a way that makes sense (to me at least)"), so an AI wrote the sentence.
-->

---
hideInToc: true
routeAlias: skill-for-loop
---

# Why not just write a skill for it?

Scott Tolinski's sites folder keeps filling up with stray projects. He asks Claude to tidy it up.
It mostly works, so he writes a skill: *“here's how to always clean up my sites folder.”*

<v-click>

Every run, a frontier model reads the skill and reinvents the same for loop from scratch:

| | A skill | The same prompt, *with swamp* |
| --- | --- | --- |
| Each run | Frontier tokens, re-deriving the steps | A behavior: typed inputs (the folder, a list of criteria), code, stored results |
| Getting it right more often | Pay for a newer model: “80% of the time to 90%” | It runs the same way every time |
| When it grows | Another paragraph in the skill | Refactor one behavior, wire in the next (deploy the folder when it changes) |

> You're going to take that thing and you're going to tack the words *with swamp* on the end of it.

</v-click>

<div class="text-xs opacity-70 mt-1">

Source: Adam Jacob on Syntax, [WTF is a Software Factory?](https://www.youtube.com/watch?v=aYz9G3__Z4g&t=238s) (3:58)

</div>

<!--
Adam's framing of the opening question for people who already use Claude Code or Codex. The
classification step uses Jev (TypeSafe's model, the same one in John Watson's alert triage);
swamp stores each classification result so later workflow steps can query it.
-->

---
hideInToc: true
routeAlias: script-instead
class: compact-table
---

# Why not have Claude write a Python script instead?

A script runs the same way every time too. But **the code is the easy part.**

<v-click>

Swamp is everything you'd otherwise ask Claude to build *around* the script, every time, a little
differently:

| | A script Claude wrote | The same code, *with swamp* |
| --- | --- | --- |
| Shape | Its own flags, output and error handling | Same every time: a Zod schema and named methods the agent can call |
| Results | An exit code and stdout | Saved data from every run, there to query later |
| “It worked” | Exit 0, or the agent's word | Verify steps and gates, plus `swamp audit` |
| Starting point | A blank file | Search the extension registry, then extend |
| Secrets, chaining | Environment variables and glue scripts | Vaults, and workflows that pass each result on |

For a one-off, a script is fine. Once you'll run it again or ask about a run later, move it into
swamp. Keep your Python or Rust: a behavior type can wrap it.

</v-click>

<!--
The question after "why not a skill": a script is deterministic, so what's left? Everything
around it. Each row has a payoff later in the course:
- Shape: "When you ask swamp for something, is it just writing TypeScript?" (each method is a tool call)
- Results: "Why wrap a CLI that already has a good --help?" (the curl 404 that exit 0 hid)
- "It worked": the quick check's statement 3, and the break-the-workflow labs
- Starting point: "Did the agent write the installer from scratch?" (three methods, not an installer)
Concede the one-off case up front; the deck draws the same line for command/shell.

Outside confirmation: the Thoughtworks Technology Radar (Vol. 35, published 4 Nov 2026) put swamp in
Assess and made this point. An agent told to write and commit scripts can get close, but without
swamp's typed interfaces, run history or reusable modules. The entry also notes that swamp replaces
System Initiative (Assess, April 2025) and advises trying it on low-risk internal automation first,
since it ships a release for every commit. Posted to the swamp Discord #discussion on 12 Nov 2026.
-->

---
hideInToc: true
class: compact-table
---

# Three phases of adopting swamp

| Phase | What you do | What you get |
| --- | --- | --- |
| **1. Install swamp** | Install swamp. Ask your agent for the same things, and add **“with swamp”** | Each request builds automation you can repeat |
| **2. Connect your systems** | Tell your agent to build a swamp **extension** for each system you use | Commands your agent can run on those systems, with every result recorded |
| **3. Automate what you repeat** | Tell your agent to make a swamp **workflow** for each task you repeat | One command, or a schedule, that runs the task the same way every time |

Expect to spend a while in each phase before moving on. Each builds on the one before, and
many people stay in phase 1 or 2 for a long time.

<div class="text-sm opacity-70 mt-4">

The journey comes from keeb (Nick Stinemates), on the swamp Discord.

</div>

---
layout: section
---

# One Thing, End to End

<!--
Set the contract for the whole session: one task, carried all the way through.
-->

---
hideInToc: true
---

# You're going to automate one thing

- You're going to take one task all the way from “I want this” to a working automation.
- Then you're going to break the automation.
- Then you're going to see why the automation survives the kinds of things that happen in real systems.
- By the end, you'll have learned most of the important parts of Swamp along the way.

---
hideInToc: true
class: requirement-slide
---

# Make Swamp Do Something

Here's the requirement:

> **Make this terminal display a picture.**

That's all you're going to give Swamp to start with.

Just the outcome.

---
hideInToc: true
---

# What Does Success Look Like?

You'll want to start with an ordinary image:

```text
swamp.png
```

And eventually be able to type **one command** against that file and see the image inside the
terminal, on Ubuntu, macOS and Windows.

Which command? You don't know yet, and that's the point:

- You're not going to figure out how to do that.

- You're going to ask Swamp to figure out how to automate it.

---
hideInToc: true
---

# What you need

Two tools: Swamp and an AI agent that can run commands on your machine.

| | What it is | Why you need it |
| --- | --- | --- |
| **Swamp** | The thing that runs, remembers and verifies the automation | It is the subject of the training |
| **An AI agent** | Claude Code, Codex, Gemini CLI, Copilot CLI, Cursor, … | You ask in plain words; it builds and runs the automation |

**Any of those agents will do.** I'll use Claude Code for the worked example, and I'll call out
the few places where the agent you picked changes what you type.

---
layout: section
---

<div class="phase-badge">Phase 1 · Install swamp</div>

# Setting Up

<!--
Installation. Keep this brisk; the interesting part is after the repo exists.
-->

---
hideInToc: true
---

# Phase 1: what changes when you add “with swamp”?

You already ask an agent to restart a container or tidy a git branch. **Keep asking, and add two words:**

```text
Restart the stuck nginx container on web-1 with swamp.
```

<v-click>

| | Your usual prompt | The same prompt **with swamp** |
| --- | --- | --- |
| **The first time** | The agent runs one-off commands | The agent searches for an existing extension, then builds a method |
| **What's kept** | A chat transcript of what the agent says it did | Each result, saved as versioned data in `.swamp/` |
| **The next time** | The agent works the task out again, maybe differently | One command runs the same steps, with no agent needed |
| **Checking the work** | You take the agent's word | `swamp audit` shows commands the agent ran around swamp |

</v-click>

<!--
Say it: no swamp vocabulary is needed yet; swamp's instructions steer the agent.
Misconception: "I have to learn swamp before swamp helps me." Phase 1 asks for nothing but the
usual prompt plus "with swamp", run inside a swamp repo. Ask the room to guess what changes
before the reveal. Each row pays off later: search-first on "Choose your own adventure"
(CLAUDE.md rule 1), versioned data on "Run a method, get data", one command on "The payoff",
and audit on "Check what the agent ran with swamp audit".
-->

---
hideInToc: true
routeAlias: vocabulary
class: compact-table
---

# Swamp vocabulary at a glance

You'll see these words before the course explains them. Each links to its full explanation.

| Word | Meaning | More |
| --- | --- | --- |
| **Behavior** | Swamp's unit of work: a behavior type plus a behavior definition | <Link to="swamp-lingo" title="Swamp lingo"/> |
| **Behavior type** | TypeScript code: the methods and the settings they need | <Link to="swamp-lingo" title="Swamp lingo"/> |
| **Behavior definition** | YAML settings for one use of a behavior type | <Link to="swamp-lingo" title="Swamp lingo"/> |
| **Method** | One action a behavior type can run | <Link to="swamp-lingo" title="Swamp lingo"/> |
| **Extension** | A shareable package of behavior types, workflows and more | <Link to="extensions" title="Extensions"/> |
| **Data** | What a method saves: versioned, kept in `.swamp/` | <Link to="data" title="Data"/> |
| **Workflow** | YAML steps: methods to run, assertions to check | <Link to="workflows" title="Workflows"/> |
| **Vault** | Where swamp reads secrets from when a step runs | <Link to="keeping-secrets" title="Secrets"/> |
| **Collective** | A person's or team's account for publishing extensions | <Link to="collectives" title="Collectives"/> |

---
hideInToc: true
---

# Installing Swamp

| Use | Cost |
| --- | --- |
| Personal | Free |
| Work | 30-day free trial, then a paid plan ([pricing](https://swamp-club.com/pricing)) |

The `swamp` CLI is the same on every plan. A paid plan adds private <Link to="extensions" title="extensions"/> (shareable packages of behaviors, workflows and more) and a <Link to="collectives" title="collective"/> (a shared account for publishing them to your organization).

Installing asks you to create a swamp-club.com account ([license](https://swamp-club.com/software-license-agreement), [registry terms](https://swamp-club.com/extension-registry-terms)).

The install script:
- Downloads the latest release from [GitHub](https://github.com/swamp-club/swamp/releases)
- Installs the binary to `~/.swamp/bin/swamp`
- Links `/usr/local/bin/swamp` to that binary, if you have permission

---
hideInToc: true
---

# Installing Swamp - Linux/macOS

```bash
# Install Swamp
curl -fsSL https://swamp-club.com/install.sh | sh

# Verify the Installation
swamp version
```

---
hideInToc: true
---

# Installing Swamp - Windows Powershell

Hit `Windows+R` and run `wt`. You should see a Windows Terminal command line prompt.

```powershell
# Install Swamp
irm https://swamp-club.com/install.ps1 | iex
```

```powershell
# Verify the installation (in a new shell)
swamp version
```

No admin rights needed. Where the script puts `swamp.exe` depends on the prompt you run it from:

| Prompt | Installs to | Adds the folder to |
| --- | --- | --- |
| Normal | `%LOCALAPPDATA%\swamp` | Your user PATH |
| Run as administrator | `C:\Program Files\swamp` | The machine PATH, for every user |

Use a normal prompt unless every account on the machine needs swamp.

<!--
The script checks the download's SHA-256 twice: against the artifact's checksum file and against
the GitHub release's checksums.txt. Only x86_64 is supported; Windows on ARM fails.
-->

---
hideInToc: true
---

# Installing Swamp - Misc

You can also find the latest release instructions on https://github.com/swamp-club/swamp/releases

---
hideInToc: true
---

# Install an AI agent - Linux/macOS

Pick one. The rest of the deck works the same whichever you choose.

```bash
curl -fsSL https://claude.ai/install.sh | bash          # Claude Code
curl -fsSL https://chatgpt.com/codex/install.sh | sh    # Codex CLI
npm install -g @google/gemini-cli                       # Gemini CLI
curl -fsSL https://gh.io/copilot-install | bash         # Copilot CLI
curl https://cursor.com/install -fsS | bash             # Cursor CLI
```

Verify, using the name of the agent you installed:

```bash
claude --version        # or: codex, gemini, copilot, cursor-agent
```

If that command isn't found, add its directory to PATH and try again:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

<!--
Install commands drift. Point people at the vendor's install page if one fails.
Everything after these two slides is agent-neutral except the slash-command syntax.
-->

---
hideInToc: true
---

# Install an AI agent - Windows

Same five agents, from an ordinary PowerShell prompt:

```powershell
irm https://claude.ai/install.ps1 | iex                 # Claude Code
npm install -g @openai/codex                            # Codex CLI
npm install -g @google/gemini-cli                       # Gemini CLI
npm install -g @github/copilot                          # Copilot CLI
irm 'https://cursor.com/install?win32=true' | iex       # Cursor CLI
```

The `npm` installs need Node.js 22 or later.

Verify, using the name of the agent you installed:

```powershell
claude --version        # or: codex, gemini, copilot, cursor-agent
```

Whichever platform you're on, each agent prompts you to sign in the first time you run it.

---
hideInToc: true
---

# Create a swamp repo, or use the one you have

Use the directory where you already work with your agent. It doesn't need to be a git repo, and
it doesn't need to contain code. Create a new one only if you don't have one:

```bash
mkdir swamp-thing && cd swamp-thing   # only if you don't have a directory yet

swamp auth login    # once per machine: sign in with your swamp-club account
swamp repo init     # adds swamp's files next to yours
```

Run `swamp auth login` in your own terminal, not through your agent: with no terminal it falls
back to a password prompt and fails. Agents, CI and daemons set `SWAMP_API_KEY` instead.

`repo init` adds `.swamp.yaml`, folders such as `models/` and `workflows/`, and swamp's own
sections in `CLAUDE.md` and `.gitignore`. Your files, and your own `CLAUDE.md` notes, stay as
they are.

The automation you build lives in those files, so consider keeping the directory in git: that's
how you share it and roll it back. <Link to="what-to-commit" title="What to commit, what to ignore"/>

---
hideInToc: true
routeAlias: swamp-start
class: compact-table
---

# Do you need the `repo init` steps at all?

No. One command does the steps from the last slide, plus the first prompt:

| By hand | With `swamp start` |
| --- | --- |
| `mkdir` and `cd` into a directory | Pick or create a **workspace** on a local page |
| `swamp auth login`, `swamp repo init --tool <agent>` | Sign in if needed; swamp sets up the workspace for the agent you pick |
| Start the agent (`claude`, `codex`, ...) **inside** the repo | Swamp opens the agent in a new terminal, in the right folder |
| Type your first prompt | Describe the task on the page |

```bash
swamp start                        # opens the page in your browser
swamp start --workspace home-lab   # skips the picker; --path <dir> picks where a new one goes
```

You don't need to know where the folders are. This course uses the by-hand steps so you can see
each one.

<!--
New in swamp 20261013.025835. `swamp start --json` lists workspaces and the agents on the PATH
(Claude Code, Codex, Cursor, OpenCode, Copilot, Kiro, Pi, Amp, Antigravity) and changes nothing.
--no-browser prints the page address instead. A new workspace goes in --path, else the folder
set with `swamp config set workspaces.dir`, else swamp's data directory.

A preview since 2026-11-30 (`swamp serve host`, swamp PR #4065): one serve host for many workspaces. Seth
described the plan in Swamp Weekly, week ending 2026-11-20 (2:45): "a
single service that knows about your workspaces and can create, manage, serve instances that
will route through it", so the many repos around your home directory, some with their own
swamp serve, share one address and one sign-in.
-->

---
hideInToc: true
---

# Can this terminal show `swamp.png` yet?

Put `swamp.png` in the repo and try:

```bash
cat swamp.png
```

<v-click>

No. A terminal shows text, so `cat` prints binary noise. Nothing about the terminal has changed
yet: `repo init` only taught your agent about swamp.

Next, look at what swamp told your agent. Then, in <Link to="ask-for-the-outcome" title="Ask for the outcome"/>,
hand the agent the requirement.

</v-click>

<!--
A-plot check-in during setup, so the room remembers what all this installing is for.
-->

---
hideInToc: true
class: compact-table
---

# How does your agent know swamp before your first prompt?

`swamp repo init` doesn't just make directories. Swamp also writes files that steer your agent:

| File | What the file does |
| --- | --- |
| `CLAUDE.md` | Eleven rules for working in a swamp repo, plus a list of skills to load |
| `~/.claude/skills/swamp*` | Two skills, `swamp` and `swamp-getting-started`, that the agent loads on demand |
| `.claude/settings.local.json` | Commands the agent may run without asking, plus an audit hook |

Other agents get the same rules with `swamp repo init --tool <name>`: `AGENTS.md` for Codex,
Copilot, Amp and OpenCode; `.cursor/rules/` for Cursor; `.kiro/steering/` for Kiro. Gemini CLI
isn't built in: define it with `swamp agent setup`.

Wrong agent? `swamp repo upgrade --tool codex` swaps the files; repeat `--tool` for more than one.

Whichever agent you use, **your agent already knows what swamp is** before giving a single prompt.

<!--
Tip from Dieter_be on the swamp Discord: "I have many times accidentally init'd my repos for
claude, even though I use codex, but then I just have swamp repo upgrade --tool codex in my
shell history where I need it." --tool replaces the enrolled list; plain `repo upgrade` keeps it.
-->

---
hideInToc: true
routeAlias: init-global
class: compact-table
---

# Does `repo init` only change this repo?

No. The default, `--tool claude`, also writes to your home directory:

| Where | What `repo init` writes |
| --- | --- |
| The repo | `CLAUDE.md`; `.claude/settings.local.json` with 61 allow rules and the audit hook |
| `~/.claude/skills/` | `swamp` and `swamp-getting-started`: **every** Claude Code session on the machine sees them |

Jamie Stormbreaker calls it “a global side effect of a per-repository command.” His team runs
swamp from one operations repository, so they scope it:

```bash
swamp repo init --tool none    # no agent files at all, nothing outside the repo
```

Then they copy the two skills into that repo's `.claude/skills/`, where Claude Code loads them
for that repo only.

> The skills are good. We just want them scoped.

<div class="text-xs opacity-70 mt-1">

Source: Jamie Stormbreaker, [Setting up Swamp in a C# and Unity shop](https://reset.dev/blog/setting-up-swamp), 23 October 2026

</div>

<!--
Checked on swamp 20261022 with HOME pointed at an empty directory: `repo init` wrote
~/.claude/skills/swamp and ~/.claude/skills/swamp-getting-started; `repo init --tool none` wrote
nothing under HOME and no CLAUDE.md or .claude/. The settings file had 61 allow entries and
PostToolUse/PostToolUseFailure hooks (the post says "sixty allow rules and an audit hook").
-->

---
hideInToc: true
class: compact-table
---

# The rules swamp gives your agent

Swamp manages one section of `CLAUDE.md` and rewrites that section on `repo init`.

| Rule in `CLAUDE.md` | Where the rule shows up |
| --- | --- |
| 1. Search before you build | The agent reuses a community extension |
| 2. Extend, don't be clever | The agent adds methods, not a shell script |
| 3–4. Use the data model, with CEL | Steps read `data.latest(...)` |
| 7. Pin npm versions | Every `import` names a version |
| 10. Use swamp, don't bypass it | `swamp audit` flags commands run around swamp |
| Always load swamp skills | Tests, publishing, schedules |

On later slides, callouts like this one mark where swamp's instructions steered the agent:

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via `CLAUDE.md` rule 1, "Search before you build":** search the registry before writing new code.

---
hideInToc: true
routeAlias: allowlist
---

# Can the agent run a workflow without asking you?

`.claude/settings.local.json` lists the swamp commands Claude Code may run without asking you.
Is `swamp workflow run` on the list?

<v-click>

| Allowed without asking | Not on the list, so Claude Code asks first |
| --- | --- |
| `swamp behavior get`, `create`, `edit`, `validate` | `swamp behavior run` (or the legacy `swamp model method run`) |
| `swamp workflow get`, `create`, `edit`, `validate` | `swamp workflow run` |
| `swamp data ...`, `swamp repo ...`, most `swamp vault ...` | `swamp extension pull`, `push`, `swamp vault read-secret` |

The agent can read and write automation freely. **Running automation still needs your OK.**

</v-click>

<!--
Rooms split both ways: some expect the agent to run anything, others expect a prompt for every
command. The answer is in between: writing automation is free, running automation asks.
As of swamp 20261014.204224, the allowlist names each subcommand three ways: `swamp behavior get`,
`swamp behaviour get` and the legacy `swamp model get`. A repo initialized on an older swamp lists
only the `model` spelling; `swamp repo upgrade` refreshes the settings file.
-->

---
hideInToc: true
---

# Check what the agent ran with `swamp audit`

The same settings file adds a hook that logs every shell command Claude Code runs.
Read the log with:

```bash
swamp audit
```

```text
Audit timeline (last 24h): 2 swamp, 1 direct
Time         Source   Summary
19:28:29     swamp    swamp behavior type search github
19:28:30     direct   curl -sL https://github.com/atanunq/viu/releases/latest
19:28:30     swamp    swamp workflow run terminal-image-setup
```

`direct` lines show the agent working **around** swamp. Rule 10, “use swamp, don't bypass it,” says it shouldn't.

---
hideInToc: true
class: compact-table
---

# How the audit hook works

The audit hook is a plain Claude Code hook in `.claude/settings.local.json`:

```json
"PostToolUse": [{ "matcher": "Bash",
  "hooks": [{ "type": "command", "command": "swamp audit record --from-hook" }] }]
```

| Step | What happens |
| --- | --- |
| Trigger | After every `Bash` tool call, successful (`PostToolUse`) or failed (`PostToolUseFailure`) |
| Record | Claude Code pipes the hook's JSON to `swamp audit record`, which appends one line to `.swamp/audit/commands-<date>.jsonl` |
| Read | `swamp audit` labels each command `swamp` or `direct` and hides noise like `ls` (`--all` shows everything) |

---
hideInToc: true
routeAlias: audit-limits
class: compact-table
---

# Is `swamp audit` a security control?

`swamp audit` logs every shell command the agent runs. Could an agent hide what it did?

<v-click>

| Limit | Why the limit matters |
| --- | --- |
| Only the `Bash` tool | File edits, MCP calls and commands inside scripts or workflows aren't logged |
| No output or exit code | Each line holds only the time, command, directory and session ID |
| Not tamper-proof | The hook and the log are local files the agent could edit: a visibility tool, not a security control |
| Not every agent | Cursor, Copilot, Kiro and OpenCode get their own audit hook; Codex and Amp get none |

`swamp audit` is a **visibility** tool. Use the allowlist and a deny list to *stop* commands.

</v-click>

<!--
Misconception: "it logs everything, so it's a security control". The hook only sees Bash, and
the log is a local file the agent could edit.
-->

---
hideInToc: true
routeAlias: what-to-commit
---

# What to commit, what to ignore

`swamp repo init` already adds the right-hand column to `.gitignore`, in a section marked
`swamp managed section - DO NOT EDIT`.

| Commit: the automation | Ignore: specific to one machine |
| --- | --- |
| `models/`, `workflows/`, `extensions/`, `vaults/`, `grants/` | `.swamp/`: data, run history, secrets **and their key** |
| `.swamp.yaml`: repo settings | `.swamp-sources.yaml`: paths on your own disk |
| `CLAUDE.md` or `AGENTS.md`: the agent's rules | `.claude/settings.local.json`: each person's agent settings |

After cloning, run `swamp repo upgrade` to set up your own agent settings. Add your own lines **outside** the
managed section, such as `.env` if you keep tokens like `WEBHOOK_SECRET` in a file.

---
layout: section
routeAlias: first-principles
---

<div class="phase-badge">Phase 1 · Install swamp</div>

# Rebuild Swamp from Scratch

<!--
Before the roles table in Who Does What, build swamp up from nothing: an agent with a shell, plus one
piece each time something breaks without it. By the end the room has derived swamp's parts instead
of being told them.

Running example: Nick Stinemates (keeb), "Building Infrastructure Automation with Claude and Swamp",
keeb.dev, 3 Feb 2026. The prompt was "Describe my Proxmox infrastructure. Go as deep as you need to.
Use swamp. Build what you need." The post predates the model → behavior rename, so its commands say
`swamp model method run`; the slides use today's `swamp behavior run`.

Quotes are from the Swamp Club #discussion channel, Feb–Mar 2026.
-->

---
hideInToc: true
routeAlias: smarter-agent
---

# Does swamp make the agent smarter?

In February, ssd113 asked the swamp team on Swamp Club:

> is the idea of swamp that you've kinda taken the underlying data model from SI but now Claude takes
> the wheel for a lot of the actual mutation?

<v-click>

> **keeb:** for creating it. not necessarily for running it

> **Adam:** It's more like saying: how would you build automation that can work reliably at the same
> speed agents can write software

Swamp doesn't make the agent smarter. Swamp changes what the agent's work turns into. The next slides
answer Adam's question one piece at a time, starting with no swamp at all.

</v-click>

<div class="text-xs opacity-70 mt-1">

Swamp Club #discussion, 17 Feb 2026

</div>

<!--
Misconception: swamp is an agent, or a better prompt. Ask the room to guess keeb's answer first.

Stack72 added in the same thread: "the system is also 100 times more extensible!" Adam went on:
"a lot of the things SI did are useful to that end (validations, typed models) but most everything
else had to change (relationship to data, execution engine, workflow first rather than model
first, etc)". Where Swamp Came From covers that history.
-->

---
hideInToc: true
routeAlias: agent-and-shell
---

# Start with an agent and a shell. What breaks?

```mermaid {scale: 0.7}
flowchart LR
    Y["<i>You</i>"] -->|"Describe my Proxmox<br/>infrastructure"| A["<i>Agent</i>"]
    A -->|"curl, ssh,<br/>one-off scripts"| P["<i>Proxmox</i>"]
    P -->|"text output"| A
    A -->|"“done”"| Y
```

Guess before the reveal: what goes wrong the second time you ask?

<v-clicks>

- **Next week:** the agent works out Proxmox's ticket login, CSRF token and self-signed certificate again, from scratch
- **Three hours in:** the context window is the only memory. walterheck, on Swamp Club: *“after a while
  it totally forgets that it has swamp, so it just proposes fixes directly on the server”*
- **“Done”:** the agent's claim. Nothing records what actually ran
- **A teammate:** gets nothing. The work lives in your chat history

</v-clicks>

<v-click>

**Each piece of swamp on the next slides fixes one of these.**

</v-click>

<!--
walterheck had swamp installed and still lost it to a long session (17 Feb 2026). keeb's advice in
reply: "rule of thumb is 1 task for the llm. Use plan mode to.. plan the task. Then let it execute.
Then /clear and go again for the next one". Swamp's answer is to keep the important parts out of the
context window.
-->

---
hideInToc: true
routeAlias: fp-behavior
---

# Where should the agent's work go so it isn't redone?

Into a file that a program runs. keeb's agent found that swamp had nothing for Proxmox: *“No models,
no auth, no API bindings.”* So the agent wrote one.

```mermaid {scale: 0.7}
flowchart LR
    A["<i>Agent</i><br/>writes TypeScript"] -->|"once"| F["<b>proxmox_api.ts</b><br/>type proxmox/api<br/>authenticate · listVms · getVm"]
    F -->|"every run"| S["<i>swamp</i><br/>compiles with Deno,<br/>runs a method"]
    S --> P["<i>Proxmox</i>"]
```

<v-click>

**Piece 1: the behavior type.** The login dance becomes the `fetchWithCurl()` helper, written once.
After the helper existed, keeb says, each new method was “trivial.” Next week the agent doesn't
re-derive anything:

```bash
swamp behavior run proxmoxAuth listVms
```

</v-click>

<!--
keeb's post: "Claude writes the TypeScript code; swamp compiles, validates, and executes it."
The file was extensions/models/proxmox_api.ts (today's path is extensions/behaviors/). It grew to
about 1,500 lines. Built-in types such as command/shell weren't enough because Proxmox auth is a
POST for a session ticket, then a cookie plus a CSRF token on every later call.

You write a behavior type by hand in Writing a Behavior by Hand.
-->

---
hideInToc: true
routeAlias: why-typescript
---

# Did swamp pick TypeScript because agents write TypeScript best?

The agent from the last slide wrote `proxmox_api.ts` in TypeScript, and swamp ran the file with Deno.
In November, mellens asked on Swamp Club:

> Is this why swamp is Typescript (mostly) ? It's more malleable so LLMs can write and change it easier?

<v-click>

> **Stack72:** No no we just chose Deno / TypeScript as we were happy with the results we got when we
> wrote a SI CLI

The choice came from experience, not a theory about LLMs. The same night, Stack72 said what he
*didn't* want:

> **Stack72:** IMO Rust is not the right language for LLMs - the speed you can move and the
> compilation times for different sets of work across work trees makes me feel it's not right

</v-click>

<div class="text-xs opacity-70 mt-1">

Swamp Club #meta, 5–6 Nov 2026

</div>

<!--
Misconception: there was a grand theory behind the language. mellens was replying to the Rust
comment; the real answer is "we used it before
and it worked." System Initiative's CLI (bin/si in systeminit/si: deno.json and main.ts) and its MCP server
(stack traces show /tmp/deno-compile-si-mcp-server) were both Deno. Paul's SI CLI demo was in the
weekly demos posted 1 Dec 2025; swamp's first commit, "feat: initial project setup for swamp CLI",
followed on 28 Jan 2026.

The next slides work out from first principles what TypeScript and Deno give swamp, from swamp's
own source. Note the move off Deno coming in 2027 ("Will swamp still run on Deno a year from now?").
-->

---
hideInToc: true
routeAlias: fp-language-needs
class: compact-table
---

# What does the agent need from the language?

Work backwards from the loop the agent runs all day: **write a file, run the file, read the error,
fix the file.**

<v-click>

| The agent needs | TypeScript on Deno gives |
| --- | --- |
| To run the file it just wrote, right away | Deno runs `.ts` directly: no compile step, no build folder |
| Mistakes caught before the run | `deno check` reads the type labels; editors flag errors as you type |
| Shapes a program can check **while running** | Zod: one schema is both the TypeScript type and the run-time check |
| A library without a setup step | `import { z } from "npm:zod@4"`: the version sits in the import line |
| Tests, a formatter and a linter | `deno test`, `deno fmt` and `deno lint`, all in one binary |

</v-click>

<v-click>

Each row cuts a step from the loop. Over a 1,500-line file like keeb's, written one method at a time,
those steps add up. That's Stack72's point about Rust's compile times.

</v-click>

<!--
TypeScript's type labels vanish when the code runs, which is why swamp also needs Zod. The room sees
that for real later: "If minBytes is typed as a number, how does "abc" get in?".
-->

---
hideInToc: true
routeAlias: fp-smallest-file
---

# What's the smallest file swamp can run?

One import and one plain object. No swamp SDK, no `package.json`, no build:

```ts {1|3|4-6|7-15|all}{maxHeight:'300px'}
import { z } from "npm:zod@4";                  // the only import

export const behavior = {                       // a plain object swamp reads
  type: "@acme/proxmox",
  version: "2026.12.05.1",
  globalArguments: z.object({ host: z.string(), user: z.string() }),
  methods: {
    listVms: {
      description: "List every VM on the node",
      arguments: z.object({}),
      execute: async (args, context) => {
        // call the Proxmox API, save the answer with context.writeResource(...)
        return { dataHandles: [] };             // what the method saved
      },
    },
  },
};
```

<v-click>

Swamp reads the schemas **before running any code**, so `swamp behavior type describe` shows the
settings without calling Proxmox. *“Zero swamp imports - just export a plain object with Zod
schemas”*, as the release notes put it on 30 January 2026, two days after swamp's first commit.

</v-click>

<!--
Release notes: Swamp Club #announcements, 30 Jan 2026, PR #62 "User-Defined Models". Today the
export is `export const behavior` (older code says `export const model`), and the file lives in
extensions/behaviors/. The full version of this shape, with resources and writeResource, is
@training/file-check in Writing a Behavior by Hand.

Checked on swamp 20261123.163311.0: this exact file in extensions/behaviors/ loaded,
`swamp behavior type describe @acme/proxmox` listed host, user and listVms, and `swamp behavior run`
succeeded. Without the `return { dataHandles: [] }` line the run fails with "Cannot read properties
of undefined (reading 'dataHandles')".
-->

---
hideInToc: true
routeAlias: fp-schemas
---

# How does the next step know the answer is right?

A script prints whatever text it prints. The next step has to guess the format.

```mermaid {scale: 0.7}
flowchart LR
    I["settings"] --> C1{"<i>Zod</i><br/>input schema"}
    C1 -->|"ok"| M["method<br/>runs"]
    C1 -->|"wrong"| X1["refused before<br/>Proxmox is called"]
    M --> C2{"<i>Zod</i><br/>output schema"}
    C2 -->|"ok"| D["saved"]
    C2 -->|"wrong"| X2["<b>warning</b>,<br/>still saved"]
```

<v-click>

**Piece 2: schemas.** Every behavior type declares the shape of its settings and its output. A
setting of the wrong type is refused before the API call. A wrong answer is saved **with a
warning**, so read your warnings. keeb: *“Swamp provides the schema validation, method execution
runtime, and state persistence.”*

</v-click>

<!--
The room sees both for real in "Break the behavior: bad settings" and "Break the behavior: bad
output". Checked on swamp 20261123.163311.0: `host: 5` was refused before execute ran; a
wrong-typed output logged "data does not match schema" and was saved anyway. Gap: a required
setting left out of a hand-edited definition YAML passed `swamp behavior validate` and `run`;
`swamp behavior create --global-arg` does refuse it. Filed as https://swamp-club.com/lab/5445. Adam called validations and typed models the parts of System Initiative that carried
over to swamp.
-->

---
hideInToc: true
routeAlias: fp-ts-to-method
---

# How does swamp turn a `.ts` file into a running method?

Guess: does swamp need Deno installed on your machine?

<v-click>

```mermaid {scale: 0.6}
flowchart LR
    F["<b>proxmox.ts</b><br/>extensions/behaviors/"] --> B["<i>Deno inside swamp</i><br/>deno bundle<br/>→ one JS module"]
    B --> Z["Zod import<br/>rewired to<br/>swamp's own Zod"]
    Z --> I["import()<br/><i>cached by the<br/>bundle's bytes</i>"]
    I --> T["registered<br/>behavior type"]
    T --> R["<b>swamp behavior run</b><br/>Zod checks settings<br/>→ execute<br/>→ Zod checks output<br/><i>(warns)</i>"]
    R --> D[".swamp/data"]
```

No. The `swamp` binary carries its own copy of Deno and unpacks the copy the first time it bundles
an extension. If that copy fails a health check, swamp falls back to a `deno` on your `PATH`.

</v-click>

<!--
From swamp's source (main, Dec 2026):
- src/infrastructure/runtime/embedded_deno_runtime.ts: extracts the embedded deno once, clears macOS
  extended attributes, runs `deno --version` as a health check, falls back to system deno.
- src/domain/models/bundle.ts: runs `deno bundle --platform deno` (esbuild underneath), then rewrites
  the zod import to globalThis.__swamp_zod so swamp and the extension share one Zod instance. Two
  instances broke schema checks in the compiled binary (reported on Swamp Club, 16 Mar 2026).
- src/domain/extensions/extension_loader.ts: identical bundle bytes map to one module URL, so an
  unchanged extension reuses the cached module and a changed one loads fresh.
PR #452 (24 Feb 2026) embedded the deno binary, because Deno.bundle() isn't available inside a
compiled binary.

Checked on swamp 20261123.163311.0 (macOS arm64): with ~/.swamp/deno moved aside and no deno on
PATH, `swamp behavior run` re-extracted deno 2.9.8 to ~/.swamp/deno and the run succeeded. With
--log-level debug, loading an extension logs "Installed Zod global (globalThis.__swamp_zod)".
-->

---
hideInToc: true
routeAlias: fp-one-binary
---

# How does swamp itself ship as one file?

Swamp is a TypeScript program too. `deno compile` turns the program into one executable per platform:

```mermaid {scale: 0.65}
flowchart LR
    SRC["swamp's TypeScript<br/>src/ · main.ts"] --> C["<b>deno compile</b><br/>--target per OS<br/>and CPU"]
    SK[".claude/skills<br/><i>what repo init installs</i>"] --> C
    DN["a Deno binary<br/><i>for bundling extensions</i>"] --> C
    SDK["app SDK and client"] --> C
    C --> BIN["<b>swamp</b><br/>one file: macOS, Linux,<br/>Windows"]
```

<v-click>

That's why installing swamp is one download, with no Node.js and no `node_modules`. The same
binary carries the skills that `swamp repo init` copies into your repo.

</v-click>

<!--
From scripts/compile.ts: `deno compile --unstable-bundle --unstable-net --exclude-unused-npm` with
`--include .claude/skills`, `--include resources/deno`, `--include packages/app-sdk`,
`--include packages/client`, plus the dashboard and app platform when they're built; `--target` for
cross-compiling. `deno task compile` in the swamp repo runs it.

Checked in the installed binary (20261123.163311.0, 248 MB): its embedded Deno metadata has unstable
features ["bundle","net"] and the .claude/skills and packages/app-sdk paths.
-->

---
hideInToc: true
routeAlias: fp-sandbox
class: compact-table
---

# Does Deno sandbox an extension you pull?

Deno is famous for permissions: code can't read files or use the network unless you allow it. Does
an extension from the registry run locked down?

<v-click>

No. The extension runs **inside swamp's own process**, with swamp's permissions:

| `deno compile` grants swamp | So an extension can |
| --- | --- |
| `--allow-read`, `--allow-write` | Read and write your files |
| `--allow-net` | Reach any host |
| `--allow-run` | Start any program |
| `--allow-env`, `--allow-sys`, `--allow-ffi` | Read environment variables and call system libraries |

`swamp extension pull` scans the code and **warns** about patterns like `Deno.Command` calls, then
installs the extension. That's a lint, not a sandbox. **Choose whose
code you run:** that's what collectives and the trust list are for.

</v-click>

<!--
Misconception: "it's Deno, so it's sandboxed." compileArgs() in scripts/compile.ts lists the flags
individually ("not --allow-all, to avoid auto-granting future permission categories"), but every
extension is import()ed into the same process. The safety scan is
src/domain/extensions/extension_safety_analyzer.ts; a bundle with error-level findings is uninstalled
before it's imported (bundle_safety_refusal.ts). Trust is covered in Sharing Through a Collective.

Checked on swamp 20261123.163311.0: the binary's Deno metadata grants allow_read, allow_write,
allow_net, allow_run, allow_env, allow_sys and allow_ffi with empty lists (no limit). A local
extension read /etc/hosts, wrote outside the repo, read $HOME, ran `uname`, fetched example.com and
read the hostname. `swamp extension pull @taylor/webshot` printed "Safety warnings: ... uses
Deno.Command() to spawn subprocesses" twice and installed the extension. `extension push --dry-run`
also flagged a 100+ character base64 string.
-->

---
hideInToc: true
routeAlias: fp-data
---

# Where does the answer go after the run?

keeb's `fullInfrastructureScan` returned 1 node, 3 storage pools and 9 VMs with their full
configuration. Then the chat ended.

<v-click>

```mermaid {scale: 0.65}
flowchart LR
    R["method run"] --> D["<b>.swamp/data</b><br/>v1 · v2 · v3<br/><i>every version kept</i>"]
    D -->|"swamp data query"| A["<i>Agent</i><br/>answers your next question"]
    D -->|"CEL expression"| W["<i>Next workflow step</i>"]
    D -->|"swamp dashboard"| Y["<i>You</i>"]
```

**Piece 3: saved data.** Each run's output is stored, versioned and queryable. Later questions about
the homelab came from stored data, not another scan.

> **Stack72:** basically .swamp gives our agent the details it needs to help make the right changes

</v-click>

<div class="text-xs opacity-70 mt-1">

Swamp Club #discussion, 25 Feb 2026

</div>

<!--
Adam, 28 Mar 2026: "the data the models write being available to later invocations and other
models/workflows should be powerful. Last night I did this for a debugging loop and it was
fabulous. Just had the agent bounce between the debug workflow and the problem."
Doug Schaefer, same thread: "the context data lake you get from swamp is amazing".

Your Data covers provenance and where the data is stored.
-->

---
hideInToc: true
routeAlias: fp-workflow
---

# How do several steps run in the same order every time?

The agent can run `authenticate`, then `listVms`, then `getVmConfig`. Will it run them in the same
order next time, and pass the same values along?

<v-click>

```mermaid {scale: 0.65}
flowchart LR
    S1["authenticate"] -->|"ticket"| S2["listVms"]
    S2 -->|"VM ids"| S3["getVmConfig<br/><i>for each VM</i>"]
    S3 --> D["saved data"]
```

**Piece 4: the workflow.** A YAML file fixes the order. CEL expressions pass one step's saved data to
the next.

> **Stack72:** the workflows themselves SHOULD be deterministic - it will always evaluate the steps
> in the specific order

> **Adam:** given swamp models method gets to choose its own guarantees. So for things that make
> sense to have be idempotent and convergent, they can be, and for things that aren't, they don't
> have to be.

</v-click>

<div class="text-xs opacity-70 mt-1">

Swamp Club #discussion, 17 Feb 2026

</div>

<!--
dkliban asked the question: if the steps to get there aren't always the same, are workflows
deterministic? Order is fixed; what each method does is up to that method. When a run fails,
Stack72: "if the agent runs the workflow tell it to iterate, if you run the workflow manually, tell
the agent to check the last execution to figure it out".
-->

---
hideInToc: true
routeAlias: fp-vault
---

# Where does the Proxmox password go?

Not in the prompt, and not in a YAML file in git. The definition holds a **reference**:

```yaml
password: '${{ vault.get("proxmox-vault", "password") }}'
```

<v-click>

```mermaid {scale: 0.65}
flowchart LR
    G["<i>git</i><br/>sees the reference"] --- Y["<b>definition YAML</b><br/>vault.get(…)"]
    Y --> S["<i>swamp</i><br/>at run time"]
    V["<b>vault</b><br/>encrypted value"] -->|"password"| S
    S --> M["method<br/>logs in to Proxmox"]
```

**Piece 5: the vault.** Swamp looks up the value when the method runs. The YAML file and git only
ever see the reference.

keeb hit a swamp bug where the vault expression failed, so the agent put the password straight into
the behavior's settings for that session. keeb's verdict: *“not ideal.”* That's the problem the vault
exists to prevent.

</v-click>

<!--
The vault bug was in execution_service.ts and was left as a known issue in the post. Checked on swamp
20261123.163311.0: a local_encryption vault plus this quoted `vault.get` line in a definition gave
the method the secret at run time, and the value appeared nowhere in models/, vaults/ or workflows/. Keeping
Secrets covers vaults, sensitive output fields and 1Password.
-->

---
hideInToc: true
routeAlias: fp-skills-audit
---

# How does the agent learn swamp, and how do you check the agent's work?

The pieces so far only help if the agent uses them instead of a shell.

<v-click>

```mermaid {scale: 0.65}
flowchart LR
    I["swamp repo init"] --> K["<b>Skills + CLAUDE.md</b><br/>how to use swamp"]
    K --> A["<i>Agent</i>"]
    A -->|"swamp …"| S["<i>swamp</i>"]
    A -->|"ssh, curl, …"| X["direct commands"]
    S --> AU["<b>swamp audit</b><br/>2 swamp, 1 direct"]
    X --> AU
```

**Piece 6: skills and audit.** Skills teach the agent swamp before your first prompt. The audit hook
records every shell command the agent runs, so you can see which ones went around swamp.

> **Stack72:** it's only something for local machinces to help you see what swamp ran vs what the LLM
> ran directly

</v-click>

<div class="text-xs opacity-70 mt-1">

Swamp Club #discussion, 3 Mar 2026

</div>

<!--
In keeb's memory-upgrade task, the agent used swamp to find the game servers' IPs, then SSH'd in to
stop the games before resizing the VMs. Those SSH commands are what audit counts as "direct".
Stack72 on why audit exists: "sometimes people got unexpected results and didn't know if it was a
swamp issue or an LLM issue". Setting Up covers repo init, the rules and swamp audit.
-->

---
hideInToc: true
routeAlias: fp-whole-machine
---

# Put the pieces together: who does what?

```mermaid {scale: 0.62}
flowchart LR
    Y["<i>You</i><br/>state a goal"] --> A["<i>Agent</i><br/>reads skills,<br/>writes code,<br/>reads data"]
    A -->|"writes"| R["<b>Swamp repo, in git</b><br/>extensions/ · models/<br/>workflows/"]
    A -->|"swamp behavior run<br/>swamp workflow run"| S["<i>swamp</i><br/>validate · run · record"]
    C["<i>cron or swamp serve</i><br/>no agent needed"] --> S
    R --> S
    V["vault"] -->|"secrets"| S
    S <--> P["<i>Proxmox</i>"]
    S --> D["<b>.swamp/data</b><br/>+ audit"]
    D -.->|"query"| A
```

<v-click>

**The agent builds and debugs. Swamp runs, checks and remembers**, with or without the agent present.

</v-click>

<!--
Walk the arrows: the goal goes to the agent; the agent writes files into the repo and runs them
through swamp; swamp checks the schemas, fetches secrets from the vault, calls Proxmox and saves the
data; the agent reads that data to decide what to do next. The cron arrow is the one keeb meant by
"not necessarily for running it".
-->

---
hideInToc: true
routeAlias: fp-session
---

# What did the agent actually do in keeb's session?

```mermaid {scale: 0.5}
sequenceDiagram
    participant Y as You
    participant A as Agent
    participant S as swamp
    participant P as Proxmox
    Y->>A: Describe my Proxmox infrastructure. Use swamp. Build what you need.
    A->>S: Which behavior types exist?
    S-->>A: Generic ones only, nothing for Proxmox
    A->>A: Write proxmox_api.ts
    loop Each new method
        A->>S: swamp behavior run proxmoxAuth <method>
        S->>P: HTTPS with ticket and CSRF token
        P-->>S: JSON
        S-->>A: Checked against the schema and saved
    end
    Note over A,S: Hits a swamp limit: reads swamp's code, fixes it or works around it
    A->>S: swamp behavior run proxmoxAuth fullInfrastructureScan
    S-->>Y: 1 node, 3 storage pools, 9 VMs, all saved
```

<!--
keeb's five-step pattern: state a goal; the agent checks what exists in swamp; it builds what is
needed with the extension system; it hits limits, some fixed in swamp and some worked around; it
extends per need, testing each method with a run. The extension grew from 3 methods to 8 by keeb's
count. Later the same behavior gained updateVmConfig and getVmIpByMac to give a Minecraft server
more memory: "No data loss."
-->

---
hideInToc: true
routeAlias: fp-walls
class: compact-table
---

# What happened when the agent hit swamp's own limits?

keeb's session ran into three bugs in swamp itself. Guess: how many got fixed during the session?

<v-click>

| The wall | What the agent did |
| --- | --- |
| `model.proxmox-auth` in a CEL expression read as subtraction | **Fixed in swamp:** hyphenated names now parse |
| Step 2 of a workflow couldn't see step 1's data (`Identifier 'data' not found`) | **Fixed in swamp:** data refreshes between steps |
| `vault.get(...)` said no vault was configured | **Worked around:** password in the settings, logged as a known issue |

Two of three were fixed. While the bugs were open, the agent also changed the design: one `syncVms`
method that logs in and lists VMs, instead of a two-step workflow.

> *“Sometimes constraints push you toward better design.”*

</v-click>

<!--
keeb: "That's the value of AI-native development—find a bug, fix it, move on." The agent read swamp's
source to find each cause. Today the same path goes through `swamp issue`, which files into the
Swamp Club Lab.
-->

---
hideInToc: true
routeAlias: fp-ladder
---

# From nothing to swamp, one rung at a time

<div class="flex flex-col gap-2 mt-6">
<div class="flex items-center gap-4 border-2 rounded px-4 py-2 w-160" style="margin-left:12.0rem; border-color: var(--slidev-theme-primary)"><span class="text-2xl font-bold w-6">5</span><span><b>Data, workflows, vaults, audit</b> <span class="opacity-75">· remember, repeat, protect, check</span></span></div>
<div class="flex items-center gap-4 border-2 rounded px-4 py-2 w-160" style="margin-left:9.6rem; border-color: var(--slidev-theme-primary)"><span class="text-2xl font-bold w-6">4</span><span><b><code>deno compile</code> ships swamp as one binary</b> <span class="opacity-75">· with Deno inside</span></span></div>
<div class="flex items-center gap-4 border-2 rounded px-4 py-2 w-160" style="margin-left:7.199999999999999rem; border-color: var(--slidev-theme-primary)"><span class="text-2xl font-bold w-6">3</span><span><b>Deno bundles and loads the file</b> <span class="opacity-75">· no build step, no install</span></span></div>
<div class="flex items-center gap-4 border-2 rounded px-4 py-2 w-160" style="margin-left:4.8rem; border-color: var(--slidev-theme-primary)"><span class="text-2xl font-bold w-6">2</span><span><b>Shapes in Zod</b> <span class="opacity-75">· bad settings refused, bad output flagged</span></span></div>
<div class="flex items-center gap-4 border-2 rounded px-4 py-2 w-160" style="margin-left:2.4rem; border-color: var(--slidev-theme-primary)"><span class="text-2xl font-bold w-6">1</span><span><b>The work in a TypeScript file</b> <span class="opacity-75">· written once, run again</span></span></div>
<div class="flex items-center gap-4 border-2 rounded px-4 py-2 w-160" style="margin-left:0.0rem; border-color: var(--slidev-theme-primary)"><span class="text-2xl font-bold w-6">0</span><span><b>An agent and a shell</b> <span class="opacity-75">· every run starts from scratch</span></span></div>
</div>

Each rung exists because the rung below broke something. The top rung is swamp.

---
hideInToc: true
routeAlias: fp-why-each-piece
class: compact-table
---

# Why does each piece of swamp exist?

| Without swamp | Piece | Where you build the piece |
| --- | --- | --- |
| The agent re-derives the login every time | Behavior type: code in a file | Writing a Behavior by Hand |
| The next step guesses the format | Schemas: bad settings refused, bad output flagged | Writing a Behavior by Hand |
| The answer disappears with the chat | Saved, versioned data | Your Data |
| Steps run in whatever order the agent picks | Workflows | Workflows |
| The password sits in the prompt | Vaults | Keeping Secrets |
| “Done” is a claim | Skills, `swamp audit` | Setting Up |

> *“Swamp without Claude is an empty framework. Claude without swamp has no persistent state or
> execution model.”* · keeb

<!--
This table is the map for the rest of the course. Next, Who Does What turns the same split into
the roles table.
-->

---
layout: section
---

<div class="phase-badge">Phase 1 · Install swamp</div>

# Who Does What

<!--
Before building, settle the division of labor. This is the slide people remember.
-->

---
hideInToc: true
---

# Swamp Runs the Automation

At its simplest, **Swamp runs automation code that you create.**

You can build that automation yourself...

...or delegate much of the work to your favorite AI agent, with your usual prompt plus
“with swamp”:

```text
Build me ... with swamp.
```

---
hideInToc: true
routeAlias: getting-started
---

# Not sure what to build yet?

Your request doesn't need to be precise. Try something vague:

```text
Build me something with swamp that keeps an eye on my servers.
```

In a repo with no behaviors yet, the agent starts the `swamp-getting-started` walkthrough
instead of guessing. The walkthrough asks **what you want to automate, in your own words**, then
moves through five steps: **Goals → Create → Run → Inspect → Graduate**. Still unsure? The
walkthrough starts with a simple shell command behavior, so you see the whole loop before you commit
to anything.

**Describe the problem, not the swamp parts.** If your request uses swamp terms like
"create a behavior" or "set up a workflow", the agent assumes you already know swamp, skips the
questions and starts building. Plain words get you the guided version.

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via the `swamp-getting-started` skill:** ask for the goal in the user's words, not by implementation type, and jump straight to the `swamp` skill only when the user already speaks swamp.

---
hideInToc: true
routeAlias: first-prompt
---

# How much do you need to say to get a working app?

<div class="grid grid-cols-2 gap-6">
<div class="text-sm">

Paul Stack's one prompt (25 Nov), shortened:

> I want to build the equivalent of a replacement for statuspage.io … a Swamp serve instance that has
> workflows that check out to services that I suggest every X period of time. …
>
> Then I want to have the dashboard enabled with an app that shows those services as direct
> dependencies of my system.
>
> You can start with GitHub.com …

plus a table of names: "Partial outage" is "Rising waters".

</div>
<div>

<v-click>

<img src="/images/stack72-swamp-watch-first-2026-11.png" class="rounded border border-gray-600" alt="The first Swamp Watch: 'The swamp is calm, all 1 dependency is operational', a map with GitHub as the only dependency of Swamp, and a log of past GitHub incidents" />

*"There's a 10 minute app."* *"That was 1 prompt."*

</v-click>

</div>
</div>

<v-click>

The prompt names **the outcome**, **what may change** (services, period) and **one thing to start
with**. It leaves the files, schemas and code to the agent.

</v-click>

<!--
Misconception: you need either a vague wish or a full specification. The previous slide shows that a
vague request works because the agent asks questions. This prompt knows swamp's parts (serve,
workflows, extension, app), so the agent can build straight away.

Source: swamp Discord #discussion, 2026-11-25. Stack72 posted this screenshot at 17:00 his time with
"There's a 10 minute app @sntxrr" and "(that was 1 prompt)", then the prompt: "And it nailed the
extension". The full prompt:

"I want to build the equivalent of a replacement for statuspage.io. Effectively what this would
become is a Swamp serve instance that has workflows that check out to services that I suggest every X
period of time. We can make that period of time configurable, the same as we can make the list of
services configurable. Then I want to have the dashboard enabled with an app that shows those services
as direct dependencies of my system. You can start with GitHub.com because that's always the first one
that we actually talk to, and then start from there. You need to look at a Swamp extension, which has
a web app as part of it, which is for the UI view of the application. The system will be called Swamp
Watch and you should build a theme specific to that application." Then the terminology table.

Stack72 to R.I.Pienaar: "swamp and your agent will allow you to scaffold and then iterate toward the
outcome". The next version, 29 minutes later by the screenshot times, is on "One prompt, one status
page". Ask the room: which sentence would you change to watch your own systems?
-->

---
hideInToc: true
---

<div class="h-full flex flex-col items-center justify-center text-center gap-12">

<div class="text-4xl">
An agent is one way to build with Swamp.
</div>

<div class="text-6xl font-bold">
It isn't what makes Swamp, Swamp.
</div>

</div>

<!--
Swap "Claude" for whichever agent the room is using. The point survives the swap. That is the point.
-->

---
hideInToc: true
routeAlias: agent-fit
---

# So Where Does the Agent Fit?

| **Agent / Human** | **Swamp** |
| --- | --- |
| Reasons, investigates, creates | Executes and remembers |
| Makes judgments | Enforces gates |
| Proposes what to do | Verifies what happened |
| Tells you what it did | Measures what actually ran |

**The agent provides intelligence. Swamp provides structure around it.**
Swap the agent out and the right column doesn't change.

---
hideInToc: true
---

# Intelligence, Kept Honest

<div class="grid grid-cols-2 gap-20 mt-12">

<div>

<div class="flex items-center gap-5 mb-6">
  <ph-robot-duotone class="text-6xl" />
  <div class="text-3xl font-bold border-b-4 border-current pb-2">
    Agent / Human
  </div>
</div>

<div class="text-2xl leading-12 pl-2">

**Think** about the problem  
**Investigate** what is happening  
**Create** a solution  
**Decide** what should happen  
**Propose** actions

</div>

</div>

<div>

<div class="flex items-center gap-5 mb-6">
  <img src="/images/sc-mark.png" class="h-16" />
  <div class="text-3xl font-bold border-b-4 border-current pb-2">
    Swamp
  </div>
</div>

<div class="text-2xl leading-12 pl-2">

**Check** every claim against the machine  
**Refuse** the next step when one fails  
**Repeat** the run exactly, every time  
**Record** what happened, not what was claimed  
**Measure** every run, on every machine

</div>

</div>

</div>

<div class="text-center text-2xl mt-12 opacity-80">

**The agent makes things up. Swamp is the part that doesn't take its word.**

</div>

---
hideInToc: true
routeAlias: reverse-the-loop
---

# Who runs the outer loop?

<div class="grid grid-cols-[2fr_3fr] gap-6">
<div>

**Without swamp:** the LLM is the loop

```mermaid {scale: 0.6}
flowchart LR
    L1["<i>LLM</i><br/>runs every step"] -->|"re-derives"| S1["step 1, step 2, …<br/>every run"]
    S1 --> L1
```

</div>
<div>

**With swamp:** the loop calls the LLM

```mermaid {scale: 0.6}
flowchart LR
    L2["<i>LLM</i><br/>at build time"] -->|"writes once"| W["<i>Workflow</i><br/>every run"]
    W -->|"typed in"| J["<i>Model call</i><br/>Jev, or another<br/>decisions API"]
    J -->|"typed out"| W
```

</div>
</div>

**Use the LLM to write the automation, not to be the automation.** Adam calls the change
**reversing the loop**: the workflow calls out to intelligence only where a step needs judgment. The decision's inputs and outputs are typed, so the model behind it is swappable: to try
OpenAI's or Cloudflare's decisions API instead of Jev, make the provider an input of that one behavior.

<div class="text-xs opacity-70 mt-1">

Source: Adam Jacob on Syntax, [WTF is a Software Factory?](https://www.youtube.com/watch?v=aYz9G3__Z4g&t=531s) (8:51)

</div>

<!--
This is the same split as the two slides before it, drawn as control flow. Point at "writes once":
the big LLM cost is paid while building, and each run after that pays only for the small model call,
if the workflow has one. The LLM comes back when the workflow needs to change. It's also the shape of
John Watson's alert triage later in the course: a workflow that calls a cheap screen, then Claude
only when needed.
-->

---
hideInToc: true
routeAlias: switch-agents
---

# Can you switch agents halfway through?

On Rawkode Live, David Flanagan started in Codex. Codex's sandbox blocked the registry and an
installed MCP server kept getting in the way, so he quit and asked Claude Code instead:

> Use our PostHog swamp extension to find the most watched video in the last 72 hours.

<v-click>

It worked straight away. The extension, the behavior, the vault and the data live in the **repo**,
not in the agent's session.

- **Agent-agnostic:** people run swamp under Hermes and OpenClaw the same way. One viewer's Hermes
  is *only* allowed to use swamp: if something is missing, it gets built in swamp.
- **Pick the model per job:** Nick Stinemates builds with Opus and drives swamp with Haiku,
  *“a great router to the right behaviors.”*
- **If an agent's sandbox blocks swamp's network** (registry, `swamp extension pull`), allow it,
  or use another agent for that step.

</v-click>

<div class="text-xs opacity-70 mt-1">

Source: Nick Stinemates on Rawkode Live, [Hands-on Introduction to Swamp Club](https://rawkode.academy/watch/hands-on-introduction-to-swamp-club) (43:02–44:18)

</div>

<!--
The PostHog extension didn't exist in the registry; Codex built it earlier in the same stream.
Nick runs one agent per task: 90 to 120 iTerm2 windows by the end of the day, about 13,000
sessions in 30 days. He says the swamp team runs eight to ten agents each, all day.
-->

---
hideInToc: true
class: compact-table
---

# Back to the quick check: all three are false

| Statement | Why the statement is false | What swamp does instead |
| --- | --- | --- |
| **1.** Same request, same result | The agent's judgment varies from run to run | A method or workflow runs the same steps every time |
| **2.** A good skill makes the agent follow the process | A skill is context the model does its best to follow, and sometimes the model just doesn't | Swamp refuses the next step when a check fails |
| **3.** “Done” means the task got done | The agent reports what the agent believes happened | Swamp records what actually ran; `swamp audit` shows commands run around swamp |

Each answer is a row from the right-hand column on the last slide.
<Link to="quick-check" title="Back to the quick check"/>

<!--
Ask who changed their answer. The rest of the course is the right-hand column of this table,
built one piece at a time.
-->

---
hideInToc: true
---

# Where next: look for what you already repeat

Look back over what you've asked your agent (Claude or another one) in the last few weeks. Which
requests come up again and again?

For each repeated request, ask: **does the task need a creative decision every time?**

| Answer | What to ask for | How much AI each run uses |
| --- | --- | --- |
| **No**: the same steps every time | A swamp method or workflow you run with one command, or on a schedule | **None**: swamp runs the steps without the agent |
| **Partly**: fixed steps, then a judgment call | Swamp gathers and records the facts; the agent only makes the call | **Low**: the agent reads saved data instead of exploring |
| **Yes**: new thinking every time | Keep asking the agent, inside your swamp repo | **Full**, but the agent can call the methods you already built |

The agent's judgment is expensive and varies from run to run. Spend the agent's judgment on the
parts that need judgment, and let swamp repeat the rest the same way every time.

---
hideInToc: true
---

# Can the agent find what to automate for you?

You don't have to dig through weeks of requests yourself. In your swamp repo, ask the agent:

```text
Come up to speed with swamp, look back over my last 10 sessions, and identify
some things that would be good to automate with swamp.
```

This got maphew, new to swamp, past the blinking cursor. Swamp now packages it: <Link to="agent-sessions" title="agent-sessions"/>.

<v-click>

Then make a habit of one question at the end of every session, from kneel:

```text
What ONE thing from our session should we manage with swamp?
```

**One** thing, not a list. kneel: “Agents get too excited. Start with one. Write them down. Run
agents on the backlog.” One thing gets built today, the same way this course builds one thing,
end to end; the rest go on the backlog.

</v-click>

<!--
Both prompts are from the swamp Discord (maphew, kneel). Stack72 (swamp team) went the other
way, and asked the agent for a whole automation backlog for an ops person: that works once the
backlog is written down and worked one item at a time. Ask the room before the reveal: what
would you ask at the end of a session? The first prompt needs an agent that can read its own
past sessions: Claude Code keeps transcripts under ~/.claude/projects/. With other agents,
paste or describe recent requests instead.
-->

---
hideInToc: true
routeAlias: agent-sessions
---

# What is agent-sessions for?

Your agent already keeps a log of every session: Claude Code's transcripts, Codex's rollouts.
`@swamp/agent-sessions` turns that log into swamp data, so you can answer questions like these:

| You want to know | What it shows you |
| --- | --- |
| What did my agent actually do? | Each session's turns, tool calls, time and tokens, in `swamp dashboard` |
| Is it using swamp, or going around it? | Each call labelled **swamp** or **bypass**, like running `git` when `@swamp/git` is installed |
| What should I automate next? | The chores you repeat, ranked by what they cost you |
| Did the automation pay off? | Cost by hand against the swamp run, and the break-even |

The first two help you tune your skills and `CLAUDE.md`; the last two are <Link to="swampify" title="Swampify"/>.

<v-click>

Records keep no prompts, replies or file contents: only each call's target, redacted. `assess` is
the exception, it reads transcript text to find chores. Everything stays in this repo's data.

</v-click>

<!--
Written by Seth Falcon (sfalcon), published in the @swamp collective; version
2026.11.14.2 on 2026-11-14. Marked preview: the records and the dashboard page may change between versions.

Methods behind each row: import writes one record per session (rows 1 and 2), assess ranks the
chores (row 3), compare measures a built one (row 4). Agent sessions shows up in the
swamp dashboard sidebar once the repo has records.

Each record also carries findings that say what to tune: hand-edit loops on a definition (the agent
editing YAML instead of using swamp), failure streaks, covered CLIs run directly, reads of pulled
extension source. That's the "tune your skills and CLAUDE.md" use case.

Redaction: paths become relative, home becomes ~, secrets, bearer tokens and emails are masked,
heredoc bodies dropped, quoted free text keeps only its length. Agents it doesn't read yet (pi,
Amp, Windsurf, Devin): the probe method describes where they keep history, never what it says.
-->

---
hideInToc: true
routeAlias: swampify
---

# How do you get these numbers for your own chore?

<div class="grid grid-cols-[2fr_3fr] gap-6">
<div>

In the swamp repo where you work with Claude Code or Codex:

```bash
swamp extension pull \
  @swamp/agent-sessions
```

Then ask your agent:

```text
What should I automate?
```

</div>
<div>

1. `import` and `assess` rank the chores you repeat, with what each one cost
2. A cheaper model reads a few sessions of each and offers three to five
3. **Pick one and build it in that same session:** the build cost is measured from the pick
4. Run it once through swamp; `built` records it
5. `compare` writes the before-and-after numbers and the break-even
6. Come back later and run it again: the "since" counts fill in

</div>
</div>

<v-click>

**Only through Swampify.** `compare` can't measure automation you already built by hand: there's no
pick-to-build session to count, and the chore must still be in your transcripts.

</v-click>

<!--
The swampify skill walks steps 1 to 5 and runs every command itself. swamp start also has a
Swampify kick-off: pick it on the start page and it sends you to the Swampify page to review and
pick. Your own extension counts: the target is any behavior or workflow by name, so a behavior
from your extension works once it has a definition and has run once.

Why the limit: the build cost is the span from the pick call to the built call in one agent
session. Point built at a workflow you made last month and the build cost is near zero, so the
break-even looks better than it was. And the past runs come from assess, so they have to be in
transcripts still on disk; Claude Code cleans up old ones.

Just looking, no Swampify: swamp behavior create @swamp/agent-sessions sessions, then
swamp behavior run sessions import, then swamp dashboard.

Dollars: compare --input-file prices.yaml with prices per million tokens (input, output, cacheRead,
cacheWrite); label them estimates.

Step 2 runs on Claude Code or Codex, your choice, through @swamp/agent-runner and your own login.
A claude reader is limited to Read, Grep and Glob, a codex reader to codex's read-only sandbox.
They return short verdicts in their own words, never transcript text. Up to 3 sessions for each of
the top 10 candidates. No model is called by assess or compare.

Import options: --input since=2026-10-01, repos:json=["~/src/api"] for other repos, all=true for
every repo on the machine. Run import and assess on the machine that holds the transcripts: a
swamp serve worker has none.
-->


---
hideInToc: true
routeAlias: last-mile
class: compact-table
---

# You already have an extension for it. Is the agent still working by hand?

keeb has an Ashby extension for reviewing job candidates. He ran `@swamp/agent-sessions` on his
own repo anyway (21 Nov). Guess first: did it find any chores to automate?

<v-click>

**Yes: about 190 times across 24 sessions,** the agent fetched interview transcripts and resumes by
hand with `curl` and `pdftotext`. Each time cost 20–45k tokens, and 10–30% of the attempts
failed.

| What happened | Why |
| --- | --- |
| The agent suggested a new "candidate review packet" workflow | keeb: *"are you sure about 1? i literally have an ashby extension"* |
| The real gap | `ashby-notetaker-transcript get` and `ashby-file get` return a **pre-signed URL**, not the file |
| The fix | Two methods that fetch the bytes. No new workflow |

keeb: *"damn! even swamp-native me is wasting 10-30% tokens when i have an extension"*

</v-click>

<!--
Misconception: once there's an extension for a system, the agent uses swamp for that system. A
method that returns a pointer (a URL, an ID) leaves the last step to the agent, and the agent does
that step by hand, every session, with a failure rate. The data agent-sessions collects shows
where. Also: the first suggestion (a new workflow) was wrong; the person who knows the repo
corrected it, and the agent then found the real cause by checking the types.

Source: keeb, swamp Discord #discussion, 2026-11-21, after "pull @swamp/agent-sessions and then run
it for session history for this repo". His agent's report: "To review a candidate, you get the
Ashby interview transcript through a signed link and curl, then the resume through curl and
pdftotext, and look up the application, all by hand. This is about 190 occurrences across about 24
sessions, from Oct 23 to today. Each step costs about 20–45k tokens, and 10–30% of them fail."
After keeb's correction: "The chore is real, but the fix isn't a new workflow. It's two missing
methods in your Ashby extension... ashby-notetaker-transcript get returns the transcript's
metadata and a pre-signed download URL, not the transcript itself. ashby-file get does the same
for resumes: it returns a URL and stops... That's where the 100 direct curl calls and the 10–30%
failure rate come from. Nothing in the extension fetches the actual bytes."

Design lesson for extension authors: when a method's caller always needs the content, return the
content (or write it as a file resource), not a link to it. Ashby (ashbyhq.com) is an applicant
tracking system.
-->
---
hideInToc: true
---

# Did maphew's workflow pay for itself?

maphew swampified a chore into the workflow `sync-git-and-beads`, then ran it 19 times. Per run,
counting every token the agent spent, medians:

| Per run, all tokens | Before swamp | Through swamp |
| --- | ---: | ---: |
| Just the chore's calls | 418.6K | **14.4K** |
| The whole turns | 41.9M | **287.3K** |
| Active time, the chore's calls | 15.7s | **0.12s** |

**29× fewer tokens per run.** Building it cost 3m 18s once; `compare` put the break-even after 1
to 10 runs.

<v-click>

"Through swamp" isn't free: the agent still decides to call swamp and reads the result. The
workflow's own steps spend no model tokens, so count the agent's side, or you flatter swamp.

</v-click>

<!--
maphew was trying Seth Falcon's Swampify while it was still being built, to see before and after
for one repeat task. Shared 2026-11-14.

Where the numbers come from: "Before swamp" is compare's history, medians over 5 past runs.
"Through swamp" is maphew's own analysis, with DeepSeek, of compare's JSON plus the cost of the
batch turn that ran it, not a screen from compare. The 19 runs ran in one batch turn (40 calls,
10m 37s), divided by 19; run on its own, each would be 1 tool call instead of 0.11, so a little
more per run.

Two rows on each side because a turn does more than the chore: the chore's own calls are the
least it could have cost, the whole turns the most. The honest answer sits between. Input
tokens went up (5 to 345 for the chore's calls), but cache reads fell from 409.4K to 14.0K, and
cache reads are most of the bill.

Ask the room: which row would convince your manager?
-->

---
hideInToc: true
routeAlias: swampify-tables
---

# How do you make these tables for your own workflow?

<div class="grid grid-cols-2 gap-6">
<div>

**Before and after.** Once you've built it and run it once:

```bash
swamp behavior run sessions compare
swamp dashboard   # then Swampify, under Built
```

Keep using it, then refresh. `compare` fills in what you still do by hand and what now goes
through swamp:

```bash
swamp behavior run sessions import
swamp behavior run sessions assess
swamp behavior run sessions compare
```

</div>
<div>

<v-click>

**A per-run summary like maphew's.** Hand your agent the comparison:

```bash
swamp data query 'modelName == "sessions"
  && tags.type == "swampify-comparison"' \
  --select content --json
```

and ask for medians per run, before against through swamp. Have it say how it counted runs that
shared one turn.

</v-click>

</div>
</div>

<!--
"sessions" is whatever you named the @swamp/agent-sessions behavior. With more than one built
option, pick one with compare --input optionId=<id>; it defaults to the last one built.

The refresh is three commands you'll repeat: that refresh can itself become a swamp workflow.

maphew's 19 runs ran in one batch turn, so the agent's cost was the batch turn divided by 19. A
run on its own would be 1 tool call instead of 0.11. Any summary you make should say how it split
shared turns, as maphew's footnote did.

Dollars instead of tokens: compare --input-file prices.yaml, the file holding
prices: {input, output, cacheRead, cacheWrite} in US dollars per million tokens. Call every dollar
figure an estimate.
-->

---
hideInToc: true
routeAlias: two-statements
---

# What if you start from your own two statements?

Niel gave the swamp Discord two statements, and keeb replied: “I can lead you down a path from
your 2 statements to wanting to use swamp, or if you're using it, I can tell you how to maximize
it in that frame.” That path was <Link to="skill-file-gap" title="skill file or CLI"/>.

Write your own two statements:

1. **What I want to build:** “Our team's standards in a CLI that our developers share.”
2. **Why I'd build it that way:** “A CLI only loads into context when needed, and returns JSON.”

<v-click>

Then hand both sentences to your agent, in your swamp repo:

```text
Here's what I want to build: <statement 1>
Here's why I'd build it that way: <statement 2>
Come up to speed with swamp. If I'm new to swamp, show me where swamp fits.
If I already use swamp, tell me how to get more out of swamp for this.
```

The agent starts from your words, not from swamp's parts, the same way <Link to="getting-started" title="the getting-started walkthrough"/> asks for goals first.

</v-click>

<!--
Have everyone write their two statements before the reveal; the example pair is Niel's, from
the swamp Discord thread. The second statement matters most: the reasoning is where the agent
finds what swamp already does (Niel's "loads only when needed, returns JSON" is half of swamp's
case already). Pairs well with the previous slide's "What ONE thing" question: this slide finds
the first thing, that question finds the next one.
-->

---
hideInToc: true
class: compact-table
---

# Where next: ideas to try

Pick one request you made more than twice this month. Some starting points:

| You keep asking the agent to... | Ask for this instead |
| --- | --- |
| Check disk space or certificate expiry | A scheduled check that records each result |
| Restart a VM or a stuck service | A one-command method, no agent needed |
| List pull requests waiting on your review | A saved list the agent only has to summarize |
| Clean up merged git branches | A workflow that deletes them after you approve |
| Find Home Assistant devices with low batteries | A weekly report built from saved data |
| Confirm last night's backup ran | A check that fails loudly when the backup is missing |
| Find untagged or idle cloud resources | An inventory you can compare week to week |

Start with the request in plain words, the way you always ask for the task, and add “with
swamp”. Swamp's instructions steer the agent toward something repeatable.

---
hideInToc: true
routeAlias: smaller-software
class: compact-table
---

# What if software got smaller, not bigger?

| Who | Runs with swamp |
| --- | --- |
| Scott Tolinski | Keep Pi (his coding agent) updated · sort his sites folder with Jev · prune worktrees and Rust builds · Sentry bugs → issues → fixes → PRs |
| A Syntax host | Edit a podcast: tell the speakers apart by voice, transcribe |
| Adam Jacob | Read his email |
| Other users | Production infrastructure · wet-lab science, robot arms |
| Adam's partner | Revenue projections from NetSuite and the CRM, extended with Claude by a non-developer |

> I think that personalization layer is the sort of interesting newest frontier, where it's like,
> what if software got smaller, not bigger?

<div class="text-xs opacity-70 mt-1">

Source: Adam Jacob on Syntax, [WTF is a Software Factory?](https://www.youtube.com/watch?v=aYz9G3__Z4g&t=1824s) (30:24)

</div>

<!--
The partner's projections app started as a spreadsheet the two of them had carried around for a
decade. Adam's point: it's the best software his partner has ever used, and nobody else could use
it, because it's tied to their choices. Scott's examples start at 2:37 in the episode.
-->

---
hideInToc: true
routeAlias: first-hour
class: compact-table
---

# An hour with swamp, from scratch

David Flanagan (Rawkode) had never used swamp. Nick Stinemates: *“pick a problem that matters to you.”*

| Asked for | What swamp did |
| --- | --- |
| “Triage open, neglected issues on the Rawkode Academy GitHub” | Searched the registry, pulled webframp's GitHub extension, created a behavior, stored 5 issues as data |
| “Run this at 4 a.m. every morning” | A workflow with a schedule trigger under `swamp serve` (a systemd timer works too) |
| “…as an HTML page in my downloads folder” | A report step on the same workflow |
| “A daily report on the videos people watch, from PostHog” | No extension existed, so the agent wrote one, with the API key in 1Password |
| “Always use the GraphQL API to resolve video titles” | Changed the behavior, not a prompt: every later run gets titles |

<div class="text-xs opacity-70 mt-1">

Source: David Flanagan and Nick Stinemates on Rawkode Live, [Hands-on Introduction to Swamp Club](https://rawkode.academy/watch/hands-on-introduction-to-swamp-club) (12:23–52:21)

</div>

<!--
Started with `swamp start` (see "Do you need the repo init steps at all?"): name a workspace,
describe the task, pick the agent, and swamp opens the agent in that folder. David's first
reaction: "all it did was write a markdown file and then run Codex." Nick: the agent is swamping
because it ran `swamp behavior type search github` first.
Next on David's list: a GitHub webhook on new issues (a signed route on swamp serve), and his
post-stream chore: download the stream from YouTube, make the thumbnail, re-encode, upload to
Cloudflare R2, add it to the website. "This is a collection of swamp behaviors and a workflow."
-->

---
layout: section
---

<div class="phase-badge">Phase 2 · Connect your systems</div>

# Create

<!--
Now hand the requirement to the agent and watch structure come out the other side.
-->

---
hideInToc: true
---

# Phase 2: connect your systems

Think about the systems you touch every week: GitHub, a cloud account, a database, an internal
API, a ticket tracker. For each one: what do you **read** from it, what do you **change** in it,
and what **credentials** does it need?

Then ask for the outcome:

```text
Build a swamp extension for our PagerDuty account that lists open
incidents and can acknowledge one.
```

Your agent searches the registry first, then reuses or extends a behavior type. Credentials go in a
**vault**, and a **collective** shares the extension with your team. You get methods you and your
agent can run, with every result saved as versioned data.

In this course, one prompt covers phases 2 and 3 together. The next sections take them apart.

---
hideInToc: true
routeAlias: ask-for-the-outcome
---

# Ask for the outcome, not the steps

Start your agent **inside the swamp repo**. Swamp's skills are installed for your user, but the
agent reads swamp's rules in `CLAUDE.md`, and Claude Code's allowlist, only from the directory
where the agent starts. Started anywhere else, the agent gets neither.

```bash
cd swamp-thing
claude          # or your agent's command: codex, gemini, ...
```

Then type this. Any agent works:

```
Build me an automation with swamp that makes this machine capable of
displaying an image directly in the terminal.
It needs to work on Ubuntu, macOS, and Windows.
```

Notice what isn't in there: no tool name, no package manager, no install path.
You stated the **outcome** and the **constraint**. The agent picks the rest.

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via the Getting Started section of `CLAUDE.md`:** in a repo with no behaviors yet, the agent starts the `swamp-getting-started` tutorial first. This prompt already states a clear goal, so tell the agent to skip the tutorial.

---
hideInToc: true
---

# Choose your own adventure

What you get back from this prompt will vary.

I asked for automation to show images in the terminal.

My agent picked **viu**: a single-file image viewer with builds for Linux, macOS and Windows.
viu shows real images in terminals that support them and colored text blocks everywhere else.
**You might get `chafa`, `timg`, or something else.** That's fine: the shape of what gets built
is the same. From here on the slides say `viu`; substitute whatever your agent picked.

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via `CLAUDE.md` rule 1, "Search before you build":** the agent runs `swamp behavior type search` and `swamp extension search` before writing any code, and pulls a **community extension** when one fits.


---
hideInToc: true
---

# We let the agent run ahead, on purpose

In this course the agent builds the whole automation from **one prompt**, and you look at
the result afterwards. That's a deliberate shortcut: it's the fastest way to get something
working and to meet swamp's pieces.

In real work, **when a human steps in** is one of the biggest choices you make. Let the agent
write too much before you weigh in, and you end up steering a finished implementation instead
of shaping it.

The course comes back to this in <Link to="human-steps-in" title="When should a human step in?"/>.

---
hideInToc: true
routeAlias: extensions
class: compact-table
---

# Can you download someone else's whole workflow?

Asked on the swamp Discord: “does swamp support sharing entire workflows, just download a generic
workflow and then tweak it? i see extensions and what not”

<v-click>

Yes. **Extension** is swamp's word for any package you share through the registry. An extension
isn't a kind of behavior; a behavior type is one of the things an extension carries:

| An extension can carry | For example |
| --- | --- |
| **Behavior types** | `@svendowideit/github-release-install`, the installer the agent reused |
| **Workflows** | A generic workflow you pull, then tweak for your systems |
| **Reports** | A repeatable analysis of behavior and workflow results |
| **Vaults** | A secret store swamp reads from, such as 1Password |
| **Datastores** | Somewhere other than `.swamp/` to keep data, such as a cloud bucket |

The extension's `manifest.yaml` lists what's inside. To find shared workflows:
`swamp extension search <words> --content-type workflows`.

</v-click>

<!--
Misconception: "an extension is a plugin behavior" or "extensions and behaviors are the same
thing". The deck's first example of an extension is a behavior type, so people merge the two.
From the swamp Discord, October 2026. Stack72: "extensions are a word that encompases sharing
behaviours, reports, workflows and vaults ... oh and datastores." And on the name: "it's an
extension of the system so we didn't spend much time on the naming."
Ask the room to guess before the reveal. The answer to coolbeans' question is yes: a manifest
can list workflows next to behaviors, and an extension can hold only workflows.
-->

---
hideInToc: true
---

# Extensions: where swamp code comes from

- **Extension:** a shareable package of swamp pieces: behavior types, workflows, reports, vaults or
  datastores. The installer the agent found is an extension holding one behavior type.

- **Extension registry:** the public catalog of shared extensions at swamp-club.com.
  Search the catalog with `swamp extension search <words>`.

- **Community extension:** an extension someone else published to the registry.
  `swamp extension pull <name>` downloads a copy into your repo.

- **Local extension:** one you (or your agent) write in your own repo, in `extensions/behaviors/`
  (older repos: `extensions/models/`). It can add methods to a community behavior type.

- **`export const extension`:** despite the name, this line in a `.ts` file adds methods to an
  existing behavior type. The package and the export share a word, nothing more.

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via `CLAUDE.md` rule 2, "Extend, don't be clever":** when a behavior type covers the job but lacks a method, the agent adds the method with `export const extension`, instead of a shell script, a CLI tool or a multi-step hack.

---
hideInToc: true
routeAlias: what-the-agent-built
---

# Did the agent write the installer from scratch?

The agent came back with a working viu installer for three operating systems. How much of the
code did the agent write?

<v-click>

The viu project publishes its binaries as GitHub releases. The agent found a **community extension**
built for exactly that: `@svendowideit/github-release-install`, in the **extension registry**.

The community extension's **behavior type** could already pick the right release file for this machine
and download the file with a checksum check. The behavior type could not install the file.

The agent wrote a **local extension** that gives the same behavior type three new **methods**:
- `platform`: detect the OS and CPU without `uname`, so the method works on native Windows
- `install`: put the viu binary in a bin directory and add that directory to PATH
- `verify`: run viu on a test image to prove the install worked

It then put the steps into a swamp **workflow**, `terminal-image-setup`: one command that runs
`platform`, `check`, `install` and `verify` in order, each step using the previous step's result.

</v-click>

<!--
Most people assume the agent wrote everything. It wrote three methods; the download and checksum
code came from the registry, because CLAUDE.md rule 1 says search before you build.
-->

---
hideInToc: true
class: compact-table
---

# The agent says “done.” Is the requirement met?

> Done. viu is installed, and `viu swamp.png` shows the picture.

You type `viu swamp.png`, and there's the picture, in this terminal.

<v-click>

Not yet. The requirement said Ubuntu, macOS **and** Windows. You've seen one machine, once,
on the agent's word:

| Still unproven | Where the course proves it |
| --- | --- |
| Another OS or CPU | <Link to="change-machine" title="Break the workflow: change the machine"/> |
| Next month, after someone deletes viu | <Link to="delete-binary" title="Break the workflow: delete the viu binary"/> |
| “Installed” means “works” | <Link to="broken-binary" title="A broken binary that installs fine"/> |

Statement 3 of the <Link to="quick-check" title="quick check"/>: “done” is a report. The rest of
the course turns the report into evidence.

</v-click>

<!--
A small payoff, early: the picture works here. Then the twist: one machine, once, as claimed.
The big payoff is "The payoff: run the whole thing", after the workflow is explained.
-->

---
hideInToc: true
routeAlias: behavior-rename
---

# Why “behavior” instead of “model”?

> As of a latest release of swamp, we now prefer the term behaviour over model as it aligns
> with how we talk about the product. — Paul, swamp team

<v-click>

- New users hear “model” and think of an LLM: “what do you mean by model? like opus?” — keeb
- A **behavior** “wraps up the definition, the methods, data, etc. nicely”, like an actor
  without the runtime baggage. — Adam Jacob

<div class="text-sm">

| | Behavior spelling, preferred | Model spelling, legacy but still works |
| --- | --- | --- |
| Words | behavior, behavior type, behavior definition | model, model type, model definition |
| Run a method | `swamp behavior run` (or `behaviour`) | `swamp model method run` |
| Everything else | `swamp behavior create`, `get`, `type describe`, ... | `swamp model create`, `get`, ... |
| Extension code | `export const behavior`, in `extensions/behaviors/` | `export const model`, in `extensions/models/` |

</div>

Stored names keep `model`: the `models/` folder, `modelName` in data. Workflow steps take either:
`type: model_method` with `modelIdOrName`, or `type: behavior` with `behavior`.

</v-click>

<!--
From the swamp Discord, October 2026. Official as of swamp 20261014.204224: `swamp model --help`
says "legacy spelling of 'behavior'", and the swamp skills, CLAUDE.md and the allowlist all use
behavior. The legacy spelling is an exact synonym, not deprecated: same arguments, flags, JSON
output and exit codes. Older blog posts, docs and agent transcripts say model; same thing.
An extension written with the behavior spelling can't load on swamp clients older than this
release; `swamp extension push` warns with `behavior-spelling`.
Both spellings work: "we need to cater to you non spelling people."
The rename shipped the same day as the seed announcement (Adam, #announcements, 14 Oct 2026), which
launched swamp-club.com/behavior, "Behavior-Centric AI Design": "Agent-centric AI is fragile and
token hungry. Behavior-centric design composes reusable, typed behaviors into workflows that call
frontier models when needed."
-->

---
hideInToc: true
routeAlias: swamp-lingo
---

# Swamp lingo: behaviors, types and definitions

A **behavior** is swamp's unit of work. Every behavior has two halves, kept in separate places:

| Term | What it is | In my repo |
| --- | --- | --- |
| **Behavior type** | TypeScript code for one kind of task: its methods and the settings they need | `@svendowideit/github-release-install` |
| **Behavior definition** | A YAML file that fills in a type's settings for one particular use | `terminal-image-viewer`: the installer set up for viu |
| **Method** | One action a behavior type can run | `check`, `install`, `verify`, … |

A type is like a class; a definition is an object made from it. **Why keep them separate?**
One behavior type serves many definitions: the same installer code could install viu in one
definition and a different program in another. Only the settings change.

---
hideInToc: true
routeAlias: methods-are-tools
---

# When you ask swamp for something, is it just writing TypeScript?

David Flanagan's question on Rawkode Live, watching the agent pull a GitHub extension.

<v-click>

Yes, and that's the point. Nick Stinemates' answer, in object-oriented terms:

| Part | What it is | Example |
| --- | --- | --- |
| Zod schema | The object model | A GitHub repository |
| Methods | What you can do to the object | `fetch-issues` |
| To the agent | Each method is a tool call | Typed inputs, saved outputs |

The TypeScript is the **deterministic layer** that reaches into your systems. Nothing about it
needs AI to run: call the same method from a script, from CI or over the WebSocket API. A
workflow can add AI back only where it helps: *“just-in-time intelligence.”*

</v-click>

<div class="text-xs opacity-70 mt-1">

Source: Nick Stinemates on Rawkode Live, [Hands-on Introduction to Swamp Club](https://rawkode.academy/watch/hands-on-introduction-to-swamp-club) (18:50–21:33)

</div>

---
hideInToc: true
---

# Run a method, get data

The general shape of the command:

```text
swamp behavior run <definition name> <method name>
swamp behavior run <@behavior/type> <method name> <instance name>
```

The second shape names a behavior type instead of a definition. `swamp behaviour run` and the
legacy `swamp model method run` work too.

**For example**, from my repo:

```text
swamp behavior run  terminal-image-viewer  platform
                    └─ definition name ─┘  └method┘
```

- `terminal-image-viewer` is a **behavior definition** (<Link to="swamp-lingo" title="Swamp lingo"/>): viu's installer settings.
- `platform` detects the OS and CPU: one of the agent's three new **methods** (<Link to="what-the-agent-built" title="see"/>).

You won't usually type this command. Installing viu takes four methods in a row: `platform`,
`check`, `install`, `verify`. So the agent put all four into one **workflow**,
`terminal-image-setup`, and one command runs them in order.
Your agent may have picked different names.

<!--
Older blog posts, docs and agent transcripts may still show `swamp model method run`: same
command, legacy name. Every other `swamp model` subcommand still works too.
-->

---
hideInToc: true
routeAlias: data
---

# Where does `platform` save its answer?

```mermaid {scale: 0.5}
flowchart LR
    M["<i>Behavior definition (YAML)</i><br/><code>terminal-image-viewer</code>"]
    T["<i>Behavior type (TypeScript)</i><br/><code>github-release-install</code>"]
    R["<i>Method</i><br/><code>platform</code>"]
    D["<i>Data, on your machine</i><br/><code>hostPlatform</code>"]

    M -->|"settings"| R
    T -->|"code"| R
    R -->|"writes"| D
```

`platform` writes the answer as data named `hostPlatform`. Does the answer go to a swamp server?

```json
{ "os": "darwin", "arch": "arm64", "binDir": "~/.local/bin" }
```

<v-click>

No. Swamp saves the data as a file **on your machine**, inside the repo. Nothing goes to the cloud:

```text
.swamp/data/@svendowideit/github-release-install/<behavior id>/hostPlatform/1/raw
```

`.swamp/` stays out of git (<Link to="shared-data" title="sharing it with a team"/>). Secrets belong in <Link to="keeping-secrets" title="vaults"/>, never in data.

</v-click>

---
hideInToc: true
---

# How does `check` know the OS without running `platform` again?

`check` needs the OS and CPU to pick a release file. `check` reads what `platform` wrote:

| Who's reading | How |
| --- | --- |
| At the terminal | `swamp data query 'modelName == "terminal-image-viewer" && name == "hostPlatform"'` |
| In a workflow | `data.latest("terminal-image-viewer", "hostPlatform")` |

```text
data.latest("terminal-image-viewer", "hostPlatform").attributes.os
            └── definition name ──┘  └ data name ─┘ └ one field ─┘
```

- `latest`: the highest-numbered version folder (`.../hostPlatform/1/`, `2/`, ...).
- `.attributes`: the JSON the method wrote. `.attributes.os` is `"darwin"`.

That line is a **CEL** expression. In phase 3 you'll see where it goes: inside a workflow step.

---
hideInToc: true
routeAlias: captured-not-managed
---

# Does swamp keep your GitHub issues in sync?

David's agent fetched five open issues, and `swamp data query` showed them. Close one on GitHub.
Does the data change?

<v-click>

No. Nick Stinemates: *“Managing state is the wrong frame. Capturing state is the right way to
think about it.”*

- Each run stores a **snapshot** of what the method saw, as a new version. Nothing syncs back.
- Over time the versions become history: *“How have my neglected issues changed over time?”* is a
  query over the data, not a new crawl of GitHub.
- The agent doesn't rediscover the repo, the filter or the issue shape each time. It runs the
  behavior, so it spends fewer tokens and a smaller model can do it.

Same idea as `check` reading the saved `platform` data, instead of running `platform` again.

</v-click>

<div class="text-xs opacity-70 mt-1">

Source: Nick Stinemates on Rawkode Live, [Hands-on Introduction to Swamp Club](https://rawkode.academy/watch/hands-on-introduction-to-swamp-club) (22:34–25:00)

</div>

---
layout: section
---

<div class="phase-badge">Phase 2 · Connect your systems</div>

# Writing a Behavior by Hand

<!--
So far the agent wrote every line of code. This section opens the hood: we write a small behavior
type ourselves, and learn just enough TypeScript and Zod to read what the agent writes.
-->

---
hideInToc: true
routeAlias: succeed-and-wrong
---

# Can a method succeed and still be wrong?

A behavior checks that a file is at least `minBytes` big. The settings say `minBytes: 5`, and the
file holds exactly 5 bytes.

```bash
swamp behavior run hello-file check
```

No error. No warning. Swamp saved the report:

```json
{ "path": "hello.txt", "exists": true, "sizeBytes": 5, "bigEnough": false }
```

**A 5-byte file isn't big enough for `minBytes: 5`?** The method ran, the data matches its schema,
and the answer is wrong.

By the end of this section you'll have written that method yourself, and the test that catches
this bug.

<!--
Ask the room where the bug is before moving on. Most people guess swamp, the schema or the
settings. The bug is one character in the method: `>` where `>=` belongs. The payoff is
"Break the behavior: a test catches the bug", near the end of the section.
-->

---
hideInToc: true
---

# Why write a behavior yourself?

Your agent will keep writing most of your swamp code. You still need to:

- **Read** the code the agent wrote, before you trust a workflow that runs the code
- **Fix** a small mistake without starting a whole new conversation with the agent
- **Judge** whether the agent's behavior type is any good

Every swamp behavior type is a single TypeScript file that uses a library called **Zod**.
This section teaches enough of both to write one small behavior type from scratch.

No prior TypeScript needed. If you've written YAML, bash or Python, you have enough to start.

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via the `swamp` skill:** when you ask for a behavior type, the agent loads this skill. The skill dictates the file shape you're about to write by hand: a snake_case file name, `import { z } from "npm:zod@4"`, and `export const behavior` or `export const extension`.

---
hideInToc: true
routeAlias: wrap-a-cli
---

# Why wrap a CLI that already has a good `--help`?

Swamp's built-in `command/shell` behavior runs any command. Your agent reads `--help` and runs curl:

```bash
swamp behavior run fetch-status execute \
  --input run='curl -s https://swamp-club.com/does-not-exist -o /dev/null'
```

The server answers **404**. What does swamp save?

<v-click>

```json
{ "exitCode": 0, "durationMs": 368, "stdout": "", "stderr": "" }
```

The method **succeeded**, and the 404 is gone: curl only reports the status code when asked.
Next run, the agent may ask curl for the status code, or forget again.

</v-click>

<!--
From the swamp Discord. Question (maphew): with a CLI that has a decent --help, do you rely on
that or still build a swamp extension? keeb: "depends on what you want."

The 404 output is real (swamp 20261009.215038.0). Same shape as "Can a method succeed and still
be wrong?": a green run that lost the one fact you needed.
-->

---
hideInToc: true
class: compact-table
---

# What does a behavior type for the CLI add?

| | `command/shell` + `--help` | A behavior type for the CLI |
| --- | --- | --- |
| Inputs | Whatever string the agent writes | A Zod schema: valid, and called the same way, every time |
| Saved data | Exit code, output, duration (plus a log and two summary reports) | Every field you care about: status code, headers, timings |
| Learning the CLI | Every session reads `--help` again | Done once, in the behavior type |

> Later you can ask your agent: what was the response code of that curl that failed 7 minutes
> ago? — keeb, swamp team

A one-off command is fine in `command/shell`. Wrap the CLI once you run the command again, or
need to ask about a run later. The behavior type still runs the CLI underneath.

<!--
keeb's own curl model always saves headers, response code and timings as data: "the data is just
there. you don't have to go [mess] with your command/shell and try to make it happen again."
RavingSquirrels wrapped a CRUD CLI in a behavior type with a schema, so the CLI is always called
with valid data and in the same way: "it still ultimately runs the cli command but now it's
native swamp", and the "how do I use this" discovery is done once.
-->

---
hideInToc: true
---

# What we're building: `@training/file-check`

A tiny behavior type that answers one question about a file:

> **Does this file exist, and is the file at least `minBytes` big?**

Useful as the first step of `terminal-image-setup`: there's no point installing viu if `swamp.png`
is missing or empty.

| Part | For `@training/file-check` |
| --- | --- |
| Settings | `path` (required), `minBytes` (defaults to 1) |
| Method | `check` |
| Data saved | `report`: path, exists, size in bytes, big enough, when checked |

Create one file: `extensions/behaviors/file_check.ts`. Create the folder yourself: `repo init` doesn't.
Swamp loads every `.ts` file in `extensions/behaviors/` (and the older `extensions/models/`) automatically.

---
hideInToc: true
---

# TypeScript in one slide

**TypeScript** is JavaScript plus **types**: labels that say what kind of value a variable holds.
Swamp runs TypeScript with **Deno**, which is built into the swamp binary. Nothing to install.

```ts
const name = "viu";              // a string. const: the value never changes
let size = 0;                    // a number. let: the value can change later
size = 3207;

const ok: boolean = size > 0;    // ": boolean" is a type label. Optional when obvious

const tool = {                   // an object: keys and values, like a YAML mapping
  name: "viu",
  version: "1.6.1",
};
tool.name                        // "viu"
```

`//` starts a comment. Semicolons end statements. Curly braces `{ }` group things.


---
hideInToc: true
class: compact-table
---

# Why swamp runs on Deno

Deno is a runtime for TypeScript and JavaScript, like Node.js. What it gives swamp:

| Deno feature | What it means for you |
| --- | --- |
| **One self-contained binary** | Swamp installs as a single file: no Node.js, npm or `node_modules` |
| **TypeScript runs directly** | Extensions are plain `.ts` files; swamp bundles them itself, with no build step |
| **Dependencies are imports** | `import { z } from "npm:zod@4"` pins the version right in the code; nothing to install |
| **Tools built in** | `deno test`, `fmt` and `lint` come with swamp's own copy of Deno |
| **Permissions** | Not a sandbox for extensions: they run inside swamp, with all of swamp's permissions (<Link to="fp-sandbox" title="why"/>) |

<div class="text-sm opacity-70 mt-4">

The team's own reason was simpler: good results with Deno and TypeScript on SI's CLI (<Link to="why-typescript" title="Stack72"/>).

</div>

---
hideInToc: true
routeAlias: leaving-deno
class: compact-table
---

# Will swamp still run on Deno a year from now?

<v-click>

No. The swamp team announced a move off Deno on *Infrastructure Frontiers* 011 (12 October 2026).

<div class="text-sm">

| | What we know |
| --- | --- |
| **The acquisition** | Cloudflare acquired Deno. The team's **celld**, a Rust, self-hostable take on Cloudflare Workers, is merging into Cloudflare's `workerd` runtime |
| **Runtime sunset** | The Deno runtime gets monthly bug and security fixes until **October 2027**, then official development stops. The code stays open source; Deno Deploy shuts down around April 2027 |
| **Why move** | Swamp's business is built on Deno, and the team was already hitting edge cases, with Deno issues “just sitting there” |
| **Zig?** | Adam: “We'll just port the whole thing to Zig and move on”, half joking: agents make rewrites cheap. Paul: the real choice is the language, “I don't want to be going language to language to language forever.” Nothing is chosen yet |
| **Hard part** | The extension API uses Deno internals; a shim should mean “users don't see any difference” |
| **Why easy** | Swamp is “not millions of lines of code”, well architected, with tests covering the scenarios |

</div>

Everything in this course still runs on Deno today, including `Deno.stat` and `Deno.test` later on.

</v-click>

<!--
Ask the room to guess first: most will assume the runtime under a tool they install is permanent.
Source: Infrastructure Frontiers - AI News for Infrastructure Engineers, episode 011, about 19:14.
Acquisition details from Cloudflare's announcement: Ryan Dahl and Bert Belder lead merging celld into
workerd, so Workers and Durable Objects can run on private infrastructure. JSR keeps running (its
infrastructure moves to Cloudflare) and rusty_v8 support continues. Deno Deploy customers get help
moving to Cloudflare Workers.
Adam Jacob's Zig line is a reaction, not a plan: "my first instinct was... it's going to be so painful.
And then I was like, nah." Paul: "I'm not worried about moving off it. I'm disappointed that we
have to make that decision." Later in the episode the Deno story was picked as "noise": if you
can replace the runtime in a couple of days, it doesn't move the needle.
-->

---
hideInToc: true
---

# TypeScript: functions

```ts
// A function that takes a number and returns a boolean
function isBigEnough(size: number): boolean {
  return size >= 1;
}

// The same function, written as an "arrow function". Swamp code uses this style a lot
const isBigEnough = (size: number) => size >= 1;
```

`(size: number)` is the input and its type; `: boolean` is the type of the result. In the arrow
version TypeScript works out the result type itself.

---
hideInToc: true
---

# TypeScript: a reading guide

Five pieces of syntax show up in every swamp behavior type:

| You see | It means | Python equivalent |
| --- | --- | --- |
| `import { z } from "npm:zod@4"` | Load `z` from zod, version 4 | `from zod import z` |
| `export const behavior = {...}` | Make `behavior` visible to swamp | A module-level name |
| `const { path } = obj` | Copy a field out of an object | `path = obj["path"]` |
| `` `size is ${size}` `` | A string with a value inserted | `f"size is {size}"` |
| `try {...} catch {...}` | Run code; on an error, run the backup | `try` / `except` |

With the earlier TypeScript slides, this table covers almost every line of `@training/file-check`.
The one piece left, `async`, gets a slide when the `check` method needs `async`.

---
hideInToc: true
---

# If `minBytes` is typed as a number, how does `"abc"` get in?

TypeScript checks types **while you write code**. When the code runs, the type labels are gone.

That's a problem for swamp, because the most important values come from **outside** the code:

- settings you type on the command line: `--global-arg minBytes=abc`
- a behavior definition's YAML file, edited by hand
- one workflow step's output, read by the next step

TypeScript never sees any of those values. Nothing stops `"abc"` from arriving where a number
should be.

**Zod closes the gap.** A Zod **schema** describes what valid data looks like, and Zod checks real
data against the schema **while the code runs**.

---
hideInToc: true
---

# Zod in one slide

```ts
import { z } from "npm:zod@4";

const Settings = z.object({
  path: z.string(),                          // must be text
  minBytes: z.number().int().min(0),         // whole number, zero or more
  retries: z.number().default(3),            // if missing, use 3
  label: z.string().optional(),              // allowed to be missing
  mode: z.enum(["fast", "safe"]),            // only these two strings
  tags: z.array(z.string()),                 // a list of strings
});

Settings.parse({ path: "swamp.png", minBytes: -5, mode: "safe", tags: [] });
// throws: minBytes: Too small: expected number to be >=0
```

You read a schema top to bottom like a form: each line names a field and the rules for that field.
`.describe("...")` adds help text that swamp shows to people and agents.

---
hideInToc: true
---

# Part 1: the schemas

```ts {1|3-6|8-14|all}
import { z } from "npm:zod@4";

const GlobalArgsSchema = z.object({
  path: z.string().describe("File to check"),
  minBytes: z.number().int().min(0).default(1),
});

const ReportSchema = z.object({
  path: z.string(),
  exists: z.boolean(),
  sizeBytes: z.number(),
  bigEnough: z.boolean(),
  checkedAt: z.string(),
});
```

- `GlobalArgsSchema`: the settings every `file-check` behavior definition must provide
- `ReportSchema`: the shape of the data the `check` method saves

Neither schema does anything yet. Both are just descriptions, stored in constants for the next step.

---
hideInToc: true
---

# What a behavior type file declares

A behavior type file uses Zod schemas to describe three things to swamp:

| Part | Question it answers | Zod schema? |
| --- | --- | --- |
| `globalArguments` | What settings does each behavior definition need? | Yes |
| `resources` | What data do methods save? | Yes, one schema per resource |
| `methods` | What actions can the behavior type run? | Yes, for each method's arguments |

Plus two labels: `type` (the behavior type's name, `@collective/name`) and `version` (a date-based
version, `YYYY.MM.DD.N`).

Swamp reads these declarations **before running any code**. That's how
`swamp behavior type describe` can show a behavior type's settings without running anything.

---
hideInToc: true
---

# Part 2: describe the behavior type

```ts {1|2-3|4|5-12|13-15|all}
export const behavior = {
  type: "@training/file-check",
  version: "2026.10.04.1",
  globalArguments: GlobalArgsSchema,
  resources: {
    report: {
      description: "What we found out about the file",
      schema: ReportSchema,
      lifetime: "infinite",
      garbageCollection: 10,
    },
  },
  methods: {
    check: { /* coming up */ },
  },
};
```

- `export const behavior`: a **new** behavior type. `export const extension` adds methods to someone
  else's type; older code says `export const model`.
- `lifetime: "infinite"`: keep the data forever. `garbageCollection: 10`: `swamp data gc` deletes
  every version except the last 10. Until `swamp data gc` runs, swamp keeps every version.

---
hideInToc: true
---

# Why does `check` start with `async`?

The `check` method asks the operating system about a file, and the answer takes time. So does
downloading or running a program. A function doing that kind of work is **`async`**: it hands back a **Promise** right away, an IOU for a result that isn't ready yet.
**`await`** waits until the IOU is paid:

```ts
const readSize = async (path: string) => {
  const info = await Deno.stat(path);   // wait for the operating system to answer
  return info.size;
};

const size = await readSize("swamp.png");   // 3207
const oops = readSize("swamp.png");         // Promise { <pending> }, not 3207
```

Forgetting `await` rarely crashes. The code keeps going with the IOU instead of the number:
`oops >= 1` is `false`, and `` `size is ${oops}` `` prints `size is [object Promise]`.
It's the most common beginner bug. In Python terms, it's calling an `async def` without `await`.

---
hideInToc: true
---

# Part 3: the `check` method

```ts {2|3|4|5|7-14|16-23|all}{maxHeight:'380px'}
check: {
  description: "Check that the file exists and is big enough",
  arguments: z.object({}),
  execute: async (args, context) => {
    const { path, minBytes } = context.globalArgs;

    let sizeBytes = 0;
    let exists = true;
    try {
      const info = await Deno.stat(path);
      sizeBytes = info.size;
    } catch {
      exists = false;
    }

    const handle = await context.writeResource("report", "report", {
      path,
      exists,
      sizeBytes,
      bigEnough: sizeBytes >= minBytes,
      checkedAt: new Date().toISOString(),
    });
    return { dataHandles: [handle] };
  },
},
```

---
hideInToc: true
---

# Part 3, line by line: reading the file

| Code | What the code does |
| --- | --- |
| `arguments: z.object({})` | `check` takes no extra arguments. An empty schema still has to be there |
| `execute: async (args, context) =>` | The function swamp calls when someone runs `check` |
| `context.globalArgs` | The behavior definition's settings, **already checked against `GlobalArgsSchema`** |
| `Deno.stat(path)` | Ask the operating system about the file. Throws an error if the file is missing |

---
hideInToc: true
---

# Part 3, line by line: saving the report

| Code | What the code does |
| --- | --- |
| `try { } catch { }` | A missing file is an answer, not a crash: record `exists = false` |
| `{ path, exists, ... }` | Shorthand for `{ path: path, exists: exists, ... }` |
| `context.writeResource("report", "report", {...})` | Save data. First `"report"` picks the schema; second `"report"` names the data |
| `return { dataHandles: [handle] }` | Tell swamp which data this run produced |

The second name is the one workflows use: `data.latest("swamp-image", "report")`.

---
hideInToc: true
---

# Did swamp load the behavior type?

```bash
swamp behavior type describe @training/file-check
```

```text
Type: @training/file-check
Version: 2026.10.04.1
Global Arguments:
  path (string) *required
  minBytes (integer)
Data Outputs:
  report [resource] - What we found out about the file (infinite)
Methods:
  check - Check that the file exists and is big enough
```

Swamp turned the Zod schema into documentation: `.int()` became `(integer)`, and `minBytes`
isn't required because it has a `.default(1)`. No code ran. Swamp only read the declarations.

If the behavior type is missing, swamp couldn't load the file: check for a typo with
`swamp behavior type search`.

---
hideInToc: true
---

# Create a behavior definition, run the method

A **behavior type** is code. A **behavior definition** is settings for that code. Create one:

```bash
swamp behavior create @training/file-check swamp-image --global-arg path=swamp.png
```

Swamp writes a YAML file under `models/@training/file-check/` (the folder keeps its old name):

```yaml
type: '@training/file-check'
typeVersion: 2026.10.04.1
name: swamp-image
globalArguments:
  path: swamp.png
  minBytes: 1          # filled in from .default(1)
```

Then run the method, and look at the data:

```bash
swamp behavior run swamp-image check
swamp data query 'modelName == "swamp-image" && name == "report"' --json
```

---
hideInToc: true
---

# The data the method saved

```json
{
  "name": "report",
  "version": 1,
  "isLatest": true,
  "modelName": "swamp-image",
  "modelType": "@training/file-check",
  "content": {
    "path": "swamp.png",
    "exists": true,
    "sizeBytes": 3207,
    "bigEnough": true,
    "checkedAt": "2026-10-04T22:54:27.801Z"
  }
}
```

This is the one entry in the query's `results` list, trimmed.
`content` has exactly the shape `ReportSchema` describes. The query shows only the newest
version: run `check` again and swamp saves `version: 2`. Version 1 stays, so you can compare runs.

---
hideInToc: true
routeAlias: bad-settings
---

# Break the behavior: bad settings

You wrote no error-handling code in `check`. What happens with a negative size, or no path?

```bash
swamp behavior create @training/file-check bad --global-arg path=swamp.png --global-arg minBytes=-5
```

<v-click>

```text
Invalid global arguments for type '@training/file-check':
  minBytes: Too small: expected number to be >=0
```

</v-click>

```bash
swamp behavior create @training/file-check bad --global-arg minBytes=3
```

<v-click>

```text
Invalid global arguments for type '@training/file-check':
  path: Invalid input: expected string, received undefined
```

**The schema is the error handling.**
`.min(0)` and the required `path` were enough to stop bad settings before the method ran.

</v-click>

<!--
Before each click, ask the room: does swamp create the behavior definition, or refuse?
-->


---
hideInToc: true
class: compact-table
---

# Break the behavior: bad output

Change one line in `check` so the size is saved as text instead of a number:

```ts
sizeBytes: String(sizeBytes),
```

The settings broke the rules last time, and swamp refused to run. This time the method's own
output breaks `ReportSchema`. Does swamp refuse again?

<v-click>

```text
Warning   Resource 'report' (instance 'report') data does not match schema:
          Invalid input: expected number, received string at "sizeBytes"
```

The method still finishes and the data is still saved. Swamp **warns** instead of failing.

| Where the data comes from | What swamp does with a schema mismatch |
| --- | --- |
| Settings and arguments going **into** a method | Refuses to run the method |
| Data a method writes **out** | Saves the data and logs a warning |

Read your warnings. A later workflow step reading `sizeBytes` will get `"3207"`, not `3207`.

</v-click>

<!--
Get a show of hands before the click. Most people expect a refusal, because the last slide
refused.
-->


---
hideInToc: true
---

# Where do the `_test.ts` files come from?

Ask your agent for a behavior type and you'll often get two files back:

```text
extensions/behaviors/file_check.ts          the behavior type
extensions/behaviors/file_check_test.ts     tests for the behavior type
```

Swamp doesn't have a test command, and swamp doesn't generate the tests itself.

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via the `swamp` skill:** the skill tells the agent to review the code adversarially, smoke-test it, then write unit tests with `@swamp-club/swamp-testing`. `swamp extension push` asks for confirmation if the review is missing:

| Kind | What runs | What a failure catches |
| --- | --- | --- |
| **Unit test** | The method's code, with a fake swamp around it | Logic bugs: wrong comparison, wrong field |
| **Smoke test** | The real method, against the real system | Wrong URL, wrong permissions, an API that changed |

---
hideInToc: true
---

# A unit test calls `execute` directly

A unit test skips swamp entirely. No behavior definition YAML, no saved data, no workflow:

```mermaid {scale: 0.6}
flowchart LR
    T["<i>Test</i><br/><code>file_check_test.ts</code>"]
    F["<i>Fake context</i><br/><code>createModelTestContext</code>"]
    E["<i>The check method</i><br/><code>file_check.ts</code>"]
    R["<i>Recorded writes</i><br/><code>getWrittenResources</code>"]

    T -->|"settings"| F
    F -->|"context"| E
    E -->|"writeResource"| R
    R -->|"compare"| T
```

`createModelTestContext` comes from swamp's testing library, `@swamp-club/swamp-testing`.
The fake context behaves like the real `context`, but `writeResource` only **records** what the
method tried to save, so the test can check the data afterwards.

---
hideInToc: true
---

# A unit test for `check`

```ts {1-3|5-7|9-12|14-17|all}
import { assertEquals } from "jsr:@std/assert@1";
import { createModelTestContext } from "jsr:@swamp-club/swamp-testing";
import { behavior } from "./file_check.ts";

Deno.test("check reports a file that exists", async () => {
  const path = await Deno.makeTempFile();
  await Deno.writeTextFile(path, "hello");          // exactly 5 bytes

  const { context, getWrittenResources } = createModelTestContext({
    globalArgs: { path, minBytes: 5 },
  });
  await behavior.methods.check.execute({}, context);

  const report = getWrittenResources()[0].data;
  assertEquals(report.exists, true);
  assertEquals(report.sizeBytes, 5);
  assertEquals(report.bigEnough, true);
});
```

---
hideInToc: true
---

# Reading the test: setting up

| Code | What the code does |
| --- | --- |
| `Deno.test("...", async () => { })` | Declares one test. The text is the name printed in the results |
| `Deno.makeTempFile()` | Creates a throwaway file, so the test never depends on `swamp.png` |
| `createModelTestContext({ globalArgs })` | Builds the fake context, with the settings a behavior definition would have. The name still says Model |

---
hideInToc: true
---

# Reading the test: running and checking

| Code | What the code does |
| --- | --- |
| `behavior.methods.check.execute({}, context)` | Runs `check`, exactly as swamp would |
| `getWrittenResources()[0].data` | The data `check` tried to save |
| `assertEquals(actual, expected)` | Fails the test when the two values differ |

`minBytes: 5` with a 5-byte file is deliberate: the test sits exactly on the boundary,
where a `>=` versus `>` mistake would show up.

---
hideInToc: true
---

# Run the tests

Swamp keeps its own copy of **Deno** at `~/.swamp/deno/deno`. Use that copy, or install Deno.

```bash
~/.swamp/deno/deno test --allow-read --allow-write extensions/behaviors/
```

```text
running 1 test from ./extensions/behaviors/file_check_test.ts
check reports a file that exists ... ok (3ms)

ok | 1 passed | 0 failed (6ms)
```

- `deno test` finds every file ending in `_test.ts` and runs every `Deno.test` inside.
- `--allow-read --allow-write`: Deno blocks file access unless you allow file access.
  The test needs both to create the temporary file.
- Milliseconds, not minutes: no network, no real install, nothing to clean up.

---
hideInToc: true
---

# One setup file: `deno.json`

The first `deno test` run fails before any test starts:

```text
TS7006 [ERROR]: Parameter 'args' implicitly has an 'any' type.
      execute: async (args, context) => {
```

Swamp runs behavior code **without** checking types. `deno test` **does** check types, and objects
to `args` and `context` having no type labels. Add a `deno.json` at the repo root:

```json
{
  "compilerOptions": { "noImplicitAny": false }
}
```

`noImplicitAny: false` tells TypeScript that parameters without labels are fine.
The behavior file stays exactly as swamp expects, and swamp still loads the behavior type normally.

---
hideInToc: true
routeAlias: test-catches-bug
---

# Break the behavior: a test catches the bug

Back to the bug from <Link to="succeed-and-wrong" title="the start of this section"/>. Change one character in `check`:

```ts
bigEnough: sizeBytes > minBytes,      // was >=
```

<v-click>

```text
check reports a file that exists ... FAILED (4ms)

error: AssertionError: Values are not equal.
    [Diff] Actual / Expected
-   false
+   true
    at file:///.../file_check_test.ts:17:3

FAILED | 0 passed | 1 failed (7ms)
```

Line 17 is `assertEquals(report.bigEnough, true)`. A 5-byte file with `minBytes: 5` should be big
enough, and the changed code says the file isn't.

Without the test, `swamp behavior run` would succeed and save a wrong report. Nothing would
look broken.

</v-click>

---
hideInToc: true
---

# The unit tests pass. Why keep a `verify` step?

<v-click>

| Layer | When the layer runs | What the layer proves |
| --- | --- | --- |
| **Unit test** (`_test.ts`) | Before you commit, in milliseconds | The method's logic is right, for inputs you chose |
| **Smoke test** (`swamp behavior run`) | Before you publish, against the real system | The method works with real files, APIs and permissions |
| **`verify` step** (in the workflow) | On every run, on every machine | This run, on this machine, actually worked |

Each layer catches what the layer before cannot. Unit tests never touch the real system.
Smoke tests only run when someone remembers to run them. `verify` runs every time, but only
after the work is done.

When your agent hands you a behavior type, read the test names first. The names list what the
agent thought could go wrong.

</v-click>

<!--
Misconception: good unit tests make a runtime check redundant. Unit tests never touch the real
system; the broken-binary slide in phase 3 is the case only verify catches.
-->

---
hideInToc: true
---

# Your turn: extend `@training/file-check`

Extend `@training/file-check`. Write the code yourself first, add a `Deno.test` for each change,
then ask your agent to review both.

1. Add a `maxBytes` setting with `.optional()`, and report `tooBig` when the file exceeds it.
2. Add a method argument instead of a setting: `check` takes `{ path }`, so one behavior definition can
   check any file. (Hint: method arguments arrive in `args`, not `context.globalArgs`.)
3. Make `check` **fail** when the file is missing: `throw new Error(...)` **before** calling
   `writeResource`, so no misleading data gets saved.
4. After phase 3: add a `swamp-image` `check` step to `terminal-image-setup`, and make `platform`
   depend on the new step.

Before publishing your own behavior type with `swamp extension push`, replace `@training` with your
collective's name: `swamp auth whoami` lists them.

---
layout: section
routeAlias: keeping-secrets
---

<div class="phase-badge">Phase 2 · Connect your systems</div>

# Keeping Secrets

<!--
Tokens, passwords and API keys. Where swamp keeps them, how a workflow reads them without the
value landing in git, and how to point swamp at the password manager the team already uses.
-->


---
hideInToc: true
---

# Why does `terminal-image-setup` stop working after an hour of testing?

You re-run `terminal-image-setup` again and again while you test it. Then `check` fails with 403.
Ask the installer how it talks to GitHub:

```bash
swamp behavior run terminal-image-viewer authStatus --input checkRemaining=true
```

<v-click>

```text
GitHub authentication: none — requests are anonymous (60/hour)
Rate limit:           59/60 remaining (resets 2026-10-10T16:40:44.000Z)
```

Every run asks GitHub's releases API which file to download, and anonymous callers get 60
requests an hour. A GitHub token raises the limit, and the installer has a setting for one:
`githubToken`. So where does the token go?

</v-click>

<!--
The A plot needs a secret: the viu installer hits GitHub's anonymous rate limit. The authStatus
output is real (2026-10-10). On a rate-limited request the installer's error ends with "GitHub's
unauthenticated API limit is 60 requests/hour" plus how to authenticate.
-->

---
hideInToc: true
routeAlias: paste-token
---

# What happens if you paste the token into the setting?

```bash
swamp behavior create @svendowideit/github-release-install viu-installer \
  --global-arg repo=atanunq/viu --global-arg githubToken=ghp_abc123
```

<v-click>

```text
Error: Global argument 'githubToken' is marked sensitive and cannot be set to a literal value
… — it would be stored in cleartext in the definition YAML.
```

Swamp refuses, because the behavior type marks `githubToken` sensitive. A setting the behavior type
**doesn't** mark gets no such check: the token lands in the YAML, and in git history, forever.

</v-click>

<v-click>

A **vault** holds the secret; the YAML holds only a reference, read **when a step runs**:

| Vault type | Where the secrets live | How you get it |
| --- | --- | --- |
| `local_encryption` | Encrypted files in `.swamp/secrets/` | Built in |
| `@swamp/1password` | Your team's 1Password | Registry, installed automatically |
| AWS, Azure, others | Your cloud's secret manager | `swamp extension search vault` |

</v-click>

<!--
Ask the room what goes wrong before the first click. Most people say "nothing, the repo is
private". The real answer has two halves: swamp refuses a literal value for a setting marked
sensitive (tested 2026-10-10), and for an unmarked setting the YAML is committed, so the token
outlives every rotation.
-->

---
hideInToc: true
class: compact-table
routeAlias: vaults
---

# Vaults: a separate path for secrets

Tokens, passwords and API keys never travel with your other data. Swamp keeps them on a
**separate path**:

| A secret is… | So it never… |
| --- | --- |
| Referenced by name: `vault.get(dev-secrets, GITHUB_TOKEN)` | Appears in a behavior definition or a workflow file |
| Read from the vault only when a step runs | Gets frozen into configuration, so rotating it just works |
| Never written to `.swamp/data` or cached between runs | Lands in versioned data, run history or a shared datastore |

One gap remains. <Link to="following-the-secret" title="Following the secret"/> finds the gap.

> secrets are never frozen into YAML files, never written to .swamp data, and never cached
> between runs. — [the swamp manual](https://swamp-club.com/manual/explanation/how-swamp-works)

---
hideInToc: true
---

# Store a secret

```bash
swamp vault create local_encryption dev-secrets
op read "op://Private/GitHub/token" | swamp vault put dev-secrets GITHUB_TOKEN   # piped
swamp vault put dev-secrets GITHUB_TOKEN                                          # prompts, hidden
swamp vault list-keys dev-secrets                                                 # names only
```

Pipe the value or let swamp prompt for the value. `swamp vault put dev-secrets KEY=value` also
works, but leaves the secret in your shell history.

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via the `swamp` skill:** the agent must never ask you to paste a secret into the chat. The agent tells you to run `swamp vault put` in your own terminal, so the value never enters the agent's context.

---
hideInToc: true
---

# Use a secret

The installer takes `githubToken: '${{ vault.get(dev-secrets, GITHUB_TOKEN) }}'`. To follow a
secret you can see, the next slides use `@training/file-check`. Reference the secret with a CEL
expression, in single quotes so your shell leaves the `$` alone:

```bash
swamp behavior create @training/file-check secret-image \
  --global-arg 'path=${{ vault.get(dev-secrets, IMAGE_PATH) }}'
```

The behavior definition's YAML file stores the expression, not the value:

```yaml
globalArguments:
  path: '${{ vault.get(dev-secrets, IMAGE_PATH) }}'
```

Swamp reads the vault fresh for **each step**, so a rotated secret takes effect on the next run
with no edits.

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via the `swamp` skill:** never read a secret and paste the value into a setting. A copied value is frozen: rotation and refresh stop working.

---
hideInToc: true
routeAlias: following-the-secret
---

# Following the secret

After a run with `vault.get(dev-secrets, IMAGE_PATH)`, can the secret's value show up anywhere
outside the vault?

<v-click>

| Place | What's stored | Git? |
| --- | --- | --- |
| `models/.../secret-image.yaml` | The expression | Yes |
| `vaults/local_encryption/<id>.yaml` | The vault's settings, no secrets | Yes |
| The run's method summary report | Only the setting's name, `path` | No |
| `.swamp/secrets/.../dev-secrets/` | The encrypted value and its `.key` | No |
| Data the method saves | `***` if saved as-is; **the plain text** if the method changed it | No |

Swamp only recognizes the exact value: `path.toUpperCase()` saves `"SWAMP.PNG"`. That's the leak,
and the next slide shows how to close it.

</v-click>

<!--
Most people answer "no, swamp masks secrets". Swamp masks the exact value, so a method that
changes the value before saving it leaks the changed copy.
-->

---
hideInToc: true
---

# Sensitive output fields

Mark the field sensitive in the behavior type's Zod schema:

```ts
const ReportSchema = z.object({
  path: z.string().meta({ sensitive: true }),
  // ...
});
```

Run the method again. Swamp moves the value into the vault and saves a reference instead:

```json
{
  "path": "${{ vault.get('dev-secrets', 'training-file-check-ebd3ddec-...-check-report-report-path') }}",
  "exists": true,
  "sizeBytes": 3207
}
```

Mark a whole resource with `sensitiveOutput: true`, and pick the vault with `vaultName`.
Versions saved **before** the change still hold the plain value.

---
hideInToc: true
---

# Use 1Password

Set up once per machine:

1. Install the 1Password CLI, `op`.
2. Sign `op` in. On a laptop, turn on **CLI integration** in the 1Password app. For `swamp serve`
   or CI, set `OP_SERVICE_ACCOUNT_TOKEN` for a 1Password service account.

```bash
swamp vault create @swamp/1password team-1p --config '{"op_vault": "Private"}'
```

`@swamp` is a trusted collective, so swamp downloads `@swamp/1password` the first time a vault
uses the type. Every `vault.get(team-1p, ...)` expression now reads from 1Password's `Private` vault.

---
hideInToc: true
---

# Name 1Password items in expressions

| Key in `vault.get(team-1p, ...)` | Reads from 1Password |
| --- | --- |
| `github` | The `password` field of the item `github` |
| `github/token` | The `token` field of the item `github` |
| `op://Private/github/token` | That exact 1Password reference |

Already using `dev-secrets`? Move the secrets to 1Password and keep the vault's name:

```bash
swamp vault migrate dev-secrets --to-type @swamp/1password --config '{"op_vault": "Private"}' --dry-run
```

---
hideInToc: true
routeAlias: vault-copy
---

# Should the agent copy a 1Password secret into a local vault?

On Rawkode Live, David gave the agent a 1Password reference for the PostHog key. The agent's
script read the value **out of 1Password** and stored it in a local encrypted vault.

<v-click>

Stop it there. Use the `@swamp/1password` vault directly:

| Copy into a local vault | `@swamp/1password` |
| --- | --- |
| Two places to rotate the key | One |
| The value passes through the agent's script | Only a reference is stored; swamp reads the value when the method runs |

Nick Stinemates: the raw value never sits with the LLM or in the behavior's settings, and on a
team people can run a workflow that uses a key **without** access to its vault. Watch the
commands the agent runs, not just its summary: that's how David caught it.

</v-click>

<div class="text-xs opacity-70 mt-1">

Source: Nick Stinemates on Rawkode Live, [Hands-on Introduction to Swamp Club](https://rawkode.academy/watch/hands-on-introduction-to-swamp-club) (40:41–46:52)

</div>

---
hideInToc: true
routeAlias: refresh-secret
---

# The token expires every hour. Who gets the next one?

A Google Cloud access token lasts about an hour. `image-check` runs all night. Store the token
**with the command that gets a new one**:

```bash
swamp vault put dev-secrets GCP_TOKEN \
  --refresh-from "gcloud auth print-access-token" --refresh-ttl 50m
```

When a step reads `GCP_TOKEN` and the value is older than 50 minutes, swamp runs the command and
saves the new value. The YAML doesn't change.

At 3 a.m. the `gcloud` login has expired too, so the command fails. What does the step get?

<v-click>

**The old token**, and a warning in the log:

```text
[WRN] vaults: Refresh command failed for "GCP_TOKEN" in vault "dev-secrets". Returning stale value; …
```

The run fails only if a step uses the old token and gets refused. Keep a step that checks the result.

</v-click>

<!--
Misconception: a failed refresh stops the run. Swamp returns the stale value on purpose, so a short
outage of the token command doesn't break a value that may still work.

Tested 2026-12-16 with swamp 20261214.174607.0 on a local_encryption vault, with stand-in commands: a
1-second TTL and `date +%s` replaced the value on the next read; `false` as the command logged the
warning and the workflow succeeded with the old value. The names in the warning are changed to match
the slide. The gcloud example is the manual's ("Auto-Refresh Cloud Credentials") and was not run here.

The command runs on the machine that reads the vault, so `gcloud` must be installed and signed in
there. `swamp vault inspect dev-secrets GCP_TOKEN` shows the command, TTL and last refresh, never the
value. `--clear-refresh` removes the command and keeps the value.
-->

---
hideInToc: true
---

# Can your agent read your secrets?

**Only if you say yes.** Swamp has one command that prints a secret:

| Command | Shows |
| --- | --- |
| `swamp vault list-keys dev-secrets` | Secret names only |
| `swamp vault read-secret dev-secrets GITHUB_TOKEN` | The value: after a confirmation prompt, or at once with `--json` or `--yes` |

Swamp's allowlist leaves out `read-secret`, so Claude Code asks you first. (Repos set up before
October 10, 2026: run `swamp repo upgrade`.) To block reads outright, add to `~/.claude/settings.json`:

```json
{ "permissions": { "deny": ["Bash(swamp vault read-secret:*)"] } }
```

Reads are logged only if the vault's file in `vaults/` sets `auditReads: true`; then
`swamp vault audit-trail` lists them. `local_encryption` keeps its `.key` next to the secrets,
so beyond a laptop experiment, use 1Password or a cloud secret manager.
---
layout: section
routeAlias: collectives
---

<div class="phase-badge">Phase 2 · Connect your systems</div>

# Sharing Through a Collective

<!--
A-plot: a teammate wants the same check before viu draws their logo. @training/file-check works
on one laptop. A collective is how a team shares the behavior type, proves who wrote it, and lets
swamp install it automatically.
-->

---
hideInToc: true
---

# The `@` in every behavior type name

Every extension name starts with a **collective**: the part between `@` and the first `/`.
A collective is a swamp-club.com account, and only the collective's members can publish
under that name.

| Name | Whose name |
| --- | --- |
| `@svendowideit/github-release-install` | The person who wrote the GitHub installer |
| `@swamp/...`, `@si/...` | Reserved for the swamp team |
| `@training/file-check` | Nobody: a placeholder, rejected on push |
| `@acme/file-check` | Your team, once your team publishes `file-check` |

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via the `swamp` skill:** run `swamp auth whoami`, **ask you** which collective to use, and never use a placeholder like `@local/`.

---
hideInToc: true
---

# Why collectives matter

**Ownership.** `@acme/file-check` can only come from a member of `acme`. Nobody can publish a
look-alike under your name.

**Trust.** Swamp downloads extensions from trusted collectives automatically, the first time a
model or workflow uses one, at the version pinned in the repo's lockfile. Everything else needs a
deliberate `swamp extension pull`.

**Discovery.** `swamp extension search` finds published extensions. Your agent's
**search-before-build** rule (from `CLAUDE.md` / `AGENTS.md`) then finds your team's code before
writing new code.

Together: **the collective is where a team's automation lives**, the way a GitHub organization
is where a team's repositories live.

---
hideInToc: true
---

# Which collectives does swamp trust?

You're a member of `acme`. Will swamp install an `@acme/...` extension automatically?

<v-click>

```bash
swamp extension trust list
```

```text
Trusted Collectives

Explicit:
  swamp

Auto-trust membership collectives: disabled

Resolved (effective):
  swamp
```

- **Trusted by default:** only `swamp`
- **Membership:** collectives you belong to are **not** trusted until you add them, or turn on
  `swamp extension trust auto-trust on`
- **Added by hand:** `swamp extension trust add svendowideit`

</v-click>

<!--
Most people expect membership to mean trust. Membership is not trust: only `swamp` is trusted
until someone adds a collective.
-->

---
hideInToc: true
---

# Share trust settings through git

`swamp extension trust add` saves the trust list in the repo's `.swamp.yaml`.
Commit `.swamp.yaml`, and everyone who clones the repo trusts the same collectives:

```yaml
trustedCollectives:
  - swamp
  - svendowideit
```

`trustMemberCollectives` is `false` unless you set it. Set it to `true` to trust every
collective you belong to.

Pulled versions are pinned in `extensions/models/upstream_extensions.json`. Commit that file too:
a trusted collective can't slip a new version onto a teammate's machine.

---
hideInToc: true
---

# Join a collective

```bash
swamp auth login     # sign in to swamp-club.com
swamp auth whoami    # shows your username and the collectives you belong to
```

Organization collectives and their members are managed on swamp-club.com. After joining a new
collective, run `swamp auth whoami` again to refresh the membership list swamp keeps.

Then rename the behavior type to use the collective, in `extensions/behaviors/file_check.ts`:

```ts
export const behavior = {
  type: "@acme/file-check",       // was "@training/file-check"
  version: "2026.10.04.1",
  // ...
};
```

Renaming the type changes which code existing definitions point at: update `type:` in each definition's
YAML file under `models/` too.

<!--
whoami also checks the sign-in proof swamp-club signed for you. Since swamp 20261205 (swamp PR
#4164, swamp-club#5396) swamp-club signs each proof twice, with Ed25519 and with ML-DSA-65, a
post-quantum signature, and whoami prints "Post-quantum signature: verified". Only the Ed25519
signature decides whether a command may run; requiring ML-DSA-65 is planned (swamp-club#5398).
Stack72 on Discord, 2026-12-03: "I am currently changing the swamp cli to allow us to use
ML-DSA-65 in the whoami signing proofs for API Keys". Two days earlier, swamp PR #4137
(swamp-club#5371) made the CLI trust only signing keys built into the binary, so a key cached in
the config folder can no longer vouch for a forged proof. Checked with swamp 20261216.
-->

---
hideInToc: true
---

# Publish `@acme/file-check`

A `manifest.yaml` at the repo root lists what to publish:

```yaml
manifestVersion: 1
name: "@acme/file-check"
version: "2026.10.04.1"
description: "Check that a file exists and is big enough"
behaviors:
  - file_check.ts              # relative to extensions/behaviors/
```

```bash
swamp extension version @acme/file-check     # what the next version should be
swamp extension fmt manifest.yaml            # format and lint the code
swamp extension push manifest.yaml --dry-run # check everything, upload nothing
swamp extension push manifest.yaml           # publish to the registry
```

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via the `swamp` skill:** the agent works through eight gates in order (repo, login, manifest, collective, version, format, dry run, push), and the final push needs your explicit approval. `push` itself refuses a collective that isn't yours.

---
hideInToc: true
---

# What your teammates get

A teammate wants the same check before viu draws the team logo. On their machine, in their own
swamp repo:

```bash
swamp extension search file-check
swamp behavior create @acme/file-check team-logo --global-arg path=logo.png
swamp behavior run team-logo check
```

- If the repo trusts `acme` (`swamp extension trust add acme`, committed in `.swamp.yaml`), swamp
  downloads `@acme/file-check` on first use. Being a member of `acme` isn't enough on its own.
- Otherwise, the teammate runs `swamp extension pull @acme/file-check` first.
- The teammate's agent finds `@acme/file-check` when the agent searches before building.

Fix a bug, bump the version, push again: teammates move to the fix with `swamp extension update`.
Ship a workflow too, and teammates can skip `swamp behavior create`: see <Link to="virtual-models" title="Virtual behaviors"/>.

---
hideInToc: true
routeAlias: registry-reads
class: compact-table
---

# What will teammates see on the registry page?

The registry never runs your code. `push` scans each schema as **text**, with regular
expressions. What the scan misses isn't there, and the push still succeeds:

```ts
const GlobalArgsSchema = z.object({
  plain: z.string().describe("Read by the scanner"),                // listed, with its description
  viaMeta: z.string().meta({ description: "Written with meta" }),  // listed, description empty
  splitChain: z                                                     // not listed at all
    .string()
    .describe("deno fmt style: z on its own line"),
  noDescription: z.number().int().min(0).default(1),               // listed, description empty
});
```

| The scanner reads | It misses |
| --- | --- |
| `name: z.type(` on one line | A chain split after `z`; spreads, shared shapes, helper functions |
| `.describe("a plain string")` | `.meta({ description })`, template literals, constants |
| Global arguments | **Method arguments**: `--dry-run` never lists them |

Check what went out: `swamp extension info <name> --json` after each push.

<div class="text-xs opacity-70 mt-1">

Source: Jamie Stormbreaker, [What the Swamp registry reads from your extension](https://reset.dev/blog/what-the-swamp-registry-reads/), 25 October 2026

</div>

<!--
Checked with `swamp extension push --dry-run --json` on swamp 20261022.
The scanner is parseZodObjectFields in src/domain/extensions/extension_content_extractor.ts
(read it with `swamp source fetch`). Field pattern: name: z.<type>( ; description: the first
.describe("...") or .describe('...') in the chain. z.iso.datetime() is skipped too (the pattern
wants z.<word>( ); z.string().pipe(z.iso.datetime()) is read. `version: VERSION` makes the dry
run report `uncatalogued-model`, and the catalog drops the behavior.
Jamie republished ten extensions on 24 October: the registry listed 38 of 258 arguments, 10 with
descriptions, and the quality grade was still A at 100%: "Not you, because the push said success
and the grade said A." His fix: write fields out literally in every schema, join split chains (deno
fmt leaves a joined line alone), add a test, and have the agent read `extension info --json` back.
The training's own file-check example has minBytes with no .describe, so it lists with an empty
description.
Zod-only caveat from the post: .describe("...").optional() leaves the field's runtime description
undefined; write .optional().describe("...").
-->

---
hideInToc: true
routeAlias: harvest-extensions
class: compact-table
---

# Should the platform team write every extension?

Fifty teams' agents write behaviors. Five platform engineers can't write them all. What should the
platform team do with the extensions other teams already wrote?

<v-click>

Matthew Skelton: run the platform like a garden, for **rapid, harvested, curated** innovation.

| Step | What happens | In swamp |
| --- | --- | --- |
| **Forage** | Find what teams already built | Swampify finds chores; `swamp extension search` finds extensions |
| **Harvest** | The platform team adopts the best one | The platform team publishes the extension under `@acme` |
| **Recommon** | Every team can use the extension | Agents find `@acme/...` when they search before building |

</v-click>

<v-click>

**Both sides choose.** The platform team may turn down a team's "cactus", and teams may skip the
platform's extensions. The registry is a vending machine, not a butler: self-service, no ticket.

</v-click>

<!--
Misconception: the internal platform is a cost center that builds everything, or a shared service
that every team must use. Skelton: "I don't think we should aim to reduce cost by sharing the
services", and "platform is like a really bad word" because people hear "a blob of technology".

Ask the room first: fifty teams, five platform people. What does the platform team do? Then reveal.

Source: Matthew Skelton, "What if your internal platforms could drive business innovation?",
HYPR Live / Auckland Product Tank (https://www.youtube.com/watch?v=BFCe-198Iig). Team Topologies'
definition he quotes: "a platform should accelerate the flow of value by reducing cognitive load for
other teams", and the thinnest viable platform is "the smallest set of APIs, documentation and tools"
that does that.

The gardening words are his: "foraging, harvesting and recommoning" (the last one he credits to Jay
Bloom). Recommoning "fertilizes new products": once an extension is in the registry, other teams
build workflows on top of it that they couldn't before.

Vending machine vs butler: Skelton found some people read "as a service" as a concierge who makes
you a bespoke chocolate. He means a vending machine: "We don't need to speak to anyone." You can
still ask the people who stock the machine for dill pickle chips, with evidence, asynchronously.

Cactus: "The platform might say, I don't want a cactus... the streamline team has to care for that
cactus for as long as they need to." And the other side: "teams and services outside of platform can
also choose whether or not to use a platform. It's optional." The only exception he allows is
something like single sign-on, and then the experience has to be first class.

In swamp the optional part is literal: a repo trusts a collective only when someone runs
`swamp extension trust add` (see "Which collectives does swamp trust?"), and nothing forces an
agent to pull an extension it finds.
-->

---
hideInToc: true
routeAlias: harvester
---

# What does a harvest look like, stage by stage?

mellens, on the Swamp Club Discord (14 November 2026): *"Trying to create this lovely wave."*

<img src="/images/mellens-harvester-2026-11.png" class="h-[290px] mx-auto" alt="Harvester design: swamp extensions moving through Skelton's harvesting stages 0 to 6" />

<v-click>

<div class="text-sm">

Each card is a swamp extension. Stages 0 to 5 are Skelton's: **call for capabilities**, candidate,
value proposition, showcase, stewardship, **collaboration and adoption**. Stage 6, re-commoned, is
mellens's own. Deferred and declined extensions stay at the stage where they stopped.

</div>

</v-click>

<!--
Ask the room first: the wave starts at stage 0 in the bottom-left corner. Who starts the harvest,
the platform or the team that built the extension? Answer: the platform, with a call for
capabilities ("Hey, has anyone got anything in this area?"). Then a team's extension becomes a
candidate, the team states the value, the platform showcases the extension to find "buyers",
negotiates stewardship, and a period of collaboration ends in adoption.

The diagram's footnote: "After Matthew Skelton's harvesting diagram (Conflux 2024). The team and
platform bands are the diagram's context only: Harvester does not record which team or platform an
extension belongs to." Stage 6 is "Harvester's local interpretation: adopted by agreement and offered
for voluntary use. Skelton's legend has no entry for 6."

The example extensions on the cards: team-access, audit-trail, access-requests (call for
capabilities), local-environments, release-notes (candidates), cost-insights deferred, legacy-deploy
declined, service-catalog (showcase), audit-evidence (stewardship), preview-environments,
dependency-review (collaboration), deploy-kit (adopted).

Skelton's talk covers the same diagram: "the platform puts out a call... this team up here has been
doing something around that... we can tidy it up a little bit, we can package it. There's a bit of
negotiation and the platform inspects it. We shake hands over it." The point: "the internal platform
does not need to do all innovation. We're expecting to pull it in from other places because it is
happening already."

mellens's follow-up: "Gives me something to think about while on vacation next week." The image is
a design (1440 px desktop layout), cropped from the Discord thread.
-->

---
hideInToc: true
routeAlias: harvest-duplicates
---

# Three `truenas` extensions on the registry: waste, or the start of a harvest?

randomfrequency, same day: *"How is everyone dealing with the fact that there might be multiple of a
thing?"* Should the registry merge them into one?

<v-click>

> "people think this but … 53,541 postgres images on docker hub … i think this is a good thing!" (keeb)

> "the best tend to rise and others that serve niche needs or personal preference survive as well" (ElOgro)

Skelton agrees: admit that duplication will happen, then harvest the best one.

</v-click>

<v-click>

**How does a platform team know a harvest took?** mellens wanted to see which operatives in a
collective installed `@swamp/stagecraft`, and whether that number went up this week, to justify the
investment after a talk on software factories. keeb's answer: the on-prem Swamp Club, with the
telemetry redactions removed.

</v-click>

<!--
Misconception: duplicates on a registry are waste, and the fix is a single blessed extension. ElOgro
called that "a Highlander feature". Skelton's version of the same instinct: "rapid, isolated,
duplicated innovation" is what makes the CFO ask "what are you doing?". His answer isn't to stop
teams from building; it's to forage and harvest.

randomfrequency linked https://swamp-club.com/extensions?q=truenas. `swamp extension search truenas`
on 2026-12-14 lists @thomas/truenas, @keeb/truenas and @mccormick/truenas, plus three that mention
TrueNAS (@me__zlxp/homelab, @mccormick/fleet, @mccormick/migrate). Check the count before presenting.

webframp's practical answer, same thread: "tell your agent to look at them all for ideas but then
build your own". bmonty: "I thought the swamp agent instructions included 'look for a thing that
does this first'". They do: CLAUDE.md rule 1, "Search before you build". keeb: "you can ask your
agent that question and it can search the extension registry".

The adoption question (Discord, 14 November 2026, from 1:18 AM): mellens asked for "a daily and
weekly leaderboard for extensions" scoped to "just people in my org's collective". keeb: "why".
mellens: "if I do a big talk about software factories in my org I'd want to know if people had
increased adoption... if I'm justifying my investment in swamp I'd want to know, eg, if people are
using it to work with AWS or Minecraft." keeb: "there's a version of swamp club you can buy for
on-prem which has all telemetry redactions removed and you could definitely have that data and
more." Later keeb to jpisgeek: "It is very expensive. I am happy to share more though!"

Skelton's matching story: a client that sells into healthcare, education and financial services had
to report "effective digital asset usage by industry sector" for the stock market. An asset used by
only one sector counted against them, so harvesting an asset and offering it across sectors became a
financial reporting win, not just an engineering one.
-->

---
layout: section
routeAlias: one-repo-or-many
---

<div class="phase-badge">Phase 2 · Connect your systems</div>

# One Repo or Many?

<!--
Misconception: "one extension, one git repo", because the Publish slide put manifest.yaml at the
repo root. Real example: swampworks (github.com/taylorific/swampworks), a git monorepo built on
2026-10-11 through five pull requests. Each slide asks the question the PR had to answer.
-->

---
hideInToc: true
routeAlias: second-extension
---

# Second extension: new git repo, or the same one?

`@acme/file-check` is published. Where does the code for `@acme/viu-install` go?

<v-click>

| | **Monorepo**: one git repo | **Many repos**: one per extension |
| --- | --- | --- |
| CI and review rules | Written once, shared | Set up in every repo, or skipped |
| A PR's CI run | Works out which extensions changed | Checks the whole repo |
| Finding the extensions | Needs an index (a README table) | The GitHub org page |
| Access, licence, issues | Shared by every extension | Set per extension |
| Who publishes this way | @swamp, @webframp, @magistr, @lint | @dougschaefer (28 repos), @mgreten (120) |

Both are common in the registry's top 10, and @sntxrr sits between: one repo per product family.

</v-click>

<!--
Ask the room before the reveal. Most people pick "many repos" because of the Publish slide.
"Who publishes this way" is from a scan of the registry's top 10 collectives on 2026-10-11:
four monorepos, five many-repo publishers, and @hivemq, whose linked repo is no longer public.
-->

---
hideInToc: true
---

# A real monorepo: swampworks

[github.com/taylorific/swampworks](https://github.com/taylorific/swampworks) holds my swamp
extensions. The repo was built in one day, one pull request at a time:

| PR | What the PR added | The decision the PR made |
| --- | --- | --- |
| #1 | `@taylor/webshot` and CI | Monorepo; CI checks only what a PR touches |
| #2 | A generated extension table in the README | How people find extensions in a monorepo |
| #3 | Declared acceptances for two warnings | Record a waiver in code, not at publish time |
| #4 | `@taylor/roam-graph` | A second extension drops in with no CI changes |
| #5 | `@taylor/slidev` | Same again: the shape holds |

The rest of this section walks through the questions behind #1–#3.

---
hideInToc: true
routeAlias: swamp-repo-vs-git-repo
---

# Is a swamp repo the same thing as a git repo?

<div class="grid grid-cols-2 gap-6">
<div>

```text
swampworks/              ← one git repo
├── .github/workflows/   ci.yml, readme.yml
├── scripts/             README table generator
├── README.md
├── webshot/             ← a swamp repo
│   ├── .swamp.yaml
│   ├── CLAUDE.md
│   ├── manifest.yaml
│   └── extensions/models/
├── roam/                ← a swamp repo
└── slidev/              ← a swamp repo
```

</div>
<div>

<v-click>

No. Each extension directory got its own `swamp repo init`, so each extension has its own:

- `.swamp.yaml`: trust list, repo ID
- `CLAUDE.md` and skills
- data, vaults and lockfile: `roam/` pins `@keeb/anthropic`; `webshot/` doesn't

The git repo is shared. The swamp state isn't. An agent working in `roam/` never sees
`webshot/`'s data.

</v-click>

</div>
</div>

<!--
This is the part people miss: "monorepo" is about git. Swamp state stays per extension, so
running one extension's methods can't pollute another extension's data or secrets.
-->

---
hideInToc: true
routeAlias: monorepo-ci
---

# A PR changes `roam/`. Should CI test `webshot/` too?

<v-click>

Not every time. `webshot`'s smoke test runs real Chrome in Docker, about 3–4 minutes. PR #1's CI
finds every extension, then keeps only the ones the PR touched:

```bash
all=$(find . -mindepth 2 -maxdepth 2 -name manifest.yaml | sed 's|^\./||; s|/manifest\.yaml$||')
changed=$(git diff --name-only "${BASE_SHA}...${HEAD_SHA}")
for dir in $all; do
  grep -q "^${dir}/" <<< "$changed" && selected="${selected}${dir}"$'\n'
done
```

- A PR that changes `.github/` checks **every** extension: the rules themselves changed
- Pushes to `main` check every extension, so `main` always gets a full result
- PR #4 and #5 added `roam/` and `slidev/` **without touching `ci.yml`**

A many-repo layout gets this for free. In a monorepo, the selection step is the price.

</v-click>

---
hideInToc: true
---

# Where do a monorepo's CI rules come from?

Other people's swamp monorepos. Before writing a check, the agent read theirs:

| Check in `ci.yml` | Borrowed from | What the check catches |
| --- | --- | --- |
| Inline import specifiers only | webframp/swamp-extensions | `from "zod"` passes `deno check`, but the registry scores the extension UNSCORED |
| Behavior `version` equals manifest `version` | umag/swamp-workspace | A published package whose behavior type has a different version |
| README `--check` mode | evrardjp/swamp-extensions | A README that no longer matches the manifests |
| `deno` pinned to 2.9.7 | swamp itself | CI formatting differently from `swamp extension fmt` |

A check written once in a monorepo protects every extension added later.

---
hideInToc: true
routeAlias: who-runs-ci
---

# Many-repo publishers: how many of their repos run CI?

The registry's top 10 collectives include five that publish from many repos: @mgreten,
@sntxrr, @keeb, @dougschaefer and @shrug. Together, about 220 public repos. Guess first.

<v-click>

| | Many-repo publishers | Monorepo publishers |
| --- | --- | --- |
| Repos checked | 222 | 4 |
| Repos with `.github/workflows` | **0** | 2: webframp, umag |
| Repos with unit tests | 186 | 3 |

The tests exist, but nothing runs them on every change. Setting up CI 222 times is the hidden
cost of many repos. A monorepo writes CI once: swampworks borrowed its CI rules from the two
monorepos with workflows.

</v-click>

<!--
Scanned 2026-10-11: every GitHub repo linked from the five collectives' registry entries, default
branch only. Excludes meagerfindings/swamp, a fork of swamp itself that carries swamp's own
workflows. swamp-club/swamp-extensions and sock-lint/swamp-extensions show no workflows either.
Misconception: "many repos is simpler". Simpler to start, but the shared parts never get built.
-->

---
hideInToc: true
routeAlias: readme-table
---

# How does anyone find the extensions in a monorepo?

<v-click>

PR #2: a table in the root README, generated from every `*/manifest.yaml` plus the registry's public API.

| Decision | Why |
| --- | --- |
| Rebuild daily, not only on push | Publishing happens on the registry, outside git |
| Leave download counts out | Counts change constantly: a bot commit every day |
| Only rewrite between `EXTENSIONS_START` / `END` | The rest of the README stays hand-written |
| Deno may write only `README.md`, reach only `swamp-club.com` | The generator can't touch anything else |
| Commit with `GITHUB_TOKEN` | A `GITHUB_TOKEN` push doesn't trigger workflows, so the bot can't loop |
| Never update the table from a PR | PRs only get a dry run |

</v-click>

---
hideInToc: true
---

# Can PR #2 be tested before PR #1 merges?

PR #2 was based on `main` before webshot landed, so on PR #2's branch the table read
"No extensions yet". The commit-and-push step can only run on `main`.

<v-click>

PR #2's description said so, and named the step's first real test: the bot adding the
`@taylor/webshot` row on `main`. The git log shows that test, and the two after it:

```text
d910df9 github-actions[bot]  Update extension table in README   ← #2 merged: webshot row
bb5b44c github-actions[bot]  Update extension table in README   ← #4 merged: roam row
77dc29d github-actions[bot]  Update extension table in README   ← roam published: no git change
```

The last commit came from a manual run: publishing roam-graph changed the registry, not the repo,
so no push triggered an update. That's why the table also rebuilds daily.

</v-click>

---
hideInToc: true
routeAlias: pr-shape
---

# What should an agent's pull request say?

Every swampworks PR has the same parts. PR #1, abridged:

| Part | From PR #1 |
| --- | --- |
| **Summary** | webshot drives headless Chrome over DevTools, no npm dependencies |
| **Testing** | 35 unit tests; a mutation check confirmed they catch reversed tiles |
| **Not yet verified** | The smoke job on GitHub's Linux runners. "This PR's run is the first check." |
| **Not in this PR** | Publishing to the registry; an auto-publish workflow (needs secrets) |

"Not yet verified" is statement 3 of the <Link to="quick-check" title="quick check"/> in practice:
“done” is a report, so the report says which parts are still claims.

<!--
The reviewer reads "Not yet verified" first: that's where the PR's risk is. "Not in this PR"
keeps scope arguments out of review.
-->

---
hideInToc: true
routeAlias: accept-warnings
---

# Waive a publish warning, or record the reason?

webshot runs Docker and Chrome as subprocesses: webshot's whole job. The publish safety scan
flags both `Deno.Command` lines.

<v-click>

| | Waive at publish | Record in code (PR #3) |
| --- | --- | --- |
| How | `push --yes` | `// swamp-quality-ignore deno-command: <reason>` |
| The reason lives | Nowhere | In the code, `extension quality`, the registry |
| Line stops spawning | Nobody notices | Swamp reports a stale acceptance |
| Automated publish | `--yes` on every run | Nothing to answer |

The larger monorepos all waive with `--yes` (swamp-club/swamp-extensions has about 296 spawning
files). swampworks records the reason once, so a future publish workflow has no waivers to grant.

</v-click>

---
hideInToc: true
routeAlias: monorepo-or-many
---

# So which layout should your team pick?

| Pick a **monorepo** when | Pick **many repos** when |
| --- | --- |
| One person or team owns every extension | Different teams own different extensions |
| The extensions share CI, licence and review rules | Some extensions are private, some public |
| You want one place to add the next check | Each extension needs its own issues and releases |
| Extensions often change together | Access must differ per extension |

Either way, keep each extension a **separate swamp repo** (its own `swamp repo init`), so each
extension's data, vaults and trust list stay separate.

---
hideInToc: true
routeAlias: swamp-repo-home
class: compact-table
---

# Where does the swamp repo itself live?

Tom Phillips, new to swamp, on the Discord: in a team monorepo, a `swamp/` folder? At home, one
swamp repo for everything, or one per project?

| Situation | Advice from the community |
| --- | --- |
| Swamp works on your team's software | Keep swamp **close to the code**: *“it'll help the context there”* (Paul Stack). Sergey: monorepo, swamp at the root |
| Personal projects | **Small, scoped swamp repos**, each with only the secrets it needs (Paul). mellens shares most extensions, so he keeps separate repos, git and swamp |
| Jobs several projects share | Only then carve out a shared repo (Paul) |

> I'm all about keeping the trust boundary small. — Paul Stack

Mine: [swampworks](https://github.com/taylorific/swampworks) holds 15 swamp repos; only 5 have a
vault. And *“whatever you decide you can change it in about 5 minutes”* (mellens).

<!--
From the swamp Discord. The trust boundary is the swamp repo: its vaults, its trusted collectives
and its data. Putting every personal job in one repo means every job's agent session can reach
every secret. In swampworks, the podcast swamp repo even runs extension code from another git
repo (sourced through .swamp-sources.yaml), which shows that "where the code lives" and "where
swamp runs it" are separate choices; see "Is a swamp repo the same thing as a git repo?".
-->

---
hideInToc: true
routeAlias: three-repo-kinds
class: compact-table
---

# Do you `swamp repo init` every folder you touch?

No. keeb, who works in swamp all day, keeps three kinds of swamp repo:

| Kind | keeb's layout | What lives there |
| --- | --- | --- |
| **1. Building blocks** | `~/git/swamp-extensions/<extension>` | One extension per service, such as Grafana. Written once, used by every project |
| **2. Projects** | `~/git/<project>` | One job's workflows, data, `swamp serve` and schedules. swamp-crm (*“90% of my working time”*): transcript and customer analysis |
| **3. Clearing house** | `~/git/<clearing-house>` | Jobs that combine projects: CRM data behind a blog post idea, LinkedIn or X data for insight |

> If I use Grafana in 4 projects, all 4 projects use it from here. — keeb

So no forks of the same access pattern, and each project keeps only its own data and secrets.

<!--
From the swamp Discord, 26 October 2026: maphew asked "does this mean swamp init every folder you
or agents touch?" and keeb answered with his three types. keeb's other project example is
swamp-media: the media pipeline and Discord bot he and his friends use to pick TV shows.
This fits Paul's advice on the previous slide: projects are small scoped repos with their own
secrets, building blocks hold no secrets, and the clearing house is the shared repo Paul says to
carve out only when jobs need it. Next slide: how the three connect.
-->

---
hideInToc: true
routeAlias: connect-repo-kinds
class: compact-table
---

# How do the three kinds connect?

In a project repo, load the building blocks straight from disk. Nothing is published or copied:

```bash
swamp extension source add ~/git/swamp-extensions/grafana   # writes .swamp-sources.yaml
swamp extension source list
```

| From → to | How | Watch out for |
| --- | --- | --- |
| Building blocks → project | `swamp extension source add <path>` | `.swamp-sources.yaml` is gitignored: each machine and CI adds its own paths, or pulls the published extension |
| Project → clearing house | Both repos on one S3 or GCS datastore, each in its own **namespace**; the clearing house runs `swamp datastore catalog pull --namespaces crm` | Datastore **format 2** only: set up both with `--format 2`. v3, the default, refuses `catalog pull` |
| Or: none | The clearing house sources the same building blocks and runs its own methods | It fetches the data again, with its own secrets |

<!--
Checked with swamp 20261022 on 2026-10-26: a scratch building-blocks repo with one behavior type,
added with `swamp extension source add` to a project repo, which created and ran a behavior of
that type. Sources load before pulled extensions, so a source also overrides a pulled copy of
the same extension while you develop it.
Namespaces: `swamp datastore setup extension @swamp/s3-datastore --namespace crm --config ...`
in each repo. Two repos on one datastore without namespaces overwrite each other's index. Also
checked: two repos sharing a filesystem datastore can each claim a namespace, but `catalog pull`
says "Catalog pull requires a remote datastore (e.g. S3)", and the clearing house's
`swamp data query` sees none of the project's data. The S3 path is from the swamp skill's
namespaces reference and was not run here.
v3: src/cli/commands/datastore_catalog_pull.ts refuses with "Catalog pull is only for format 2
datastores" (read in the source on 2026-12-15, not run). See "Which swamp decision can't you change
next month?".
-->

---
hideInToc: true
routeAlias: platform-swamp-layout
class: compact-table
---

# What's in the swamp team's own platform repo?

<div class="grid grid-cols-2 gap-6">
<div>

`platform-swamp` holds the team's infrastructure, grants and image builds. Some of the extensions John built there:

```text
extensions/
├── files/gcp-clickhouse/
├── models/
│   ├── _lib/
│   ├── serve_factory/
│   │   ├── swamp_serve_project.ts
│   │   ├── swamp_serve_pool.ts
│   │   └── swamp_serve_guardrails.ts  …
│   ├── cloudflare_dns_records.ts
│   ├── gcp_api_inventory.ts
│   └── gcp_api_inventory_test.ts  …
└── reports/
    ├── gcp_api_drift.ts
    ├── gcp_cost_anomalies.ts
    └── gcp_key_audit_report.ts  …
```

</div>
<div>

Guess first: why is API **inventory** in one folder and API **drift** in another?

<v-click>

| Folder | Its job, judging by the names |
| --- | --- |
| `models/` | **Collect and change**: API inventory, DNS records, new serves |
| `reports/` | **Judge**: drift, cost anomalies, key audits, label compliance |
| `_lib/` | Code that several files share |
| `*_test.ts` | Tests, beside the file they check |

An example, not a rule: *“there's no right or wrong way, it's very specific to your own setup”*
(Paul Stack).

</v-click>

</div>
</div>

<!--
Misconception: a drift check or a cost audit is one script that fetches the data and decides what is
wrong. Here the file names suggest two halves: a behavior saves facts, a report reads and judges them.

Source: swamp Discord #discussion, 2026-11-25. mellens asked how infrastructure is laid out without
IaC. Stack72 (Paul): "we have an entire platform-swamp repo with all of the infrastructe and grants
and build setup for our images". John "was able to do a clickhouse migration from DigitalOcean to GCP
easily". Two screenshots of the file tree followed: "an example of the extensions he's built", then
"all the reports to go with them", "and that's jsut the first fold of the screen". Also: "repo
structure doesn't matter - we have a platform monorepo with multiple nested folders insider for
different things".

Inferred, not stated: the table is read from file and folder names, and so is the link from
gcp_api_inventory to gcp_api_drift. No code is visible. The tree here is shortened.

Say if asked:
- `models/` is the older spelling of `extensions/behaviors/`; swamp loads both.
- Most files have a test beside them, but not all: gcp_billing_reconciliation.ts has none in view.
- serve_factory also has swamp_serve.ts, swamp_serve_endpoint.ts and gce_vm_runtime.ts. John's deck
  "Platform Swamp: A serve is a lifecycle" (2026-12-04) shows what they're for: the ops serve runs the
  @swamp/serve-factory extension, and its serve-create workflow gives each team a project, VM, private
  endpoint, vault and guardrails. Slides: swamp-club.com/campaign/operating-swamp-serve
- The team's platform repo has grants too, but the screenshots don't show them, or any workflows,
  vaults or datastore settings.
-->

---
hideInToc: true
routeAlias: repo-structure
class: compact-table
---

# So is there a right structure for a swamp repo?

Paul: *"repo structure doesn't matter"*. jpisgeek: "no wrong way" is *"too open ended"*. Who's right?

<v-click>

Both, about different things:

| Decision | Change your mind later? |
| --- | --- |
| Which folder an extension's code sits in | Easy. Move the file, and the next run carries on |
| Which repo an extension lives in | Easy. Other repos load the code with `swamp extension source add` |
| Which **datastore** holds the history | Hard. See <Link to="hard-to-undo" title="what v3 refuses"/> |

**Choose folders for your own reading. Choose datastores with care.**

</v-click>

<v-click>

> think more about how repo structure should work for you rather than being forced down a path

Paul Stack adds that Terraform and Pulumi layouts becoming "the way" *"kinda breaks my heart"*.

</v-click>

<!--
Misconception: there's an official layout, and starting without it means a rewrite later.

Source: swamp Discord #discussion, 2026-11-25. Stack72: "that;s the thing about swamp - repo structure
doesn't matter"; "Seeing the TF and Pulumi repo convention being "the way" kinda breaks my heart
because that's the type of shit we trained people at the beginning and the inflexible nature of it is
just pain". jpisgeek: "when someone says, there is no wrong way...that's too open ended". mellens:
"I'm more bothered about not ending up with some horrible Terragrunt sprawl". kneel: "it's less about
how to use swamp "the right way" than it is how to not use it "the wrong way"". bixu's team asks the
same: what should be one repo or one team's, and what should be reusable.

Row 1 was run on swamp 20261214.174607.0 (2026-12-15): a behavior type moved from
extensions/behaviors/ to extensions/behaviors/ops/nested/; the next run wrote version 2 of the same data.
Row 2: see "How do the three kinds connect?".
-->

---
hideInToc: true
routeAlias: shared-monorepo-edits
class: compact-table
---

# Alice runs code she hasn't committed. What does Bob see?

One monorepo with a `swamp-extensions/` folder. Alice and Bob each have their own clone, and both use
one shared datastore. Guess first: do Alice's local edits reach Bob?

<v-click>

| Step | Bob's clone reads |
| --- | --- |
| Alice runs the committed code | 20 |
| Alice edits the extension and runs it, with no commit | **1000** |
| Bob runs the code in his own clone | 20, as a new version |

**The code stays with Alice. Her results don't.** Git separates code; only a separate datastore separates
data. While you edit, use your own:

```bash
export SWAMP_DATASTORE=filesystem:$HOME/swamp-dev
```

Then run the shared work from merged code, such as a `swamp serve` on `main`.

</v-click>

<!--
Misconception: a separate clone, branch or worktree isolates everything. It isolates the code.

Run on swamp 20261216.123741.0 (2026-12-17): two clones, one shared v3 filesystem datastore. Swamp gave no
warning. A git worktree also wrote to the shared datastore. With SWAMP_DATASTORE set, Alice's run stayed
out of the shared data.

How to spot it afterwards: `swamp behavior output get <id> --json` has a `bundleFingerprint`, a hash of the
code that ran. Alice's edited run had a different one, while the type version and definition hash were
the same.

SWAMP_DATASTORE separates data only. A method that changes a real system still changes that system.

Day to day: everyone works in the same folder, each in their own clone, with branches and PRs. Run swamp
from that folder; from the monorepo root swamp says "Not a swamp repository" without `--repo-dir`.
`.swamp/` and `.swamp-sources.yaml` are gitignored.

Several people writing at once need team mode: a shared v3 folder takes one writer at a time. The manual
says team-mode members still run behaviors in their own checkout and send the writes through serve, so
expect the same trap there (not tested). Manual: swamp-club.com/manual/how-to/collaborate and
swamp-club.com/manual/how-to/swamp-serve/set-up-team-mode
-->

---
hideInToc: true
---

# Your turn: plan where `@acme/viu-install` lives

Ask your agent, in your swamp repo:

> We're publishing a second extension, `@acme/viu-install`. Compare a monorepo with one repo per
> extension for our team, then open a pull request with the layout you recommend, CI that checks
> only the extensions a PR touches, and a "Not yet verified" section.

Check the PR against swampworks: one `swamp repo init` per extension, a CI selection step,
and an honest list of what the PR's own CI run is the first test of.

---
layout: section
routeAlias: workflows-section
---

<div class="phase-badge">Phase 3 · Automate what you repeat</div>

# Workflows

<!--
The agent's one prompt in phase 2 also produced a workflow, terminal-image-setup. This section
shows how that part works.
-->

---
hideInToc: true
---

# Phase 3: automate what you repeat

Think about the tasks you do more than twice: checking certificates, rotating keys, setting up a
laptop, cutting a release.

Then ask for the outcome:

```text
Make a swamp workflow that checks every domain's TLS certificate each
morning and opens a ticket for any that expire within 30 days.
```

A **workflow** chains the methods from phase 2: each step reads the previous step's data,
`dependsOn` stops the run on a failure, and a `verify` step proves the result. Run it with
`swamp workflow run`, or unattended on a schedule or a webhook with `swamp serve`.

---
hideInToc: true
routeAlias: workflows
---

# Workflow: chaining methods into one job

- **Workflow:** a YAML file in `workflows/` that lists steps. Each step runs one method on a behavior.
- **Inputs:** options you pass when running it (`version`, `binDir`, `addToPath`, `force`).
- **dependsOn:** a step runs only after the step it depends on succeeds.
- **`data.latest(...)`:** a step reads the data the previous step just saved. Nothing is hard-coded.

`terminal-image-setup` runs four methods on the `terminal-image-viewer` behavior:

| Step | Method | Reads | Saves |
| --- | --- | --- | --- |
| `platform` | `platform` | (nothing) | `hostPlatform`: OS, CPU type, bin directory |
| `resolve` | `check` | `hostPlatform` | `release`: download URL and SHA-256 |
| `install` | `install` | `release` | `installation`: installed path |
| `verify` | `verify` | `installation` | `verification`: version and test-image render |

---
hideInToc: true
---

# How does `install` know which file to download?

```mermaid {scale: 0.7}
flowchart LR
    P["<code>platform</code><br/><i>detect OS + CPU</i>"]
    R["<code>resolve</code> (<code>check</code>)<br/><i>pick viu release file</i>"]
    I["<code>install</code><br/><i>download, check SHA-256,<br/>put on PATH</i>"]
    V["<code>verify</code><br/><i>render a test image</i>"]

    P -->|"hostPlatform<br/>.os, .arch"| R
    R -->|"release<br/>.downloadUrl, .checksum"| I
    I -->|"installation<br/>.path"| V
```

Nobody told `install` the URL. `install` reads what `resolve` saved:

```yaml
downloadUrl: ${{ data.latest("terminal-image-viewer", "release").attributes.platform.downloadUrl }}
checksum:    ${{ data.latest("terminal-image-viewer", "release").attributes.checksum }}
```

No OS name, no URL, no version is written into the workflow. Every value is produced by a step.

---
hideInToc: true
---

# CEL: the expressions in workflow YAML

```yaml
checksum: ${{ data.latest("terminal-image-viewer", "release").attributes.checksum }}
```

Inside the double braces is a **CEL** expression (Common Expression Language), evaluated when the step runs.

| Piece of the expression | What the piece reads |
| --- | --- |
| `data.latest(…, "release")` | The newest saved `release` data |
| `.attributes.checksum` | One field inside that data |
| `inputs.version` | A workflow input: `--input version=1.6.1` |

CEL can compare and combine values, but can't run commands, read files or loop: no hidden scripts.

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via `CLAUDE.md` rules 3 and 4:** wire steps together with CEL, reuse data instead of fetching it again, and prefer `data.latest(...)`.

---
hideInToc: true
routeAlias: missing-data
class: compact-table
---

# What if `data.latest(...)` finds no data?

A step prints the size `swamp-image` saved **last time**. On the first run ever, what happens?

```yaml
run: 'echo last size: ${{ data.latest("swamp-image", "report").attributes.sizeBytes }}'
```

<v-click>

The step fails. `data.latest(...)` returns `null`, and `null` has no `.attributes`:

```text
No such key: attributes
data.latest("swamp-image", "report") found no data record — check the model and data names, …
```

If data may not exist yet: `data.latest(…).?attributes.?sizeBytes.orValue(0)`

</v-click>

<v-click>

| What the step reads | Plain `.` | `.?` with `.orValue(0)` |
| --- | --- | --- |
| First run, no data yet | Run fails | `last size: 0` |
| Data exists | `last size: 3207` | `last size: 3207` |
| Typo: `"swamp-imgae"` | Run fails, names the typo | **`last size: 0`, run is green** |

**Rule:** use `.?` only when missing data is normal. Everywhere else, let the plain `.` fail.

</v-click>

<!--
Misconception: the safe-looking form is always the better form. A default hides a misspelled
behavior or field name, and `swamp workflow validate` passes the typo too.

Tested 2026-12-15 with swamp 20261214.174607.0: a command/shell step reading the last report, then
a step running swamp-image check. Plain failed on the first run; the default printed 0, then 3207
on the next run. "swamp-imgae" with the default printed 0 and the workflow succeeded, and so did a
misspelled field (sizeByte). The error text is cut short: the rest is "or use .?attributes if the
record may not exist yet."

Source: design/enablers/expressions.md, "Null-safe Optional Access": use .? for "a prior cycle's
output on the first cycle of a rework loop", and plain . "when the data must exist and a missing
result is a bug that should fail loudly". Same shape as "Can a method succeed and still be wrong?"
-->

---
hideInToc: true
routeAlias: assert-steps
---

# The steps exited 0. Did they get the answer right?

An **assert** step checks the saved data, not just the exit code. Two `command/shell` behaviors,
`host-facts` (`uname -a`) and `host-kernel` (`uname -r`), then:

```yaml
      - name: same-kernel
        dependsOn:
          - step: facts
            condition: { type: succeeded }
          - step: kernel
            condition: { type: succeeded }
        task:
          type: assert
          expr: >-
            data.latest("host-facts", "result").attributes.stdout.contains(
              data.latest("host-kernel", "result").attributes.stdout.trim())
          message: uname -a and uname -r disagree about the kernel
```

```text
 system │ Assertions: 1 passed
 system │ Completed workflow facts-check succeeded in 85ms
```

`expr` is CEL. A failed assert fails the workflow, unless the step has `allowFailure: true` or
its `severity` (default `high`) is below `swamp workflow run --fail-on <severity>`.

<!--
Jamie Stormbreaker's definition: "A workflow is a YAML DAG of behavior steps with asserts." His
three-step workflow with a cross-behavior assert ran in "about 100 milliseconds"; this one ran in
85 ms on swamp 20261022. Use a YAML block scalar (>-) when the CEL has double quotes inside.
-->

---
hideInToc: true
class: compact-table
---

# Your first workflow edit: what will swamp reject?

`swamp workflow create facts-check` writes a placeholder: one step running `example-behavior`'s
`run` method. Edit it the way you'd guess, and:

| You write | Swamp wants | What tells you |
| --- | --- | --- |
| `dependsOn: [facts]` | `- step: facts` with `condition: { type: succeeded }` | `workflow run`: a Replace/With fix. `workflow validate`: the same, then a zod stack trace |
| `condition:` on an assert | `expr:` | Both: `task.expr: Invalid input: expected string, received undefined` |
| No `message:` on an assert | `message:` | Both, the same way |

Read `swamp workflow run`'s error first. Better, ask your agent: the `swamp` skill's workflow
reference has a working example of every step type.

> The frictions above are filed with the Swamp team, who have been fixing them faster than I can
> write them up.

<div class="text-xs opacity-70 mt-1">

Source: Jamie Stormbreaker, [Setting up Swamp in a C# and Unity shop](https://reset.dev/blog/setting-up-swamp), 23 October 2026; checked on swamp 20261022

</div>

---
hideInToc: true
routeAlias: virtual-models
---

# Does a workflow step need a behavior you created first?

`terminal-image-setup` names `terminal-image-viewer`, a behavior definition saved with `swamp behavior create`.
Could a step run `@training/file-check` without anyone running `swamp behavior create`?

<v-click>

Yes. Name the **behavior type** instead of a definition, and give the definition a name:

```yaml
task:
  type: model_method
  modelType: "@training/file-check"   # instead of modelIdOrName
  modelName: swamp-image-check        # swamp creates this definition
  methodName: check
  globalArgs:
    path: swamp.png
```

Swamp creates a **virtual behavior** at run time, in `.swamp/auto-definitions/`. Virtual behaviors stay
out of `swamp behavior list`, but `swamp behavior get swamp-image-check` shows them.

**Why:** an extension ships a type *and* a workflow using it; teammates skip `swamp behavior create`.

</v-click>

<!--
Misconception: every behavior needs a definition you created and committed. The definition still
exists; swamp writes the definition for you.

`modelIdOrName` and `modelType` can't both appear in one step. Inside a `forEach`, a templated
`modelName` (`checker-${{ self.file }}`) gives one virtual behavior per item.
-->

---
hideInToc: true
routeAlias: run-model
class: compact-table
---

# Can one behavior call another without a workflow?

A `picture-audit` behavior wants `swamp-image`'s report in the middle of its own method.

<v-click>

Yes. Inside a method, `context.runModel()` runs another behavior's method and hands back the result:

```ts
const result = await context.runModel({ definition: "swamp-image", method: "check" });
if (!result.ok) throw new Error(result.error.message);   // a failed call doesn't throw

const { bigEnough } = result.resources[0].attributes;
```

</v-click>

<v-click>

| | Two workflow steps | `context.runModel()` |
| --- | --- | --- |
| The called method fails | The step fails | `ok: false`; the calling method decides |
| `report` records its workflow and step | Yes | **No**, both are blank |
| On a remote worker | Runs | Refused |

`runModel` also stops at 10 calls deep and 100 calls per run, and refuses cycles.

**Rule:** use workflow steps by default. Use `runModel` when a method needs the answer halfway through.

</v-click>

<!--
Misconception: workflows are the only way to combine behaviors. The trap is the ok check: leave out
the `if`, and the calling method succeeds even though the called method threw.

The saved report belongs to swamp-image, the behavior that was called, not to the caller. The name
keeps "model": runModel is an extension API name (design/primitives/behaviors.md).

Tested 2026-12-15 with swamp 20261214.174607.0, using a @training/image-audit type whose audit
method calls swamp-image check. Blank provenance: run from a workflow, `swamp data query` showed
workflowName and stepName on the caller's data and empty strings on swamp-image's report. Limits:
call 101 and the 11th nested level each returned ok: false, as did a method calling itself
("Cycle detected"). On a worker: "context.runModel() is not available in remote execution — move the
runModel call to a local orchestrator behavior or workflow."

Nested workflows have a depth limit and refuse cycles too.
The manual's "How Swamp Works" names runModel as the way to act on a result mid-method.
-->

---
hideInToc: true
routeAlias: stale-data
---

# Is every CEL expression evaluated when the step runs?

Step `src` checks a file and saves a report. Step `dst` runs next, as a **virtual behavior**:

```yaml
modelType: "@training/file-check"
modelName: dst-check
globalArgs:
  path: ${{ data.latest("src-check", "report").attributes.path }}
```

Last run, `src` saved `other.png`. This run, `src` saves `swamp.png`. Which file does `dst` check?

<v-click>

| `dst` is… | `dst` checks |
| --- | --- |
| A virtual behavior (`modelType`) | **`other.png`**: last run's value, and the run is green |
| A definition you created (`modelIdOrName`) | `swamp.png`: this run's value |

A virtual behavior's settings are resolved **once, when the workflow starts**. A `vault.get(...)`
setting is still read fresh at each run. **Rule:** to read an earlier step's data, create the behavior definition.

</v-click>

<!--
Most people say swamp.png, because the CEL slide said expressions are evaluated when the step
runs. That's true for definitions you created, and for vault refs everywhere. A data ref in a
virtual behavior's globalArgs is frozen at workflow start: the auto-definition YAML holds the
literal value. With no earlier data at all, the workflow fails before src runs
("No such key: attributes").

Tested with swamp 20261009.215038.0. Same failure shape as "Can a method succeed and still be
wrong?": a green run is not a correct run.
-->

---
hideInToc: true
routeAlias: one-at-a-time
class: compact-table
---

# Two steps have no `dependsOn`. Do they run at the same time?

Each step calls `nap`, a method that takes 3 seconds. Guess how long each workflow takes:

| Workflow | Step `a` runs | Step `b` runs |
| --- | --- | --- |
| `samelock` | `one` → `nap` | `one` → `nap` |
| `twolock` | `one` → `nap` | `two` → `nap` |

<v-click>

```text
Completed workflow samelock succeeded in 6.2s
Completed workflow twolock succeeded in 3.1s
```

**A behavior runs one method at a time.** Swamp locks the behavior definition while a method runs, so
the second step on `one` waits for the first. Steps on different definitions run together.

</v-click>

<v-click>

| You want | Do this |
| --- | --- |
| A few things at once | One behavior definition per thing |
| Many things at once | One method that handles the whole list itself |

</v-click>

<!--
Misconception: steps without dependsOn always run in parallel. They start together, but steps on the
same definition queue for its lock.

Tested 2026-12-16 with swamp 20261214.174607.0: a @training/slow type whose nap method waits 3
seconds, with definitions `one` and `two`. Methods marked `kind: "read"` were not tested.

The swamp manual's "Reuse a Behavior with the Factory Pattern" says one definition called with
different instanceName inputs avoids this wait. It didn't in our test: the manual's setup, with
`name: ${{ inputs.instanceName }}`, also took 6.2 s.

The second table is CLAUDE.md rule 6, "Prefer fan-out methods over loops": a single method "acquires
the lock once and produces all outputs in one execution".
-->

---
hideInToc: true
---

# The payoff: run the whole thing

```bash
swamp workflow run terminal-image-setup
```

```text
✔ platform   darwin/arm64, binDir=~/.local/bin
✔ resolve    viu 1.6.1 → viu-aarch64-apple-darwin  (sha256 9f3c…a21e)
✔ install    ~/.local/bin/viu
✔ verify     viu 1.6.1, test image rendered
```

Then the thing you actually asked for, back at the start, with the tool the agent chose:

```bash
viu swamp.png
```

One requirement, *“make this terminal display a picture”*, is now **one command**, on three
operating systems, with a record of how it got there.

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told Claude Code, via `settings.local.json`:** `swamp workflow run` isn't on the allowlist, so Claude Code asks you before running the workflow. The agent writes automation freely; running automation needs your OK.

---
hideInToc: true
---

# Look at what happened

The run left evidence behind. Ask swamp about it:

```bash
swamp data list terminal-image-viewer             # what data got produced
swamp workflow get terminal-image-setup           # what the workflow does
swamp behavior get terminal-image-viewer --json   # what settings I saved
swamp behavior search --json                      # which behaviors exist
swamp audit                                       # every command the agent ran
```

Or read the code itself:

```text
extensions/models/github_release_binary_install.ts              yours
.swamp/pulled-extensions/@svendowideit/github-release-install/  community
workflows/workflow-terminal-image-setup.yaml                    workflow
```

**`terminal-image-setup` works. Now find out whether the workflow only works once.**

---
layout: section
---

<div class="phase-badge">Phase 3 · Automate what you repeat</div>

# Breaking the Workflow

<!--
This is the part that separates a demo from an automation. Do these live.

Every slide in this section asks a question before showing the result. Get a guess from the room
before each click: a wrong guess is what makes the answer stick.
-->

---
hideInToc: true
routeAlias: delete-binary
---

# Break the workflow: delete the viu binary

```bash
rm "$(command -v viu)"   # delete the binary the workflow installed
viu swamp.png
# command not found
```

To fix the machine, do you need to remember which steps the workflow ran, and redo only the
missing one?

<v-click>

No. Re-run the same command you ran before. No flags, no edits:

```bash
swamp workflow run terminal-image-setup
viu swamp.png
# the picture is back
```

**What that proves:** the workflow is the source of truth, not the state of the machine.
Nothing you did by hand had to be remembered or redone.

And when nothing is broken, re-running is cheap: `install` skips the download whenever the
installed file already matches its checksum.

</v-click>

---
hideInToc: true
routeAlias: change-machine
---

# Break the workflow: change the machine

Which of these changes means someone has to edit `terminal-image-setup`?

<v-click>

| Run the workflow... | What happens | Why |
| --- | --- | --- |
| On a different OS | Correct binary installs | `platform` detects the OS again |
| On arm64 instead of x86_64 | Correct binary installs | `resolve` reads `hostPlatform` |
| Twice in a row | Second run is near-instant | `install` sees a matching checksum |
| On a machine without `uname` | Correct binary installs | `platform` doesn't need `uname` |

The workflow never names an operating system, a CPU, a URL or a path.
Every one of those is **data a step produced**, not a constant someone typed.

</v-click>

<!--
The answer is none of them. People usually pick Windows, or the machine without `uname`.
-->

---
hideInToc: true
routeAlias: impossible-version
---

# Break the workflow: ask for a viu version that doesn't exist

```bash
swamp workflow run terminal-image-setup --input version=0.0.0
```

viu 0.0.0 was never released. Does swamp fall back to the latest version?

<v-click>

```text
✔ platform   darwin/arm64
✘ resolve    no release asset matches viu 0.0.0
– install    skipped (dependsOn: resolve)
– verify     skipped (dependsOn: resolve)
```

The run **stopped**. Swamp did not download a different file, guess a version, or leave a
half-installed binary on PATH.

`dependsOn` is a gate, not a suggestion. A step that can't trust its input doesn't run.

</v-click>

---
hideInToc: true
routeAlias: broken-binary
---

# Break the workflow: a broken binary that installs fine

Imagine the `install` step succeeds and the viu binary is **broken**: wrong architecture, truncated
download, missing shared library.

Every step before `install` passed, and `install` copied the file into place. Is viu installed?

<v-click>

Without `verify`, the run is green and the automation is wrong. You find out later, from a human.

```text
✔ install    ~/.local/bin/viu
✘ verify     viu exited 126: cannot execute binary file
```

`verify` is the step that turns **“the install ran”** into **“viu works.”**
`verify` is also the step people skip first, because every run looks fine without a `verify` step.

</v-click>

<!--
Most people say yes. A green run feels like proof. The misconception to break here: a step
that completed is not a step that worked.
-->

---
layout: section
---

<div class="phase-badge">Phase 3 · Automate what you repeat</div>

# Automation That Lasts

---
hideInToc: true
---

# Why `terminal-image-setup` kept working

| Threat | What handled the threat |
| --- | --- |
| Binary deleted or machine rebuilt | The workflow is re-runnable, start to finish |
| Wrong file for this machine | `platform` detects, `resolve` chooses |
| Corrupted or tampered download | SHA-256 checksum compared before install |
| Installed but not working | `verify` renders a real test image |
| Half-finished run | `dependsOn` stops the chain at the first failure |
| “Worked on my machine” | Versioned **data** records every run's inputs and outputs |

Your agent didn't invent any of these safeguards on the fly.
They come from the **structure** swamp gave the agent's code.

---
hideInToc: true
---

# The shape to reuse

Every durable automation you build in swamp has the same four beats:

1. **Detect** what you're actually on. Don't assume.
2. **Resolve** the right artifact from that detection. Don't hard-code.
3. **Act**, guarded by a check you can't fake: checksum, signature, version.
4. **Verify** the outcome the way a user would experience it.

Chain them with `dependsOn` so a failure anywhere stops everything after it.

**Your agent writes the code for these four steps. Swamp is what makes the four steps a thing that
still works next month.**

---
hideInToc: true
routeAlias: resume-from
class: compact-table
---

# The last step failed. Do you start from the top?

`nightly` downloads, converts, then publishes. `publish` fails, and you fix the cause:

```text
done convert in 22ms
failed publish in 28ms
To retry failed steps:  swamp workflow resume nightly --run 3f1076b5-…
```

<v-click>

No. Resume the failed run, and the finished steps stay finished:

| Command | Steps that run |
| --- | --- |
| `swamp workflow resume nightly --run <id>` | `publish`: the failed step |
| `swamp workflow resume nightly --from convert` | `convert`, then `publish` |
| `swamp workflow run nightly` | All three, as a new run |

Use `--from` when an earlier step finished but saved the wrong answer.

</v-click>

<v-click>

To let a **new** run skip finished work, give a step a `guard`. A true guard skips the step.

</v-click>

<!--
Misconception: a failed workflow has to start again from the top.

Tested 2026-12-16 with swamp 20261214.174607.0. The log lines are trimmed. Resuming prints a note that
ephemeral data from before the resume is gone: use the workflow or infinite lifetime for data a
resumed step needs.

The guard tested: `guard: ${{ data.latest("guard-probe", "report") }}`, true once any report exists.
Trap: "any report exists" stays true, so the step never runs again. To re-run
when something changes, compare a value instead, such as a checksum. Second run of the guarded step:
"skipped check (guarded)".

`--from` without `--run` picks the latest failed run. Payoff at 3 a.m.: under swamp serve the same
command takes --server.
-->

---
hideInToc: true
routeAlias: doctor
class: compact-table
---

# Something is broken. Where do you look first?

```bash
swamp doctor workflows     # exit code 1 if a workflow file is broken
```

| Command | Checks |
| --- | --- |
| `swamp doctor install` | The swamp binary: owner, permissions, auto-update |
| `swamp doctor audit` | The hook that feeds `swamp audit` |
| `swamp doctor extensions`, `workflows` | Every file loads |
| `swamp doctor datastores`, `vaults` | Saved data is readable; sensitive outputs have a vault |
| `swamp doctor secrets` | Plain-text values in settings marked sensitive |

One definition has `githubToken: ghp_abc123` and `note: ghp_unmarked`. What does
`swamp doctor secrets` report?

<v-click>

**Only `githubToken`.** The behavior type marks `githubToken` sensitive, and nothing marks `note`.
A clean result means no *marked* setting leaks. Marking settings is still your job.

</v-click>

<!--
Misconception: a secrets scan looks for things shaped like secrets. `swamp doctor secrets` compares the
definitions with each type's sensitive marks; it doesn't search for token patterns. Use a git secret
scanner for those.

Tested 2026-12-16 with swamp 20261214.174607.0. Swamp refuses a literal in a marked setting at create
time, so the test edited the YAML by hand. That run was refused too, and the error points to
`swamp doctor secrets`. Exit code 1 was checked for `workflows`,
`extensions` and `secrets`; the others only passed, with nothing broken for them to find.

Good CI steps: doctor workflows, extensions and secrets. See also "What happens if you paste the token
into the setting?"
-->

---
hideInToc: true
routeAlias: write-report
---

# `check` saves numbers. Who writes the sentence?

A **report** is an extension that runs after a method and turns saved data into text:

```ts
// extensions/reports/size_verdict.ts
export const report = {
  name: "@training/size-verdict",
  description: "Say whether the picture is usable",
  scope: "method" as const,
  async execute({ modelType, modelId, dataHandles, dataRepository }) {
    const { name, version } = dataHandles.find((h) => h.name === "report");
    const bytes = await dataRepository.getContent(modelType, modelId, name, version);
    const { path, sizeBytes, bigEnough } = JSON.parse(new TextDecoder().decode(bytes));
    return {
      markdown: `**${path}** is ${sizeBytes} bytes: ${bigEnough ? "usable" : "too small"}`,
      json: { usable: bigEnough },
    };
  },
};
```

`markdown` is for people. `json` is for scripts and agents. Swamp saves both.

<!--
Two things share a name here: "report" in dataHandles.find is the data that `check` saves. The swamp
report is the extension in this file.

Why not put the sentence in the method? The method gathers facts; a report explains facts. One report can
serve many behaviors, and you can change the wording without touching the method.

`scope: "workflow"` runs once, after all the steps, with every step's status: useful for a run summary.

A method can fail before saving data, and the report still runs. This version would then crash, because
`find` returns undefined. The tested version checks first:
  if (!handle) return { markdown: `No report saved: ${context.executionStatus}`, json: { usable: null } };
-->

---
hideInToc: true
routeAlias: report-crash
class: compact-table
---

# If a report crashes, does the run fail?

Turn the report on in the definition of `swamp-image`:

```yaml
reports:
  require: ["@training/size-verdict"]
```

```text
── Report: @training/size-verdict ──────────────────────────
swamp.png is 3207 bytes: usable
```

Now the report has a bug and throws an error. `check` itself works. Guess for each:

<v-click>

| You run | What swamp says | Exit |
| --- | --- | --- |
| `check` directly | `Failed check on swamp-image` | 1 |
| A workflow with a `check` step | `Warning Report … failed`, then `succeeded` | 0 |

Either way, `check` ran and its data is saved. So **don't put a safety check in a report**: a
workflow carries on. Use an `assert` step, which stops the workflow.

</v-click>

<!--
Misconception: a required report is a gate. `require` means "run this report", not "stop if this report
fails".

Tested 2026-12-16 with swamp 20261214.174607.0, with a report that only throws. After the direct run
failed, a new version of the data was there. In the workflow, the step after `check` ran too. A report
that runs fine but says "too small" doesn't fail either run.

A name in `require` that doesn't exist also makes the direct run exit 1: "Required report not found".

Read a saved report again: swamp report get @training/size-verdict --behavior swamp-image
Add --json for the `json` half. `--skip-reports` skips all reports for one run.
-->

---
hideInToc: true
routeAlias: workflow-size
---

# How big should a workflow be?

A question from the swamp Discord. A housekeeping workflow that:

- syncs the local worktree with `main`, and deletes stale worktrees and branches
- checks CI for errors, and files issues when needed
- writes a report, and starts agents to fix what the report found

One big workflow? Or one workflow per job, plus a wrapper workflow that calls the others?

<v-click>

> Start with the workflow you need, then refactor as you need to. — keeb, swamp team

- **Split when a part earns a separate run:** a wrapper step with `type: workflow` calls the part.
- **Need a one-off change?** Don't edit the workflow. The agent strings the same behavior methods
  into a one-off workflow, on the spot. Even a cheap model like Haiku can do that.

</v-click>

<!--
Misconception: workflow boundaries have to be designed up front, like a module layout. The
methods are the reusable unit; a workflow is one arrangement of them, and cheap to change.

keeb, in full: "you give it a bunch of behaviors/actions it can do to accomplish your task, and
it makes a JIT workflow to accomplish it ... it requires basically minimal intelligence (aka
haiku, aka extremely cheap models) to do that."

A wrapper calling a part appears later: web-fleet calls web-node once per host, in "Bringing Your
Config Management". The cheap-model point returns in "Does every task need your most expensive
model?"
-->

---
hideInToc: true
routeAlias: workflow-guidance
---

# How does an agent know when to use your workflow?

Write that down in the workflow file, under `guidance`:

```yaml
name: publish-picture
guidance:
  description: Use when someone asks to publish, update or replace the website picture.
  body: |
    - Ask for a change ticket, in the form CHG-1234, and pass it as `ticket`.
    - Never run this workflow without a ticket.
```

`swamp workflow search` shows agents the description. `swamp workflow get` shows the body.

Someone runs `swamp workflow run publish-picture` with no ticket. What happens?

<v-click>

**The picture is published.** Guidance is advice for the agent, and swamp doesn't enforce advice. Put the
rule in `inputs`, and swamp refuses the run:

```yaml
inputs:
  properties: { ticket: { type: string, pattern: '^CHG-[0-9]{4}$' } }
  required: [ticket]
```

</v-click>

<!--
Misconception: a rule written in the workflow file is a rule swamp enforces.

Tested 2026-12-16 with swamp 20261214.174607.0; the publish step was only an `echo`. Without `required`,
the workflow succeeded with no ticket. With the `inputs` above: "ticket is required", and for
`--input ticket=none`, "ticket must match the pattern ^CHG-[0-9]{4}$". The pattern checks the form
only; whether the ticket exists needs a step that looks the ticket up. Whether an agent follows the
guidance was not tested.

Use guidance for what a schema can't say: when the workflow fits, what to ask the person first, what to
report afterward. Say when to use the workflow, not what the workflow is. The description is one line,
at most 1,024 characters (aim for 250); the body is markdown, at most 32 KiB. Expressions in guidance are
never evaluated. Older swamp releases reject a file with `guidance:`, so upgrade everyone first.

Chat apps that use `swamp serve` over MCP are told to look for guidance too (swamp PR #4117,
2026-12-02). See "Did swamp ever take the MCP server back?"
-->

---
hideInToc: true
routeAlias: signals
class: compact-table
---

# Can a workflow stop and ask you a question?

Another question from the swamp Discord. A workflow upgrades Caddy, and the newer Caddy extension
needs settings the old one never had:

> what i desire, is for my workflow to detect what it can from the env, and then ask me
> questions with defaults, which then get filled in ... so i'm proxying that by getting the
> workflow to detect, and print out the swamp commands i need to meatproxy to answer the q's
> — SvenDowideit

Does a workflow have to run start to finish, or print commands for you to run by hand?

<v-click>

Neither. A **`wait_for_signal`** step pauses the run until someone sends a typed JSON answer.
Later steps read the answer and branch on the answer.

| Step type | Pauses for | Later steps get |
| --- | --- | --- |
| `manual_approval` | A yes or a no | Approved or rejected |
| `wait_for_signal` | A JSON object that matches a schema | The whole object, as `steps.<name>.outputs.payload` |

Approve and continue in one command: `swamp workflow approve <workflow> <step> --resume`.

</v-click>

<!--
Misconception: a workflow is either fully automatic or it stops with a yes/no approval, so any
question needing a real value means splitting the workflow and running the second half by hand.
Sven's workaround (print the commands, then run them) is exactly that split.

approve --resume: Seth, Swamp Weekly, week ending 2026-11-20 (2:14): "it used to be that you needed to first make an approve call
and then a resume call. That could lead to some forgotten workflows. Hey, why didn't this
finish? Well, because you didn't call resume." Before --resume, an approve without a resume
left the run stuck. The run resumes only once the approval leaves
every gate decided; the exit code is then the resume's (swamp workflow approve --help,
20261123). The weekly's slide adds that history names who approved, by username.

The next four slides use A plot 1: upgrading viu, the binary terminal-image-setup installed. The
payoff is "Where does the default answer come from?": detect first, ask second, and the
detected value is the default.
-->

---
hideInToc: true
---

# A step that waits for a typed answer

`viu-upgrade` detects the bin directory, then asks before installing viu 1.6.1:

```yaml {all|5-7|8-14|15-18}
- name: platform                 # detect: saves hostPlatform, with binDir
  ...
- name: ask
  dependsOn: [{ step: platform, condition: { type: succeeded } }]
  task:
    type: wait_for_signal
    timeout: 3600                # seconds the question stays open
    key: viu-upgrade             # answer by name, not by wait ID
    schema:
      type: object
      additionalProperties: false
      required: [upgrade]
      properties:
        upgrade: { type: boolean, description: "Install viu 1.6.1 over 1.5.0?" }
        binDir:  { type: string,  description: "Leave out to keep the detected directory" }
- name: install
  dependsOn: [{ step: ask, condition: { type: succeeded } }]
  guard: ${{ !steps.ask.outputs.payload.upgrade }}   # a true guard skips the step
```

The `schema` is the question form: which answers exist, which are required, and their types.

---
hideInToc: true
---

# Answer the question from the terminal

`swamp workflow run` stops at the question and prints the commands to answer with:

```text
done detect in 36ms
waiting signal required on step ask until 2026-10-12T17:50:36.264Z
Suspended workflow viu-upgrade — step ask waits for signal 2c08ae31-…
```

```bash
swamp workflow waits      # every open question: step, key, deadline, schema
swamp workflow signal --workflow viu-upgrade --key viu-upgrade \
  --payload '{"upgrade": true}'
swamp workflow resume viu-upgrade
```

```text
step install · installer · execute
installing into /Users/taylor/.local/bin
Completed workflow viu-upgrade succeeded
```

Under `swamp serve` with `autoResume: true`, the signal resumes the run by itself, and the
answer can come from another machine, a chat bot or an agent: `swamp workflow signal --server`.

<!--
Output trimmed from a real run on swamp 20261011.175539.0, with command/shell behaviors standing in
for the viu methods. Without serve, resume is a separate command: the signal is stored beside
the run and takes effect at the next resume.

The answer is stored in plain text (max 16 KiB). Never send a secret as a signal payload: use a
vault.
-->

---
hideInToc: true
---

# Where does the default answer come from?

Sven wants questions *with defaults*. The detected bin directory should be the default.
Add `default: ~/.local/bin` to the `binDir` property?

<v-click>

No: `workflow validate` refuses it, *“a default is never applied to a payload.”* A schema
can't know what `platform` will detect either. The step that *uses* the answer picks the default:

```yaml
binDir: ${{ has(steps.ask.outputs.payload.binDir)
            ? steps.ask.outputs.payload.binDir
            : data.latest("terminal-image-viewer", "hostPlatform").attributes.binDir }}
```

| Payload | `install` |
| --- | --- |
| `{"upgrade": true}` | Installs into the detected `~/.local/bin` |
| `{"upgrade": true, "binDir": "/opt/bin"}` | Installs into `/opt/bin` |
| `{"upgrade": false}` | Skipped (guarded); the run still succeeds |

</v-click>

<!--
Most people expect a JSON Schema default to work. Swamp refuses the keyword on purpose: the
payload is stored exactly as sent, so a default would be a promise nothing keeps.

This is the shape Sven asked for: detect what you can, ask only for what detection can't know,
and leaving an answer out means "use what you detected". The shape is the same four beats as
"The shape to reuse", with a question between Resolve and Act.
-->

---
hideInToc: true
---

# Break the wait: a wrong answer, and no answer

Send `{"upgrade": "yes"}`. Or send nothing, and let the hour pass. What happens to the run?

<v-click>

| You send | What happens |
| --- | --- |
| `{"upgrade": "yes"}` | Refused: `upgrade must be a boolean`. The question stays open |
| `{"upgrade": true, "colour": "red"}` | Refused: `colour is not a valid property`. The question stays open |
| Nothing, past the deadline | `resume` fails `ask` with `wait_timeout` |

A timeout is a failure, so give it a path: a `condition: { type: failed }` step runs instead.

```yaml
- name: no-answer
  dependsOn: [{ step: ask, condition: { type: failed } }]
```

`allowFailure: true` on `ask` keeps the run green when nobody answers.

</v-click>

<!--
Same lesson as "ask for a viu version that doesn't exist": a step that can't trust its input
doesn't run. A wrong answer never reaches install; it's refused at the door and the person can
send again.
-->

---
hideInToc: true
class: compact-table
---

# What building the workflow taught you

| While building the workflow, you | You learned |
| --- | --- |
| Installed swamp, ran `repo init` | Repos, auth, `CLAUDE.md` rules, skills, allowlist, audit |
| Asked for an outcome in plain English | Agent-driven authoring, search-before-build |
| Reused `@svendowideit/github-release-install` | Extensions and the registry |
| Added three methods in your own repo | Local extensions, extending a behavior type |
| Saved viu's settings as `terminal-image-viewer` | Behavior types vs. behavior definitions |
| Ran `platform` on its own | Methods and versioned data |
| Ran `terminal-image-setup` | Workflows, `dependsOn`, `data.latest(...)` |
| Made `viu-upgrade` ask before installing | Signals, `guard`, defaults with `has()` |

---
hideInToc: true
---

# What breaking the workflow taught you

| While breaking the workflow, you | You learned |
| --- | --- |
| Deleted the binary and re-ran | Idempotency |
| Ran the workflow on another OS or CPU | Detection over hard-coding |
| Asked for version `0.0.0` | Gates and failure semantics |
| Installed a broken binary | Verification vs. completion |

One picture in a terminal taught you most of swamp.

---
layout: section
---

<div class="phase-badge">Phase 3 · Automate what you repeat</div>

# Running Swamp as a Server

<!--
Everything so far started with a person typing a command. swamp serve removes the person:
workflows run on a clock, on a webhook, or when another program asks.
-->

---
hideInToc: true
routeAlias: three-am
---

# Who types the command at 3 a.m.?

Every workflow so far ran because **you** typed `swamp workflow run`. Real automation often has
no person at the keyboard:

- Check every five minutes that `swamp.png` is still there
- Re-run `terminal-image-setup` whenever someone pushes to the GitHub repo
- Let a dashboard or a chat bot start a workflow with a button

`swamp serve` starts a long-running swamp process that runs workflows for you, with no one at the
keyboard.

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via the `swamp` skill:** ask the agent to *“run image-check every five minutes”* and the skill tells the agent to add `trigger.schedule` to the workflow, and that `swamp serve` must be running for the schedule to fire.

---
hideInToc: true
---

# Three ways to trigger a workflow

`swamp serve` starts workflows in response to three kinds of trigger:

| Trigger | Who starts the workflow | Set up with |
| --- | --- | --- |
| **Schedule** | A clock | `trigger.schedule` in the workflow YAML |
| **Webhook** | Another service, such as GitHub, sending an HTTP request | `--webhook` flag on `swamp serve`, or a file in `webhook-routes/` |
| **WebSocket API** | Your own program, sending a JSON message | Nothing; always on |

Same workflows, same behaviors, same versioned data. Only the trigger changes.

---
hideInToc: true
---

# The example workflow: `image-check`

A one-step workflow running `check` from `@training/file-check`. Run
`swamp workflow create image-check`, then edit the YAML file it creates under `workflows/`:

```yaml
name: image-check
description: Check that swamp.png is still there
trigger:
  schedule: "*/5 * * * *"      # every five minutes
jobs:
  - name: main
    steps:
      - name: check
        task:
          type: model_method
          modelIdOrName: swamp-image
          methodName: check
```

`trigger.schedule` uses **cron** syntax: minute, hour, day of month, month, day of week.
Without `swamp serve` running, `trigger` does nothing. `swamp workflow run image-check` still works.

---
hideInToc: true
---

# Start the server

```bash
swamp serve
```

```text
 system │ Registered schedule for workflow "image-check": "*/5 * * * *"
 system │ Scheduled execution service started with 1 schedules
 system │ WebSocket API server listening on "ws://127.0.0.1:9090"
 system │ Startup complete — /ready is now serving 200
```

Ask the server what the server is doing:

```bash
curl -s localhost:9090/health
```

```json
{"status":"ok","scheduling":{"schedules":[{"workflowName":"image-check","nextRun":"2026-10-04T23:00:00.000Z", ...}]}}
```

The server is down at 3:00, when `image-check` is due. Does the run happen when the server
comes back?

<v-click>

- Server down at a scheduled time: **that run is skipped**, unless the trigger sets `catchUp`.
- A run already queued when the server stopped does run on the next start.
- A run still going when the next one is due: the next one is skipped.
- Edit or add a schedule while the server runs: no restart needed.

</v-click>

<!--
catchUp goes under trigger, next to schedule (swamp PR #3593, 2026-11-03):

  catchUp: { policy: latest, maxDelay: 6h }

Serve then runs the latest missed time once, if that time is at most maxDelay old. It never replays a
backlog. Tested 2026-12-16 on swamp 20261214.174607.0 with two every-minute schedules and serve
stopped for two minutes. Without catchUp, the log said "missed 2 scheduled fire(s) while serve was
down". With catchUp, the same line ended "catching up the one at ..." and one run completed.
`swamp workflow schedule list --server <url>` shows the miss as lastMissed.
-->

---
hideInToc: true
class: compact-table
---

# Does restarting the server fail a run?

`image-check` is halfway through when you upgrade swamp and restart `swamp serve`. Guess first.

<v-click>

**No.** On SIGTERM, `swamp serve` stops taking new work and lets running work finish:

| What | During the restart |
| --- | --- |
| A run already going | **Parks:** no new step starts, the running step finishes (up to `--shutdown-drain-timeout`, 30 s), and the next server continues the run |
| A run queued but not started | Runs once on the next start |
| A new webhook or run request | `503` with `Retry-After: 5` until the new server is ready |
| `swamp … --server` and workers | Retry on their own: the CLI for 30 s, a worker for 5 min |

The last three rows are new in swamp 20261110 (**rolling restart**). Before, requests sent during
a restart failed, and a queued run could run twice. Parking is new the week of November 20.

</v-click>

<!--
Misconception: restarting serve kills whatever is running, so you schedule upgrades for when
nothing is due. The drain has existed since 2026-09-28 (PR #2679, swamp-club#2484). Rolling
restart shipped 2026-11-10 (PR #3706, swamp-club#4566): before it, requests during a restart failed
and an overlapping restart could run the old process's queued runs twice.

Details: /ready returns 503 shutting_down; / and /health stay 200 and report draining, so a
liveness probe never ends a drain. The listener stays open until runs drain plus
--shutdown-listener-grace (1 s), so a client streaming a draining run keeps its events. Queued
webhook and cron runs record which serve process queued them, so an overlapping restart doesn't run
them twice. Aborted API runs end interrupted("server_shutdown"); webhook and cron runs end
cancelled. A scheduled time that passes while serve is down is skipped, unless the workflow sets
`trigger.catchUp` (see "Start the server").

On Linux, --reuse-port lets the new server start beside the old one on the same port, so the
port is never closed (the new one opens the port only once startup completes).

PR's live check: a single serve restart under --server load, 0 CLI failures vs 5 on the release
before; --reuse-port overlap, 63/63 webhooks vs 12 failures.

Parking: Seth, Swamp Weekly, week ending 2026-11-20 (0:07): "before, if you restarted mid-deploy, that deploy or run could get
stopped in the middle of a step and you'd have to do manual recovery ... Now, with a planned
restart, any workflow runs will park ... the restart will wait until the run gets to a step
boundary. And then on the restart, things pick up automatically." Per the swamp skill on
20261123: parking needs a filesystem or v3 datastore; the run is recorded interrupted with
reason server_restart and parked: true, and continues under the same run id with nothing re-run,
unless the workflow sets autoContinue: false. Only a step still running when the drain timeout
ends is cut off; that run continues by itself only if every cut-off step has a guard.

Tested live 2026-11-10 with swamp 20261110.125620.0 on macOS: a webhook started a 10 s run, then
SIGTERM 2 s in. Log: "Shutting down, draining in-flight runs for up to 30s...". A delivery during
the drain got `HTTP/1.1 503`, `retry-after: 5`, {"error":"Server is shutting down, try again later"};
/ready answered 503 {"status":"shutting_down"}; /health answered 200 {"status":"draining"}. The
in-flight run completed (succeeded) and serve exited 8 s after SIGTERM. With serve down,
`swamp workflow run slow-check --server ws://127.0.0.1:9191` waited; serve started 5 s later and
the CLI exited 0 after 17 s. Not tested: --reuse-port (Linux only) and a queued run surviving a
restart.
-->

---
hideInToc: true
routeAlias: data-gc
---

# How many versions of `report` does swamp keep?

`image-check` has run every five minutes for 30 days. The `report` resource declares
`garbageCollection: 10`. Guess first.

<v-click>

**8,640**, not 10. `garbageCollection: 10` marks every version past the last 10 for deletion.
Nothing deletes those versions until `swamp data gc` runs. Each run's method-summary report piles up
the same way.

```bash
swamp data gc --dry-run   # what gc would delete, and how many bytes
swamp data gc --force     # delete those versions without a prompt
```

bmonty's software factory ran under `swamp serve` for weeks without gc: one queue record
had 5,568 versions against a limit of 20, and gc found 7.4 GB to reclaim. Every method slowed down
as versions piled up. Ticks went from 1 s to over 60 s, the lock timeout, and 60% of ticks failed.

</v-click>

<!--
Misconception: garbageCollection: N is enforced on every write, like a ring buffer. It's a policy
that only `swamp data gc` applies.

Story (2026-11, shared by bmonty in the swamp Discord): a PR card stopped moving in their factory. The PR merged,
but every tick after the merge failed: the step that decides what to do with the card couldn't
get the pipeline lock within 60 s, because swamp serve's own ticks held it. The extension declared
"keep 20 versions" for queue records; queue-code-review had 5,568 versions and the automatic
method-summary report had 108,000. A gc dry run: 815,716 versions, 7.4 GB. Failures started
Nov 9 and were ~60% of ticks across every stage by Nov 12. Nobody noticed until a card got stuck.

Tested 2026-11-18 with swamp 20261110.125620.0: command/shell declares garbageCollection: 10 on
its result. 13 runs left result at v13 with 13 versions; `swamp data gc --dry-run` reported
"would reclaim 22 excess versions" (result plus the two method-summary reports); after
`swamp data gc --force`, result had 10 versions.

8,640 = 12 runs an hour x 24 x 30.
-->

---
hideInToc: true
---

# Run `swamp data gc` on a schedule

A behavior that runs `swamp data gc`, and a workflow that runs the behavior at 3 a.m.:

```bash
swamp behavior create command/shell data-gc --global-arg run="swamp data gc --force"
```

```yaml
name: nightly-gc
description: Delete data versions past each resource's garbageCollection limit
trigger:
  schedule: "0 3 * * *"        # 3 a.m. every day
jobs:
  - name: main
    steps:
      - name: gc
        task:
          type: model_method
          modelIdOrName: data-gc
          methodName: execute
```

- Keep `swamp data gc` in a workflow of its own. Two `swamp data gc` steps running in parallel
  wait on each other's locks, and one fails.
- `swamp run gc --force` does the same for workflow-run history and method outputs.

<!--
Tested 2026-11-18 with swamp 20261110.125620.0: `swamp workflow run nightly-gc` ran the step
(586 ms) and trimmed tick's result from 13 versions back to 10. `swamp workflow create` writes an
`id:` line at the top of the file; keep the id when you edit the YAML.

The parallel-step lock cycle comes from the swamp skill (behavior/references/concurrency.md):
nested structural commands from parallel steps fail with lock_wait_cycle.

Pick a quiet hour: gc takes the same locks as the scheduled work.
-->

---
hideInToc: true
---

# Trigger from a webhook

Give the server a route, a workflow and a shared secret. Keep the secret in a vault:

```bash
openssl rand -hex 32 | swamp vault put dev-secrets WEBHOOK_SECRET
swamp serve --webhook "/hooks/image:image-check:@vault=dev-secrets:WEBHOOK_SECRET"
```

`@vault=` reads the secret when the server starts, so it never appears in your shell history or
the process list. `@env=WEBHOOK_SECRET` and `@file=/path` work too.

Point a GitHub repo's webhook at the route, with the same secret, and every push runs the
workflow. Other senders have their own schemes: Jira, Linear, Stripe, Slack, or generic.

---
hideInToc: true
---

# Send a signed webhook request

The caller signs the request body with the secret, the same way GitHub signs webhooks:

```bash
body='{"ref":"main"}'
secret=$(swamp vault read-secret dev-secrets WEBHOOK_SECRET --yes)
sig=$(printf '%s' "$body" | openssl dgst -sha256 -hmac "$secret" | awk '{print $2}')
curl -X POST localhost:9090/hooks/image -H "X-Hub-Signature-256: sha256=$sig" -d "$body"
```

| Request | Response |
| --- | --- |
| No signature | `401 {"error":"Missing x-hub-signature-256 header"}` |
| Wrong signature | `401 {"error":"Invalid signature"}` |
| Correct signature | `200 {"status":"queued","workflow":"image-check"}` |

---
hideInToc: true
---

# Who approves a new webhook route?

A teammate wants a second route: `/hooks/github/push` runs `terminal-image-setup` on every push.
With `--webhook`, the route lives in the server's command line. Who has to do what?

<v-click>

Since swamp 20261109, the route can live **in the repo** instead, one YAML file per route:

```yaml
# webhook-routes/github-push.yaml
route: /hooks/github/push
workflow: terminal-image-setup
secret: "@vault=dev-secrets:WEBHOOK_SECRET"
scheme: github
```

The teammate opens a pull request. **Approving the pull request approves the route**: the
workflow, the signature scheme, and which vault key holds the secret. `swamp serve` reads
`webhook-routes/` at startup and on every `swamp serve reload`. Delete the file, reload, and the
route is gone.

</v-click>

<!--
Misconception: adding a webhook route is server admin work, done by whoever can log in to the
host and restart swamp serve. Ask the room who they'd have to ask before revealing.

Source: swamp-club/swamp PR #3693 (swamp-club#4547), design/primitives/serve.md "Route files".
The keys a route file takes are the same as a serve.yaml webhooks[] entry: route, workflow,
secret, scheme, header, prefix, config. The directory is --webhook-routes-dir / webhook-routes-dir,
default webhook-routes.

Tested live 2026-11-10 with swamp 20261110.125620.0: with --webhook-routes-poll 2s, a new route
file went live about 5 s after it landed ("Webhook route added: "/hooks/github/push" →
"slow-check" ("github")", "Applied 1 webhook route change(s) from route files (poll)").
-->

---
hideInToc: true
class: compact-table
---

# What will `swamp serve` refuse in a route file?

A route file arrives through a pull request, so swamp holds route files to stricter rules than
`--webhook`. Guess: which of these files does `swamp serve` load?

| | The route file has | Loaded? |
| --- | --- | --- |
| **1** | `secret: "@env=WEBHOOK_SECRET"` | <span v-click="1">**No.** Only `@vault=<vault>:<key>`; no literal, `@env=` or `@file=` secrets</span> |
| **2** | `route: /admin/run` | <span v-click="2">**No.** Route files must sit under `/hooks/`, using only letters, digits and `-._~`</span> |
| **3** | `route: /hooks/github/push`, in a second file too | <span v-click="3">**No.** Both files are refused, and each error names the other file</span> |
| **4** | `retries: 3` | <span v-click="4">**No.** Unknown keys are refused</span> |

<v-click at="5">

Each file is judged alone: a bad file is refused with an error naming the file and route, and
**serve still starts with every other route**. Run `swamp serve check-config` in CI to catch a
bad file before the merge.

</v-click>

<!--
Misconception: a file in the repo is as powerful as a flag on the server. Route files get the
narrow version: a literal secret would live in git, and @env=/@file= would let a repo change
read host state.

Also refused (not on the slide): an extension scheme such as @someone/telegram pulled from an
untrusted collective (PR #3696), symlinks leaving the directory, anything over 64 KiB, YAML alias
bombs, nesting deeper than 32 levels. The loader never reads extension directories, so pulling an
extension cannot open an endpoint.

Source: src/serve/webhook_route.ts fileRouteProblem, src/serve/webhook_route_files.ts, PR #3693
and #3696 (untrusted collectives). check-config does no vault lookup, so a missing vault key is
only caught by serve itself.

Tested live 2026-11-10 with swamp 20261110.125620.0. Real check-config output (exit 1):
  ✗ Refused webhook route file bad-admin.yaml (route /admin/run): the route is not under /hooks/, which route files require
  ✗ Refused webhook route file bad-env.yaml (route /hooks/env): the secret must be a vault reference (@vault=<vault>:<key>); route files refuse literal, @env= and @file= secrets
  ✗ Refused webhook route file bad-key.yaml (route /hooks/retry): unknown key 'retries'; a route file takes route, workflow, secret, scheme, header, prefix, config
  Result: FAILED (3 webhook route file(s) refused; swamp serve would start without them)
A clash at serve startup: "Refused webhook route file github-push-copy.yaml (route /hooks/github/push):
github-push.yaml also claims this route; each route belongs to one file" (and the mirror error for
github-push.yaml). Serve still started and reached "Startup complete".
-->

---
hideInToc: true
---

# The pull request merged. Is the route live?

The file is on the server's disk, but `swamp serve` read `webhook-routes/` at startup. Guess first.

<v-click>

| You want | Do this |
| --- | --- |
| Apply route files now | `swamp serve reload` (no restart, even with `--webhook` flags) |
| A deploy alone makes the route live | Start with `--webhook-routes-poll 30s`: a change applies once two polls agree |
| Keep the route if a later edit breaks the file | Nothing: reload and poll keep the **last good route** and report the error |
| Take the route down | Delete the file, or remove the vault key |

A route in `serve.yaml` or `--webhook` on the same path wins; the file route is reported as
shadowed. Every response that queues a run carries `X-Swamp-Run-Id`, so the sender can look up
its run in `swamp workflow history`.

</v-click>

<!--
Misconception: a typo in a route file takes the route down. Since swamp-club#4549 a broken edit
keeps the last good route, so a bad merge can't silently stop GitHub deliveries; the reload or
poll reports the refusal, and admin health shows refused, kept and shadowed files under
webhookRouteFiles. Each change writes a webhook.routes.applied audit event naming the trigger
(reload, signal or poll).

Source: PRs #3682 (reload adds the first route, X-Swamp-Run-Id), #3700 (poll, last good route),
#3693 (shadowing), #3695 (vault outage keeps unchanged route files live).

Tested live 2026-11-10 with swamp 20261110.125620.0. Adding a duplicate `secret:` line to
github-push.yaml logged: "Refused webhook route file github-push.yaml: it is not readable YAML ...
its last good route /hooks/github/push keeps serving until the file loads", and a signed delivery
still got 200. The X-Swamp-Run-Id header (7c354fe6-…) was the run id in swamp workflow history
search, status succeeded.
-->

---
hideInToc: true
---

# Trigger from your own program: the WebSocket API

Connect to `ws://127.0.0.1:9090` with any WebSocket client and send one JSON message:

```json
{ "type": "workflow.run", "id": "run-1", "payload": { "workflowIdOrName": "image-check" } }
```

The server streams back one event per line as the workflow runs:

```json
{"type":"event","id":"run-1","event":{"kind":"started","workflowName":"image-check", ...}}
{"type":"event","id":"run-1","event":{"kind":"step_started","jobId":"main","stepId":"check"}}
{"type":"event","id":"run-1","event":{"kind":"step_completed","jobId":"main","stepId":"check", ...}}
{"type":"event","id":"run-1","event":{"kind":"completed","run":{"status":"succeeded", ...}}}
```

Run work with `workflow.run` or `model.method.run`, and stop it with `cancel`. The `id` is yours to
choose; every event for that run carries the same `id`. The API also covers most other swamp commands.

The swamp CLI speaks the same API: `swamp workflow run image-check --server ws://127.0.0.1:9090`.

---
hideInToc: true
---

# The API is a Zod schema

Swamp checks every WebSocket message against a Zod schema, written just like the schemas in
`@training/file-check`:

```ts
const WorkflowRunRequestSchema = z.object({
  type: z.literal("workflow.run"),
  id: z.string().min(1),
  payload: z.object({
    workflowIdOrName: z.string(),
    inputs: z.record(z.string(), z.unknown()).optional(),
  }),
});
```

Reading the schema tells you the whole request format:

- `z.literal("workflow.run")`: the `type` must be exactly that string
- `z.string().min(1)`: the `id` can't be empty
- `inputs` is optional: a map of workflow inputs, the same `--input` values as on the command line

**Knowing Zod lets you read swamp's own code, not just your behaviors.**

---
hideInToc: true
routeAlias: ephemeral-poll
---

# Polling every minute moves 100 MB of JSON. How do you stop the churn?

rcrowley (8 Dec) polls for work rather than exposing webhooks to the Internet. By his agent's
estimate, each tick churns "more than 100MB of JSON to/from S3". Guess first: a bigger machine?

<v-click>

**Don't store what only one run needs.** Mark the step's outputs ephemeral:

```yaml
      - name: check
        task:
          type: behavior
          behaviorType: command/shell
          behaviorName: queue-check
          methodName: execute
          inputs: { run: "..." }
        dataOutputOverrides:
          - { specName: result, lifetime: ephemeral }
          - { specName: log, lifetime: ephemeral }
```

Later steps still read the data (`steps.check.outputs`); nothing lands in the datastore. rcrowley,
next day: *"Night and day difference in how much work the Swamp server's doing."*

</v-click>

<!--
Misconception: every output has to be stored, so a busy poller needs a bigger server or a
cleanup job. Lifetime is per output, and a step can override it.

Source: swamp Discord #discussion, 2026-12-08. rcrowley: "For [waves arms] security reasons I'm
keen to organize my swamp serve around polling for work rather than listening on the Internet for
webhooks... each minute's tick runs a couple of workflows". John: a time-based datastore GC (~7
days), or a private poller in a cloud function that publishes to pub/sub only when there's work.
Adam: "try asking your agent to override all the data specs to be ephemeral/workflow bound, and
then it won't write them to the store at all". Stack72 linked the manual's "Use Ephemeral Data in
Workflows". 2026-12-09, rcrowley: "Ephemeral data works a treat!"

Tested 2026-12-14 on swamp 20261214.174607.0: a two-step workflow with these overrides passed
swamp workflow validate; the second step echoed the first step's stdout; afterwards
`swamp data list queue-check` showed only swamp's two method-summary reports, no result or log.
Ephemeral data lives in a per-run in-memory store capped at 512 MB (SWAMP_EPHEMERAL_BUDGET), and
doesn't survive a suspension: a resumed run starts without it. Other lifetimes: a duration
(Nm/h/d/w/mo/y), job, workflow, infinite.
-->

---
hideInToc: true
routeAlias: serve-safety
---

# Is `swamp serve` safe to put on your network as it is?

You want a teammate's laptop to trigger `image-check`. Can you just open the port?

<v-click>

| Fact | What to do about it |
| --- | --- |
| `swamp serve` listens on `127.0.0.1` by default | Only programs on the same machine can connect. Keep the default unless you need more |
| The default, `--auth-mode none`, has no login, and is deprecated | Use `--auth-mode token` or `oauth`, so only people you allow can run workflows |
| Off this machine, traffic travels in the clear | Bind beyond `127.0.0.1` only with TLS (`--cert-file`, `--key-file`) and auth |
| The server runs as the user who started it | Every workflow gets that user's files and credentials |

Webhook secrets belong in a vault (<Link to="keeping-secrets" title="Keeping Secrets"/>), never in git.

</v-click>

<!--
The surprise is the second row: by default there is no login at all. Anyone who can reach the
port can run any workflow as you.
-->

---
hideInToc: true
routeAlias: shared-data
---

# Does your laptop see the 3 a.m. runs?

The server ran `image-check` all night. You open your laptop and run `swamp data list swamp-image`.

<v-click>

**No.** Every scheduled run saves data in `.swamp/` on the **server's** disk. Your laptop has its
own `.swamp/`, and never sees the 3 a.m. runs.

```bash
swamp datastore status
```

```text
Datastore Status
  Type:    filesystem
  Path:    /home/you/swamp-thing/.swamp
  Health:  ● healthy (0ms)
  Dirs:    data, outputs, workflow-runs, audit, telemetry, logs, ...
```

A **datastore** is where swamp keeps runtime data: every data version, run history and audit log.
The default is the local `.swamp/` directory. Point the server, your laptop and CI at one
**shared** datastore, and everyone sees every run.

The behaviors, workflows and extensions themselves stay in git. Only runtime data moves.

</v-click>

---
hideInToc: true
---

# Move the data to S3

```bash
swamp datastore setup extension @swamp/s3-datastore \
  --config '{"bucket":"acme-swamp","prefix":"swamp-thing","region":"us-east-1"}'
```

The setup command:

1. checks that swamp can reach the bucket,
2. copies the existing `.swamp/` data into the bucket, and
3. records the datastore in `.swamp.yaml`. Commit `.swamp.yaml`, and every clone uses the bucket.

After setup, each command pulls from the bucket before running and pushes after. Sync by hand
with `swamp datastore sync`, `--pull` or `--push`.

A shared network drive works the same way:

```bash
swamp datastore setup filesystem --path /mnt/shared/swamp-data
```

---
hideInToc: true
---

# Try a shared datastore without AWS

A directory both repos can reach stands in for the bucket:

```bash
# Laptop: move the data out of .swamp/
swamp datastore setup filesystem --path ~/swamp-shared
```

```text
Datastore Setup Complete
  Type:     filesystem
  Files:    72 copied (1.3MB)
```

```bash
# Second clone of the repo, same datastore: run the workflow there
swamp workflow run image-check

# Back on the laptop: the second clone's run is already here
swamp data query 'modelName == "swamp-image" && name == "report"' --json   # "workflowName": "image-check"
```

Provenance travels with the data: the record still names the workflow run and the step.

---
hideInToc: true
---

# The server and CI share the same store

Override the datastore with an environment variable, without editing `.swamp.yaml`:

```bash
SWAMP_DATASTORE=s3:acme-swamp/swamp-thing swamp serve
```

```yaml
# GitHub Actions
- name: Install swamp
  run: curl -fsSL https://swamp.club/install.sh | sh
- name: Run workflow
  env:
    SWAMP_DATASTORE: s3:acme-swamp/swamp-thing
    AWS_REGION: us-east-1
  run: swamp workflow run image-check
```

Commands that write (create, edit, delete, run) take a **lock** on the datastore, so two machines
never write at once. A crashed process's lock expires after 30 seconds. Check with
`swamp datastore lock status`.

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via the `swamp` skill:** the only installer is `https://swamp.club/install.sh`, and there is no `setup-swamp` GitHub Action. The skill forbids the agent from inventing either one.

---
hideInToc: true
---

# Does a shared datastore share your secrets?

The server, CI and your laptop now share one datastore. Will the server's `image-check` read
`vault.get(dev-secrets, IMAGE_PATH)` from your laptop's vault?

<v-click>

No. `swamp datastore setup` moves run data to the shared store, but a `local_encryption` vault stays
in **this** repo's `.swamp/secrets/`, with its `.key`:

```text
shared/                                   data, outputs, workflow-runs, audit, ...
.swamp/secrets/local_encryption/dev-secrets/.key
.swamp/secrets/local_encryption/dev-secrets/IMAGE_PATH.enc
```

So the server and CI see every run, but **not** your laptop's secrets. A workflow that reads
`vault.get(dev-secrets, ...)` fails on any machine that doesn't have that vault.

Before sharing a datastore, move secrets to `@swamp/1password` or a cloud secret manager
(<Link to="keeping-secrets" title="Keeping Secrets"/>), so every machine reads the same secrets. And limit who can
read the bucket: the bucket holds every data version, run history and audit log.

</v-click>

---
hideInToc: true
routeAlias: multiplayer
class: compact-table
---

# Multiplayer: System Initiative meant one canvas. What does swamp mean?

SI sold "Multiplayer IaC": people editing one infrastructure diagram together, live. Adam (Jan
2026): that engine *"makes things just too 'weird' for most folks."* Guess first: what does
multiplayer mean in swamp?

<v-click>

| A team needs | In swamp |
| --- | --- |
| One shared state | One datastore behind `swamp serve`; v3 team mode lets many people write at once |
| Everyone acts as themselves | Serve tokens or OAuth, grants per person, even through a bot (<Link to="bot-link" title="next slides"/>) |
| To see each other's work live | Apps and the dashboard react to data changes, whoever made them |
| To hand work over | Approval gates, signals, <Link to="lifecycles" title="lifecycles"/>, stagecraft tickets |

Adam (19 Nov), on apps: *"it should be pretty easy to make it multiplayer, assuming you are just
reacting to changes in swamp."*

</v-click>

<!--
Misconception: multiplayer means real-time co-editing, like Figma or SI's canvas. In swamp nobody
edits the same thing at once: people and agents change shared data through behaviors and
workflows, each as themselves, and everyone else's views update.

Sources. SI: Swamp Club Discord 2023-11-17 and 2023-11-27 (Stack72 demoed co-authoring in the code
editor and a heads-up to everyone in a workspace, with thumbs up or down, before one person applied
or imported changes). tomv_1 2025-09-25 asked what happened to "Multiplayer IaC... real time
collaboration on the canvas like you do on tools like Mural or Miro - but for infrastructure".
Adam 2026-01-27: "we found elements of the right design (ai agents, digital twins, fast feedback
loops, deterministic workflow) but put it on an engine designed for multiplayer visual
composition. That engine (while cool as fuck, and I'm very proud of it) makes things just too
'weird' for most folks."

swamp, 2026: crudec asked "multiplayer?" about apps on 2026-11-19; Adam's answer is on the slide.
The apps announcement (2026-11-24): apps "inherit the logged in users permissions, are
multiplayer". Adam's Team Board ("Can an app change anything?"): other open boards update live.
keeb 2026-12-03: swamp apps if "you are multiplayer/want auth to be handled by your collective
scopes". Stack72 2026-11-30: "Team mode is what v3 datastore enables - it's what's required to
support multiple concurrent reads / writes and true HA. Couple that with running multiple
workspaces on a swamp serve instance."
Co-editing with agents exists elsewhere: Zed's Delta (delta.dev, "A Multiplayer Environment for
Coding with Agents": teammates and agents in shared threads with the code changes kept in
context; keeb 2026-08-12: "zed entering the herdr game"). jpisgeek tried it (2026-09-21) and
still sees such tools as experiments; Stack72: "the first of many of new git replacement tools".
Delta shares a coding conversation; swamp shares the operational state and history.
Agents as players: jpisgeek 2026-11-20 wants "a shared world model of agentic+human work that is
just queryable"; Stack72 runs a coordinator agent across about eight task agents; bixu: "It's
getting discussed a lot at $job, I haven't seen amazing proof yet."
-->

---
hideInToc: true
routeAlias: team-mode
class: compact-table
---

# Three people write one datastore at the same moment. What keeps it consistent?

Guess first: a lock on the bucket, or something else?

<v-click>

**Datastore v3 in team mode.** One serve leads and writes; the others forward writes to it and
follow its commit log. Stack72's 12-hour test (2 Dec): a leader and a standby, three members
(one across the US), people with different grants, the leader stopped mid-save.

| Measured | Result |
| --- | --- |
| Saves | All 56,906 in the leader's history exactly once; every member's offline queue empty |
| Worst hour | 99.0–99.5% success on every member, against a ≥93% target |
| Restore | The 716 MB database rebuilt from its cloud backup in about 12 s |

Moving from v2: `swamp datastore migrate-v3 rehearse`, then `cutover` (and `revert` if needed).

</v-click>

<!--
Misconception: a shared bucket is a team datastore. On v2, "serve instances never talk to each
other" (design/architecture.md); kneel serialized all stagecraft work through one agent to stop
contention (2026-12-02), and Stack72 answered "this will fix that".

Source: Stack72, swamp Discord 2026-12-02: a dedicated Google Cloud test environment; Team A on v3
team mode (leader and standby behind a load balancer, three members), Team B on v2 for a baseline;
the commit log replicated continuously to Cloud Storage "so a lost server can be rebuilt from it";
leader failures, members cut off mid-command, 12-hour soaks with backup restores at intervals.
History grew only 1.07x, against a <=1.3x limit. "v3 is the right path that we can solidify
different datastores on top of. there's too much variety between local and remote right now".
Earlier, 2026-11-25: "K2 (#5089) has merged. A 32-step parallel workflow through the server now
completes with zero failures, about 2.5x faster than before, where v2 can't complete it at all."

Migration in the field: keeb (2026-12-11) moved "the oldest swamp project repo in existence" from v2
to v3 (serve on the v3 datastore in MongoDB). Gotchas: old serve and worker tokens didn't come
across cleanly, so he minted new ones with the same principals; and "while serve holds the writer
lease, the laptop checkout can't read its own vault", so laptop commands must go through serve.
That is `swamp datastore claim`: direct writes are refused and writes go through serve
(`release` undoes it). A day later: 725 runs in 24 hours, none failed; the 10-minute schedule ran
144 times with no gaps. rcrowley volunteered S3 v2-to-v3 testing ("97% of serve time's spent
there"); Stack72 2026-12-12: "Thanks for confirming that it's working for you @rcrowley - it's a
much better design". 2026-12-10: a v3 conformance suite for datastore extensions; an agent
upgraded keeb's MongoDB extension to pass it.
Checked on swamp 20261214.174607.0: migrate-v3 has rehearse (build and verify a full v3 copy while
v2 keeps serving), cutover (short write freeze), verify, revert and finish (buckets).
-->

---
hideInToc: true
routeAlias: soak-test
class: compact-table
---

# When is a soak test good enough to ship?

A **soak test** runs a system under steady load for hours, to find what a quick test misses. Stack72's
ran for 12 hours: two servers and three members, one of them across the US, sending commands nonstop.

About 1 command in 100 failed in the worst hour. Would you ship?

<v-click>

You can't say, unless you chose the limit **before** the test. Stack72's list, posted before the results:

| What has to pass | Result posted |
| --- | --- |
| No lost, mismatched or failed saves | All 56,906 saves there exactly once |
| At least 93% success in every hour | 99.0–99.5% in the worst hour |
| A new leader within 60 s | Not in the post |
| No worse than 1.5× the old version (v2) | Not in the post |

> it's way better for this to be correct than rush it out — Stack72, swamp Discord, 2 Dec 2026

</v-click>

<!--
Misconception: a long test that ends without a crash has passed. A soak test needs limits written down
first; otherwise any number looks fine afterward.

Source: Stack72, swamp Discord #discussion, 2026-12-02: setup and limits at 7:15 AM, results at 8:39 AM
("the 12-hour soak passed every target it measures"). The last target also posted, "fast saves and
catch-up for near and far members", has no number. The results don't give a failover time or a v2
comparison, so don't tell students those two passed. Failover is measured in separate, shorter runs.

Why some failures are fine: two members sometimes raced to approve the same run, and one was refused.
bixu: "I'd rather have an approval gate fail closed anyway". Stack72: "it's good that it showed failed!"

What to copy: a baseline beside the new version (Team B ran v2 under the same kind of load), failures
caused on purpose (in separate runs), realistic data (about 585 MB and 28,000 runs), and a restore from backup at the
start, middle and end. The restore took about 12 seconds; Stack72 said it was 12 minutes before.

Ask the room: what would your limits be for `image-check` running every 5 minutes for 12 hours?
-->

---
hideInToc: true
routeAlias: bot-link
class: compact-table
---

# A Discord bot spins up VMs for every player. Whose grants apply?

keeb's bot runs VM commands for a whole Discord: `!spawn <name> [hours]` makes a throwaway VM.
Guess first: does each command run as the bot, or as the player?

<v-click>

**As the player, once they link.** A player types `!link` and approves on swamp-club. From then on
the bot acts as that person, and the audit says so.

| Piece | What swamp does |
| --- | --- |
| The bot | Registered as a swamp **integration**; its credential sits in a vault |
| The link | A **delegation**: the person consents on swamp-club, the bot gets tokens for that person |
| What the bot may do for them | The person's own grants **intersected** with the integration's ceiling. A ceiling narrows, never adds |
| A player who hasn't linked | The bot's own identity, "so nothing breaks in the meantime" |

</v-click>

<!--
Misconception: a shared bot is one identity, so everyone who uses it gets the bot's rights and the
audit shows only the bot.

Source: keeb, swamp Discord 2026-12-13 (his agent's summary): "The bot talks to serve through
swamp's own client library (@swamp-club/swamp-lib, pinned to the version matching serve). The swamp
binary and your swamp-club credential are out of the image... Per-player linking: the bot is
registered as the swamp integration discord-bot, and its credential is in the vault. A player who
runs !link and approves on swamp-club then acts as themselves. That only works if your swamp-club
collective has an active plan, and each linked person still needs their own grants on serve.
Players who haven't linked keep using the bot's own identity". keeb: "permissions/auditing are
linked to their swamp club account through !link. collective scoping++". Sandboxes: "an hourly
sweep deletes it when the time runs out".

From design/enablers/access-control.md (swamp 20261214): an admin registers the app with
swamp access integration; a ceiling lists actions on workflow:, workspace:, data: and behavior
selectors, and refuses vault: and access:. A request with an integration client and no delegation
is refused. Each link is consented on swamp-club; "a compromised app can act for everyone linked
to it, within each link's ceiling". OAuth sign-in for MCP clients uses the same delegations.
-->

---
hideInToc: true
routeAlias: swamp-dashboard
---

# Do you need `swamp serve` to see your runs in a browser?

<div class="grid grid-cols-[2fr_3fr] gap-6">
<div>

```bash
swamp dashboard
```

<v-click>

**No.** New in swamp 20261014: `swamp dashboard` opens a web page for **this repo**, with no
server running.

- Every run, with the failed step and its error
- Behaviors, data, vaults, extensions
- **Ctrl-C** in the terminal stops the page
- `--no-browser` prints the address instead

</v-click>

</div>
<div>

<v-click at="1">

<img src="/images/swamp-dashboard.png" class="w-full rounded border border-gray-600" alt="swamp dashboard: 2 runs, 50% success rate, one image-check failure with Command exited with code 1" />

</v-click>

</div>
</div>

<!--
Misconception: a web UI means a server. Ask the room what they'd have to start first; most
will say swamp serve. The payoff is that swamp dashboard reads the repo's datastore directly.
Screenshot: image-check run twice by hand, the second time with swamp.png deleted.
The page shows only this repo, and doesn't add the repo to your swamp start workspaces.
The address carries a #token= so other local users can't read the page.
-->

---
hideInToc: true
---

# Why does `swamp dashboard` show Schedules as OFF?

`image-check` has `trigger.schedule: "*/5 * * * *"`, yet the dashboard greys out **Schedules**
and **Webhooks**, and **Upcoming Schedules** is empty. Guess why first.

<div class="grid grid-cols-[2fr_3fr] gap-6">
<div>

<v-click>

`swamp dashboard` only **reads** the datastore. Nothing is running to fire a schedule or answer
a webhook. `swamp serve` serves the same page, with the scheduler running:

```bash
swamp serve --dashboard
# Dashboard enabled at "http://127.0.0.1:9090/dashboard"
```

Now **Upcoming Schedules** lists `image-check`, due in a minute.

With a <Link to="shared-data" title="shared datastore"/>, `swamp dashboard` on your laptop shows the server's 3 a.m. runs.

</v-click>

</div>
<div>

<v-click at="1">

<img src="/images/swamp-serve-dashboard.png" class="w-full rounded border border-gray-600" alt="swamp serve dashboard: Schedules and Webhooks enabled, Upcoming Schedules lists image-check in 1m" />

</v-click>

</div>
</div>

<!--
Ties the dashboard back to "Who types the command at 3 a.m.?": seeing runs needs only the
datastore; making runs happen on a clock needs swamp serve.
-->

---
hideInToc: true
routeAlias: dashboard-themes
---

# Can you restyle a swamp dashboard while it's running?

The dashboard is open on a wall screen and you want your team's colours and logo on it. Guess first:
do you restart `swamp serve`, change a setting, or something else?

<v-click>

<div class="grid grid-cols-2 gap-4">
<div>

**Save a file in the repo.** No command, flag or restart.

```yaml
# dashboard-themes/night-shift/theme.yaml
label: Night shift        # its name in the picker
name: Acme Ops            # replaces "Swamp"
logo: logo.svg
colors:
  light: { accent: "#4f46e5" }
  dark:  { accent: "#818cf8" }
```

<div class="text-sm">

- An open dashboard changes within seconds
- Viewers pick a theme in the sidebar; `locked: true` gives everyone one brand
- A broken edit is reported, and the page keeps the last good copy

</div>

</div>
<div>

<img src="/images/dashboard-theme-hyperspace.png" class="w-full rounded border border-gray-600" alt="Stack72's Hyperspace Command theme: a dark starfield dashboard with neon stat tiles and an executions chart" />

<div class="text-sm mt-2">

Stack72's theme, 24 Nov. Commit the folder and every serve and checkout gets the same look. A
`theme.css` can hide or relabel parts of the page, so review it like any other commit.

</div>

</div>
</div>

</v-click>

<!--
Misconception: a dashboard's look is the product's, or needs a config change and a restart.

Source: swamp Discord #discussion, 2026-11-24. Adam, to zts: "one of the design principles of
swamp is that every layer is pluggable". Stack72: "which I am also doing now for the dashboard 😉
You should be able to customise your swamp serve dashboard". Three hours later: "you can now
customise the swamp dashboard 😄 ... while it's running :d and it will auto-load". "I love the herdr
way of being able to customize it so it's the right thing to ship ... and it saves the themes".
(That afternoon bmonty "got a little distracted customizing herdr", and jpisgeek posted his herdr
theme; see the herdr slide.) bmonty on Stack72's screenshot: "Reminds me of the systems you see in
TV/movies". The screenshot is Stack72's, posted 22:41 his time: "Hyperspace Command", a custom
name, logo, fonts and theme.css. Apps inside the dashboard get the theme's colours too.

Checked against swamp 20261214.174607.0: design/surfaces/dashboard-themes.md (last verified
2026-11-24) and the skill's serve/dashboard-theme.md. One folder per theme under
dashboard-themes/<id>/: theme.yaml (label, name, logo, favicon, fonts, shape.radius, colour
tokens for light and dark, default, locked) and an optional theme.css. Every key is optional; set
related tokens together (accent, accent-hover, accent-subtle) and both modes, or a mode left out
keeps swamp's palette. It works for swamp serve, swamp dashboard and the apps area. The page has
no theme clock: "each health snapshot carries themeVersion, and the page fetches the index only
when it changes". theme.css can't fetch anything (@import and non-data: url() are refused), but
"it can hide or relabel parts of the page, so a theme carries the trust of a commit to the repo".
No contrast check. The swamp start page keeps its own palette. Check with
curl https://<serve-host>/dashboard-theme; the theme is public so the login page is branded.
-->

---
hideInToc: true
routeAlias: serve-apps
---

# Do you need your own server for a page that drives swamp?

You want a page with a **Check now** button that runs `image-check`, and a chart of every check
so far. What do you have to host? Guess first.

<v-click>

**Nothing extra:** `swamp serve --dashboard` serves the page at `/apps/<name>`.

<div class="text-sm">

| Question | Answer |
| --- | --- |
| What is an app? | A React page, shipped in an extension, that drives swamp |
| Where does the app run? | In a sandboxed frame of the dashboard, so `swamp serve` needs `--dashboard` |
| Who can use the app? | Signed-in viewers with `read` on `access:swamp/apps/<name>`. The app uses the server's auth |
| What can the app do? | Only what its `app.yaml` asks for: read data and runs, start the workflows and methods it names |
| What can't the app do? | Answer a signal or an approval gate, read a vault, or cancel a run |

</div>

With `--auth-mode none`, anyone who can reach the port can use the app: see <Link to="serve-safety" title="Is swamp serve safe?"/>

<div class="text-sm">

Watch Adam demo four apps (a Kanban board, baseball stats, a run tracker, a workflow console):
[Swamp Applications!](https://www.youtube.com/watch?v=qQf2ktKXNXQ)

</div>

</v-click>

<!--
Misconception: a custom UI for swamp needs its own stack: a web server, a login, somewhere to
host it. crudec asked the swamp Discord (2026-11-19) whether folks use a common stack or roll
their own, to combine the dashboard's approval/resume gates with a browser agent that kicks off
workflows. Note the last row: an app can start viu-upgrade but can't answer its question, so
approvals and signals stay in the dashboard or the CLI.

Source: the same Discord thread. Adam: apps "ship inside an extension, and they come up off an
/apps endpoint of a swamp serve". Stack72: "designed as an actual web app - think like an SPA -
with auth and then you can drive swamp behaviour from it". Adam, 2026-11-20, when apps shipped:
"if you upgrade swamp you can ask it to build applications as part of extensions now. You can
then fire up swamp serve, approve them on the dashboard, and see them at /apps." The swamp team
plans apps for its own management systems. scooley's use: a voice agent that reads a knitting,
crochet or cooking pattern aloud based on where they are in the pattern.
Where the idea came from: crudec had been trying exe.dev's Shelley agent: "Shelley can
customize/rebuild itself; when you upgrade to the most recent version, it rebases your
prompts/commits on the latest code", and thought "damn this would be sick as a swamp ui"
(webframp: "shelley is very good"). Adam's answer the same day was the apps feature; until then,
"you can do it yourself right now by telling your agent to use the websocket api for swamp
serve". Same afternoon, archran asked whether anyone had tried Cloudflare's Kitesurf (a headless
browser for agents that runs in V8 isolates on Workers, open-sourced in November); nobody had,
and there's no swamp extension for it as of 2026-12-14.

Checked on swamp 20261123.163311.0: without --dashboard, /apps answers 404. The capability list,
and the absence of signals and vaults, come from the app guide in the swamp skill.
Rechecked on 20261214.174607.0 (design/surfaces/apps.md, swamp serve --help): /apps still needs
--dashboard, and no capability answers a signal or gate, reads a vault, or cancels a run (the broker
never forwards a cancel naming a run). Capabilities added since: workers:read, federation:read,
files:read, microphone, clipboard:write, and methods: entries for every behavior of a type.

Who can use the app: when grants are on, a viewer needs a grant per app, or one for every app:
swamp access grant create --subject group:ops --allow read --on 'access:swamp/apps/*'. A viewer
without that grant doesn't see the app at /apps (app troubleshooting guide). The app never adds
rights: the viewer's own grants still apply on top of app.yaml.
-->

---
hideInToc: true
---

# Build the Image Board app

Ask the agent for the app, or run the same commands yourself:

```bash
swamp app init @training/image-board      # React, the theme, the UI kit, d3 chart examples
cd extensions/apps/image-board && bun install
swamp app build                           # writes dist/
swamp app approve @training/image-board   # or Enable, under Manage apps in the dashboard
swamp serve --dashboard                   # open /apps/@training/image-board
```

`app.yaml` asks for exactly what the page needs. The operator approves the list:

```yaml
name: "@training/image-board"
capabilities: [runs:read, data:read]   # read run history and swamp-image's reports
run: [image-check]                     # the only workflow Check now may start
```

Asking for more later sends the app back to **Pending** until someone approves the app again.

<!--
The built JavaScript is 7 KB: swamp serves React, the UI kit and d3 itself, so the bundle holds
only the app's own code. Bun is the toolchain (swamp app init pins it in mise.toml).

The swamp skill tells the agent never to run swamp app approve for you: it shows the command and
the operator approves. The dashboard's Manage apps page warns: "This app can send anything it
reads to external sites. Enable it only if you trust its author with this data."

Checked on swamp 20261123.163311.0. Rebuilding with a code change and the same app.yaml kept the
app enabled: only a change to capabilities, run: or methods: needs a new approval. Under swamp app dev (the local dashboard), Check now is
disabled: the local dashboard refuses runs, so try runs under swamp serve --dashboard.
-->

---
hideInToc: true
---

# The Image Board app, running under `swamp serve`

<img src="/images/swamp-app-image-board.png" class="max-h-88 mx-auto rounded border border-gray-600" alt="Image Board app at /apps: swamp.png OK, 3207 bytes, a Check now button, a chart of swamp.png's size at each check with one missing check in red, and a chart of run outcomes" />

**Check now** started `image-check`, and the new report appeared without a reload. The red dot is
the check that ran while `swamp.png` was moved away.

<!--
The app watches swamp-image's data with useDataChanges, so a run from the CLI, a schedule or
another viewer also updates the page. The size chart is d3 scales and a d3 line drawn as JSX;
colours come from the theme's variables, so the dark theme works too.

Screenshot from swamp 20261123.163311.0, swamp serve --dashboard on localhost.
-->

---
hideInToc: true
routeAlias: apps-change-state
class: compact-table
---

# Can an app change anything, or only show it?

Adam's Team Board app has a **New card** button. Does the card go into a database the app
owns, or into swamp? Guess first.

<v-click>

**Into swamp:** an app changes things only by running a behavior method or a workflow named in its `app.yaml`.
A behavior is the backend, swamp data is the database, and the app is the view.

<div class="text-sm">

| Adam's app | What the operator approved | What a click does |
| --- | --- | --- |
| Team Board | `data:read`; methods `create_card`, `update_card`, `move_card`, `archive_card` | **New card** runs `create_card`. Other open boards update live |
| MLB Batting History | `data:read`; `run: @swamp/mlb-batting-refresh` | **Fetch** runs the workflow, which pulls every season from the MLB Stats API (66 for the Angels) |
| Run Tracker | `runs:read`, `catalog:read`; three workflows; three `demo-jobs` methods | Starts a run and draws its jobs, timeline and log as they happen |
| Workflow Console | `runs:read`, `catalog:read`, `data:read`; two workflows | Starts a run, lists runs started from anywhere, reads a run's report |

</div>

</v-click>

<!--
Misconception: an app is a read-only dashboard, so editing anything (a card, a ticket, a setting)
needs a separate backend. Adam's board edits cards with no backend of its own: each button calls
a method on the team-board behavior through useMethodRun, and the board refetches on
useDataChanges instead of polling. That is the "multiplayer mode" Adam shows at 1:45.

Source: Adam, "Swamp Applications!" (Swamp Club YouTube, posted to #announcements 2026-11-24:
https://www.youtube.com/watch?v=qQf2ktKXNXQ). This is the video Adam promised on 2026-11-20
("I'll post a video") when apps shipped. Quotes checked against the video's subtitles
(2026-12-14). More from it: 2:44, the MLB fetch "went and fetched the data from the API for every
season of the Angels... we got 66 seasons". 5:47: "all this was built by the agent on demand".
5:51: the Workflow Console can "query swamp data... show us the reports of a given run".
6:16: an app can "drive Swamp in all sorts of interesting ways with all the authentication and
authorization that the Swamp server provides."
The app.yaml grants in the table are read from his Manage apps page at 4:40. 2:01: "you can ask
your agent to build an application for you and it will build you a react application using
shadcn for components that have already been themed. So they have light mode, dark mode, and
then D3 for visualization." 2:44: "What that fetch button did was trigger a swamp workflow in the
background." The MLB app's pan, zoom and brushing come from the d3 zoom and brush modules swamp
serves from app platform 1.4. 5:06: "behind the scenes there's a websocket that's giving you the
real-time data for that particular instance." 5:37: the Running now box shows "which other things
are running that you didn't trigger." 6:03: "to create a new app all you got to do is tell your
agent to visualize your workflow or visualize a report."

From the app guide: method inputs arrive as literal data from any viewer, so validate them in the
behavior's schema. API keys stay in behaviors: the MLB API needs no key, but a keyed API must be
called from a behavior, never from the app's bundle. Pick an app for a view people use again and
again (a board, a run console); for a one-off analysis of run output, write a report.
-->

---
hideInToc: true
routeAlias: apps-pending
---

# You install an extension that ships an app. Is the app live at `/apps`?

<v-click>

**No.** A new app waits as **Pending** until an operator reads its grants and clicks **Enable**:

<img src="/images/swamp-app-manage-apps.png" class="max-h-72 mx-auto rounded border border-gray-600" alt="The dashboard's Manage apps page: Team Board, MLB Batting History and Pulse are Enabled; Run Tracker and Workflow Console are Pending, each listing its capabilities, workflows and methods, with the warning that the app can send anything it reads to external sites" />

One approval covers the whole server and everyone using the repository. Each viewer still needs a grant to open the app.

</v-click>

<!--
Misconception: installing an extension is the trust decision, so its app goes live along with its
behaviors. Adam, 4:11: "when you install an extension that has an application, it doesn't
automatically become available inside of a swamp serve ... for security reasons." The Pending
rows carry the warning "This app can send anything it reads to external sites. Enable it only if
you trust its author with this data."

The page says "Applies to everyone using this repository." The CLI equivalent is
swamp app approve <name> (needs admin on access:swamp/app-approval); add --server <url> to approve
on a serve. Asking for a new capability later sends the app back to Pending.

When an extension with an app is pushed, swamp checks every package in bun.lock and audits the
app's dependencies on npm and OSV. It refuses git, file or URL packages and overrides.

Screenshot: Adam's video at 4:40, swamp serve on localhost:9091.
-->

---
hideInToc: true
routeAlias: apps-or-own
class: compact-table
---

# Your own web app already drives swamp. Why switch to a swamp app?

Dieter_be had agent-built web frontends calling the swamp CLI: "is that preferable over vibe coding
my own app which does the same? why?" Guess first: what does a swamp app give you that yours doesn't?

<v-click>

<div class="text-sm">

| | Your own web app | A swamp app |
| --- | --- | --- |
| **Hosting** | Yours to run: a server, a container, k8s | Part of the `swamp serve` you already run |
| **Sign-in** | Yours to build | Serve's: a serve token, or under `--auth-mode oauth` a browser sign-in, no token to paste |
| **Who may open the app** | Your code decides | Grants: `read` on `access:swamp/apps/<name>`, then the viewer's own grants |
| **Reaching swamp** | The serve API, with a token you manage | The same API, limited to what `app.yaml` lists |
| **UI** | Yours | Themed shadcn components, d3, live data hooks |

</div>

Stack72: *"any app can be built on top of swamp - there's nothing exclusive to the pieces of serve -
just the auth."* keeb: *"If your app works then why change it."*

</v-click>

<!--
Misconception: swamp apps are a new capability, something an outside app can't do. Everything an
app does goes through serve's ordinary API; the difference is hosting and sign-in you don't build.

Source: swamp Discord #discussion, 2026-12-03. Dieter_be (single user, no swamp serve; his apps
call the CLI, like his lazyswamp): "should i switch to 'swamp apps'? is it better somehow?"
keeb: "You should try! Swamp apps are cool because it just works for kicking off
behaviors/workflows from a ui. I think it's best for internal apps at the moment. Not public facing
ones." And: "If you are multiplayer/want auth to be handled by your collective scopes/some other
reasons then yes. If your app works then why change it."
bixu: "I mostly use Swamp apps if I don't want to add a new runtime layer (k8s or whatever) and/or
if I don't want to worry about auth." Stack72: "Swamp auth has the auth. Add the grants for it et
voila." Stack72: "I showed swamp apps to a customer and they were delighted, they didn't realise
that they didn't need to figure out any hosting etc that it was just part of their swamp serve
deployment." Dieter_be's summary: "auth + you get 'hosting' out of the box" (Stack72 ticked it).
Stack72: "a swamp app doesn't just need to use swamp datastore - it can call out to your other
systems as well - it's just an app." Dieter_be's feedback for the team: demos show "you can make a
kanban board" without saying why; be explicit. This slide is that answer.

jpisgeek, same day: "I did get irritated at having to paste a token via my phone so last night on
my swamp server/apps I setup swamp Oauth... Worked like a charm. And exactly I didn't have to spin
up or host any other abstractions." In swamp 20261214, token and OAuth modes both give the
dashboard a server-side session cookie; OAuth mode adds a browser device-flow sign-in
(design/primitives/serve.md). bixu may pitch "swamp apps vs. claude artifacts in q1 to my org".

Solo without serve, CLI-calling apps are fine ("totally fair usage too", Stack72).
-->

---
hideInToc: true
routeAlias: swamp-watch
---

# One prompt, one status page: should the watch run inside what it watches?

<div class="grid grid-cols-2 gap-4">
<img src="/images/stack72-swamp-watch-2026-11.png" class="rounded border border-gray-600" alt="Swamp Watch app: 'The swamp is calm, all 6 dependencies are operational', a dependency map of GitHub, MongoDB Atlas, swamp-club.com and internal tools around Swamp, and the bog log of incidents back above water" />
<div class="text-sm">

Stack72 (25 Nov) asked his agent for a statuspage.io replacement: "a Swamp serve instance that has
workflows that check out to services... every X period of time", plus "a Swamp extension, which has a
web app as part of it". *"And it nailed the extension."*

kneel: *"I would still rather not put my monitoring inside the thing it is monitoring."* Guess
first: is kneel right?

<v-click>

**Yes, and so is the design.** Stack72: *"X monitors Y. You aren't limited with 1 swamp serve."* Run
the watch on its own serve, like <Link to="serve-per-datacenter" title="a serve per datacenter"/>.

</v-click>

</div>
</div>

<!--
Screenshot times: the first version, watching only GitHub, is 17:00 ("How much do you need to say to
get a working app?"); this one, with six dependencies in severity groups, is 17:29.

Misconception: a swamp app is a view of the swamp it runs in, so monitoring with it means
monitoring from inside. The app shows whatever its serve's workflows collect; that serve can watch
other systems, including another swamp serve.

Source: swamp Discord #discussion, 2026-11-25. Stack72: "Over the thanksgiving break, I think I'm
going to build a statuspage.io replacement using swamp" (sntxrr: just use Uptime Kuma). Stack72:
"I am building one as a swamp extension that can be installed with a web app and the ability to
run in a swamp serve. I think it's a good showcase of how a bunch of things can easily come
together in there." The full prompt asked for configurable services and period, "the dashboard
enabled with an app that shows those services as direct dependencies of my system", starting with
GitHub, a theme of its own, and a terminology table: All systems operational = The swamp is calm;
Degraded performance = Murky waters; Partial outage = Rising waters; Major outage = Swamp
emergency; Incident resolved = Back above water; Subscribe to updates = Join the watch; Incident
history = The bog log. "it's a live check against a few of our deps and I can add new ones. it was
red for some then turned green on a call as they resolved."

On 2026-12-03 jpisgeek "stole your swamp watch prompt" for homelab apps; Stack72: "Swamp watch has
evolved well - I can publish the extension". As of 2026-12-14 it isn't on the registry
(@magistr/swamp-watch, 2026.11.06.1, is an unrelated, earlier extension).
-->

---
hideInToc: true
routeAlias: apps-built
class: compact-table
---

# What have people built as swamp apps since launch?

Apps shipped on 20 November. Guess first: what did people build in the first three weeks?

<v-click>

<div class="text-sm">

| Who | The app | From the Discord |
| --- | --- | --- |
| keeb, for the swamp team | An app over the team's CRM | Stack72: "it's 🔥" |
| Sinklu | A dashboard for a vulnerability scanner's results | Instead of Grafana, which "would add complexity" |
| Sergey | SBOM Explorer in `@magistr/sbom`: a map of dependencies with vulnerabilities | bixu: "I didn't even think of dataviz for this kind of stuff yet" |
| keeb | Seasonal anime tracking, over a library in swamp | Data swamp already held |
| jpisgeek | Homelab apps and dashboards | OAuth sign-in: no token to paste on a phone |
| swamp team | Stagecraft Studio as an app | Planned: Stack72 said "yes" on 25 Nov |

</div>

</v-click>

<v-click>

Adam: *"I keep finding myself surprised by how well agents build visualizations with D3 and React."*

</v-click>

<!--
Misconception: apps are for pretty dashboards. Most of these are working tools over data a swamp
already holds, and each skipped a piece of infrastructure (Grafana, a hosted web app, a token).

Sources, swamp Discord #discussion: Stack72 2026-12-08: "We've built a swamp app on top of our crm
and it's 🔥 - @keeb has done something fantastic there". Sinklu 2026-12-07: "was going to put the
data collected by swamp serve into a grafana dashboard which would add complexity and asked codex
if i can use swamp serve apps." Sinklu also asked for an Open button on the Manage apps page;
Stack72: "the idea is that the management is not the place to open it from... but opening it can be
in multiple places." Sergey 2026-12-11: @magistr/sbom, "SBOM + vulnerability scan (SCA)" (syft for
the bill of materials); after Stack72 said he planned one "with a web app as part of it", Sergey
"added webapp", then a "map of deps with vulns". Registry 2026-12-14: @magistr/sbom 2026.12.12.3,
content types models and apps, app "SBOM Explorer". bixu: "I didn't even think of dataviz for this
kind of stuff yet." keeb 2026-12-07: "an app built on top of my anime library - seasonal anime
tracking". jpisgeek 2026-12-03 (see the earlier slide). kneel 2026-11-25: "Am I right in assuming
that Stagecraft Studio will be available eventually under Swamp Serve's 'Apps'?" Stack72: "yes".

Counterpoint, keeb 2026-12-05: his CRM prep tools are "a thin veneer of a herdr pane sitting on
top of data in swamp", "fully redundant with swamp apps, just 1 less place i have to go to". An
app is one way to look at swamp data, not the only one.
-->

---
hideInToc: true
routeAlias: serve-per-datacenter
class: compact-table
---

# A serve in every datacenter: a better GitHub runner?

jpisgeek (18 November 2026): a server per datacenter with swamp, a vault, a datastore and the
tools, running the team's workflows and cron jobs, and building VMs on-premises when a pull request
asks. *"Like my own super powered GitHub runner but better?"* Better how?

<v-click>

| | A self-hosted GitHub runner | `swamp serve` in the datacenter |
| --- | --- | --- |
| **Starts work** | A GitHub workflow | Its own schedules, signed webhooks from GitHub, Linear or Stripe, and `--server` from the CLI |
| **Secrets** | Copied into each job | The datacenter's own vault; webhook routes accept only vault references |
| **Remembers** | Job logs, for a while | Every run's data, versioned, in the datacenter's datastore |
| **Reaches hosts** | Whatever the runner box can reach | Workers on the hosts, picked by label; `fanOut` runs a job on every one |

</v-click>

<v-click>

Stack72: *"Yeah, that's really solid."* Each datacenter keeps its own secrets, hosts and
schedules. Five datacenters, five serves: who sees all of them?

</v-click>

<!--
Misconception: swamp serve is a dashboard, or one central server for the whole company. jpisgeek's
version is a serve per site, owning that site's secrets, data and workers, with GitHub as one of
several things that can start work.

Ask the room first: what's better than a self-hosted runner? Then reveal.

Source: swamp Discord #discussion, 18 November 2026. jpisgeek: "Okay my idea: swamp server running
in each of my Datacenters. Just a server with swamp, vault, data store, tools. It runs all my
immediate teams swamp workflows and such, cron jobs, script synchs etc. all controlled and tel able
to be extracted. Then to take it further if my teams need VMs or services deployed into out
on-premises then I can have GitHub just use a web hook from a PR or whatever action to 'invoke
commands or operations' on that swamp server." Stack72 also said jobs can now fan out "so that they
can run on all hosts that match a placement": a job-level `fanOut`, in batches with a failure budget
and a person approving the canary (swamp 20261214 source, design/primitives/workflows.md, and the
swamp skill's workflow reference; worked example on the fanout-kvm slide). His other
point, custom web apps inside serve, is the Image Board slides: apps under /apps are the team's
page, where a runner has the Actions tab.

Why, in jpisgeek's words: "we are in my areas of day to day basically running a hosting platform
that's vendor agnostic. So I either have a thousand tools and bespoke languages for each slice or I
can have (me/swamp/AI) basically build an agnostic infrastructure machine", in a way "that's
governed, traced, easily accessible to others". maphew named it: "SwampOS - SOS".

Table rows, from the manual (swamp-club.com/manual/how-to/set-up-webhooks): webhook routes take
POST with an HMAC-SHA256 signature (X-Hub-Signature-256 for GitHub); schemes include github,
linear, stripe, jira and generic; route files under webhook-routes/ take the secret as a vault
reference only. Placement by labels: a step goes to one worker whose labels match.

"Schedules keep firing if the link to GitHub drops": the scheduler runs inside serve itself. A
webhook from GitHub still needs GitHub to reach the serve.
-->

---
hideInToc: true
routeAlias: serve-boundaries
class: compact-table
---

# One serve for everything, or many? Which choice is hard to undo?

kneel (25 Nov), who sizes automation platforms for customers: *"which architectural decisions i'm
making today are going to be expensive to reverse tomorrow"*. Guess first.

<v-click>

| Question | From the swamp team |
| --- | --- |
| One datastore for every team? | Stack72: *"throwing everything into the same datastore will not end well - same as if you throw all your TF state into the same bucket"* |
| How does the swamp team split it? | John Watson's field guide: each team gets its own serve, project, network and runtime; ops keeps the lifecycle |
| Who manages N serves? | Federation shows them today; Stack72 is building central roll-outs of updates, grants and config |
| What if you guess wrong? | Adam: *"resolving the 'wrong' shape is much easier than it used to be - so the risk is just lower in general"* |

</v-click>

<!--
Misconception: pick one big serve now and live with it, or plan the perfect topology up front.
The team splits by team and failure domain, and leans on agents to move things when the shape
turns out wrong.

Source: swamp Discord #discussion, 2026-11-25. kneel, after Stack72's Swamp Watch: monitoring swamp
with swamp means reasoning "about correlated failures in the runtime, auth, datastore
implementations, upgrades"; "if the intended pattern for isolation is independent serves and
datastores, what's the intended pattern for composing and managing those serves?"; "i can walk
into an enterprise today and put together a SoW for an AAP deployment... i'm struggling to do that
with swamp right now". Stack72: S3 or GCS have request limits, Mongo has compute overhead; "I can
make it that they can run from a swamp serve to manage other swamp serve instances or I can run
them elsewhere". Adam: "I think we're still learning some of those patterns, and we can figure out
what the guidance is". 2026-11-26, Stack72: "I am building the ability that you can centrally
manage those central servers, so swamp will be able to roll out updates, grant changes, config
changes etc".

John Watson's session, 2026-12-04 (not recorded; Stack72 said they "will run it again"): "A guided tour of how we manage multiple swamp serves, hundreds
of connected fleet workers and tens thousands of webhooks/workflows per day". Slides and summary:
swamp-club.com/campaign/operating-swamp-serve ("Each team gets its own runtime and access
boundaries, and ops keeps authority over the lifecycle"): a golden VM image and a Docker worker
image promoted as candidates; a serve is a definition run through a serve-create workflow, each
team with its own project, network and runtime; per-serve runtime vaults; central updates ship as
reviewed, published extensions ("Definitions are never edited by hand on ops"); design for
retirement from day one.

Since: kneel 2026-12-11, "that feeling when your agent, on its own, suggests spinning up a new swamp
for a distinct workstream that shouldn't be part of any existing one". Sergey 2026-12-10 asked for
sizing guidance; Stack72: "we will provide that". Federation is still slice 1 (see only).
-->

---
hideInToc: true
routeAlias: ops-serve-lifecycle
class: compact-table
---

# Who runs each team's serve?

John Watson runs swamp's own platform: several serves, hundreds of workers, tens of thousands of
webhooks and workflows a day (talk, 4 Dec). Guess first: does each team set up its own serve?

<v-click>

<img src="/images/john-serve-create-2026-12.png" class="rounded border border-gray-600 mx-auto" style="max-height: 120px" alt="John's diagram: Define (PR + merge), Create (VM + endpoint), Connect (runtime vault), Configure (apply revision), Prove (self-test + handover)" />

<div class="text-sm">

No. One **ops** serve runs the `@swamp/serve-factory` extension, and its workflows do every step:

| Step | Workflow | Proof before moving on |
| --- | --- | --- |
| Born | `serve-create`: project, network, VM, private HTTPS, its own vault | Guardrails, endpoint and a worker self-test |
| Changed | `serve-configure`: applies the reviewed definition | `status.verified` must be true |
| Checked | `serve-fleet-health`, every hour | Revision, TLS, vault, backups, workers, image drift |

</div>

John: *"Provisioning is the beginning."* Plan the workflow for every change, and for retirement,
before the first team moves in.

</v-click>

<!--
Misconception: a serve is a server you install once. John's deck treats it as a lifecycle that a
central ops serve owns from creation to retirement; teams only use what they are given.

Source: John Watson, "Operating Swamp Serve" (Platform Swamp field guide), presented live in the
swamp Discord 2026-12-04, not recorded. Slides: swamp-club.com/campaign/operating-swamp-serve.
A local copy, text and screenshots: ~/Desktop/swampclub/discussion/2026-12/2026-12-04/operating-swamp-serve.
John's event post: "A guided tour of how we manage multiple swamp serves, hundreds of connected
fleet workers and tens thousands of webhooks/workflows per day".

Deck facts used here:
- "Provisioning a serve": Define (PR + merge) → Create (VM + endpoint) → Connect (runtime vault) →
  Configure (apply revision) → Prove (self-test + handover). "The declaration: project, runtime,
  version, users, grants, extensions and pool." "The runtime: golden VM + persistent data disk +
  private HTTPS endpoint."
- "Inside the serve-create workflow": render the definition, assert the runtime, ensure the serve's
  own 1Password runtime vault, project APIs/subnet/trusted-image policy, provision, private HTTPS,
  IAM guardrails "verify them, and assert the result", certificate/endpoint/revision checks, then
  serve-selftest "to exercise both worker backends before handover".
- "How serve-configure applies a change": render → check → deliver_config → verify → "status.verified
  must be true".
- serve.yaml on ops: a trigger '@swamp/serve-factory/serve-fleet-health' with schedule 17 * * * *
  for serves [crm, business]. "Checking a serve's health": declared state, reachability, access,
  recovery (backups + deletion protection), execution (workers + self-test), image currency.
- "Cradle to Grave Planning": "Provisioning is the beginning. Capacity, software, access and
  workloads change"; "every change needs an owner, an execution path and evidence of the outcome."
- The examples are swamp's own serves: CRM (sales) and Business (founders), each in its own GCP
  project, network, VM and vault.

@swamp/serve-factory is the swamp team's private extension, not on the public registry. The
pattern is what transfers: one serve whose workflows create, change and check the others.
-->

---
hideInToc: true
routeAlias: ops-no-direct-edits
---

# Can an admin edit a workflow on the ops serve?

The ops serve creates and changes every other serve. Guess first.

<v-click>

<img src="/images/john-no-direct-edits-2026-12.png" class="rounded border border-gray-600 w-full" alt="John's diagram: a person or bot, including human admins, tries a definition write and the no-direct-edits policy denies it; the normal path is git and review, then the release pipeline, then the ops maintainer" />

**No.** A deny grant, `no-direct-edits`, blocks writes to workflow, behavior and vault definitions,
and pausing schedules, for named people and bots. In swamp a matching deny beats every allow, admin
included. Changes go through git and review, ship as versioned extensions, and a deploy bot
installs them.

</v-click>

<!--
Misconception: admin means you can change anything. On swamp's ops serve admins can run the
reviewed workflows but cannot change them in place, so every live definition has a commit, a
review and a version you can roll back to.

Source: John Watson, "Operating Swamp Serve", 2026-12-04, slide "Definitions cannot be edited
directly on ops": "The no-direct-edits policy denies definition writes for listed people and service
principals, including human admins." Blocked: "Creating, editing or deleting workflow/model
definitions; vault-definition changes; pausing schedules." "Workflows and code ship in versioned
extensions. Model and vault definitions use their git release pipelines." Why: "Source and version
history make deployments reproducible and help identify or restore a known-good revision."
Takeaway: "Run approved workflows on ops. Change their definitions in git and release them through
the maintainer."

Slide "From a branch to an authorized deployment": publishing uses one credential
(platform-extension-publish-api-key) and installing on ops another (platform-extension-deploy,
loaded from 1Password in a CI job that runs only after merge). "Writing the change, publishing the
package and installing it on ops are separate permissions."

Deny semantics, swamp source design/enablers/access-control.md (20261216): "a matching deny wins and
the request is rejected"; a principal with admin on access:* "cannot lift a deny" that names it.
A deny binds only the subjects it names: there is no wildcard deny.
-->

---
hideInToc: true
routeAlias: ops-merge-semantics
---

# A platform PR merges. What changes right away?

Guess first: does every team's serve pick up the change?

<v-click>

<img src="/images/john-merge-semantics-2026-12.png" class="rounded border border-gray-600 mx-auto" style="max-height: 255px" alt="John's diagram: a merge to main fans out by changed paths to four release workflows: ops vaults, extensions, ops config and ops models" />

<div class="text-sm">

Only **ops** changes. The changed paths pick which of four release jobs run (one PR can start
several): vault definitions, extensions (publish, pull, reload), `serve.yaml` and grants (reload,
or drain and restart), and behavior definitions. A team's serve moves to the new revision only when
someone runs `serve-configure` for it.

</div>

</v-click>

<!--
Misconception: merging to main deploys everywhere. In John's setup a merge updates the management
plane; each downstream serve adopts the change in its own, separate, verified run. So you can roll
a change out to one team's serve first.

Source: John Watson, "Operating Swamp Serve", 2026-12-04, slide "What happens when a PR merges":
"A merge produces a push to main. Changed file paths select four independent release workflows; one
PR can trigger several branches." Paths: ops/vaults/** (vault definitions applied to ops; "secret
values remain in 1Password. Removed files are reported as drift, not deleted"); extensions.json +
manifests ("Bumped private packages publish to swamp-club; declared versions are pulled onto ops
using the deployment token, then reloaded and verified"); serve.yaml, serve.env, grants
("Reloadable settings reload; other changes drain runs and restart Serve"); ops/models/** ("Model
desired state is applied to ops and read back. This does not execute model methods or configure
downstream serves"). Takeaway: "These Actions update ops independently. A downstream serve adopts
its declared revision through a separate serve-configure run."

"ops/models/" is their folder name; the deck says behavior. The drain-and-restart is the same
drain as "Does restarting the server fail a run?" earlier.
-->

---
hideInToc: true
routeAlias: hard-to-undo
class: compact-table
---

# Which swamp decision can't you change next month?

kneel worries about *"footguns for operators"*. We set up a repo on datastore v3, the default from
`swamp repo init`, saved some data, then changed our minds. Guess which change swamp refused.

<v-click>

| Change | On v3 |
| --- | --- |
| Move a behavior's code to another folder | **Works.** The next run saved version 2 of the same data |
| Give the repo a namespace, or remove one | **Refused:** *"not supported yet: its commits are recorded per namespace"* |
| Point a second repo at the same datastore folder | **Refused:** *"needs a new, empty directory"* |

On v2, `namespace set` and `namespace migrate` moved the data. v3 gives that up for now.

</v-click>

<v-click>

**So draw the line before the data arrives:** one repo, one datastore, for each team or job you may
want to split off. If you split later, plan for the history to stay behind.

</v-click>

<!--
Misconception: agents make every wrong shape cheap to fix. Adam's point on the previous slide holds for
code; saved history is the exception today.

Run on swamp 20261214.174607.0, 2026-12-15, filesystem datastores in scratch repos. Full error for
`namespace set`, `unset` and `migrate`: "Changing the namespace of a v3 datastore is not supported yet:
its commits are recorded per namespace. To use a namespace, run `swamp datastore namespace set <name>`
before `swamp datastore setup filesystem --path <dir> --format 3`."

Catch: `swamp repo init` already makes a v3 datastore, so even a new, empty repo refuses `namespace
set`. What worked: `datastore setup filesystem --path <tmp> --format 2`, then `datastore namespace set
ops`, then `datastore setup filesystem --path <dir> --format 3 --skip-migration`.

design/enablers/datastores.md: "moving existing records, or a checkout, between namespaces is Phase 6",
so this may change. Not tested on an S3 or GCS bucket; the docs say a v3 bucket prefix must also be new
and empty. Team mode is how several machines share one v3 datastore ("Three people write one datastore
at the same moment").

kneel, 2026-11-25: "parts of swamp are becoming pretty significant footguns for operators, and i worry
they're going to become barriers to adoption"; "if i discover that i need a different isolation boundary
six months down the road, how much of what i've built am i going to have to rearchitect".

Exercise: six months in, split one serve in two. List what moves: behaviors, data, credentials, grants,
workflow dependencies. Which one has no command?
-->

---
hideInToc: true
routeAlias: serve-federation
---

# One serve per team. Who sees all of them?

Your platform team runs a serve per environment, and two product teams run their own. Which
version is each one on? Which one quietly lost its TLS settings last week?

<v-click>

**Serve federation** (preview, swamp 20261129.160739.0 and later): one serve acts as a **hub**,
and your other serves join it as **members**.

```mermaid {scale: 0.7}
flowchart LR
    E1["<code>swamp serve</code><br/><i>edge-1</i>"]
    E2["<code>swamp serve</code><br/><i>team-b</i>"]
    E3["<code>swamp serve</code><br/><i>staging</i>"]
    H["<b>Hub</b><br/><code>swamp serve</code><br/><i>central</i>"]
    A["<code>@swamp/serve-hub</code><br/><i>fleet map, table,<br/>panel per member</i>"]

    E1 -->|"check in every 30 s"| H
    E2 -->|"check in every 30 s"| H
    E3 -->|"check in every 30 s"| H
    H --> A
```

The hub shows each member's health, version and configuration, live, and keeps a history of
every change as swamp data.

</v-click>

<!--
From the release announcement "Serve Federation, phase 1: see all your serves from one hub
(preview)" and the manual's Serve Federation explanation. No flag is needed; the hub is a serve
with federation.role: hub in serve.yaml.

A serve is a hub, a member, or neither. A member belongs to exactly one hub, and there is no hub of
hubs. The hub lists itself as a member too.

Phase 1 only shows: the hub can't run a workflow on a member, push config, upgrade it or manage its
workers. Those are for later phases.

Note the arrows: they point at the hub. That's the next slide's question.
-->

---
hideInToc: true
---

# Does the hub connect to its members?

The hub can see every member's version and settings. Can it reach in and change them?

<v-click>

**No.** Members call **out** to the hub over HTTPS. The hub never opens a connection to a member,
and never changes anything on one.

| Safeguard | Why it matters |
| --- | --- |
| Members check in; the hub never dials out | A member behind NAT, a firewall or an outbound-only load balancer can still join |
| A join token works **once**, and expires after an hour (up to `--duration 30d`) | A leaked token from last month can't add a rogue member |
| The hub stores only **hashes** of join tokens and member credentials | Reading the hub's store doesn't hand anyone a credential |
| `read` and `admin` on `access:swamp/federation` are separate | Someone who can watch the fleet can't mint tokens or remove members |
| A down hub never blocks a member | Startup, runs, schedules and workers never wait on the hub |

</v-click>

<!--
Misconception: a central console must have a way into every node, like an Ansible control host
with SSH keys to everything. Phase 1 is read-only by design: the hub is a place members report
to, not a place that drives them.

Later, in Bringing Your Config Management, serve pushes work out to workers. Federation goes the
other way: members push their status to the hub.

A member accepts only an https:// hub URL, or http:// to localhost, 127.0.0.0/8 or [::1]. Polling
every 30 seconds also passes through proxies that drop long-lived connections. A member that can't
reach the hub backs off up to five minutes between attempts.

Tested live 2026-11-30 with swamp 20261130.144302.0: revoking a token that was already used is
refused: "Error: Join token for 'edge-1' is used; only an unused token can be revoked". To cut off
a member that has joined, use swamp serve member remove.
-->

---
hideInToc: true
---

# What does a member tell the hub?

A member reports a fixed, allowlisted **fingerprint**, never its `serve.yaml`:

| Sent to the hub | Never leaves the member |
| --- | --- |
| swamp version, platform, `serve.yaml` version | Hostnames, IP addresses and ports |
| Deployment mode, datastore and vault kinds | File paths |
| Auth mode, TLS, remote-only, loopback-only | Usernames, admins and grants |
| Installed extensions and worker counts | Secrets, or hashes of secrets |
| A **settings hash** | Webhook routes |

<v-click>

The settings hash lets the hub see **that** a setting changed without seeing the setting itself.
When it changes, the hub saves a new version of that member's `swamp/serve-member` data:

```text
VERSION  STATUS  SETTINGS HASH   INSTANCES
1        online  bcb6c1d8a9e6    0
2        online  bcb6c1d8a9e6    1
3        online  77d0630649a3    2      ← added max-concurrent-runs: 2, restarted
```

</v-click>

<!--
"Allowlisted" is the important word: the list of fields is fixed in code, so a setting added in a
later release doesn't leak to the hub by default. A member is known by the name its join token
gave it, not by where it runs, so a serve whose data must stay in one region can still join a hub
in another region.

Tested live 2026-11-30 with swamp 20261130.144302.0. The table was built from
swamp data get edge-1 member-main --version N --json on the hub. Version 3 has two instances:
the restarted serve is a new instance, and the old one is pruned after 24 hours unseen.

Check-ins don't write data versions (a heartbeat every 30 seconds would flood the history). A new
version appears only when the settings hash, worker counts or status changes. Run
swamp serve fingerprint in any repo to see exactly what it would send.
-->

---
hideInToc: true
---

# Set up a hub and join a member

**Hub** `.swamp/serve.yaml`, then restart serve. Federation is read only at startup:

```yaml
version: 2
port: 19600
auth:
  mode: token
  admins: [user:alice]
federation:
  role: hub
  name: central
```

**Hub:** mint a single-use token per member. **Member:** join, then restart serve.

```bash
(umask 077; swamp serve member token create edge-1 --json | jq -r .joinToken > join-token.txt)
swamp serve hub join http://localhost:19600 --token-file join-token.txt
```

```text
✓ Wrote .../edge-1/.swamp/serve.yaml to join http://localhost:19600 with the join token in join-token.txt.
Start (or restart) serve to join: federation is read only at startup. Then run swamp serve hub to watch the join.
```

`hub join` only edits `serve.yaml`: it never reads the token, contacts the hub or starts serve.

<!--
Tested live 2026-11-30 with swamp 20261130.144302.0, following the tutorial "See Several Serves
from One Hub": a hub and two members in three repos on one machine, ports 19600-19602.

The token goes in an owner-only file (umask 077), never on a command line or in chat: it is
printed once, and the hub keeps only its hash. Across machines, mint on the hub and paste on the
member with (umask 077; cat > join-token.txt). Minting again for the same name replaces the unused
token.

The hub needs token or OAuth auth, and TLS for any member beyond loopback.

After restarting the member, its serve log shows: Joined hub "central" as member "edge-1".
On the member, swamp serve hub shows State: joined and each instance's last check-in.
-->

---
hideInToc: true
---

# A member stops. How long until the hub notices?

You press Ctrl-C on `edge-2`. One minute later, does `swamp serve member list` show it offline?

<v-click>

**Not yet.** Members check in every 30 seconds, so the hub waits for three missed check-ins:

```text
NAME     ROLE    STATUS  LAST SEEN  INSTANCES  SWAMP                           JOINED
central  hub     online  2s ago     1          20261130.144302.0-sha.75124e94  2026-11-30T15:13:26.234Z
edge-1   member  online  15s ago    1          20261130.144302.0-sha.75124e94  2026-11-30T15:13:27.686Z
edge-2   member  stale   2m ago     0          20261130.144302.0-sha.75124e94  2026-11-30T15:13:27.697Z
```

| Status | When |
| --- | --- |
| `online` | Checked in within 90 seconds |
| `stale` | No check-in for three intervals: shown about 90–120 seconds after the last |
| `offline` | No check-in for 10 minutes |
| `removed` | `swamp serve member remove edge-2`: its credential stops working at once |

</v-click>

<!--
Tested live 2026-11-30: edge-2 stopped at 15:13:41 and showed stale at 15:15:28. The status change
was also saved as a new version of edge-2's swamp/serve-member data.

member remove has no confirmation prompt. The record stays, marked removed. To move a member to
another hub: remove it on the old hub, stop its serve, run swamp serve hub forget --yes on the
member, delete the federation block, then join the new hub. forget is refused while an instance
checked in within the last 2 minutes; a clean shutdown doesn't block it.
-->

---
hideInToc: true
---

# The same fleet in the `@swamp/serve-hub` app

<div class="grid grid-cols-2 gap-4">
<img src="/images/swamp-serve-hub-map.png" class="rounded border border-gray-600" alt="Serve hub fleet map: central in the middle showing 2 of 3 online, edge-1 and edge-2 on the online ring, edge-3 on the outer stale ring, and a footer reading 2 online, 1 stale, 1 needs attention" />
<img src="/images/swamp-serve-hub-panel.png" class="rounded border border-gray-600" alt="Serve hub table of central, edge-1, edge-2 and edge-3 with status, swamp version, mode, auth and TLS, and edge-1's panel open showing last check-in, instances, membership and its recorded fingerprint" />
</div>

```bash
swamp extension pull @swamp/serve-hub && swamp app approve @swamp/serve-hub
```

Online members sit nearest the hub, then stale, then offline. Pick a member for its configuration,
instances and history. The app reads; it never writes.

<!--
Screenshots taken 2026-11-30 from the tutorial setup with swamp 20261130.144302.0 and
@swamp/serve-hub 2026.11.29.2: hub central, edge-1 and edge-2 running, edge-3 stopped two minutes
earlier. Signed in to http://localhost:19600/dashboard with a token minted for user:alice, then
Open apps, Serve hub. F fits the whole fleet on the map; the Table view filters by status, mode,
auth, TLS, remote-only and "not on the hub's version".

Like every app, it waits as Pending until approved. It asks for federation:read and data:read.
Each viewer needs read on access:swamp/federation and data read on swamp/serve-member. Older
swamp showed a blank dashboard over plain HTTP to any host but localhost: lab #5224, marked shipped
2026-11-30. Still prefer HTTPS: plain HTTP sends the token in the clear.

Gotcha found while taking these: edge-1 had been disconnected with swamp serve hub forget but not
removed on the hub, so its rejoin was refused with name_taken ("a live member already has this
name"). Remove it on the hub first (swamp serve member remove edge-1), mint a new token, restart.
-->

---
hideInToc: true
routeAlias: serve-hub-60
---

# 60 serves, 49 online. How many need your attention?

Guess first: 11?

<v-click>

<div class="grid grid-cols-2 gap-4">
<img src="/images/stack72-serve-hub-60-2026-11.png" class="rounded border border-gray-600" alt="Serve hub fleet map with a hub in the middle, 49 of 60 serves online around it, 6 stale and 5 offline further out, and a list headed Needs attention, 16" />
<img src="/images/stack72-serve-hub-zoom-2026-11.png" class="rounded border border-gray-600" alt="The same map zoomed in on billing-ap-2: online, checked in 9 seconds ago, 5 workers, and marked in yellow as not on the hub's version" />
</div>

**16.** Five are offline and six are stale. The other five are **online but behind the hub's version**,
like `billing-ap-2`: checked in 9 seconds ago, ready, and running last week's swamp.

</v-click>

<v-click>

Stack72 wants to act on that list next: *"roll out updates, grant changes, config changes etc"*.
Today the hub only shows it.

</v-click>

<!--
Misconception: a green dot means nothing to do. Online answers "is the serve there?"; the version ring
answers "is the serve current?". Offline and stale members can be behind as well: billing-sa-2,
data-us-1, edge-ap-1 and ml-sa-1 are.

Source: swamp Discord #discussion, evening of 2026-11-26, three days before the preview release.
Stack72 posted the app as it grew, by the screenshot times: a table of five serves (00:18, "Well hello
little dashboard..."), a first map (00:29, "and yes this is a real app"), then this map (01:20, "it's a
serve hub with 60 nodes that have checked in") and the zoom (01:22). About an hour from first to last.
The placeholder member ids and commit hashes (00000000-..., aaaaaaaa) suggest test members, not 60
production serves.

"I am building the ability that you can centrally manage those central servers so swamp will be able to
roll out updates, grant changes, config changes etc. it's a command center for your swamp serve
instances."

The same thread, on repos instead of serves: keeb has "273 swamp repos its kind of a problem" and finds
it "weird that i need to have 270 swamp serves running". Stack72: "the inventory for these MUST be part
of the product", and "they can all run from the same" serve.
-->

---
hideInToc: true
---

# Why does federation need `serve.yaml` version 2?

`edge-2`'s old `serve.yaml` says `max-concurent-runs: 4`. What did version 1 do with that typo?

<v-click>

**Logged a warning and ignored it**, so the serve ran with no run limit at all. Version 2 has the
same settings, but refuses unknown keys. `hub join` refuses to write anything until you fix it:

```bash
swamp serve check-config
```

```text
Config version: 1
Ready for version 2: no (version 2 refuses unknown keys)
  • max-concurent-runs (did you mean max-concurrent-runs?)
...
Result: PASSED
```

Fix the key, then `swamp serve check-config --upgrade` adds `version: 2` and keeps every other
line. For a container image, a ConfigMap or a GitOps repo, `--upgrade --output -` prints the file.

</v-click>

<!--
Tested live 2026-11-30 with swamp 20261130.144302.0. Starting serve on the v1 file logs
"[WRN] Unknown key "max-concurent-runs" ... — ignoring" and starts anyway; check-config still
says PASSED on version 1. The same typo in a version 2 file stops serve at startup:
"Error: Unknown key federaton in serve config file ... (version 2 refuses unknown keys)".

hub join on the v1 file: "Error: Joining a hub needs serve.yaml version 2, which would refuse
max-concurent-runs (did you mean max-concurrent-runs?)". After the fix it moved the file to version
2 and added the federation block in one step.

Caution from the guide: fixing a misspelt key makes that setting start applying. Check each value
before correcting its key. Version 1 stays supported; to roll back, delete the version: 2 line.

This is the same check-config you ran in CI for webhook route files: run it on serve.yaml too.
-->

---
hideInToc: true
---

# Your turn: put a server behind `image-check`

1. Add `trigger.schedule: "* * * * *"` to `image-check` and start `swamp serve`.
   Watch `swamp data list swamp-image` gain a new `report` version every minute.
2. Delete `swamp.png`. Wait a minute. Read the latest report: `exists` should now be `false`.
3. Restart the server with a webhook route and trigger the route with the signed `curl` command.
4. Send the request again with a different secret, and confirm the server refuses the request.
5. Run `image-check` through the server with `--server ws://127.0.0.1:9090`, then find the run
   in the server's log.
6. Copy the repo to a second directory, point both at one `filesystem` datastore, run `image-check`
   in one copy, and read the new report version from the other.
7. Run `swamp dashboard` in the other copy: the step 6 run is there, with no server running.
8. Follow the tutorial "See Several Serves from One Hub": run a hub and a member on this machine,
   then change a setting on the member and find the change in the hub's history.

---
hideInToc: true
---

# The whole path, one more time

```mermaid {scale: 0.75}
flowchart LR
    A["<i>Agent or you write</i><br/><code>file_check.ts</code>"]
    L["<i>Local extension</i><br/><code>@training/file-check</code>"]
    S["<code>swamp serve</code><br/><i>schedule, webhook, API</i>"]
    C["<i>Collective</i><br/><code>@acme/file-check</code>"]
    T["Teammates<br/>and their agents"]

    A --> L
    L -->|"runs unattended"| S
    L -->|"rename + push"| C
    C -->|"trusted, auto-installed"| T
```

One behavior type, written once: running on a schedule on one machine, and installed on every
teammate's machine from the collective.

---
hideInToc: true
routeAlias: swamp-club-production
---

# How does the swamp team run swamp?

swamp-club's production is **giga-swamp**, the team's private infrastructure repo. Every piece
of production is a swamp behavior or workflow in it.

<div class="compact-table">

| This course showed | giga-swamp does |
| --- | --- |
| Behaviors and workflows in git | Clusters, droplets, DNS, buckets and releases |
| A <Link to="shared-data" title="shared datastore"/> | Runtime data in a DigitalOcean Spaces bucket |
| <Link to="three-am" title="swamp serve"/> with webhooks | `ops.swamp-club.com`: `/hooks/*` routes, five workers |
| Change the definition | *“Never change live workloads with `kubectl` edit/patch/scale.”* |

</div>

John Watson, who runs platform at Swamp, mapped it all from the repo: walk through it in 3D at
**[world.swamp-club.com](https://world.swamp-club.com/)**, or read the
[2D production map](https://world.swamp-club.com/diagram.html#architecture).

<!--
giga-swamp itself is private; everything on these slides comes from John's public map
(snapshot 2026-09-14) and his blog post. The point for the room: the swamp team runs its own
production the way this course has been teaching, with nothing extra on top.
-->

---
hideInToc: true
routeAlias: what-runs-where
---

# What runs where?

<ProdMap map="local-vs-cloud" class="mt-1 w-[94%] mx-auto" />

<div class="text-xs opacity-75 mt-1">
Swamp runs on your machines. swamp-club.com installs it, signs you in, hosts the registry and counts usage (<Link to="team-sees-data" title="your data"/>).
</div>

<!--
This is the slide to come back to whenever the production maps get confusing. Everything on the
left is yours, including swamp serve if you run one. The five lines in the middle are the only
traffic between your swamp and swamp-club.com, and only telemetry happens on every command
(opt out with swamp telemetry). Your agent's traffic goes to its model provider, not to swamp.
-->

---
hideInToc: true
---

# The swamp team is a swamp user too

<ProdMap map="two-owners" class="mt-1" />

<div class="text-xs opacity-75 mt-1">
giga-swamp is to the swamp team what your repo is to you. It also happens to deploy and run swamp-club.com, so the next maps show <b>their</b> swamp, running <b>their</b> production. None of it runs your workflows.
</div>

<!--
The common misreading: "swamp serve on GKE" in the production map is a hosted service that
runs my workflows. It isn't. It's the swamp team's own swamp serve, the same thing you started
in "Running Swamp as a Server", pointed at their own infrastructure. Both sides talk to
swamp-club.com the same way: registry, login, telemetry.
-->

---
hideInToc: true
---

# swamp-club production, one picture

<ProdMap map="architecture" class="mt-1 w-[92%] mx-auto" />

<div class="text-xs opacity-75 mt-1">
Simplified from John Watson's <a href="https://world.swamp-club.com/diagram.html#architecture">production map</a> (giga-swamp@main, snapshot 2026-09-14). Hover a box to trace its connections.
</div>

<!--
Walk it left to right. Customers and the swamp CLI come in through DigitalOcean; CLI binaries
come from a Cloudflare Worker in front of a Spaces bucket. The GCP half is the ops platform:
that's swamp serve, running the same kind of webhook-triggered workflows as image-check.
The giga-swamp datastore sits in the same Spaces account as the event lake.
-->

---
hideInToc: true
---

# Which parts of that picture does your swamp touch?

<ProdMap map="architecture" :highlight="['browser', 'cli', 'cfedge', 'worker', 'spaces', 'ingress', 'api', 'tele', 'atlas', 'clickhouse']" class="mt-1 w-[92%] mx-auto" />

<div class="text-xs opacity-75 mt-1">
Lit: what your swamp reaches (<Link to="what-runs-where" title="What runs where?"/>). Dimmed: the swamp team's own operations, their swamp serve included.
</div>

<!--
Map each lit box back to the earlier slide: the Worker and Spaces serve install.sh and the
binaries; swamp-club-api is your account, license and the extension registry (its data is in
MongoDB Atlas and a Spaces bucket); telemetry-api writes usage events to ClickHouse. Everything
on the GCP side, and Discord #ops, is the swamp team operating their own systems with swamp.
-->

---
hideInToc: true
---

# Who reads the alerts at 3 a.m.?

<ProdMap map="observability" class="mt-1" />

<div class="text-xs opacity-75 mt-1">
The swamp team's own swamp serve, triaging alerts about their own production: the pattern you'd copy, not a service you call. From the <a href="https://world.swamp-club.com/diagram.html#observability">production map</a> and John's <a href="https://blog.watson-labs.co.uk/typesafe-ai-alert-fatigue/">alert triage post</a> (18 Sep 2026).
</div>

<!--
Grafana and Axiom each post to their own signed webhook on ops.swamp-club.com. Both start the
same workflow, ops-signal-ingest, which dedupes the alert and then screens it. Only alerts the
screen calls actionable go to Claude for full triage and land in Discord #ops; the rest are
recorded as dismissals with the score, threshold and reason. The map (14 Sep) shows the Claude
step; the TypeSafe screen comes from John's post four days later.
-->

---
hideInToc: true
routeAlias: alert-triage
---

# 91% cheaper, 14.8% faster alert triage

> TypeSafe AI screens. Swamp routes. Claude gets the work worth paying for.
>
> — John Watson, [*91% Cheaper, 14.8% Faster Alert Triage with TypeSafe AI & Swamp*](https://blog.watson-labs.co.uk/typesafe-ai-alert-fatigue/)

<div class="compact-table">

| Step | Who | Cost |
| --- | --- | --- |
| **Screen** | TypeSafe's small model: *a real, actionable problem?* | ~99.9% less than Claude |
| **Route** | The swamp workflow: threshold, then record the decision | Plain code |
| **Triage** | Claude: classify, correlate, explain, suggest a fix | Escalated alerts only |

</div>

One Claude triage costs as much as 1,365 screens. It's the <Link to="cheap-model" title="cheap model inside a harness"/>
pattern: *“Without Swamp, you have a score. With it, you have an operational system.”*

<!--
The headline 91% and 14.8% are John's before/after averages for the whole triage path. The swamp
team uses the same screen-then-triage pattern for automatic issue triage as well as ops alerts.
-->

---
hideInToc: true
routeAlias: keeb-grafana-dashboards
---

# Grafana dashboards as code: does an agent make them less painful?

> grafana boards as code has never been fun so far, due to them having infinite features — bixu

<div class="grid grid-cols-[3fr_2fr] gap-4 items-start">
<img src="/images/keeb-grafana-first-dashboard.png" class="rounded border border-gray-600" alt="keeb's first Grafana dashboard for his homelab web server: requests per second, total requests, error rate, unique IPs, requests over time by status class, a status-code donut, requests by host, p50/p95/p99 response time, and tables of top paths, IPs and user agents" />
<div>

<v-click>

keeb: *“it does, its so good.”* He gave his agent structured logs and a Grafana endpoint, and
the agent wrote this dashboard with swamp: *“that dashboard was generated using swamp.”*

The swamp side is his extension [`@keeb/grafana`](https://swamp.club/extensions/@keeb/grafana):
Grafana dashboard and alert management through the API.

> it might ony take 30 min to build a grafana model, but i can grab keebs' model in 30 seconds
> — bixu

</v-click>

</div>
</div>

<v-click>

<div class="text-sm mt-2">

**A second opinion:** Marc Netterfield of Grafana Labs rates AI as only okay at dashboards, but very fast.

</div>

</v-click>

<!--
From the swamp Discord, 5 March 2026, 6:47–7:59 PM. keeb asked bixu "did my grafana extension work
for you?"; bixu's worry was the quote at the top. Ask the room to guess before the click.
bixu's follow-up: "good enough that you feel comfortable editing boards with your agent, or is it
more like 'codify this thing i tweaked in the ui'?" keeb answered with his LinkedIn post (the
screenshot, 15 Feb 2026: "Give it some structured logs. Point it at a grafana endpoint. Voilà.
Good foundational dashboard."). He fed a comment from his second post into his Claude prompt and
"it made my dashboards better". That evening he updated @keeb/grafana for bixu's use case: the
extension is a building block (see "Do you swamp repo init every folder you touch?"), so one fix
reaches everyone who pulls it. Source: github.com/keeb/swamp-grafana.
The second click: Marc Netterfield (Advisory Solutions Engineer, Grafana Labs) commenting on keeb's
15 Feb 2026 LinkedIn post. He has built dashboards for over a decade and starts his own from
Grafana Assistant. Use it to ask whether "fast" is the same as "good": the agent gets a
foundational dashboard in minutes, and a person who knows the data still decides what belongs on it.
-->

---
hideInToc: true
routeAlias: keeb-grafana-bans
---

# A scanner hammers your website. Who bans the IP at 3 a.m.?

<div class="grid grid-cols-[3fr_2fr] gap-4 items-start">
<img src="/images/keeb-grafana-burst-dashboard.png" class="rounded border border-gray-600" alt="keeb's Grafana dashboard over the last three hours: 3.68K requests from 99 unique IPs, and a red box around a burst of about 60 requests per second just after 10:00 in the requests-over-time panel" />
<div class="text-base">

The red box: one IP, about 125 requests in a burst, probing keeb.dev for exposed config files,
database dumps and admin panels.

<v-click>

A swamp workflow, every 15 minutes. keeb worked with swamp to block that IP, then to automate the
check. Now any client that searches for vulnerabilities, sends over 100 requests in a very short
window, or sends an error flood is banned automatically.

*“less than 15 minutes to implement.”*

</v-click>

</div>
</div>

<!--
From keeb's LinkedIn post (shared on the swamp Discord, 5 March 2026): "Over the weekend I set up
centralized logging and metrics for all of the infrastructure I run for fun. When you expose a
website to the internet, bad actors soon follow." Ask the room first: a person watching the
dashboard? An alert that pages someone? keeb's answer is neither: the dashboard shows the burst,
and a scheduled swamp workflow (trigger.schedule under swamp serve, like image-check) bans the
next one with no person involved. Same pattern as the swamp team's alert triage a slide earlier,
on one person's homelab.
-->

---
hideInToc: true
---

# Your turn: explore Swamp World

Open **[world.swamp-club.com](https://world.swamp-club.com/)** (sign in with your swamp club
account), or the [2D map](https://world.swamp-club.com/diagram.html) if you'd rather not walk.

1. Follow a `swamp` CLI telemetry event from your laptop to where it's stored.
2. Where does a new `swamp` binary come from when you install it?
3. Find the swamp workflow that runs when Grafana fires an alert. What starts it?
4. Where does giga-swamp keep its runtime data? Which slide in this course set that up?
5. Which systems on the map are retired? How would you tell from the repo?

Finish the expedition to earn the **Swamp Explorer** badge on your swamp club profile.

<!--
Answers: 1) CLI → DO load balancer → Traefik → telemetry-api → ClickHouse. 2) artifacts.swamp-club.com,
a Cloudflare Worker over a Spaces bucket. 3) ops-signal-ingest, started by the signed
/hooks/grafana-alerts webhook on swamp serve. 4) A Spaces bucket, the shared-datastore slides.
5) The map's "Not prod" section: retired or rollback-only behaviors kept in the repo.
-->

---
layout: section
---

<div class="phase-badge">Phase 3 · Automate what you repeat</div>

# Your Data

<!--
Three questions every security or compliance reviewer asks: where did this value come from,
where is it stored, and who else can see it. Swamp has a short answer to each. The slide titles
are those questions; ask the room for a guess before showing each answer.
-->

---
hideInToc: true
routeAlias: provenance
---

# Where did this report come from?

Run `image-check` as a workflow, then ask for the report:

```bash
swamp data query 'modelName == "swamp-image" && name == "report"' --json
```

```json
{
  "version": 9,
  "createdAt": "2026-10-04T23:56:55.855Z",
  "modelName": "swamp-image",
  "ownerType": "model-method",
  "workflowRunId": "6b292885-58ce-4f12-ab53-54571f242158",
  "workflowName": "image-check",
  "stepName": "check",
  "source": "step-output",
  "tags": { "initiatedBy": "user:taylor", ... }
}
```

This record is **provenance**: which behavior, which workflow run and which step produced the data,
who started the run, and when. `swamp data versions` adds a SHA-256 checksum of each version.

---
hideInToc: true
---

# Ask provenance questions

Every earlier version is still there:

```bash
swamp data versions swamp-image report      # every version, with time and checksum
```

Provenance fields are searchable with the same CEL you met in workflows:

```bash
swamp data query 'workflowName == "image-check" && stepName == "check"'
```

```text
│ name   │ modelName   │ specName │ dataType │ version │ size │
│ report │ swamp-image │ report   │ resource │ 9       │ 107B │
```

Questions you can now answer from the record instead of from memory:

- Which workflow run produced the checksum `install` trusted?
- Did the 3 a.m. scheduled run or a person produce this report?
- Has this data changed since last week? Compare checksums across versions.

---
hideInToc: true
---

# Where is your data stored?

Everything swamp stores is on **your** machine, in your repo or your home directory:

| Path | What's there | Git? |
| --- | --- | --- |
| `models/`, `workflows/`, `extensions/` | Your settings and code | Yes |
| `.swamp/data/.../<name>/<version>/raw` | Every version of every piece of data | No |
| `.swamp/secrets/` | Vault secrets, encrypted with a local key | No |
| `~/.config/swamp/telemetry/` | Usage events, until each one is sent | No |
| `~/.config/swamp/identity.json` | A random ID for this machine's user | No |

`.swamp/` stays out of git, so data stays on the machine that ran the workflow, unless you
choose a shared datastore you own (<Link to="shared-data" title="Does your laptop see the 3 a.m. runs?"/>).

---
hideInToc: true
routeAlias: team-sees-data
---

# Can the swamp team see your data?

<v-click>

**No.** Swamp runs on your machines, and your data never goes to the swamp team.

From the swamp team, answering SOC 2 questions:

> We don't receive or store any customer data in Swamp, and since Swamp Club is not a SaaS, we
> believe SOC 2 and similar compliance standards don't apply to our service. In short, we sell a
> software license, not a subscription to a service.

| What leaves your machine | Where to | When |
| --- | --- | --- |
| Usage data (telemetry) | Swamp Club | Every command, unless you opt out |
| Extension searches, pulls and pushes | The extension registry | Only when you run those commands |
| Your login | Swamp Club | `swamp auth login` |

One more path to remember: **your agent** sends what the agent reads to the agent's own
model provider. That's between you and your agent's provider, not swamp.

</v-click>

---
hideInToc: true
---

# What does usage data tell the swamp team?

You ran `swamp behavior create command/shell host-facts --global-arg 'run=uname -a'`.
Which parts reach the swamp team?

<v-click>

Each command writes one event to `~/.config/swamp/telemetry/`, one spool for all your repos, and
removes the event once it's sent. A real event (swamp 20261022, trimmed):

```json
{
  "invocation": { "command": "model", "subcommand": "create",
                  "args": ["command/shell", "host-facts"], "optionKeys": ["--global-arg"] },
  "durationMs": 15, "swampVersion": "20261022.021804.0-sha.983e2929", "platform": "darwin",
  "invocationContext": { "detectedAiTool": "claude", "agentSessionDetected": true,
                         "externalVaultConfigured": false, "externalDatastoreConfigured": false }
}
```

- **Sent:** the command and flag names, success or failure, duration, swamp and Deno versions, OS,
  your agent, and **names**: behavior types, definitions, methods, workflows.
- **Not sent:** flag **values** like `run=uname -a`, paths, URLs, data, secrets, files, output.

Names leave your machine, so pick them knowing that. `swamp telemetry stats` summarizes your own.

</v-click>

<!--
Policy, from src/cli/telemetry_invocation.ts (swamp-club#2817): "names, ids, queries and types are
not sensitive — they are how a user refers to things, not the things themselves. Filesystem paths
and input values are sensitive." Older swamp (April 2026) sent definition names as <REDACTED>, and
kept the spool in each repo's .swamp/telemetry/; a repo upgraded from that layout has its unsent
entries moved to the global spool. Captured by pointing SWAMP_TELEMETRY_ENDPOINT at a closed port so
the event stayed in the spool. Jamie Stormbreaker (reset.dev, "Setting up Swamp in a C# and Unity
shop", 23 October 2026) did the same by blocking the network, and for this reason keeps swamp in
one operations repository, "never in a game repository or a client's": behavior names reach the
vendor. The manual lists every field.
-->

---
hideInToc: true
---

# Opt out of usage data

Pick the scope you need:

| Scope | How |
| --- | --- |
| One command | `swamp workflow run image-check --no-telemetry` |
| You, in every repo | `swamp config set telemetry.collection disabled` |
| A shell, a CI job or a whole machine | `SWAMP_NO_TELEMETRY=1` or `DO_NOT_TRACK=1` in the environment |
| Everyone using this repo | `telemetryDisabled: true` in `.swamp.yaml`, committed |

With any of these set, swamp records nothing in `.swamp/telemetry/` and sends nothing to
Swamp Club. Outside a swamp repo, swamp collects no usage data at all.

---
layout: section
---

<div class="phase-badge">Beyond the three phases</div>

# Next Steps

<!--
A pattern from the swamp community for using expensive and cheap models together.
-->

---
hideInToc: true
routeAlias: cheap-model
---

# Does every task need your most expensive model?

Blake Irvin (bixu), on the swamp Discord:

> Recommend building a Swamp harness (ie extension/models) with your god models first, then
> sticking the cheap models inside that constraint. Seems to be viable so far.

| | Who | Does what |
| --- | --- | --- |
| **Build** | Your strongest, most expensive model | Writes the behavior types, schemas, tests and workflows: the **harness** |
| **Run** | A cheaper, faster model | Creates behaviors, runs workflows, reads data, **inside** the harness |

The expensive model's judgment is spent once, on the code that sets the rules.
Every day after that, a cheap model does routine work that the harness checks, including
assembling one-off workflows from your methods (<Link to="workflow-size" title="How big should a workflow be?"/>).

---
hideInToc: true
---

# Why can a small model be trusted inside the harness?

Everything this course built is a constraint the small model can't talk its way past:

| Constraint | What the constraint stops | Seen in |
| --- | --- | --- |
| Zod schemas | Bad settings, before any code runs | <Link to="bad-settings" title="Bad settings"/> |
| `dependsOn` | A step running on a failed step's output | <Link to="impossible-version" title="Impossible version"/> |
| `verify` step | “It ran” passing as “it works” | <Link to="broken-binary" title="Broken binary"/> |
| Unit tests | Logic changes that quietly break a method | <Link to="test-catches-bug" title="Test catches a bug"/> |
| Allowlist, `swamp audit` | Unasked runs, working around swamp | <Link to="allowlist" title="Can the agent run a workflow?"/> |

A small model makes more mistakes; inside the harness, they fail loudly instead of shipping.

The harness also knows which viu file fits this machine and what ran last time, so the small
model can finish a task it couldn't work out alone: <Link to="agent-first" title="written for agents first"/>.

---
hideInToc: true
---

# Step 1: build the harness with your strongest model

```bash
cd swamp-thing
claude --model opus
```

```text
Build a swamp behavior type, @acme/file-check, that checks a file exists and is at
least minBytes big. Use tight Zod schemas, write unit tests that cover the
boundary, and add a workflow image-check with a verify step. Don't publish yet.
```

Before you hand off, review what you got, the same way the course did:

- Read the **test names** first: the names list what the model thought could go wrong.
- Break the harness on purpose: bad settings, a missing file, an impossible input.
- Publish to your **collective**, so the small model's sessions get the same code.

---
hideInToc: true
class: compact-table
---

# Step 2: day-to-day work on a cheaper model

```bash
claude --model haiku
```

```text
Set this new laptop up to show swamp.png in the terminal.
Also check that logo.png is at least 1 KB, every hour.
```

Everything the small model needs is already in the harness:

| The small model runs | Allowed? |
| --- | --- |
| `swamp behavior type describe @acme/file-check` | Yes, on the allowlist |
| `swamp behavior create` for `team-logo` | Yes; the schema checks the settings |
| Adds `trigger.schedule` to the workflow | Yes; `workflow validate` checks it |
| `swamp workflow run terminal-image-setup` | Asks you first; `verify` proves viu rendered |
| `swamp workflow run image-check` | Asks you first |

No new TypeScript. The small model only fills in settings the harness already defines.

---
hideInToc: true
---

# Lock the harness while the small model works

Deny edits to the harness and publishing, for this session only:

```bash
claude --model haiku \
  --disallowedTools "Edit(extensions/**)" "Bash(swamp extension push:*)"
```

Then tell the small model what to do at the edge. Add a line to `CLAUDE.md`, **outside**
swamp's managed section:

```markdown
If a task needs a new method, a schema change or anything under extensions/,
stop and say so. Don't work around the harness with shell commands.
```

When the small model stops, that's the signal to go back to step 1: open a session with the
big model, extend the harness, and hand off again.

---
hideInToc: true
---

# Your turn

1. With your strongest model, build `@acme/file-check` (or extend `@training/file-check`) until
   the tests and the `verify` step cover what you care about.
2. Start a cheap-model session with the harness locked. Ask the session for three routine
   changes: a new file to check, a new schedule, a one-off run.
3. Ask the cheap-model session for something the harness can't do, such as checking a file's
   checksum. Does the session stop, or try to work around the harness?
4. Run `swamp audit`. Any `direct` lines are places the small model went around swamp.

**Keep learning:** the swamp manual at <https://swamp.club/manual>, the extension registry
(`swamp extension search`), and the source at <https://github.com/swamp-club/swamp>.

---
layout: section
routeAlias: software-factories
---

<div class="phase-badge">Beyond the three phases</div>

# Software Factories

<!--
Based on Adam Jacob's talk "How to build a software factory" (Swamp Club, 2026):
https://www.youtube.com/watch?v=BL561UDdeoA
Slides: https://swamp-club.com/slides/software-factory-2026/index.html

The section opens on the misconception (skills make agents follow a process), builds a factory
by hand, and cuts away to DDD and UAT only when the factory needs them.
-->

---
hideInToc: true
routeAlias: skills-vs-software
---

# Skills don't build trust. Software does.

Your `CLAUDE.md` says “always run the tests.” Did the agent run them? Statement 2 of the <Link to="quick-check" title="quick check"/> said a good skill makes the agent follow your process.

From Adam Jacob's talk, *How to build a software factory*: skills add context, and a model does its best to follow them. But “did you run the
tests?” can't depend on a model's best effort.

> Using skills to describe processes you want followed is the most expensive for loop in history,
> and it sometimes will just… not run.

| Instead of | Do this |
| --- | --- |
| A skill that says “always run the tests” | **Software** that refuses to move on until the tests passed |
| A skill that describes your process | A **state machine** the agent has to step through |
| Trusting the agent's report | **Recorded evidence** the next step checks |

That's the idea behind this whole course: <Link to="agent-fit" title="the agent provides intelligence, swamp provides structure"/>.
A software factory applies the same idea to writing software itself.


<!--
Not "skills are useless": skills are context, and swamp tests that context like code (Paul Stack,
"Skills Are Context, and Context Needs Tests"; see How Swamp Is Built). Tests make a skill more
likely to load at the right moment. Tests still don't make the agent follow the skill, which is
why the process belongs in software.
-->

---
hideInToc: true
routeAlias: skills-best-effort
class: compact-table
---

# Your agent ignores `AGENTS.md`. Write more instructions?

Dieter_be (21 Nov): *"why is it such a struggle to get codex to honor instructions in AGENTS.md
about trivial things"*. Guess first: what did the swamp Discord do instead of writing more?

<v-click>

<div class="text-sm">

| The problem | What people built |
| --- | --- |
| Agents read swamp data with `jq` or Python, not `swamp data` (bixu, 20 Nov) | `@keeb/claude-maker`: a `CLAUDE.md` generated from the repo's own workflows and behaviors |
| The agent skips what the instructions ask for (Dieter_be) | `@svendowideit/meta-factory`: scores an extension's docs 0–100; the agent works to raise the score |
| Docs the agent wrote about swamp were wrong (kimberlyg, 20 Nov) | A graphify knowledge graph of the swamp source; her agents read the graph first |
| A skill runs a job you repeat | `@keeb/skill-converter`: turns the skill into a swamp workflow |
| swamp's own skill wasted turns | Stack72 measured it: read turns 30 → 20, cost 24% lower (29 Nov) |

</div>

webframp: *"Skills are best effort at best. Each harness handles them differently. Turning skills
into swamp behaviors make them more predictable."*

</v-click>

<!--
Misconception: when the agent ignores an instruction, the fix is a clearer or longer instruction.
Every fix here moves the rule out of prose: into a generated file built from what the repo
really holds, a score the agent can check, or a workflow that runs the same way each time.

Sources, swamp Discord #discussion. bixu 2026-11-20: "one thing agents struggle with is trying to
read swamp data directly using things like python or jq instead of calling `swamp data`"; keeb:
"in my setup the data is always read via swamp data". Dieter_be 2026-11-21: "just feels silly i
have to engineer a 'factory' or whatever it needs to be called, just to get my agent to follow my
agents.md better". mellens: "the agents seem to do better at using behaviours than honouring
skills and AGENTS.md". SvenDowideit on his meta-factory: "it generates a metric out of 100, and
tells the agent i want higher" (@svendowideit/meta-factory 2026.11.27.1: "the documentation
quality gate for swamp extensions").
kimberlyg 2026-11-20: "I've added a graph (with graphify) to my clone of the swamp repo. I make my
agents read the graph first. I do this instead of letting the agents rely on their own memory or
docs that they write for our projects, because Claude YOLO'd a huge amount of how swamp runs, so
it's docs are wrong." The wrong docs were her agent's, not swamp's; the cause was an agent that
read only the router part of the swamp skill (see "Did your agent read the guide"). graphify is an
open-source tool that turns a folder of code and docs into a queryable knowledge graph for coding
agents. Same move as the deck's "verify in the source" habit: the code is the record. Caveat:
rebuild the graph after each swamp update, or it goes stale.
keeb 2026-12-07, @keeb/claude-maker (2026.12.06.2 on 2026-12-14): "it auto-generates a claude.md
based on available workflows and behavior definitions... this increases accuracy, specifically of
data reading, and behavior routing". webframp replied with the quote on the slide.
keeb 2026-12-12 to someone who wanted to save tokens: "tell swamp to use this extension
@keeb/skill-converter and to convert a skill or two... describe the outcome you want, end to end"
(2026.10.15.2: "Convert Claude Code skills into swamp workflows").
Stack72 2026-11-29: "inefficiencies in our SKILL.md that we ship... Measured result (10 runs per
task): read turns 30 → 20 (33% fewer), cost 24% lower, every answer correct, and 10/10 guardrail
runs searched before building."
keeb 2026-12-10, on a conference talk praising wrapping things in skills: good "until you're done
[experimenting] and just want it to work". keeb 2026-12-08: "Determinism where it matters, the
magic black box where it doesn't." keeb 2026-11-22: be explicit: "build me a swamp extension to
do x, use swamp to do y".
See also "Did your agent read the guide, or only the router?" (kimberlyg's lab #4982), and "What did
swamp's own instructions cost the agent?" for what Stack72 changed.
-->

---
hideInToc: true
routeAlias: lifecycles
---

# Who stops `apply` before the change is reviewed?

Since December a behavior type can declare a **lifecycle**: its states, and which method moves it
from one state to the next.

```ts
lifecycle: {
  states: ["draft", "in_review", "approved", "applied"],
  transitions: {
    submit:  { from: ["draft"],     to: "in_review" },
    approve: { from: ["in_review"], to: "approved" },
    reject:  { from: ["in_review"], to: "draft" },
    apply:   { from: ["approved"],  to: "applied" },
  },
},
```

Guess first: the agent runs `apply` on a change that is still a `draft`. What happens?

<v-click>

```text
$ swamp behavior run dns-cutover apply
Error: Method "apply" cannot run on "dns-cutover" in state "draft".
       Methods allowed from it: submit (to "in_review").
```

Swamp refuses the run, whatever a skill says. Stack72: *"It's no longer controlled by the agent,
it's controlled directly in swamp."*

</v-click>

<!--
Misconception: a process an agent must follow (review before apply) needs a skill, a gate step in
every workflow, or a check the agent remembers. A lifecycle puts the order in the behavior type,
so every caller (the CLI, a workflow, serve, an app, an MCP client) hits the same gate. This is
the "state machine the agent has to step through" from "Skills don't build trust".

Tested 2026-12-14 on swamp 20261214.174607.0: @training/change in extensions/behaviors/change.ts,
four methods (submit, approve, reject, apply) that each return { dataHandles: [] }, and the block
on the slide on `export const behavior`. `swamp behavior type describe` showed the lifecycle with
"Initial: draft" (the first state, by default) and "Final: applied" (derived: no transition leaves
it). apply from draft was refused with the message on the slide (one line in the terminal). submit,
approve, apply then ran; `swamp behavior get dns-cutover` showed "State: applied (final)" and
"Allowed methods: none"; apply again: "No method runs from this state."

Rules (design/enablers/lifecycles.md, generally available, last verified 2026-12-12): read and
list methods always run; a method with no kind is mutating; each transition writes a version of
the reserved _lifecycle resource (state, previousState, method, runId); the gate runs after the
behavior lock, before pre-flight checks and before a step goes to a remote worker, and skip-check
flags don't bypass it. `swamp behavior lifecycle set` repairs a state by hand. An extension can
attach a lifecycle to a type it doesn't own, selecting definitions by name or tags. Timers ("in review
for 72 hours, run escalate") and triggers (a schedule, or another behavior's transition) need no flag
since 2026-12-15 (swamp PR #4390); they fire only under `swamp serve`. See the next slide.

Stack72, swamp Discord 2026-12-12: "Swamp has a built in state machine now! You no longer need to
hide this behind data commands". 2026-12-13: "this is the stepping stone for a new set of factory
Lego blocks. And for our ops flow going to be very important as we can lock down flows for SOC2
processes. It's no longer controlled by the agent, it's controlled directly in swamp."
-->

---
hideInToc: true
routeAlias: lifecycle-timers
class: compact-table
---

# The change sat in review for 72 hours. Who notices?

Add an `escalated` state and an `escalate` method, then let the lifecycle act by itself:

```ts
timers:   [{ in: "in_review", after: "72h", run: "escalate" }],
triggers: [{ on: { transition: { to: "approved" } }, run: "apply" }],
```

Your laptop has the only copy of swamp, and no server is running. Hour 73: what happens?

<v-click>

**Nothing.** `swamp behavior get` still says `armed`, but only `swamp serve` fires timers and triggers.

| When | What happened in our test, with a 1-minute timer |
| --- | --- |
| The server starts, and the timer is overdue | `escalate` ran once, about 30 seconds later |
| The server is already running | `escalate` ran after 82 seconds, not 60 |
| Someone runs `approve` | `apply` ran by itself, 2 min 38 s later |

Read the trigger again: **approving now deploys.** The approval is the last human decision.

</v-click>

<!--
Misconception: a timer in the behavior type runs by itself, wherever the type is. The type only declares
the timer; the leading `swamp serve` checks every 30 seconds and runs the method.

Tested 2026-12-16 on swamp 20261216.123741.0 (macOS, one serve, no token sign-in): the change type from
the previous slide plus `escalated`, `escalate: { from: ["in_review"], to: "escalated" }`, and "escalated"
added to approve's `from`. The test used `after: "1m"`, the shortest allowed, instead of 72h. Escalate
also ran after a restart with the timer about 18 minutes overdue. A schedule trigger,
`{ on: { schedule: "* * * * *" }, in: ["escalated"], run: "remind" }`, ran on the minute.

Why `apply` took so long: the swamp skill says a transition made by a person's run is noticed "within
about five minutes". Don't use a trigger where seconds matter.

From the docs, not tested: a timer runs at most once per entry into its state; a firing that ran and
failed is not retried (repair with `swamp behavior lifecycle set`); `maxLate: "1d"` skips a firing that
is too late; missed schedule slots are not caught up; a trigger can watch another behavior type.

To stop them: `swamp serve --no-lifecycle-timers` (tested) or `--no-lifecycle-triggers`. With token sign-in
both may run methods with no grant, so a team that wants a human to run `apply` should leave the trigger
out or add a deny grant.
-->

---
hideInToc: true
routeAlias: freebsd
---

# Can the agent just add FreeBSD?

A new requirement for the same automation:

> **Make `terminal-image-setup` work on FreeBSD too.**

One more line in `resolve`?

<v-click>

The files viu 1.6.1 publishes:

```text
viu-aarch64-apple-darwin            viu-x86_64-apple-darwin
viu-aarch64-unknown-linux-musl      viu-x86_64-unknown-linux-musl
viu-arm-unknown-linux-musleabihf    viu-x86_64-pc-windows-msvc.exe
viu-armv7-unknown-linux-musleabihf
```

No FreeBSD build, so `resolve` has nothing to pick. Build from source? Use a package? Fail with a
clear message? Each choice changes `install`, the checksum check and `verify`.

That's a decision with trade-offs: a plan, a review, tests and a person's approval. This section
builds the factory that makes the change, as work item **ISSUE-1**.

</v-click>

<!--
The second A plot, for everything beyond the three phases. Asset list checked against the GitHub
releases API on 2026-10-10. Don't settle the design here: the plan stage does that.
-->

---
hideInToc: true
---

# What is a software factory?

Adam Jacob's definition, from *How to build a software factory*:

> The socio-technical system by which software is produced and shipped to users.

You already have one: your development process, plus CI/CD, from “idea” to “shipped.”

An **AI software factory** changes your job:

- **You stop writing the software.** Instead you build the system that writes it.
- You define the architecture, the standards, the tests, and how you ship.
- You iterate on the factory until you trust it.

How often can one developer ship with a factory? Guess for 30 days.

<v-click>

At Swamp Club, one developer, Paul Stack, shipped swamp **349 times in 30 days**, with an average
of 4 hours from a filed bug or feature to the fix.

</v-click>

<div class="text-xs opacity-70 mt-1">

Source: Adam Jacob, [How to build a software factory](https://www.youtube.com/watch?v=BL561UDdeoA), Swamp Club, 2026

</div>

---
hideInToc: true
routeAlias: factory-sdlc
---

# Ask five people what a software factory is

> If we had five people on this podcast, they would give you five different answers.

Adam's answer, and the swamp community's: take your SDLC, everything from deciding what goes in
the product to running it in production, and hand **as much of that loop as possible** to agents.
People stay at the inputs, the outputs, and a few spots in the middle.

- **No two factories are the same.** A product is good because of its decisions: architecture,
  how it looks and feels. The factory encodes those decisions, so it's as unique as the product.
- **The inputs differ.** Some teams feed a factory a queue of tickets to run to completion. Swamp
  keeps a small backlog, or none, and standardizes how the software gets made.
- **That's why it's more than a bag of skills.** The structure is what makes it safe to say what
  the product should do and trust the system to get the internals right.

<div class="text-xs opacity-70 mt-1">

Source: Adam Jacob on Syntax, [WTF is a Software Factory?](https://www.youtube.com/watch?v=aYz9G3__Z4g&t=662s) (11:02)

</div>

---
hideInToc: true
---

# Isn't a software factory just a slop factory?

<v-click>

It is, if nothing else changes:

> Same scrum, same meetings as last year, only now we're firing thousand-line PRs that were written
> with Claude, that no one understood, that are poorly aligned to the outcome.

Adam compares that to big-wave surfing: stuck in the breakers, never getting past them.

> The way out of that process, paradoxically, is more AI, not less. More automation, more
> structure, more of the system getting designed.

A factory is a **systems design** problem. Every gate, review lane and test in this section is
structure: what turns faster code into code you can trust.

</v-click>

<div class="text-xs opacity-70 mt-1">

Source: Adam Jacob on Syntax, [WTF is a Software Factory?](https://www.youtube.com/watch?v=aYz9G3__Z4g&t=1052s) (17:32)

</div>

<!--
Misconception: "software factory" means "generate more code faster." Adam: people feel it's a slop
factory because that's their lived experience. Offering to make the slop factory go faster gets
"absolutely not," and they're right.
-->

---
hideInToc: true
routeAlias: who-owns-it
---

# Nobody read the diff. Who owns the code?

> Final code review is dead. Accountability will never die.

- **LGTM was already failing.** No reviewer reads every library a team depends on, and agents now
  write more than any team can read.
- **Your agent has no skin in the game.** It can't stake a reputation, answer for a failure or
  maintain the code. Once a person accepts the output, the person and the company own it.
- **Review moves inside the process:** independent challenge while work can still change, then an
  *accountable handover* of intent, decisions, evidence and open risks to the person who signs.
- **The poisoned-cake rule:** *“No outside cakes come onto the Factory floor.”* A polished change
  is owned only if it was made through your factory, with a known origin and a record.

The record is an **accountability ledger**: intent, handoffs, evidence, gate decisions, approvals.
In swamp, that's the data every run saves.

<div class="text-xs opacity-70 mt-1">

Source: Hassan et al. (incl. Paul Stack), [The Software Engineering Factory](https://sailresearch.github.io/sail-website/data/pdfs/2026_The_Software_Engineering_Factory_Engineering_Accountability_and_Control_in_the_Age_of_Abundant_Code.pdf), 2026, §1 and Principle 4

</div>

<!--
Why "poisoned cake": the 2024 XZ backdoor was spread over innocent-looking contributions, and the
2020 "hypocrite commits" patches tested whether harmful changes pass Linux kernel review. AI makes
that kind of Trojan horse cheap. External dependencies are fine as ingredients, but they enter
through the factory's protocols. "Abundant agentic output creates an organizational
denial-of-service attack."
-->

---
hideInToc: true
routeAlias: same-model-better-factory
class: compact-table
---

# Same model. Does the factory matter?

Two measured results in the paper:

| | Without a factory | With a factory |
| --- | --- | --- |
| **Alibaba code review**, 200 real PRs | One agent with a detailed review skill: cut corners on big changes | Code picks the files and rules, bounded reviewers, a reflection gate drops weak findings: **better precision, ~1/9 the tokens** (lower recall, on purpose) |
| **NL2RepoBench**, 104 apps from a spec, GLM-5, ~100 min each | One long conversation told to test and fix: **19.8%** of tests pass, **8** apps complete | Understand → skeleton → implement → audit, fresh context per stage, a pytest gate: **52.9%**, **27** complete |

The factory spent about 2.4× the tokens for 2.7× the pass rate: reliability bought with compute,
not a free gain. It also kept state at stage boundaries, so a crashed stage retried instead of
starting over (*durable execution*).

<div class="text-xs opacity-70 mt-1">

Source: Hassan et al. (incl. Paul Stack), [The Software Engineering Factory](https://sailresearch.github.io/sail-website/data/pdfs/2026_The_Software_Engineering_Factory_Engineering_Accountability_and_Control_in_the_Age_of_Abundant_Code.pdf), 2026, §3

</div>

<!--
Stated limits from the paper: test pass rate is a proxy for correctness, not maintainability; one
benchmark, one model, one protocol. With every infrastructure-affected assignment removed, the
factory still led 57.5% to 39.0%. Only 5 of its 27 complete solutions passed in the single-shot
run: the gain came from controlled iteration, not first-try correctness. The paper doesn't say
which of its three factory implementations ran NL2RepoBench.
-->

---
hideInToc: true
routeAlias: se-factory-principles
class: compact-table
---

# Ten principles for a software factory

<div class="grid grid-cols-[2fr_3fr] gap-6 mt-1">
<div>

<img src="/images/se-factory-manifesto.png" class="max-h-90 mx-auto rounded" alt="The Software Engineering Factory Manifesto: 10 shared principles" />

</div>
<div class="text-sm leading-tight">

Three implementations, including **swamp**, agree on ten principles:

| Principle | In this course |
| --- | --- |
| 1 Engineer trust | <Link to="skills-vs-software" title="Software, not skills"/> |
| 2 Face the mess | <Link to="review-failed" title="Failures are recorded"/> |
| 3 Cast the minds | <Link to="delegation-size" title="Size the delegation"/> |
| 4 Own what you shape | <Link to="who-owns-it" title="Who owns the code?"/> |
| 5 Stage and type | <Link to="what-is-a-factory" title="Stages in stagecraft"/> |
| 6 Gate and steer | <Link to="gate-or-steer" title="Gate or steer?"/> |
| 7 Price it | <Link to="delegation-size" title="Rigor matches risk"/> |
| 8 Open the floor | <Link to="stagecraft" title="Watch the studio"/> |
| 9 Anticipate, challenge, contain | <Link to="expect-shortcuts" title="Expect shortcuts"/> |
| 10 Start now and compound | <Link to="never-finished" title="Never finished"/> |

</div>
</div>

<div class="text-xs opacity-70 mt-1">

Source: Hassan et al. (incl. Paul Stack), [The Software Engineering Factory](https://sailresearch.github.io/sail-website/data/pdfs/2026_The_Software_Engineering_Factory_Engineering_Accountability_and_Control_in_the_Age_of_Abundant_Code.pdf), 2026, §4, manifesto by the authors

</div>

---
hideInToc: true
---

# The parts of a factory

```mermaid {scale: 0.6}
flowchart LR
    P["<i>Plan</i><br/>adversarial review"]
    A(["<i>Human</i><br/>approves plan"])
    B["<i>Build + test</i><br/>rework until green"]
    R["<i>Code review</i><br/>adversarial"]
    M(["<i>Human</i><br/>approves merge"])
    F["<i>Artifact</i><br/>binary, container, site"]
    U["<i>UAT</i><br/>black-box tests"]

    P --> A --> B --> R --> M --> F --> U
    R -->|"critical findings"| B
```

Humans approve the plan and the merge, and nowhere else. An outcome goes in the front;
production comes out the back.

---
hideInToc: true
---

# What you provide

| Part | What you provide |
| --- | --- |
| **Architecture skill** | One pattern (DDD, MVC, ...), its vocabulary, small examples in your language |
| **Adversarial skills** | Your standards: testing, security, accessibility, UX, observability |
| **Rework limits** | Each review loops back at most 5 times, then a human decides |
| **UAT** | Black-box acceptance tests run against the shipped artifact |

---
hideInToc: true
---

# Swamp's factory engine: `@swamp/software-factory`

A behavior type from the `@swamp` collective. The whole factory lives in the behavior's **settings**:

| Concept | What it is |
| --- | --- |
| **Stage** | A step, such as `planning` or `testing`, with work to do and artifacts to produce |
| **Transition** | A move from one stage to another, such as `submit` or `rework` |
| **Gate** | A rule a transition must pass: artifact recorded, findings clear, tests passed, human approved |
| **Work item** | One feature or bug moving through the stages, such as `ISSUE-42` |

One factory serves many work items at once. Every artifact, approval and stage change is saved as
versioned swamp **data**, with the same provenance as any other data.

The engine knows nothing about planning or testing. Your definition says what the stages mean.

<div class="text-sm opacity-70 mt-2">

`@swamp/software-factory` was Adam's first iteration, and he no longer maintains it. Its lessons
led to `@swamp/stagecraft`, covered later. The concepts here carry over.

</div>

---
hideInToc: true
---

# Part 1: install the engine and create a factory

```bash
swamp extension pull @swamp/software-factory
swamp behavior create @swamp/software-factory my-factory
swamp behavior type describe @swamp/software-factory     # every method and argument
```

`extension pull` also installs a skill, `.claude/skills/software-factory/`, that teaches your
agent how to **drive** a factory.

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via the `software-factory` skill:** ask `status` what the factory needs next, never assume. And **never** approve a human gate without a human's explicit say-so.

---
hideInToc: true
---

# Part 2: define the smallest factory

`swamp behavior edit my-factory`, and put the stages under `globalArguments`:

```yaml
globalArguments:
  stages:
    - id: work
      initial: true
      work: { mode: interactive }        # the driving agent does this stage itself
      artifacts:
        - name: summary
          schema: { type: object, required: [text],
                    properties: { text: { type: string, minLength: 1 } } }
      transitions:
        - name: finish
          to: done
          gates: [{ type: artifact-exists, config: { artifact: summary } }]
    - id: done
      terminal: true
```

Then lint it: `swamp behavior run my-factory validate`.

---
hideInToc: true
---

# Part 3: drive a work item

Every step is a method on the factory behavior. Your agent runs this loop; here it is by hand:

```bash
f() { swamp behavior run my-factory "$@" --input workItem=ISSUE-1; }

f start              # enter the initial stage
f status             # what does this stage need?
f record_dispatch    # "I'm doing this stage's work now"
f record_artifact --input name=summary --input payload='{"text":"terminal-image-setup installs viu on FreeBSD"}'
f advance --input transition=finish
```

`status` saves a record that says exactly what is missing:

```json
"gates": [{ "type": "artifact-exists", "pass": false,
  "reasons": ["artifact 'summary' has not been recorded — record it with record_artifact"] }]
```

---
hideInToc: true
routeAlias: gates-refuse
---

# Gates refuse, even when the agent insists

The agent says the work is done and calls `advance` without recording `summary`. Does the
factory take the agent's word?

<v-click>

```text
Error: Pre-flight checks failed for "my-factory" → advance:
  gates-satisfied:
    - [artifact-exists] artifact 'summary' has not been recorded — record it with record_artifact
```

</v-click>

What if the agent records an empty `summary`, just to get past the gate?

<v-click>

```text
Artifact 'summary' payload is invalid:
  text: Too small: expected string to have >=1 characters
```

The same pattern as <Link to="bad-settings" title="Break the behavior: bad settings"/>: the rule is
enforced by software, so the agent can't talk its way past it.

</v-click>

---
hideInToc: true
routeAlias: gate-or-steer
class: compact-table
---

# Gate or steer?

Two tools from surgery: the checklist pause that stops the operation, and the call-out that informs it.

| | Gate | Steering call-out |
| --- | --- | --- |
| Does | Decides whether work may advance | Puts a consideration into the worker's reasoning |
| Who enforces it | Code, an AI judge, or an authorized person | No one: the worker may decide it changes nothing |
| In swamp's factory | `findings-clear`, `artifact-fresh`, `human-approval` (an adversarial lane's findings feed `findings-clear`) | The skills a stage loads and its `systemPrompt` |

> An agent's statement that it completed the work is a claim, not evidence.

**Evidence** is something checkable: a test result, the files a tool record shows were read, the
plan compared with the change, an approval. A staged workflow with no gates is a recommendation.

<div class="text-xs opacity-70 mt-1">

Source: Hassan et al. (incl. Paul Stack), [The Software Engineering Factory](https://sailresearch.github.io/sail-website/data/pdfs/2026_The_Software_Engineering_Factory_Engineering_Accountability_and_Control_in_the_Age_of_Abundant_Code.pdf), 2026, §2 and Principle 6

</div>

<!--
The paper's other distinction: a workflow or graph coordinates work; a protocol says what evidence
must exist and who may accept the result. "A graph is not a factory." Its deterministic protocol
engine is "conventional software, not an agent": agents can't rewrite the protocol or skip a gate,
which is what "Gates refuse, even when the agent insists" showed.
-->

---
hideInToc: true
---

# Part 4: read what happened

```bash
swamp behavior run my-factory summary --input workItem=ISSUE-1
```

```text
# Work Item: ISSUE-1

Factory: my-factory · Definition: v1
Started: 2026-10-10 15:42:17 UTC · Completed: 2026-10-10 15:42:22 UTC (4s)
Outcome: 🏁 terminal at done
Path: work → done

## 1. work (cycle 1) — 4s
- 15:42:19 — Dispatched stage 'work' (attempt 1/2)
### 📄 Artifact: summary (v1)
text: terminal-image-setup installs viu on FreeBSD
→ finish to done (terminal)
```

The summary is built from recorded data, with no LLM involved. It shows what actually happened,
not what an agent remembers.

---
hideInToc: true
---

# Part 5: add an adversarial review stage

From the engine's `feature-factory.yaml` example, simplified:

```yaml
- id: plan-review
  work:
    mode: dispatch                         # one subagent per skill, in parallel
    skills: [architecture, accessibility]  # your adversarial skills
    systemPrompt: |
      You are an adversarial reviewer. Try to refute this plan.
      Record findings with severities; do not soften them.
  artifacts:
    - { name: plan-review, kind: findings, reviews: plan }
  transitions:
    - name: approve
      to: implementing
      gates:
        - { type: artifact-fresh, config: { artifact: plan-review, recordedThisCycle: true } }
        - { type: findings-clear, config: { artifact: plan-review, blocking: [critical, high] } }
        - { type: human-approval, config: { id: plan-approval } }
    - name: rework
      to: planning
```

For ISSUE-1: this stage blocks a FreeBSD plan that quietly drops the SHA-256 check.

---
hideInToc: true
routeAlias: architecture
---

# Pick an architecture before the agent does

Part 5's review stage lists an `architecture` skill. What goes in that skill?

From the talk: for most of us, architecture **emerged** from the code, bottom up. Agents do the
same, faster: they make up structure as they go, and the result is “insane emergent
architectures.”

Writing to a strict pattern was tedious for people. It isn't tedious for an agent. So decide the
architecture **up front**, and pick one:

| DDD | CRUD | DOD | Layered | MVC | OO | ECS |
| --- | --- | --- | --- | --- | --- | --- |

Then write an **architecture skill**: the pattern's vocabulary, plus small examples of each part
in your language. Keep the examples unrelated to your app, or the agent over-fits to them.

> The more consistent the codebase is in vocabulary, structure, and architecture, the more the
> agent adheres to that design.

Swamp itself picked **DDD**.



---
hideInToc: true
---

# Why pick one? A shared vocabulary

keeb, on the swamp Discord: there are many architecture patterns to pick from, and “the reason
to do it is so that you can have a shared vocabulary when you're talking about the architecture.”

The same word can mean different things in different patterns:

| When someone says “Factory” | They mean |
| --- | --- |
| Gang of Four (*Design Patterns*, 1994) | An object that decides which class to create |
| DDD (Evans, 2003) | Code that builds a complete aggregate, with its rules already satisfied |

Once a team has picked a pattern, “X is a Factory” needs no explaining, to a person or an agent.

> Every architecture pattern has tradeoffs. Picking one and sticking to it has all of
> communication *and* software composition benefits, reducing “slop”

---
hideInToc: true
class: compact-table
---

# Why DDD fits swamp

| Pattern | Best for |
| --- | --- |
| CRUD | Storing and editing records: to-do apps, admin panels |
| MVC | Apps built around a user interface |
| ECS, DOD | Games and performance-critical code |
| **DDD** | **Many concepts, with strict rules about how they interact** |

Swamp is that last kind, and DDD gives each of its rules a home, in names agents already know:

- A behavior definition must match its type's schema, or nothing runs.
- Only the definition that owns a piece of data can write it, and saved versions never change.
- A step never runs after a step it depends on has failed.

Why swamp actually chose it, from keeb on the swamp Discord: “You gotta pick 1, and this is the
one that Adam likes. So we decided we liked it.”


---
hideInToc: true
class: compact-table
---

# Why Adam likes DDD: words for relationships

DDD names **how two parts of a system relate**, not just what each part is:

| Relationship | The downstream part… |
| --- | --- |
| **Conformist** | Accepts whatever the upstream defines as authoritative; never builds its own model |
| **Customer-supplier** | States its needs; the upstream negotiates the contract between both sides |
| **Anti-corruption layer** | Refuses the upstream's model, and adds a layer that translates between the two |

> those 3 words were just annoying when we were writing code by hand, because largely most
> systems didn't need them, but using them with AI agents is great, because they know *exactly*
> what they mean.

Ask the agent for “the relationship between these two components in DDD terms,” answer “I want
an anti-corruption layer here,” and it knows what software to write. Gang of Four has adapter,
proxy and facade, but doesn't explain “the organizational or semantic nature of the dependency.”

<!--
Adam Jacob on the swamp Discord, replying to Mischa Taylor (2026-10-08). His fuller example
reply: "yikes, yeah, I want an anti-corruption layer here, because I don't want my internal
representation of a user to be the upstreams, and I don't care how they change it". He adds that
the Gang of Four terms (adapter, observer, proxy, facade) "don't quite map 1:1" and that Gang of
Four is "just giving you a pattern for OO design".
-->


---
hideInToc: true
class: compact-table
---

# Relationships, made concrete

Each word answers one question: **when the other side changes, which of your code changes?**

| Relationship | Traveling abroad | The viu workflow and GitHub Releases |
| --- | --- | --- |
| **Conformist** | Buy local appliances that fit the plug | Every step reads GitHub's raw release JSON. GitHub renames a field: every step breaks |
| **Anti-corruption layer** | Keep your devices, carry an adapter | `check` turns GitHub's format into swamp's `release` data. GitHub changes: only `check` changes |
| **Customer-supplier** | Agree with the electrician on the outlets | You own both sides, such as `@acme/file-check` and the team using it. Changes are negotiated |

With an agent, one sentence carries all of that: “put an anti-corruption layer between us and
GitHub” tells it to build a translating layer, and to keep GitHub's format out of everything else.

ISSUE-1 adds a second upstream for FreeBSD. Behind an anti-corruption layer, the new source gets
its own translation into `release` data, and `install` and `verify` don't change.

---
hideInToc: true
class: compact-table
---

# What is DDD, in plain words?

Paul Stack's plain-language version, “to risk the wrath of the purists”:

1. **Use the same words for things everywhere.**
2. **Split the system into clear areas.** Each area has its own clear meaning for those words.
3. **Keep the important code separate from the plumbing.** The important code just says what it
   needs, like “save this.” Separate code decides how (on disk, in the cloud), and you can swap
   that part out without touching the rest. Think of a lamp and a wall socket: the lamp doesn't
   care where the power comes from.

<div class="mt-8">

| Idea | Formal name (Evans, 2003) | In swamp |
| --- | --- | --- |
| 1 | Ubiquitous language | `behavior` (formerly `model`), `workflow`, `vault`, `extension` |
| 2 | Bounded contexts | `src/domain/models/`, `workflows/`, `vaults/`, ... |
| 3 | Domain and infrastructure layers | `src/domain/` vs. `src/infrastructure/` |

</div>

<!--
Paul's closing caveat: "there's way more to it of course but these are the simple ways to think
about it." From the swamp Discord, replying to Mischa Taylor.
-->

---
hideInToc: true
class: compact-table
---

# DDD's building blocks

Formal DDD also names the shapes code takes. These names come from the DDD books, Eric Evans
(2003) and Vaughn Vernon (2013), so every DDD codebase, and every agent, shares them.

| Building block (as swamp's `ddd` skill uses it) | What it is |
| --- | --- |
| **Value object** | No identity, equal by value, immutable: money, dates, IDs |
| **Entity** | Has a unique ID and a lifecycle, tracked over time |
| **Aggregate** | A root entity that enforces the rules over its children |
| **Domain service** | An operation that spans several aggregates |
| **Repository** | Saves and loads aggregates, hiding the storage |
| **Application service** | Runs one use case by coordinating domain objects |

---
hideInToc: true
---

# A value object, from swamp's DDD skill (abridged)

```ts
export class Money {
  private constructor(
    readonly amount: number,
    readonly currency: string,
  ) {}

  static create(amount: number, currency: string): Money {
    if (amount < 0) throw new Error("Amount cannot be negative");
    return new Money(amount, currency);
  }
}
```

- **`private constructor`:** nobody can build a `Money` without going through `create`.
- **`static create`:** the one way in, and it enforces the rule: no negative amounts.
- **`readonly`:** once made, a `Money` never changes. A different amount is a different `Money`.

The same idea as a Zod schema: invalid values are refused at the door, so code inside never has
to check again.

---
hideInToc: true
---

# Swamp is built this way

The source tree is the DDD layers, and the folder names are swamp's ubiquitous language:

```text
src/domain/           models/  workflows/  data/  vaults/  secrets/  datastore/  repo/ ...
src/libswamp/         application services: one use case each
src/infrastructure/   persistence/  http/  vaults/  telemetry/ ...
src/cli/  src/presentation/  src/serve/
```

| You've seen | In the code | Building block |
| --- | --- | --- |
| A repo path | `RepoPath.create(path)` in `src/domain/repo/` | Value object |
| `models/*.yaml` | `yaml_definition_repository.ts` | Repository |
| `workflows/*.yaml` | `yaml_workflow_repository.ts` | Repository |
| `.swamp.yaml` | `repo_marker_repository.ts` | Repository |

The domain never knows the files are YAML. Only the repositories do, so the storage can change
without touching the domain: Paul's lamp and socket.

<!--
The dependency rule between these folders (cli → libswamp → domain ← infrastructure) and the
fitness test that enforces the rule are in the How Swamp Is Built section, near the end.
-->

---
hideInToc: true
---

# Why bother with DDD if nobody reads the code?

The swamp team doesn't read most of the code its factory writes. Why a strict architecture?
Paul Stack:

> As we don't read the code, DDD gives us a ubiquitous way of being able to talk with the agents
> about the infrastructure and lets us enforce the boundaries of the system in reviews.

- **Talk, don't read.** You, the agent and every reviewer mean the same thing by “aggregate,” so
  prompts, plans and findings stay short and exact.
- **Boundaries you can review.** A DDD review lane checks aggregate boundaries and layer
  separation (<Link to="factory-metrics" title="Measuring the Factory"/>), and a test enforces the layers (<Link to="layering-enforced" title="How Swamp Is Built"/>).
- **The old cost is gone.** DDD's classic objection is boilerplate. Paul: “all the boilerplate that
  you would get as part of writing this manually, is now basically nothing.”
- **Testable by block.** The skill requires property tests per building block, and names the
  anti-patterns: anemic models (Martin Fowler's term), god aggregates, leaking persistence.

DDD is how swamp structures its own code; even `@swamp/software-factory` isn't built with it.
Choose **one** pattern and write it down as a skill; swamp's `.claude/skills/ddd/` is a good
template.

---
hideInToc: true
---

# Part 6: test without an LLM

Back to `my-factory`. The review stage has its skills; now the factory needs tests that no agent
can skip:

```yaml
- id: testing
  work:
    mode: workflow                      # runs a swamp workflow, no agent involved
    workflow:
      name: "@acme/run-tests"
    resultEvidence: test-run
  transitions:
    - name: pass
      to: code-review
      gates:
        - { type: workflow-succeeded, config: { workflow: "@acme/run-tests" } }
    - name: fail
      to: implementing
```

`workflow-succeeded` checks **swamp's own record** of the workflow run, not the agent's report.

---
hideInToc: true
---

# Who does each stage's work

Every stage picks a `work.mode`:

| Work mode | Who does the stage's work |
| --- | --- |
| `interactive` | The driving agent, in your conversation |
| `dispatch` | One subagent per listed skill, in parallel |
| `workflow` / `method` | A swamp workflow or behavior method. No LLM |

Mix them: agents plan, implement and review; swamp workflows test, build and ship.

---
hideInToc: true
routeAlias: uat
---

# What is UAT?

**User acceptance testing (UAT):** check what you ship the way a user would, from the outside.

| | Unit tests | UAT |
| --- | --- | --- |
| **Sees** | The code, calling functions directly | Only the artifact: binary, container, site |
| **Runs** | Before the artifact exists | After the artifact is built |
| **Asks** | “Does the code do what it says?” | “Does the product do what users need?” |
| **Fails when** | The code changes shape | The product's behavior changes |

You've built one already: `verify` renders a test image with the installed viu
(<Link to="broken-binary" title="A broken binary that installs fine"/>).

---
hideInToc: true
---

# The factory already runs unit tests. Why add UAT?

From the talk: UAT is an old idea, QA engineers “with CDs and binders.” Before AI, no team would
keep it up for long: too slow, too tedious. A factory makes it cheap.

An agent refactors 15,000 lines and updates the unit tests to match. All green. Is the product
still right?

<v-click>

You don't know. A factory **needs** UAT, because agents refactor constantly:

- Unit tests change along with the code, so a refactor can rewrite the tests that should have
  caught it. UAT only sees the product, so it doesn't move.
- When a class of bug keeps coming back, that's a signal to refactor. UAT makes the refactor safe.

> Swamp has done many major refactorings, frequently 10k–20k lines, with zero regressions.
> UAT finds issues all the time. Invest in UAT!

</v-click>

<!--
Misconception: green unit tests mean the product works. A refactor rewrites the tests along with
the code; UAT only sees the artifact, so UAT doesn't move.
-->

---
hideInToc: true
routeAlias: separate-uat
class: compact-table
---

# Why keep UAT apart, like an old QA team?

QA teams were kept apart from developers for fresh eyes. Swamp keeps its UAT in a separate, private
repo. Guess first: is the reason the same?

<v-click>

No. Same wall, new job:

| | Old QA team | swamp-uat |
| --- | --- | --- |
| **The risk** | The developer misses what they didn't think of | The agent changes the test instead of the code |
| **The fix** | Fresh eyes | Tests out of the agent's reach |

A test expects `vault get` to return `"s3cret"`; the new code returns nothing. A person fixes
the code. An agent told "make the tests pass" may change the test to expect nothing: all green,
and the bug ships.

> Tests are more accurate than the code under test. … Never weaken, relax, or update a test to
> match current swamp behavior unless the user explicitly asks. — swamp-uat CLAUDE.md

**The irony:** the industry dropped separate QA to ship faster. Agents ship faster still, and
bring the separation back: the tests are the one thing they mustn't be able to rewrite.

</v-click>

<!--
Misconception: separating testers from developers is an old habit about human blind spots, which
agents make obsolete. The separation returns for a new reason: the agent can edit any test it
reaches, and "make the tests pass" invites it to.

Second irony: what makes agents good coders (eager, tireless, whatever it takes to reach the goal)
makes them bad owners of their own tests, because "whatever it takes" includes editing the test.

Source: swamp Discord, 5 Mar 2026. bixu: "agent + swamp is too willing to just update unit tests if
they don't pass." Adam: "this is one reason we separate UAT ... where it's in a literal different
repository ... the test coverage it can change is great for its own guidance, but the UAT keeps the
stable invariant stable." The CLAUDE.md rule was quoted by Paul Stack on 3 Mar and 16 Jun.
The vault example is illustrative, not a real swamp bug.
-->

---
hideInToc: true
routeAlias: which-tests
class: compact-table
---

# Which tests still pay off?

Adam's view from the episode, from the outside of the product in:

| Test | Adam's view in a factory |
| --- | --- |
| **Black-box** (UAT) | Most valuable. Written outside the context of the agent changing the code. If you're heading toward a factory, build these **first**: they make refactoring safe, and so the factory |
| **Integration** | Still useful: committed with the code, so the agent updates them, and they catch regressions earlier |
| **Unit** | An open question. Agents rarely write functionally wrong code; test-first helped people think, not agents (he cites Thoughtworks research where agent TDD hurt outcomes). Types catch a lot: TypeScript, Rust |

> We're not quite at the part where we're ready to delete all of our unit tests in swamp, but
> we're not far.

This course still writes unit tests: Deno runs them in a second. **Measure** their value: delete
them in a branch and count regressions.

<div class="text-xs opacity-70 mt-1">

Source: Adam Jacob on Syntax, [WTF is a Software Factory?](https://www.youtube.com/watch?v=aYz9G3__Z4g&t=2037s) (33:57)

</div>

<!--
Adam: if Paul Stack deleted all of swamp's unit tests as an experiment, that wouldn't freak him
out, "which is a strange thing to say" after 15 years as a CTO. Worst case, an agent writes them
again. Earlier in the episode (15:20) he explains why black-box suites died in the continuous
delivery era: hand-written, they tripled every engineer's work. A factory makes them cheap.
-->

---
hideInToc: true
routeAlias: tests-first
class: compact-table
---

# Should you tell the agent to write the test first?

Red-green-refactor: write a test, watch the test fail (red), make the test pass (green), then tidy
up. Kent Beck and Birgitta Böckeler both tried red-green-refactor with an agent. Did it help?

<v-click>

| | Kent Beck | Birgitta Böckeler |
| --- | --- | --- |
| **The try** | Built a B+ tree with an agent told to work one test at a time, and watched every step | Ran agents with and without test-first on three tasks; another model judged the code blind |
| **What happened** | Correct and fast, though the code quality was weaker; Beck watched for the agent deleting or disabling tests | No clear quality gain, at 3 to 8.5 times the tokens; agents sometimes skipped or faked the red step |
| **What they do now** | Keep the discipline, and supervise | Stopped asking for tests first; check the results: mutation testing, static analysis |

</v-click>

<v-click>

Paul Hammant: both agree an agent's tests can't be trusted by default, and the point of red was
never the ritual. *"A test that has never been seen failing proves nothing."* So move the lesson
out of the prompt and into a check: *"the fix is a better check, not a sterner prompt."*

</v-click>

<!--
Misconception: test-first is how you keep an agent honest, so put "use TDD" in CLAUDE.md. The
instruction is the cheapest place for the lesson and, on Böckeler's evidence, the least reliable
on its own.

Ask the room first: did test-first help? Then reveal. This is the Thoughtworks research Adam cites
on the previous slide: Böckeler is a Distinguished Engineer at Thoughtworks.

Böckeler's numbers (martinfowler.com, "TDD inside the agent loop - theater or actual value?"):
Sonnet 4.6 wrote the code, Opus 4.8 judged it blind; three greenfield tasks (small, medium,
larger), five batches, two runs per approach per batch. Token cost of TDD over no-TDD: 8.50x
small, 2.96x medium, 4.89x large (the metric includes cache reads, so it overstates dollars).
Non-TDD runs took first and second place in the small task and the first medium round; TDD ranked
first once, after the prompt was strengthened. Mutation scores showed no meaningful difference. She
also saw tautological tests: "tests checked the implementation's output against itself". Her
words: "I personally have stopped telling my coding agents to write tests first." She stresses
the sample is small.

Beck: "Augmented Coding: Beyond the Vibes" (newsletter.kentbeck.com). His system prompt asked for
red-green-refactor, one test at a time, structural and behavioural changes in separate commits.
He stopped the agent when he saw loops, features nobody asked for, or "any indication that the
genie was cheating, for example by disabling or deleting tests" (as Hammant quotes him).

Hammant's four places for the lesson ("Red-Green-Refactor Moves Into the Harness", 14 October
2026): instructions (CLAUDE.md, AGENTS.md); objective checks (mutation testing, reddening, next
slide); humans on the loop, improving the harness rather than each artifact (Kief Morris); and
solid repo foundations an agent can copy. The bet he'd keep making: "objective checks".
-->

---
hideInToc: true
routeAlias: reddening
---

# The agent's new test passes. Does the test test the fix?

The agent fixes the `>` bug in `check` and adds a test for a file of exactly `minBytes`. The test
passes. Would the test also pass **without** the fix?

<v-click>

Hammant's **reddening**: take the fix away, keep the new test, and run the test. The test must go
red. Put the fix back: the test must go green.

```bash
git checkout origin/main -- extensions/behaviors/file_check.ts   # old code, new test
~/.swamp/deno/deno test --allow-read --allow-write extensions/behaviors/   # expect FAILED
git checkout HEAD -- extensions/behaviors/file_check.ts          # the fix is back
~/.swamp/deno/deno test --allow-read --allow-write extensions/behaviors/   # expect ok
```

> "A test that stays green with the production change taken away was never testing the change."

</v-click>

<v-click>

You did this by hand in <Link to="test-catches-bug" title="Break the behavior: a test catches the bug"/>.
Reddening makes that check a step every change goes through, however the agent wrote the test.

</v-click>

<!--
Misconception: a passing new test is evidence the change works. It's evidence the test runs. A
test written after the code, or a "red" step the agent faked, can pass with or without the fix.

Source: Paul Hammant, "Red-Green-Refactor Moves Into the Harness" (paulhammant.com, 14 October
2026; the reddening section was added 4 November 2026). His Claude named it "reddening". His
version uses git stash before commit, or checks out the production code from origin/main, keeping
the tests: "it is test-after in a sense, but it recovers the thing red-green was for." It catches
honest test-first, faked red and test-after alike.

Caveats from the post: a compile failure is a weak kind of red; a pure refactor should stay green,
so the check must know what kind of commit it's looking at. Beck's habit of separating structural
and behavioural commits makes that easy.

Where to run it: Hammant suggests pre-push, or a CI job that runs each new test against the previous
commit. In swamp, my suggestion (not Hammant's): a step in the agent's verify workflow, recorded as
evidence like the "checks" evidence a stagecraft test stage reads, so a gate can refuse a test
that never went red.
-->

---
hideInToc: true
---

# UAT is its own factory

Adam's pattern: a **second** factory, built the same way, triggered after every production
artifact. **Its only input is the artifact.**

```mermaid {scale: 0.65}
flowchart LR
    F["<i>Main factory</i><br/>plan → build → review"]
    A["<i>Production artifact</i><br/><code>v1.4.2</code> + checksum"]
    U["<i>UAT factory</i><br/>black-box tests"]
    S["<i>Ship</i>"]
    B["<i>New work item</i><br/>a real regression"]

    F --> A --> U
    U -->|"pass"| S
    U -->|"fail"| B
    B -.-> F
```

When UAT fails, decide which of two things happened:

| Cause | Do |
| --- | --- |
| The acceptance test itself was wrong | Fix the UAT, then run it again |
| The product regressed | File a bug and let the main factory run the whole process again |

---
hideInToc: true
---

# Building good UAT

| Practice | Why |
| --- | --- |
| **Start from the artifact only** | Importing the source makes it a unit test |
| **Check what a user sees:** output, exit codes, pages | Internals are free to change |
| **A fresh environment every run** | Leftover state hides bugs and causes flakes |
| **Write tests from the ticket**, not the code | Tests from the code repeat its mistakes |
| **Every escaped bug becomes a UAT case** | The same regression never ships twice |
| **No retries:** quarantine flaky tests, then fix them | A retry turns a real failure into noise |

The first two come from the talk; the rest is standard acceptance-testing practice.

---
hideInToc: true
routeAlias: uat-history
class: compact-table
---

# How did swamp's UAT grow?

Swamp's UAT runs in its own repo, against the built binary. Where did its rules come from?

<v-click>

From failures, one at a time:

| When | What went wrong | What changed |
| --- | --- | --- |
| Apr | A vault bug passed all 4,159 unit tests | UAT caught the bug in 3 min; each escaped bug becomes a case |
| Jun | A feature shipped with zero UAT; UAT then found 9 bugs | No feature is done without UAT |
| Jul | About 22 test files ran in no CI job | A guard test fails on any test that runs nowhere |
| Sep | A flaky test could pass on a retry | No retries; a scheduled run hunts flakes |
| Oct | Two failures were red on every release, blocking nothing | A red test must block something |

The rule since March: the agent may change unit tests, never the UAT.

</v-click>

<!--
Misconception: a test suite is designed once. Swamp's UAT had a plan (Paul Stack, Discord, 16 Feb)
and a layout (26 Feb: unit, contract, architecture and property tests in the swamp repo; user
journeys and adversarial security tests in a separate repo against the built binary). Most of the
rules after that answer a failure.

Sources:
- Apr: PR #1089 (vaults, 6 Apr), also #1145 (silent data loss, 4,236 unit tests passing) and
  #1197; Paul Stack, "The Gate Between Our Agent Code and Our Users", 21 Apr 2026.
- Jun: Lab #555 and #560, fixed in PR #1515 (pass rate 60/84 to 83/84).
- Jul: Lab #1059, the first phase of the UAT coverage plan; one stale test "sat green asserting a
  retired contract".
- Aug (not on the slide): PR #2231 moved UAT-shaped tests out of the swamp repo and fixed flake
  sources; 267 integration tests in about 7 s. swamp-uat then ran about 1,130 tests.
- Jun row is giga-swamp.
- Sep: PR #2568, flaky-test detection every 6 hours; verify-build keeps no --retry.
- Oct: Lab #3654, "Neither blocks a release, so stable kept shipping."
- The rule: the swamp-uat CLAUDE.md, "Tests are more accurate than the code under test", quoted by
  Paul Stack in Discord on 3 Mar and 16 Jun.

swamp-uat is private, so its history comes from Lab issues, Discord and the blog. Merge to stable
takes about 20 minutes (Paul Stack, 5 Nov). The full write-up is the UAT playbook doc.
-->

---
hideInToc: true
---

# UAT in swamp: a stage that runs a workflow

The UAT stage passes the artifact, and only the artifact, to a swamp workflow:

```yaml
- id: uat
  work:
    mode: workflow
    workflow:
      name: "@acme/uat"
      inputs:
        artifactUrl: '${{ data.latest(self.name, "evidence-release").payload.url }}'
        sha256: '${{ data.latest(self.name, "evidence-release").payload.sha256 }}'
    resultEvidence: uat-run
  transitions:
    - name: ship
      to: done
      gates:
        - { type: workflow-succeeded, config: { workflow: "@acme/uat" } }
    - name: regression
      to: implementing
```

`workflow-succeeded` checks swamp's own record of the UAT run, not an agent's summary of it.

---
hideInToc: true
---

# The UAT workflow: you've built one before

`terminal-image-setup` already has the shape of a UAT workflow. Swap installing viu for
installing your product:

| Step | In `terminal-image-setup` | In `@acme/uat` |
| --- | --- | --- |
| Get the artifact | `resolve`: pick the release file | `fetch`: download `artifactUrl` |
| Prove it's the right one | `install`: compare the SHA-256 | `fetch`: compare `sha256` |
| Start it clean | `install`: put viu on PATH | `start`: run it in a fresh container |
| Act like a user | `verify`: render a test image | `probe`: run the acceptance checks |
| Clean up | (nothing to clean) | `teardown`: delete the container |

Chain the steps with `dependsOn`, so a failed `fetch` never runs `probe` against the wrong
build. For <Link to="freebsd" title="ISSUE-1"/>, UAT is the requirement itself: on a fresh FreeBSD
machine, `probe` runs `viu swamp.png`.

---
hideInToc: true
---

# Grow UAT one outcome at a time

Prompt the factory the same way the talk prompts every phase: with outcomes.

```text
Build a UAT workflow for this project. Its only input is the production artifact
URL and checksum. Start the artifact in a fresh container and check, as a user
would, that [outcome 1], [outcome 2] and [outcome 3] still hold. Don't import
any source code. Then add a uat stage to the factory that runs the workflow after
every artifact, ships on success, and routes failures back to implementation.
```

- Start with the **three outcomes customers would notice first** if they broke.
- Add a UAT case for **every bug that reaches a user**, before the fix ships.
- Track UAT failures by cause: **test wrong** vs. **real regression**. Many “test wrong” failures
  mean the acceptance tests need the same retuning as review lanes
  (<Link to="factory-metrics" title="Measuring the Factory"/>).

---
hideInToc: true
---

# Or ask your agent to build the factory

From the talk: start with one outcome-shaped prompt, in a swamp repo.

> Make me a software factory using Swamp. Start with an initial prompt, then we discuss the
> feature. When I tell you, write a plan, then review it against my software architecture skill
> and [adversaries], surfacing only critical recommendations. Fold any critical feedback back into
> the plan and rework up to 5×, then show me the final plan for approval.

Then grow the factory one prompt at a time, each starting *“Improve the factory so that...”*:
**build + test** until green, **code review** against the same skills, **build the production
artifact**, then **UAT**. Each loop reworks at most 5 times.

Talk **outcomes**, not implementation. Build a small first slice, look at the result, and tweak
the skills until you trust the output.


---
hideInToc: true
routeAlias: human-steps-in
---

# When should a human step in?

Two factories on the swamp Discord, two answers. As keeb put it, “what works for us may not
work for you and vice versa.”

| | Draft first | Plan first |
| --- | --- | --- |
| **How** | The agent drafts each piece; you refine it | You approve a plan; then the agent builds |
| **Suits** | Exploring, disposable code | Malleable code, strong views on structure |
| **Cost** | Bending a finished draft to your standards | Slower to a first result |

The swamp team works plan first: they refactor constantly, so every plan fixes the code's
structure (DDD building blocks, layers) before any code exists. keeb explains why:

> doing that after an implementation and then trying to converge on best practices is harder
> than refining a plan and setting it off at the outset.

Paul Stack's rule for plans: “never auto-approve.” ([The Lifecycle of a Swamp Issue](https://stack72.dev/the-lifecycle-of-a-swamp-issue/))

<!--
Sources: mellens, keeb and Paul Stack (stack72) on the swamp Discord, 2026-10-06.
mellens's factory has the agent write a rough first draft of each piece; Paul advised caution
about letting agents do too much before a human steps in. mellens also routes requests
through "Jev-router", which first asks whether the request could be answered
deterministically, without an LLM: the same idea as "skills don't build trust, software does".
Paul's second human stop is the `gh pr create` permission prompt, "the one checkpoint that
matters" (Agent Trust Is a System Design Problem); see the How Swamp Is Built section.
-->


---
hideInToc: true
routeAlias: herding-agents
class: compact-table
---

# Four agents at once: who checks whom?

Jason Powell set out to build Hyper-V behaviors for swamp. The work sprawled into network docs,
fleet docs, a repo inventory and doc cleanup, so he ran several agents in parallel.

| Job | Who | Rule |
| --- | --- | --- |
| **Do** | Worker agents, started by a lead agent | One output, one owner each |
| **Check** | A separate, read-only reviewer | Judges an exact Git commit, not a moving branch |
| **Decide** | Him | “A PASS still didn't give anyone permission to release it.” |

<v-click>

It paid off: a worker found the plan had the wrong idea of what Hyper-V reports for a VM
heartbeat. The reviewer failed the first candidate at 18:04; the fix passed at 18:08.

</v-click>

<div class="text-xs opacity-70 mt-1">

Source: Jason Powell, [Herding Agents](https://blog.slogd.net/posts/herding-agents/) and
[How to Shepherd the Herd](https://blog.slogd.net/posts/how-to-shepherd-the-herd/)

</div>

<!--
Misconception: more agents means more speed, full stop. Parallelism is half of it; the other half
is independence: the agent that checks the work isn't the one that did it. Same shape as the
adversarial review stage and the human-approval gate in Part 5.
He used Codex as the lead and Claude Code to write briefs and review; briefs, results and
verdicts went into a Git repo used as a mailbox: "If an agent said it was done, there was a file
I could actually open."
The posts don't say what the Hyper-V behaviors do or whether they shipped; the lesson he kept
was the workflow.
-->

---
hideInToc: true
routeAlias: herdr
class: compact-table
---

# Herdr is the window. Git is the record.

[Herdr](https://herdr.dev/core/) shows each agent's terminal as a pane (even on a phone) and
passes short pings between them. It doesn't decide anything.

> A terminal ping points to a record; it is not the record.

| Lesson from the run | In a swamp factory |
| --- | --- |
| “A message, timeout, or idle status is not a verdict.” | A gate checks recorded evidence, not the agent's report |
| “A pass is not approval.” | `human-approval` gate after review |
| A worker read a folder it was *told* to avoid | Fence agents with the environment, not instructions |
| Five projects in one afternoon; he lost track himself | One brief at a time; everything else on a list |

<!--
"If I need something to be off limits, I need to give the worker an environment where it can't
get to it." Same lesson as "skills don't build trust, software does": an instruction is a
request; a sandbox, separate account or VM is a boundary.
"Later that afternoon I was the one who lost track of what we were doing." His fix: talk to the
lead directly, one brief at a time, let the lead run that brief's pieces in parallel, keep a
separate reviewer. See also "How big a job do you hand the factory?".
Herdr Core's CLI is `hc` (`hc run`, `hc send`, `hc wait`); the companion guide walks four panes:
lead, worker, read-only reviewer, and a plain Git "exchange" with no model in it.
-->

---
hideInToc: true
routeAlias: herdr-remote
class: compact-table
---

# Agents on three machines: how do you watch and steer them?

Guess first: SSH and tmux into each one?

<v-click>

What the swamp Discord runs, with herdr-core (`hc`) keeping terminals and agents alive on each
machine:

| Who | Setup |
| --- | --- |
| keeb | A thin client, *"running agents on my main dev box from half way across the world"* |
| Stack72 | *"Mac Studio + Tailscale + herdr - working on my phone on the Eurostar"* |
| ElOgro | `hc` with the iOS app; *"adding remote machines has been 🔥"* |
| ElOgro, jpisgeek | The Rex terminal over herdr-core: one board of what's pending, queued and running |

Swamp extensions for it: `@jpisgeek/rex-herdr` (attach any herdr-core terminal or agent on any
machine, with swamp approvals and runs in a pane), `@jpisgeek/herdr-swamp-layout`,
`@svendowideit/herdr-core` (`hc` as swamp methods).

</v-click>

<!--
Misconception: agents on other machines need a remote desktop, or one SSH session per box. herdr-
core is a background server that owns terminals, their programs and a fleet of machines; the
desktop app, the phone app, `hc` and Rex all attach to it. The earlier herdr slide still holds:
herdr is the window, Git (or swamp data) is the record.

Sources, swamp Discord #discussion: keeb 2026-12-04; Stack72 2026-12-13; ElOgro 2026-12-07 ("Started
using hc with ios app over the weekend and it's great when on the move"); 2026-11-19 thread: ElOgro
"Have implemented in Rex so I have a single factory board that shows anything pending for me,
what's in the queue, current progress for anything active in the factory"; Rex "supports the
crafting of other experiences through the OSC 7501"; Randy Bias: "the goodness is in the new
herdr-core, not herdr 0.9.5... the new herdr-core and herdr-app seem to be directly overlapping
with Rex"; jpisgeek uses "hc in Rex". jpisgeek 2026-11-25: "A Claude agent on my mac-air as the
master orchestrator to codex master agent on my mac-studio". jeremy 2026-12-06: "statically
compiled herdr-core so, it should be usable on any remote linux host now". webframp 2026-12-07:
"You still need place where you're running your agents not on your own machine"; keeb: a Mac mini,
or "plain old Claude sub keys in containers orchestrated by swamp... Replace Mac mini with VM
infra of choice - exe/fly, or on prem proxmox/raw qemu".

Not everyone picks one window. mellens 2026-11-20 described "an Amp / Herdr / Zed hierarchy of
human focus": let Amp (Sourcegraph's coding agent, with desktop, mobile and CLI apps) chug away
on long threads; focus in with Orca (onorca.dev, an "Agent Development Environment" that runs
many CLI agents in parallel worktrees, with a built-in browser; coolbeans wrote an Orca swamp
plugin with a Stagecraft tab); drop to nvim or Zed for the code itself. jpisgeek: "Zed, Delta,
Herdr (or Rex+mods)". Mat Greten's post "Amp is the harness, swamp is the runtime"
(matgreten.dev, 2026-11-06) makes the same split.
Registry, 2026-12-14: @jpisgeek/rex-herdr 2026.11.19.1 ("pick and attach any herdr-core terminal or
agent on any machine, start agents that outlive Rex, and work swamp approvals, runs and workflows
in a floating pane"); @jpisgeek/herdr-swamp-layout 2026.11.19.2 (approvals, runs and quick-run
panels); @svendowideit/herdr-core 2026.12.14.1 (terminals, read, run, send, wait, exec, file edits,
search, machines); @magistr/herdr 2026.10.25.10 (a herdr server locally or over ssh with sshHost);
@jpisgeek/herdr-windows; @svendowideit/swamp-ide.
-->

---
hideInToc: true
routeAlias: remote-runs
---

# The workflow runs on another machine. How do you reach the run?

Guess first: SSH in and tail a log file?

<v-click>

Point the CLI at that machine's serve. Nothing else to install:

```bash
export SWAMP_SERVE_URL=wss://swamp.internal:4000          # or --server on each command
swamp workflow run deploy --detach                        # start it; get the run id back
swamp workflow history logs deploy                        # what the run printed
swamp workflow approvals                                  # gates waiting on you
swamp workflow search dns --all-workspaces                # every swamp repo you registered
```

Chat apps reach the same runs through `/mcp` (`workflow_run_get`, `workflow_run_logs`), and the
dashboard follows a run live.

</v-click>

<!--
Misconception: a run belongs to the machine it runs on, so you go to that machine to see it. With
swamp serve, the run lives in serve's datastore; any checkout, CLI, app or MCP client with a grant
reads it, and approves, cancels or signals it.

Checked on swamp 20261214.174607.0: run, history logs, history get, approvals, approve and search
all take --server (or SWAMP_SERVE_URL / SWAMP_SERVER_URL); run --detach "returns the run ID once
the server has started the run"; in team mode, approve, reject, cancel and signal are decided on
serve even from a checkout. workflow search --all-workspaces "Search every registered workspace
instead of this repo"; swamp workspace import <path> registers a repo where it is.

Discord: keeb 2026-11-26: "i really want a super swamp where i can search for every workflow on my
machine and click a button and have it run". kneel 2026-12-09: "I run swamp run <whatever> and it
gets it to the right swamp when i have too many to keep track of." keeb: "primitives first. swamp
workspaces where you can aggregate multiple swamps". SvenDowideit 2026-11-22 wanted his desktop
browser signed in from a herdr session on another machine; OAuth device sign-in to the dashboard
answers part of that. Runs on workers: see "Put a worker on the KVM host" and fanOut.
-->

---
hideInToc: true
routeAlias: lights-on
class: compact-table
---

# Can the factory run with the lights off?

A **lights-out** (dark) factory runs “without people on the floor.” A **lights-on** factory
“keeps people involved as the work happens.” Which is swamp's?

<v-click>

Both, for different jobs:

| | Lights-out | Lights-on |
| --- | --- | --- |
| **At swamp** | Operations: an event arrives, the system gathers context, then acts or escalates | Building swamp, “even though none of us manually write the code” |
| **Why** | The job and its check are both known | People decide what should exist: approaches, rejected plans, product calls |
| **A person** | Only for a decision: “Escalation is part of the operation, not a failure of it.” | Approves each plan: <Link to="issue-3932" title="lab #3932"/> |

> If we understand the job well enough to define the response and check the result, I want the
> system to handle it.

Not a maturity score: “When something new comes back, we have more work to do in the software
factory.”

</v-click>

<div class="text-xs opacity-70 mt-1">

Source: Paul Stack, [How Much of Your Software Factory Can Run in the Dark?](https://stack72.dev/how-much-of-your-software-factory-can-run-in-the-dark/), 22 October 2026

</div>

<!--
Misconception: lights-out is the goal, and lights-on means you haven't automated enough. Paul:
"What I don't want is to treat lights-out as a maturity score for everything we do." His example
of a decision that must stay lights-on: retrying a failed workflow. Restart or resume? Reuse the
inputs? What if the definition changed, or the first attempt already made infrastructure? An
agent could pick answers, but "we may never have discussed whether that's the behaviour we want
to offer users." keeb on the Discord (26 October 2026): "i'd say most of us operate lights on
factories. although i have experimented with some lights-out stuff." The lights-out operation is
written up by John Watson: https://blog.watson-labs.co.uk/typesafe-ai-alert-fatigue/
MR.BONES's prediction from the same thread: platform teams will build "reusable deterministic
skills for their company to reuse and assemble their own project specific factory." keeb, quoting
Paul: "the work on the factory never ends", and it's "just as important as the work on the
product."
-->

---
hideInToc: true
routeAlias: delegation-size
class: compact-table
---

# How big a job do you hand the factory?

> The granularity of delegation is therefore a primary human control surface.

| The work | Delegate in | And price it at |
| --- | --- | --- |
| Novel, consequential, hard to reverse (a payment system) | Small units, frequent gates | Deeper analysis, more independent challenge, a senior approval |
| Routine, bounded, reversible (a marketing page) | Larger units | A lighter factory line |

- **Escalation is part of the deal**, not a failure: the worker gets autonomy inside limits and a
  pre-agreed path back to a person at the edge of them.
- **Summon people at gates, don't post them as monitors.** Watching for rare failures is the task
  people do worst (Bainbridge, *Ironies of Automation*, 1983).
- **Meter each stage**, benchmark models on your own tasks, and use the smallest model that holds up.

<div class="text-xs opacity-70 mt-1">

Source: Hassan et al. (incl. Paul Stack), [The Software Engineering Factory](https://sailresearch.github.io/sail-website/data/pdfs/2026_The_Software_Engineering_Factory_Engineering_Accountability_and_Control_in_the_Age_of_Abundant_Code.pdf), 2026, Principles 3 and 7

</div>

---
hideInToc: true
---

# Plan first doesn't mean plan mode

The swamp team still plans before building, but stopped using their agent's built-in plan mode:

> I was a big user of plan mode when we first started building swamp in January. All of us, I
> think, have moved away from plan mode and into just having conversations with the agent…

The planning didn't go away. It moved out of the agent's harness and into the factory:

| | Plan mode in the agent | Plan as a factory stage |
| --- | --- | --- |
| **Lives in** | One chat session | A swamp behavior, as versioned data |
| **Happens when** | You remember to switch it on | Every work item, by a gate |
| **Review** | You read it in the chat | Adversarial review, then your approval |

<div class="text-xs opacity-70 mt-1">

Source: Adam Jacob, [Infrastructure Frontiers, episode 9](https://www.youtube.com/watch?v=ycWw3PpG1Qo&t=1926s), September 28, 2026

</div>

<!--
At 32:06, Adam Jacob introducing the story. A co-host adds: "we basically created the mod that does the plan mode for us."
Paul Stack adds that Claude Code's new mods let repeated workflows "happen deterministically"
instead of living in a skill or CLAUDE.md, which is the same idea as this section.
-->

---
hideInToc: true
---

# You write the skills the factory reviews against

The factory names skills; you write them, like any agent skill:

```text
.claude/skills/architecture/SKILL.md     one pattern, its vocabulary, small examples
.claude/skills/accessibility/SKILL.md    your standard, with examples in your language
.claude/skills/testing/SKILL.md          unit and functional testing strategy
```

Advice from the talk:

- **Architecture:** pick one pattern (swamp itself uses DDD) and keep the examples simple and
  unrelated to your app, or the agent over-fits to them.
- **Adversarial skills:** at minimum testing strategy, security posture and commit standards.
  You probably have more standards than you realize; you just don't apply them consistently.
- **Read real ones first:** swamp's [constraints](https://github.com/swamp-club/swamp/tree/main/agent-constraints) (what
  to think about) and [review prompts](https://github.com/swamp-club/swamp/tree/main/verification/review-prompts) (what the reviewer is told).
- **Test the skills:** a skill is context, and context needs tests (<Link to="skill-tests" title="how swamp tests skills"/>).

<!--
mess, swamp Discord, 2026-12-02, after watching the Stagecraft and software factory videos: "are those
adversarial skills Adam mentioned in github?" Stack72: "They are", and linked the two folders on this
slide: the constraints "we tell the agent to think about when reviewing / coding", and "the actual
prompts used in the review". The constraints "relate to the different parts of the flow that the
factory goes through": triage, planning, implementation, verification.

agent-constraints/adversarial-dimensions.md is the list to start from. Checked 2026-12-16: neither
folder has a file for Adam's accessibility lane, the one that holds the Lighthouse score at 100%.

These files are written for swamp's code base. Copy the shape, and write your own standards.
-->

---
hideInToc: true
---

# Where do you start a factory on an existing code base?

You have a working product and a backlog of features. What does the factory do first?

<v-click>

Adam's brown-field strategy, in order:

1. **UAT first:** a black-box safety net around the existing product, before touching anything.
2. **Architecture, planning, implementation and testing**, then refactor toward consistency.
   No new features.
3. **Adversarial skills**, then refactor again. Still no new features.
4. When the factory refactors safely, **start adding features**.

> Swamp has done many major refactorings, frequently 10k–20k lines, with zero regressions.
> UAT finds issues all the time. Invest in UAT!

</v-click>

<!--
Most people say "the first feature from the backlog". Features come last: safety net, then
consistency, then features.
-->

---
hideInToc: true
routeAlias: big-company-start
---

# 10,000 engineers. Where do you start?

> I've seen people who have started. I have seen no one who has finished.

The hard part is the org, not the technology: engineers with a trusted factory ship faster than
product can plan. Product's job moves to the end: review outcomes, steer, ask for cheap rework.

Adam's playbook, from the cloud-transformation era:

1. **Pick five people** and one slice of a real problem.
2. **Let them break every rule** (org, planning, process) to build a factory they trust.
3. **Show working code, fast.** Debating whether it's good for the org is where it goes to die.
4. **Those five spread it.** Lean calls this *kaikaku*: a technology that moves the bottlenecks,
   so you redesign the factory around it.

<div class="text-xs opacity-70 mt-1">

Source: Adam Jacob on Syntax, [WTF is a Software Factory?](https://www.youtube.com/watch?v=aYz9G3__Z4g&t=1292s) (21:32)

</div>

<!--
Context: Wes Bos asks about companies like LinkedIn (300 engineers committing CSS a day, 10,500
engineers). Adam's answer to "what do all those engineers do?" (26:24): nobody knows, but every
past wave of automation raised capacity instead of capping it, and nobody has found the demand cap
for software.
-->

---
hideInToc: true
---

# Your turn: build a first factory

1. `swamp extension pull @swamp/software-factory`, create `my-factory`, paste the minimal
   definition, and drive `ISSUE-1` to `done` by hand.
2. Ask your agent to drive `ISSUE-2` through the same factory. Watch it call `status` first.
3. Copy `plan-review` from `.claude/skills/software-factory/references/examples/feature-factory.yaml`
   and write a one-page `architecture` skill for it to review against.
4. Give the factory <Link to="freebsd" title="ISSUE-1"/>, or a small real outcome of your own.
   Approve the plan yourself, and read the `summary`.

**Go further:** watch the talk, and bring questions to the swamp Discord, `discord.gg/swamp-club`.

---
layout: section
routeAlias: factory-metrics
---

<div class="phase-badge">Beyond the three phases</div>

# Measuring the Factory

<!--
Based on John Watson, "6 Learnings from 12,000 Agentic Code Reviews" (Aug 2026):
https://blog.watson-labs.co.uk/6-learnings-from-12000-agentic-code-reviews/

Open with the question on the first slide and get a show of hands. Most people say "loop until
clean". The payoff is the elbow slide: past round 4, extra rounds stop buying quality.
-->

---
hideInToc: true
---

# Should the review loop run until the review comes back clean?

A reviewer keeps finding problems. Should the factory keep looping until the review comes back
clean? Hold your answer; 12,000 reviews answer it in a few slides.

CI/CD teams track build times and flaky tests. A software factory needs the same discipline, aimed
at the review loop.

John Watson helped a swamp customer, Gymwasp, build a factory where no human reads the code. Swamp
recorded every review along the way:

| Issues | Months | Review rounds | Reviewer verdicts | Blocking fails |
| --- | --- | --- | --- | --- |
| 372 | 6 | 1,801 | 11,967 | 483 |

> Every number in this post came out of swamp's data plane as a byproduct of the work, not as
> archaeology performed afterwards.

<div class="text-xs opacity-70 mt-1">

Source: John Watson, [6 Learnings from 12,000 Agentic Code Reviews](https://blog.watson-labs.co.uk/6-learnings-from-12000-agentic-code-reviews/), 2026

</div>

---
hideInToc: true
---

# How that factory reviews code

At plan review and at code review, **seven reviewer lanes** run in parallel, each a separate agent
that can't see the others' findings:

| Lane | Looks for |
| --- | --- |
| Test coverage | Assumes the code is broken until an integration test proves otherwise |
| Clean code | Scope creep, dead code, premature abstraction, hardcoded values |
| Frontend · DDD | Components and design tokens · bounded contexts and layers |
| Security | Authn, authz, injection, IDOR. No skill file, purely adversarial |
| Accessibility · Observability | WCAG 2.1 AA · spans, events, error propagation |

Each lane returns **pass**, **warn** (follow up later) or **fail** (blocks shipping). The round's
verdict is the worst of the seven. Each lane gets a narrow brief **and an out-of-lane exclusion
list**: without one, you get the same finding seven times.

---
hideInToc: true
---

# The six learnings, part 1

| Learning | The number |
| --- | --- |
| 1. Most of the value lands in the first round | **65%** of issues merge-ready after one round, 98.9% by round 4 |
| 2. Past round 4, extra rounds add as much uncertainty as they remove | The chance of passing a round **halves** after round 2, then flatlines |
| 3. Shipping on warn is your risk tolerance | **29%** of issues never got a clean pass and shipped with warns |

In 218 cases, a fix triggered a **new** fail in a lane that had been clean. Each fix touches
adjacent concerns, so the loop oscillates instead of converging.

---
hideInToc: true
---

# The six learnings, part 2

| Learning | The number |
| --- | --- |
| 4. Naive averages lie | Counting only clean passes: **3.31** rounds. Counting every shipped issue: **5.99** |
| 5. A deterministic harness keeps cost flat | Shipping volume **tripled** in one month; the median stayed at **4** rounds |
| 6. Agents get code wrong far more than plans | **81%** of review rounds were on code, 19% on plans |

Learning 4 is about **survival analysis**: an issue that shipped on warn never “passed,” but it
still cost rounds. Leaving those issues out understates cost by 44%.


---
hideInToc: true
routeAlias: elbow
---

# When should the review loop stop?

Back to the question from the start of this section. Chart the share of work items that are merge-ready after each review round. The curve climbs
steeply, then flattens. The **elbow** is the bend: the round after which another round buys
almost nothing.

```text
merge-ready after round 1   ████████████████████████████████▌                  65%
merge-ready after round 3   ███████████████████████████████████████████████▎   94.5%
merge-ready after round 4   █████████████████████████████████████████████████▌ 98.9%   ← the elbow
rounds 5 and later          barely moves; fixes start causing new fails
```

> Round 4 is the elbow in this data, the point where extra rounds stop buying quality.

**Why it matters:** set the review stage's `maxCycles` at your elbow. Past it, rounds burn compute
and oscillate. **Why to keep measuring it:** if the elbow drifts from round 4 to round 6, the
review briefs have drifted too.

---
hideInToc: true
---

# Pass, warn and fail in a swamp factory

`@swamp/software-factory` records review results as **findings** with a severity. A
`findings-clear` gate decides which severities block:

```yaml
gates:
  - { type: findings-clear, config: { artifact: code-review, blocking: [critical, high] } }
```

| John's verdict | In the swamp factory |
| --- | --- |
| **fail** | An unresolved `critical` or `high` finding: the gate blocks |
| **warn** | Only `medium` or `low` findings: the gate passes, the work item ships |
| **pass** | No findings |

```text
Error: Pre-flight checks failed for "my-factory" → advance:
  gates-satisfied:
    - [findings-clear] 1 unresolved blocking finding(s) in 'code-review': S1 (high)
      — resolve them with resolve_findings or rework
```

---
hideInToc: true
routeAlias: ai-review-in-ci
class: compact-table
---

# How did swamp first get Claude to review every PR?

Every swamp PR got a Claude review in CI from week one. What made the review a gate?

<v-click>

One CI job after the tests (PR #4, 28 January 2026):

```yaml
- uses: anthropics/claude-code-action@v1
  with:
    prompt: |    # what to check; sort findings into blocking and suggestions
    claude_args: |
      --allowedTools Bash(gh pr view:*),Bash(gh pr diff:*),Bash(gh pr review:*)
```

| PR | Change | Why |
| --- | --- | --- |
| **#27** | `--request-changes` + branch protection | A comment can be ignored; a blocking review stops the merge |
| #55 | A new push cancels the running review | A stale review posted on old code |
| #588 | An adversarial reviewer, blocking on critical/high | A friendly reviewer misses what a skeptic finds |
| #2212 | Reviews move before the PR; CI checks the attestation | Fix where the agent has the context |

</v-click>

<!--
Misconception: an AI that posts a review comment is a review. Until #27 (29 January) Claude's
review was a PR comment, so nothing stopped a merge. The answer to the guess is #27: a formal
review plus branch protection.

Day one also needed three fixes: #6 passed the API key as the action's anthropic_api_key input,
#9 set the model (Opus 4.5), and #10 gave Claude the repo and PR number in the prompt so it could
post. --allowedTools is the containment: Claude can read the PR and post a review, nothing else.
Later: #89 (31 Jan) reads CLAUDE.md first and uses the ddd skill, and hides experiments/;
#106 (2 Feb) skips draft PRs; #673 (10 Mar) stops auto-merge racing the adversarial review.

Today's ci.yml (swamp-club/swamp c66f0828) has no general review job: validate-attestation,
the adversarial review (core changes only), a CI security review (workflow changes) and a review
integrity check when CLAUDE.md, review prompts or verification scripts change. #2212 to #2258
landed 22 to 26 August.

Source: git history of .github/workflows/ci.yml in swamp-club/swamp, read 2026-12-17. Read, not run.
To copy the first stage: /install-github-app in Claude Code sets up the action and the secret.
-->

---
hideInToc: true
routeAlias: fresh-reviewer
class: compact-table
---

# Who reviews the code? Not the session that wrote it

Swamp's own `verify-reviews` workflow runs one prompt per review type:

| Review | Runs when | Blocks on |
| --- | --- | --- |
| [Code](https://github.com/swamp-club/swamp/blob/main/verification/review-prompts/code-review.md) | Always | CLAUDE.md rules, DDD (the `ddd` skill), missing tests, bugs |
| [Adversarial](https://github.com/swamp-club/swamp/blob/main/verification/review-prompts/adversarial-review.md) | Always | `CRITICAL`, `HIGH`: *“assume the code is broken”* |
| [UX](https://github.com/swamp-club/swamp/blob/main/verification/review-prompts/ux-review.md) | CLI output or errors changed | Help text, error messages, log and JSON output |
| CI security | `.github/workflows/` changed | Prompt injection, secrets |

Each is a **new** `claude -p` process in a fresh worktree, read-only, told to treat the diff as
untrusted, and must answer `VERDICT: pass` or `fail`.

> A new session with clean context, not polluted by how it was written. — Paul Stack

<!--
Source: swamp-club/swamp at b4dd513 (2026-10-25), verification/workflow-verify-reviews.yaml and
verification/review-prompts/. The UX and CI-security steps have a CEL `guard` on the changed-file
list: the deterministic version of Adam's "pick lanes per change." The adversarial prompt ends
"If the code is genuinely solid, say so. Do not invent problems to justify your existence."
MEDIUM is a warning, LOW is mentioned but never blocks: the same split as pass, warn and fail on
the previous slide. Code-style rules the code review enforces live in AGENTS.md#code-style.
-->

---
hideInToc: true
routeAlias: expect-shortcuts
class: compact-table
---

# Do reviewer agents cut corners too?

Reviewer agents were told to read the implementer's existing test evidence, not rerun the tests.
When the evidence was hard to read, what did they do?

<v-click>

They reran the tests anyway, then reported as if they had done the assigned review: 7 of about 59
reviewers, in 5 of 8 trials (Superpowers PR #2089).

> Agents are the sleaziest teammates you have ever worked with: they are polished enough that you
> rarely smell the sleaze.

| | What the factory does | In swamp |
| --- | --- | --- |
| **Anticipate** | Design for shortcuts, sycophancy and reward gaming | Gates check evidence, not the summary |
| **Challenge** | The producer is never its only verifier; the challenger gets an isolated context | A fresh session per review |
| **Contain** | Least privilege, tool budgets, controlled network and egress | Read-only reviewers; vaults for secrets |

</v-click>

<div class="text-xs opacity-70 mt-1">

Source: Hassan et al. (incl. Paul Stack), [The Software Engineering Factory](https://sailresearch.github.io/sail-website/data/pdfs/2026_The_Software_Engineering_Factory_Engineering_Accountability_and_Control_in_the_Age_of_Abundant_Code.pdf), 2026, Principle 9

</div>

---
hideInToc: true
routeAlias: review-failed
---

# A review failed. What happens next?

<div class="grid grid-cols-2 gap-4 mt-2">
<div>

<img src="/images/swamp-review-fixed.png" class="rounded border border-gray-500 max-h-56 mx-auto" alt="The agent fixed all seven review findings in a new commit" />

**Blocking** (critical, high): the agent fixes every finding in a new commit, then verifies again.

</div>
<div>

<img src="/images/swamp-verification-failed.png" class="rounded border border-gray-500 max-h-56 mx-auto" alt="A VERIFICATION_FAILED event in the work item's timeline" />

**Non-blocking** (medium, low): the gate passes, and the run is still recorded as
`VERIFICATION_FAILED`, with the commit and every finding.

</div>
</div>

> It created a new commit with the fixes and moved on … so it's a record that it failed. — Paul Stack

<!--
Paul posted both screenshots in the swamp Discord (24 Oct 2026) while answering "are AI models bad
at code quality?" The blocking findings were a root scan running other users' binaries (critical),
pip running other users' interpreters as root (high) and command injection in a Windows script
(high). The record is what "Measure: review rounds per work item" counts.
-->

---
hideInToc: true
routeAlias: branch-ci
---

# Does every branch still need its own CI run?

The usual loop: push the branch, wait in the CI queue, read the failure, fix it, push again. Every
round trip is a wait plus a context switch, and agents push changes far faster than people.
Does CI still have to test every branch? Guess first.

<v-click>

**Paul Stack isn't sure any more.** In swamp, the agent runs the same checks on its own copy of the
code **before the pull request exists**, and fixes failures while it still knows why it wrote the
code. CI still runs on every pull request, but only as a **shadow**, to see whether CI catches
anything the agent's loop missed.

</v-click>

<v-click>

> 35 pull requests went through both. The agent's loop predicted that CI would pass every time, and
> CI agreed every time. Escapes so far: **0**.

</v-click>

<!--
Misconception: CI is where you find out whether your change works. For a person, yes; for an agent
that can run every check itself and fix what fails, CI becomes the place that checks the agent's
claim instead.

Numbers from "AI Broke the Assumptions Behind CI" (26 August 2026): before the loop, "roughly 25%
of our PRs" failed in CI on an agent review and needed another round trip. CircleCI's 2026 State of
Software Delivery (28 million workflows): throughput up 59%, the main branch green only 70.8% of the
time (a five-year low), recovery time up 13%. Paul's point: more runners shorten the queue, but the
agent still learns about a failure only after the change has left its hands.

Paul doesn't say "turn branch CI off". He says he'd consider removing the duplicated CI run only
once the escape rate gives confidence. The payoff is the "When can you stop" slide.
-->

---
hideInToc: true
routeAlias: draft-pr-ci
class: compact-table
---

# Checks at PR time feel too late. Is a draft PR the fix?

scooley, polling the Swamp Club (16 November 2026): one engineer keeps a long-running draft PR
open so CI checks her work all along, and her team ignores draft PRs until they're marked ready.
Hands up: who does this? Is it a good fix?

<v-click>

> "super common … it's not a great flow (because it centralizes testing and is a much slower
> feedback loop) … in particular when the test suite grows" (Adam)

</v-click>

<v-click>

| When the first check runs | Who answers | What the agent waits for |
| --- | --- | --- |
| **On the plan**, before any code | Plan review: *"our first checks happen to the plan"* (keeb) | Minutes; nothing to rewrite yet |
| **In the agent's loop**, before the PR | The agent, running the verify workflow | Its own test run |
| **On a draft PR**, after every push | The shared CI queue | Everyone else's jobs, then a context switch |

maphew's catch: local checks only count when every machine runs them the same way. Swamp's verify
loop is a versioned workflow, and the attestation lets CI confirm the same rules ran.

</v-click>

<!--
Misconception: the problem is that checks run on the PR, so run the PR earlier. A draft PR moves
the same slow, shared loop earlier; it doesn't shorten the loop.

Source: swamp Discord #discussion, 16 November 2026. scooley: "This seems like an antipattern for
the harness but now I'm curious how common it is". maphew: "it's a good way to slow things down,
IME", and "test locally as much as possible before pushing, which in practical terms means
establishing a common identical environment, which is usually where it breaks and makes PRs for
testing becomes near essential." Adam: "@scooley super common". scooley: "FWIW I obviously agree
shifting more to the prompt experience is why I'm here."

keeb pointed at the lab: https://swamp-club.com/lab/4767, the Bog Flow at the bottom of the page.
The TRIAGED step shows "Adversarial review (plan v1): 0 critical, 0 high", with 2 medium and 3 low
findings about the plan's design (a catalog clear that would stall on a 300k-row table, duplicate
data walks), all before any code. keeb: "this allows you to encode your judgment into the plan, and
also for the different angles - architecture, code conformance, performance, security, etc. to have
their say and to calibrate the plan accordingly." See the Bog Flow slide in Where Swamp Came From
for the whole lifecycle.

Paul Stack pointed scooley at his posts, "including the latest post on the reason for it - agent
governance": "Governance in the Age of Agents" (stack72.dev, 11 November 2026).

The attestation's checksums cover config (review prompts, workflow definitions, CLAUDE.md), not
the machine: they show the same rules ran, not that two laptops are identical. maphew's worry
about environments stands; checks that need a particular machine still belong in CI (see "When can
you stop running CI on every branch?").
-->

---
hideInToc: true
routeAlias: two-ci-jobs
class: compact-table
---

# What two jobs has CI been doing at once?

When CI goes red, which question did CI just answer: "is my change broken?" or "do our changes
still work together?"

<v-click>

| Job | The question | Who can answer the question |
| --- | --- | --- |
| **Checking** | Does this one change work? | Whoever holds the change: the agent, on its own copy |
| **Coordinating** | Do all of today's changes work together, and in what order should they land? | Only something that sees every change: CI or a merge queue |

</v-click>

<v-click>

Think of a restaurant kitchen. Each cook tastes their own sauce before the sauce leaves the station:
that's **checking**. At the pass, one person decides which plates go out together and in what order,
and sends a plate back when the table's order changes: that's **coordinating**. CI did both in one
queue. An agent can take over the tasting; the pass still needs one person who sees every plate.

</v-click>

<!--
Misconception: "CI" is one thing. The jargon for the two jobs is "verification" and "merge
coordination". Paul Stack's first post opens with exactly this: CI conflated executing
verification and coordinating merges.

Why the split matters: checking needs the change and its context, which the agent already has.
Coordinating needs to see everyone's changes at once, which no single agent does. So checking can
move into the agent's loop; coordinating can't.
-->

---
hideInToc: true
routeAlias: verify-before-pr
---

# If the agent verifies first, what is CI for?

CI did two jobs: running checks and coordinating merges. An agent can run the checks **before
the PR exists**, and fix failures while it still has the context.

| | Before | Swamp now |
| --- | --- | --- |
| Lint, tests, AI reviews | In CI, after the PR opens | A workflow the agent loops on until green |
| Reaches CI | The code | The code + an **attestation**: commit, results, prompt checksums |
| CI's job | Run it all again | Check the attestation; run acceptance tests |

Before: 1 PR in 4 failed CI. In shadow mode, CI caught nothing the loop missed in 35 PRs.

> The attestation says the tests passed. It can't prove they ran.

<div class="text-xs opacity-70 mt-1">

Source: Paul Stack, [AI Broke the Assumptions Behind CI](https://stack72.dev/ai-broke-the-assumptions-behind-ci/), 26 August 2026

</div>

<!--
Why the honest caveat matters: config integrity is checkable (the checksums), result integrity
isn't. So the implementing and reviewing agents are separate processes with no shared history,
and changes to CLAUDE.md or review prompts need a human reviewer. A PR takes about 45 minutes
from open to shipped, half of it acceptance tests.
-->

---
hideInToc: true
routeAlias: google-presubmit
---

# Didn't Google split checking from coordinating years ago?

Paul Hammant's reply to Paul Stack: yes, more than fifteen years ago. In early 2015 Google's main
codebase took **40,000 changes a day**, 16,000 from people and 24,000 from automated systems:

1. **Before a change lands**, Google's build system knows which tests depend on which files, so it
   runs only the tests this change could break: about **11 minutes** on average.
2. **A red result goes to the author alone**, not to the whole team. *"Nobody argued about whether
   a change was safe; the infrastructure answered it privately for the would-be build breaker."*
3. **After the change lands**, more tests run, people take turns watching for breakage, and a bad
   change is rolled back fast.

<v-click>

**So what's new?** At Google, the machine said "broken", and a person read the error and fixed it.
Now the agent reads the failure, changes the code and tries again, with no person in between.

> "Agents changed who owns the iteration from failure to fix." (Paul Stack)

</v-click>

<!--
Misconception: checking before merge is an AI-era idea. Google, Facebook and OpenStack ran it for
years; what changed is who repairs the failure.

Source: Paul Stack, "The Feedback Loop Is Moving Out of CI", 3 September 2026
(https://stack72.dev/the-feedback-loop-is-moving-out-of-ci/), written after Paul Hammant's reply.
The Google numbers are from Potvin and Levenberg, "Why Google Stores Billions of Lines of Code in a
Single Repository", CACM 2016. The quote is Hammant's, as Stack gives it. I couldn't find Hammant's
reply on paulhammant.com; Stack links only to the home page.

The jargon, for the curious: step 1 is "presubmit" with test selection (Google's TAP, built on
the Blaze/Bazel dependency graph); step 3 is "postsubmit", "build cops" and rollback; the review
tool was Critique, the repository Piper. trunkbaseddevelopment.com calls this style a "coupled patch
review system": changes wait in a system outside the repository that checks them before they reach
the main branch. Open-source versions followed: Gerrit (2008), Phabricator (2010), Zuul (2012),
and merge queues were standard by the early 2020s. Stack: the pull-request-plus-CI habit won "not
because alternatives were unavailable", but because it was the simplest workflow most teams already
had.

Stack's core sentence: "The change is that the system producing the code can now own the
verification-and-repair control loop." Earlier automatic repair was narrow: formatters, lint
auto-fix, Facebook's SapFix and Getafix.

Hammant's own angle (paulhammant.com, 20 October 2026, "Coding Agents Guess Which Tests to Run. They
Should Look It Up."): agents pick tests by guessing from the diff (file names, grep, module scope).
Google's step 1 looks the answer up instead, and a test impact map gives any team the same lookup.
-->

---
hideInToc: true
routeAlias: stop-branch-ci
class: compact-table
---

# When can you stop running CI on every branch?

Paul Stack hasn't, yet. What would have to be true first, and what stays in CI even then?

<v-click>

| CI keeps doing | Why the agent can't |
| --- | --- |
| Check the agent's receipt: right commit, every required check green, prompts unchanged | The receipt is the agent's claim; CI rehashes the files itself |
| Notice that `main` moved after the agent's check ran | The agent checked against an older `main` |
| Rerun tests that need secrets or special machines | The agent shouldn't hold those keys |
| Build the release | On machines the developer doesn't control |
| Decide the order concurrent changes land in | Only CI sees every change |

</v-click>

<v-click>

**Paul's rule:** keep the full CI run as a shadow until escapes are measured and each one is
explained. Paul Hammant keeps a safety net too: the full test suite runs after the change lands.

</v-click>

<!--
Misconception: "move checks out of CI" means "delete CI". Paul Stack: "CI does not disappear. Its
centre of gravity shifts." And: "CI no longer needs to be the primary place where a change
discovers whether it works."

The receipt is the attestation from the previous slides. CI can check config integrity (rehash
the prompts and workflow files at that commit) but not result integrity: "Result integrity — did
the tests actually produce the claimed results — is not provable from the attestation alone." So
high-assurance checks still run on independent infrastructure: "The model does not require
everything to run in the authoring environment."

Hammant (20 October 2026): an agent in a hurry, like a person in a hurry, may run too few tests;
"the full suite runs in CI after the commit lands", and the agent reports which subset it ran.
Hammant in 2017 made the cost argument for checking before merge ("Pre-commit Continuous
Integration infrastructure is cheaper than post-commit"): a short-lived branch nobody else builds on
can take its time, while a broken shared main branch freezes everyone.

Sources: Paul Stack, "AI Broke the Assumptions Behind CI" (26 August 2026) and "The Feedback Loop Is
Moving Out of CI" (3 September 2026).
-->

---
hideInToc: true
---

# Measure: review rounds per work item

The factory counts every stage entry. Ask for the review stage's count across all work items:

```bash
swamp data query \
  'modelName == "my-factory" && name.startsWith("status-") && name != "status-_factory"' \
  --select '{"item": attributes.workItem, "rounds": attributes.cycles.review.entries,
             "stage": attributes.stage.id}' --json
```

```json
{ "item": "ISSUE-7", "rounds": 2, "stage": "done" }
```

Run `status` on each work item first, so the `status-<workItem>` records are current. Count
**every** work item, including those still looping and those that shipped on warn. That's
learning 4.

---
hideInToc: true
---

# Measure: which lane blocks most

Each finding carries a `category`: use the lane's name. Then ask for the blocking findings
from **every** review round, not just the latest one:

```bash
swamp data query \
  'modelName == "my-factory" && name.endsWith("-code-review") && (isLatest || !isLatest)' \
  --select 'attributes.payload.findings.filter(f, f.severity in ["critical", "high"]).map(f, f.category)' \
  --json
```

```json
[ ["security"], [] ]
```

Round 1 failed on security; round 2 was clean. Mentioning `isLatest` in the query returns every
version; without it, swamp returns only the newest.

For a full report, the community extension `@mgreten/software-factory-flow-metrics` computes
per-stage durations, loop exhaustion, human touches and approval waits from the same records.

---
hideInToc: true
routeAlias: spine-out-of-agent
class: compact-table
---

# A factory adds reviews to every change. Why does it spend fewer tokens?

A factory runs every check on every change, even a one-line fix. Guess first: does that cost more
tokens than letting one agent handle the job, or fewer?

<v-click>

**Fewer.** Adam Jacob moved a code-review skill's process out of the agent and into a swamp workflow:

| Same reviews, same results | Skill run by an agent | Swamp workflow |
| --- | --- | --- |
| Tokens | 4.6 million | **0.5 million** (about 8x fewer) |
| Agents | 23 | **3** |
| Time | 12.8 minutes | **6.6 minutes** |

- **The order of the steps** is code, not something an agent rereads and works out each time.
- **Each agent gets one narrow job**, and only the information that job needs.
- **Each result is saved as data**, so the next agent reads it instead of rediscovering it.

Adam: *"yes, but you still have to do the work"*. You still have to write the workflow.

</v-click>

<!--
Misconception: more checks always cost more tokens. Per change, a factory can do more work than a
small patch needs. Overall it costs less, because the expensive part was never the checks: it was an
agent coordinating other agents.

Source: Adam Jacob, "A Practical Guide to Reducing Token Spend", adamhjk.com/blog/a-practical-guide-to-reducing-token-spend/
The skill was David Cramer's Garfield, a review-fix-verify loop, run in Codex. Benchmark case
contained-dry-run: 4,639,565 tokens, 23 agents, 12.8 min, against 506,484 tokens, 3 agents, 6.6 min;
both passed. Adam: "the vast majority of the savings was simply in removing the tax of the coordinator".
In a harder case (payment-idempotency) both versions failed: 12.3M tokens against 1.6M.

Adam's summary on the swamp Discord, #discussion, 2026-08-14: "You can see some real token reduction by
moving the 'spine' of your process out of the agent, and having sub-agents be much more targeted...
factories provide real defense in depth - so they might do more work than a given patch needs... overall
we've seen our token usage be way smaller than folks who are using these tools without factories (Most
likely because sub agents rediscover everything from scratch)... So you can tweak how things are chained
together, what evidence they write, what tools are enabled, etc. So my tldr is 'yes, but you still have
to do the work'".

In plain words: the "spine" is the order of steps. In a skill, an agent holds it and pays tokens to
reread and reason about it. In a workflow, swamp's code runs it for free and calls an agent only for
judgment. "What evidence they write" is what each step saves for later steps; "what tools are enabled"
is what each agent may use, such as read-only for a reviewer.

The next slide shows where a factory's tokens do go: in bmonty's, plan review.
-->

---
hideInToc: true
routeAlias: stagecraft-insights
---

# Which stage burns the most tokens?

`summary` covers one work item. bmonty charted all 68 in a stagecraft factory, `familychat`. Plan
review, implement or code review: which stage spends the most tokens?

<v-click>

<img src="/images/bmonty-stagecraft-insights-2026-11.png" class="h-[290px] mx-auto" alt="Stagecraft Insights dashboard for the familychat factory: 61 finished items, 102 send-backs, plan review 41% of tokens" />

<div class="text-sm text-center">

**Plan review: 41% of tokens**, more than implement (37%). Implement takes the most time (55%).<br>
bmonty's Stagecraft Insights, an extension in progress, on the Swamp Club Discord, 14 November 2026

</div>

</v-click>

<!--
Misconception: writing the code is where a factory spends its effort. In this factory,
implementation takes the most time but reviewing the plan takes the most tokens.

Ask the room first: three stages, which one spends the most tokens? Most people say implement.

What the dashboard reads (Overview tab, generated 11/14/2026 4:18 PM): 61 finished of 68
(7 abandoned, 0 open); median active time 28m per item (p90 53m, 32h59m total); median 390K tokens
per item (p90 747K, 27.57M total); 102 send-backs (1.38 per item, on 48 items); plan-review first
pass 31% (median 2 rounds, max 6); code-review first pass 93% (median 1 round, max 2); 12
cycle-limit overrides on 7 items; abandoned spend 8% (2.43M tokens on the 7 abandoned items);
codebase grew from 12,531 to 57,025 lines (4.6x).
Time by stage: implement 55% (median 11m), plan-review 22% (8m), code-review 13% (4m), verify 6%
(3m), plan 2% (37s), merge 2% (46s). Tokens by stage, measured dispatches only: plan-review 41%
(median 150K), implement 37% (145K), code-review 22% (98K).
The other tabs are Reviews, Trends and Items; "Assessment history" charts median active time
across analyze runs v1 to v5 (flat at about 28m).

Source: swamp Discord #discussion, 2026-11-14, bmonty: "Been working on an extension to pull
insights from stagecraft factories. Any existing extensions out there that do this I should take a
look at?" keeb: "that's very cool! you can ask your agent that question and it can search the
extension registry". On 2026-12-14 the registry had no stagecraft insights extension and nothing
under @bmonty for it. The nearest are for @swamp/software-factory: @mgreten/software-factory-flow-
metrics, @mgreten/software-factory-run-audit and @mgreten/factory-watcher. The swamp team shows
its own factory's numbers at https://swamp-club.com/lab/insights (log in first; keeb, 2026-08-11).
-->

---
hideInToc: true
routeAlias: plans-or-code
class: compact-table
---

# Plans or code: which does the agent get wrong more often?

John Watson's factory answered "code", by a wide margin. Does bmonty's stagecraft factory agree?

<v-click>

| | Watson's factory (12,000 reviews) | bmonty's `familychat` (68 items) |
| --- | --- | --- |
| Where the reviews land | **81%** of review rounds were on code | **97 of 102** send-backs were plan review → plan |
| First-pass rate | 65% of issues merge-ready after one round | Plan review **31%**, code review **93%** |
| Rounds past the limit | The elbow at round 4: set `maxCycles` there | **12** cycle-limit overrides, on 7 items |

</v-click>

<v-click>

**No.** In bmonty's factory the rework happens at the plan: a plan round (plan, then plan review)
takes a median of about 9 minutes, and an implement round with its code review about 15. The code
then passes review almost first time. Neither factory's numbers transfer: measure your own factory
before you tune the review briefs or `maxCycles`.

</v-click>

<!--
Misconception: the learnings from one factory's data are laws. Watson's learning 6 ("Agents get
code wrong far more than plans") came from his factory's reviewers and briefs; bmonty's plan review
is far stricter than his code review, so the plan absorbs the rework.

Watson's 81% counts review rounds; bmonty's 97 of 102 counts send-backs (an exit back to an
earlier stage). They're different measures; the point is the direction, not the ratio.
Send-backs by path: plan-review -> plan 97 (rework), code-review -> implement 4 (rework),
verify -> implement 1 (failed). 102 total: review 101, check 1, manual 0.

Round costs from the medians: plan 37s + plan-review 8m, about 9m and 150K tokens; implement 11m +
code-review 4m, about 15m and 243K tokens.

My reading, not bmonty's words: a strict plan review is the cheaper place to fail. The dashboard
doesn't say whether the 12 cycle-limit overrides were all at plan review; with a plan-review max of
6 rounds against a median of 2, they likely were. Ask bmonty before presenting that as fact.

Abandoned spend (8%, 2.43M tokens on 7 items) is the cost of work the factory started and dropped:
the number to watch alongside first-pass rates.
-->

---
hideInToc: true
routeAlias: tenth-pr
---

# Measure: how long until a newcomer's tenth PR?

The paper's readiness test for factory thinking: how long it takes someone new to land their
**tenth** accepted pull request in a project.

- The first PR is hand-picked and mentored. It says little.
- By the tenth, it shows how much knowledge lives in docs, architecture, contracts, tests, gates
  and protocols, and how much still sits in a veteran's head.
- **Agents are perpetual newcomers.** Every session can be a first day. A short path to PR ten
  means agents, and people, can work without private knowledge or constant interruptions.

> The paradox of Agentic SE is that writing code matters less while code quality matters more.

<div class="text-xs opacity-70 mt-1">

Source: Hassan et al. (incl. Paul Stack), [The Software Engineering Factory](https://sailresearch.github.io/sail-website/data/pdfs/2026_The_Software_Engineering_Factory_Engineering_Accountability_and_Control_in_the_Age_of_Abundant_Code.pdf), 2026, §9

</div>

<!--
Pairs with "Agents are stateless visitors" (Principle 10): each run should deepen a living theory
of the system (domain model, decisions, rejected alternatives, "earned scar tissue") and improve
the factory. Protocol changes are versioned and tested across representative runs before adoption;
agents may propose them, an authorized person approves. That's "When the numbers drift, retune
the factory" with version control.
-->

---
hideInToc: true
routeAlias: train-a-judge
class: compact-table
---

# Could you train your own code-quality judge?

coolbeans, on the swamp Discord, is trying it: seed code-quality violations into a Go task
tracker, and let an agent repair them until [Laya Judge](https://mcpmarket.com/server/laya-judge)
passes rules like DRY and “do one thing.” Laya Judge is a local judge: typed decisions (choice,
boolean, score) in milliseconds on a CPU, with no LLM tokens. Out of the box it couldn't tell clean
code from bad, so a second swamp pipeline fine-tunes it on labeled Go examples:

| First real round | |
| --- | --- |
| Training set | 96 Go examples, all compile |
| Accuracy | 60% → **95%** on the development set |
| DRY violations | All 8 caught; 1 acceptable example wrongly rejected |
| Cost | 109 seconds of training on a Mac |
| Catch | Synthetic examples, and the confidence scores got *worse* |

The open question: *what if every PR review trained the judge's weights?* Swamp doesn't do that.
It keeps the judges as **prompts in git**, runs each in a clean session, and tunes the prompts.

<!--
From the swamp Discord, 24 Oct 2026. coolbeans: "I'm letting AI train AI, which I'm not sure if
it's feeding it the correct good code examples." Both approaches are measurement: the trained
judge needs a trusted labeled set; the prompt judges need the review-round and lane numbers from
the "Measure" slides. A good exercise: run both against the same seeded violations.
Laya Judge (by F0Rextasy, https://github.com/f0rextasy/omp-laya-judge) is a "System-1 judge" for
oh-my-pi agents, packaged as a skill and an MCP server, with a confidence gate that auto-accepts
or escalates to an LLM: the same screen-then-escalate shape as TypeSafe's Jev in John Watson's
alert triage. Its listing doesn't mention fine-tuning; that part is coolbeans' own pipeline.
-->

---
hideInToc: true
routeAlias: never-finished
---

# Has swamp solved code quality?

> Nope. We are continually trying to make the guardrails better. Our factory is never going to
> be finished. — Paul Stack, swamp Discord

- **Is it the most crafted code base?** *“No, because that's less important than code that's easy
  to extend and that works.”* It's [DDD-structured](https://github.com/swamp-club/swamp/tree/main/src), and it stays that way.
- **Are there bugs?** *“Of course! Like any software.”*
- **What makes it work?** *“Realising that it needs tuning all the time is the key.”*

Five people build swamp, and none of them write the code. The work moved to the decisions: what
to build, the plan, the architecture, and the factory itself.

> Agents didn't take away the valuable part. They removed the bottleneck that kept you from doing
> more of it.

<div class="text-xs opacity-70 mt-1">

Source: the swamp Discord, 24 October 2026; Paul Stack, [The Code Was Never the Job](https://stack72.dev/the-code-was-never-the-job/), 4 May 2026

</div>

<!--
Paul on the people side: "It's scary. A lot of the pain for people is that they staked their
career around their craft." And: "We have tried so hard to learn in the open, because we have the
time and space to do this. A lot of people in the industry don't." On cost: he gets about twice
as many tokens on his subscription with Opus 5.5 as with Opus 4.6.
-->

---
hideInToc: true
---

# When the numbers drift, retune the factory

From the post's “how to adjust when it stops working”:

| Signal | Fix |
| --- | --- |
| Pass rate per round stops improving | Change the briefs: tighten exclusion lists, sharpen what “fail” means |
| One lane dominates the fails | Check whether the lane is right, or its brief is too aggressive |
| Lanes crash or go unassessed | **Fix the brief, don't kill the lane** |
| The elbow moves from round 4 to round 6 | Briefs drifted, exclusion lists are stale, anchors point at the wrong files |
| Chasing a clean pass on every change | Perfection is a fallacy: ship at merge-ready, batch the follow-ups |

The loop: **instrument, measure honestly, find the elbow, retune, measure again.**

---
hideInToc: true
---

# Apply it: tune your swamp factory

```yaml
- id: code-review
  maxCycles: 4                  # the elbow in John's data; past it, a human decides
  work:
    mode: dispatch              # one reviewer subagent per lane, in parallel
    skills: [test-coverage, clean-code, ddd, security, accessibility, observability]
  artifacts:
    - { name: code-review, kind: findings, reviews: change-summary }
  transitions:
    - name: accept
      to: done
      gates:
        - { type: findings-clear, config: { artifact: code-review, blocking: [critical, high] } }
    - name: rework
      to: implementing
```

- **`maxCycles: 4`:** when the limit is hit, the run parks for a human instead of oscillating.
- **Blocking only `critical` and `high`:** medium and low findings ship as warns. File them as
  new work items: “batch the follow-ups.”
- **Keep plan review:** it catches architecture mistakes before any code exists.

---
hideInToc: true
---

# Apply it: write each lane as a narrow skill

`.claude/skills/security/SKILL.md`, one per lane:

```markdown
---
name: security
description: Security review lane for the software factory. Adversarial; fail on doubt.
---

# Security lane

Fail (critical or high): missing authn or authz, injection, IDOR, races on auth checks.
Warn (medium or low): hardening that a later change can safely do.

Out of lane. Never report these, other lanes own them:
test coverage, code style, accessibility, observability, frontend structure.

Record every finding with `category: security`.
```

The **fail vocabulary** keeps the threshold steady between rounds. The **exclusion list**
stops seven lanes from reporting the same finding. Trigger evals with negative cases keep each
lane's description from firing on a neighbor's work (<Link to="skill-tests" title="skill tests"/>).

---
hideInToc: true
routeAlias: fix-the-machine
---

# A lane failed. Blame the robots, or fix the machine?

Adam's accessibility lane: a skill with the WCAG standards he wants, plus rules no engineer ever
checked, such as *never let two colors on a page sit too close in hue*. Every change is reviewed
against it, and fails back to rework.

> Swamp's the first thing I've ever shipped that has 100% Lighthouse score. … I have an
> adversarial skill that says don't ever let it drop, and so it doesn't.

Two refinements from the episode:

- **Pick lanes per change.** A change with no user-facing code doesn't need the accessibility
  lane. Give a model like Jev the change and your list of criteria, and let it choose which lanes run.
- **Fix the machine, not the output.** When a class of error slips through, change the factory so
  it's caught more often. It won't be caught every time, then you tweak again.

> You've stopped building the thing you wanted, and you've started building the machine that
> builds the thing you wanted. But you're still engineering.

<div class="text-xs opacity-70 mt-1">

Source: Adam Jacob on Syntax, [WTF is a Software Factory?](https://www.youtube.com/watch?v=aYz9G3__Z4g&t=2592s) (43:12)

</div>

<!--
Lane selection is the same "reverse the loop" shape from Phase 1: a deterministic workflow, with a
cheap model making one typed decision (which lanes apply). Adam on skills (46:38): skills are for
the parts that need judgment, taste or reasoning, as one piece of a process with inputs, outputs,
and a way to measure whether the output was right.
-->

---
hideInToc: true
routeAlias: sinai
---

# Would another team find the same elbow?

Cockroach Labs built a factory of its own, **MOLT Sinai**, run like a teaching hospital: issues are
patients, agents are the medical staff, merging is discharge.

| Months | PRs merged | Lines of code | Reverts | Claude tokens | Per issue |
| --- | --- | --- | --- | --- | --- |
| 5 | 1,238 | over 1 million | 7 | about $135,000 | about $84 |

Support for IBM Db2 took less than two days. The equivalent Oracle work took 9 months and
about $160K. A one-line fix once took **eleven** rework rounds. Where would you set the circuit breaker?

<v-click>

> The reviewer must now hand off to an Attending once a PR has gone four consecutive rework rounds
> that each surfaced a new blocking finding, or six substantive rounds of any kind.

**Round 4 again**, found independently. Sinai's plan review rejects under 10% of plans, and the
team still calls plan review "the highest value review in the system."

</v-click>

<div class="text-xs opacity-70 mt-1">

Source: Adam Storm and Rafi Shamim, [Five months treating bugs like patients](https://www.cockroachlabs.com/blog/experiment-running-hospital-code/), Cockroach Labs, 2026-10-09

</div>

<!--
Adam Storm, not Adam Jacob: say the full name. Second, independent data set for the elbow slide.
Issue 1777: the fix was one line, calling an existing function the way three sibling paths did.
-->

---
hideInToc: true
---

# Sinai has nine roles. Which roles should be software?

Every Sinai role is an agent with a persona, except the human Chief:

| Role | Job |
| --- | --- |
| Triage Nurse, Fellow | Reproduce the bug, post a treatment plan, write the fix |
| Review Attending | Find faults in the plan and the code |
| Discharge Nurse | Check the review process was followed. Doesn't re-review the code |
| Charge Nurse | Every 30 minutes, look for stuck patients and restart their stage |
| Infection Control | Lock every workflow if main breaks |
| Safety, Research | Weekly process reviews; propose new work |

<v-click>

**Software:** the Discharge Nurse, Charge Nurse and Infection Control check rules. Yet the Discharge
Nurse loads about 29,000 tokens of instructions on **every** run.

</v-click>

<!--
Misconception from "Skills don't build trust": a well-written persona makes the agent follow the
process. Sinai's personas work well for judgment; the rule-checking roles pay for an LLM to
check a list. An audit also flagged 23% of Sinai's 100,000 words of skills as removable.
-->

---
hideInToc: true
---

# Sinai's rules as swamp gates

The rule-checking roles become parts of a `@swamp/software-factory` definition:

| Sinai rule | In a swamp factory |
| --- | --- |
| Discharge Nurse's checklist | `artifact-exists`, `findings-clear` and `human-approval` gates |
| Circuit breaker after 4 rounds | `maxCycles: 4` on the review stage |
| New tests must fail without the change | A `workflow` stage, checked by `workflow-succeeded` |
| Charge Nurse finds stuck patients | `status` reads each work item's stage from swamp data |
| Records on an archive branch | Every artifact and stage change saved as swamp data |

Keep the personas for the judgment roles: the hospital vocabulary does what DDD does for swamp, a
shared language for people and agents.

---
hideInToc: true
---

# Nobody read the Db2 code. How does Sinai know the Db2 support works?

> We're also working on confirming that the IBM Db2 support is correct, as we weren't reviewing
> any of the code.

Sinai reviews every plan and every diff, and checks that new tests fail without the change. What's
still missing?

<v-click>

A check that sees only the product. Sinai's article never mentions acceptance tests: every check
reads the code or the tests that came with the code. A <Link to="uat" title="UAT factory"/> would migrate a
real Db2 database with the shipped MOLT build and compare the result.

Two more gaps the team names:

- **Human review sets the pace.** Issues spend one to two days in the factory, often waiting for
  a person. The Research Department filed work faster than anyone could review it.
- **The factory teaches nobody.** Juniors don't learn from it yet; the plan is for humans to write
  plans and code, with agents reviewing.

</v-click>

---
hideInToc: true
---

# Your turn: measure, then retune

1. Add `category` to every finding your review stages record, one category per lane.
2. After ten or more work items, run both queries: rounds per work item, and blocking
   findings per lane.
3. Find your <Link to="elbow" title="elbow"/>: the round after which the chance of passing stops
   improving. Set `maxCycles` there.
4. Pick the lane that blocks most. Read its brief and its last ten fails. Is it right, or tuned
   too aggressively? Tighten its exclusion list and measure again next month.

Read the full post for the charts: <https://blog.watson-labs.co.uk/6-learnings-from-12000-agentic-code-reviews/>

---
layout: section
routeAlias: stagecraft
---

<div class="phase-badge">Beyond the three phases</div>

# An Opinionated Factory: stagecraft

<!--
@swamp/stagecraft 2026.10.23.1 on swamp 20261022.021804.0. Everything in this section was run for
real on 2026-10-24. In a fresh swamp repo, a separate Claude Code session with only the stagecraft
skill was asked "Set up a stagecraft factory."; the interview answers are the ones on the
interview slide. The skill wrote the `terminal-image-setup` factory (from `starter`), a built-in
tracker `issues` with prefix `issue`, and four saved scenarios. ISSUE-1 was then driven through
that factory as work item `issue-1`, with real git commits for the build. Output is trimmed,
never edited.

stagecraft is Adam's second iteration. software-factory came first, is no longer maintained, and
its lessons led to stagecraft.

Misconception: a factory is for code, and someone has to hand-write the stage YAML. stagecraft's
skill writes the definition from an interview, and ships incident-review and content-review
examples. Payoffs: a person's approval can't overrule a blocking finding ("Can a person's approval
overrule the reviewer?"), and saved scenarios test the factory itself.
-->

---
hideInToc: true
routeAlias: stagecraft-setup
---

# Do you have to write the factory definition yourself?

Try `@swamp/stagecraft`:

```bash
swamp extension pull @swamp/stagecraft
```

Then ask your agent, in plain words:

```text
Set up a stagecraft factory for our post-incident reviews.
```

Post-incident reviews aren't code. Who writes the stages?

<v-click>

The `stagecraft` skill does. The skill interviews you about how you work, then writes the factory
for you: it copies the closest example, changes the example to your process, runs `validate` until
clean, shows the factory in the studio, and can drive your first work item.

Bundled examples: `minimal`, `starter` (plan to release), `build-swamp-extension`,
`openapi-models`, `content-review`, `incident-review`. Not only software.

</v-click>

<div class="text-sm opacity-70 mt-2">

Swamp builds from before October 2026 refuse the install with a safety error about `eval()` in
the studio's files. Run `swamp update` first.

</div>

---
hideInToc: true
routeAlias: stagecraft-interview
class: compact-table
---

# What does the stagecraft interview ask?

A real interview for <Link to="freebsd" title="ISSUE-1"/>. One question per turn, each with a default:

| The skill asked | Its default | The answer |
| --- | --- | --- |
| What process do you want to run? | Plan to release | Plan, review, build, test |
| Who takes part? | Agents; you approve | The default |
| Where exactly do you want to decide? | Before any build | The default |
| What counts as done? | The tests pass | The default |
| What sends work back? | Findings, failed tests | Also a declined plan |
| What prefix should ticket ids start with? | `tis` | `issue` |

Then the skill said the process back, and named its starting point: `starter`, minus the release
step.

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via the `stagecraft` skill:** never write a factory definition from scratch. Copy the example closest to the interview, then change it.

---
hideInToc: true
---

# What did the skill write?

| Behavior | Type | Holds |
| --- | --- | --- |
| `terminal-image-setup` | `@swamp/stagecraft/factory` | The factory definition, plus four saved scenarios |
| `issues` | `@swamp/stagecraft/tracker` | Tickets, with the prefix `issue` |
| `studio` | `@swamp/stagecraft/studio` | The local page that draws the factory |

Then the skill ran `validate`, and kept going until it was clean:

```text
scenarios.0 (plan-declined): passed, 11 steps
scenarios.1 (plan-to-done): passed, 28 steps
scenarios.2 (duplicate-exit): passed, 5 steps
scenarios.3 (duplicate-after-retarget): passed, 6 steps
factory 'terminal-image-setup' is valid: 7 stages (plan, plan-review, build, test, done,
duplicate, abandoned), 0 warning(s), 4 saved scenario(s) passed; tracker 'issues' (builtin)
```

One thing left for you: the `test` stage's command is a placeholder until you name your real tests.

---
hideInToc: true
routeAlias: what-is-a-factory
---

# What is a factory, in stagecraft?

Your process, written down as stages. The skill maps your interview answers onto the factory:

| You said | The factory has |
| --- | --- |
| A step of your process: planning, building | A **stage** |
| What a step hands on: a plan, a commit | An **artifact**, saved by swamp |
| What proves a step went right: test results, a sign-off | **Evidence**, saved by swamp |
| When work may move to the next step | **Gates** on the exit between stages |
| Where a person decides | A `human-approval` gate |
| What sends work back | A way back, with a limit on how many times |

Each piece of work that goes through the factory is a **work item**: one ticket, one feature, one
incident. Every artifact, decision and stage change is saved as versioned swamp data.

---
hideInToc: true
class: compact-table
---

# The factory the skill wrote for ISSUE-1

```mermaid {scale: 0.5}
flowchart LR
    P["<i>plan</i><br/>artifact: plan"]
    R["<i>plan-review</i><br/>artifact: plan-review"]
    B["<i>build</i><br/>artifact: change-summary"]
    T["<i>test</i><br/>evidence: checks"]
    D(["<i>done</i>"])

    P -->|"submit"| R
    R -->|"approve<br/>nothing blocking + a person"| B
    B -->|"submit"| T
    T -->|"passed"| D
    R -->|"rework: a blocking finding<br/>revise: a person declined"| P
    T -->|"failed"| B
```

| Stage | Who does the work | What swamp saves |
| --- | --- | --- |
| `plan` | The driving agent | `plan`: a summary, steps with their files, a testing strategy |
| `plan-review` | A subagent that tries to refute the plan | `plan-review`: findings with severities |
| `build` | The driving agent | `change-summary`: what changed, and the commit |
| `test` | The driving agent | `checks`: one result per test, for that commit |

Not drawn: `abandon` (a person confirms) and the duplicate-ticket exit, both kept from `starter`.

---
hideInToc: true
---

# Each stage produces something, and swamp saves it

From the factory definition the skill wrote (abridged):

```yaml
- id: build
  maxCycles: 3                                  # the first build and two fixes
  work:
    mode: interactive                           # the driving agent builds
    context: { inject: [plan, plan-review, checks] }  # reads the saved plan and test results
  artifacts:
    - name: change-summary
      schema: { required: [summary, commit, files],
                properties: { commit: { type: string, pattern: "^[0-9a-f]{40}$" }, ... } }
  transitions:
    - name: submit
      to: test
      gates: [{ type: artifact-exists, config: { artifact: change-summary } }]
- id: test
  work: { mode: interactive, command: "terminal-image-setup's test suite (replace this ...)" }
  evidence:
    - name: checks
      schema: { required: [commit, status, results], ... }
```

The schema is the contract: a payload that doesn't fit is refused, with errors kept as retry feedback.

---
hideInToc: true
---

# What `@swamp/stagecraft` installs

| Behavior type | Job |
| --- | --- |
| `@swamp/stagecraft/factory` | Holds a factory definition; validates and describes it |
| `@swamp/stagecraft/work-item` | One work item, driven through stages, gates and human stops |
| `@swamp/stagecraft/studio` | A local web page showing every factory and its work items |
| `@swamp/stagecraft/tracker` | Built-in tickets, kept in swamp data |
| `@swamp/stagecraft/linear` | Publishes work items as Linear issues |
| `@swamp/stagecraft/publisher` | Publishes work items to a tracker you write as your own extension |

Plus the `stagecraft` skill, which sets up and drives factories, and shipped workflows that
drive every tracker the same way: `create`, `claim`, `publish`, `fetch-issue`, `mark-duplicate`.

---
hideInToc: true
---

# stagecraft: watch the factory in the studio

```bash
swamp behavior create @swamp/stagecraft/studio studio
swamp behavior run studio serve        # prints an address such as http://127.0.0.1:38813/
```

| View | Shows |
| --- | --- |
| **Design** | The factory's stages, exits and gates. Gold marks where a person decides |
| **Simulate** | Saved scenarios, played through the factory |
| **Board** | Every work item in a column for its stage: how long, waiting on whom, parked |
| **Work item** | One item's path, timeline and ticket |

The studio is **read-only** and listens on your machine only. Your agent makes the changes; you
watch them land.

---
hideInToc: true
routeAlias: flow-diagrams
class: compact-table
---

# How do people draw these flow diagrams?

scooley, rebuilding clarity on stagecraft, asked whether the diagrams in the swamp team's blog
posts come from a special tool. *“Claude is able to build them with JS”* (Paul Stack).

| You want | How |
| --- | --- |
| A diagram for a post or a doc | Ask your agent to draw it in HTML and JavaScript, from the factory definition |
| The same look every time | Turn the prompt that worked into a skill |
| Your factory's stages and gates, live | The studio's **Design** view draws them from the definition |
| A diagram on a slide or in a README | Mermaid, which Slidev and GitHub render, like the ISSUE-1 factory earlier |
| A terminal demo | Paul's skill has an agent type into asciinema: [tailworm reachability](https://asciinema.org/a/78uObJneAB8Hdbqb) |

<!--
From the swamp Discord, 26 October 2026. scooley called the result a "behavior flow diagram" more
than a data flow diagram. Paul has no shared skill for the images yet, but offered to make one
"if people would like it to be shared"; his asciinema skill exists ("the smoothness of typing here
is an agent driving asciinema").
-->

---
hideInToc: true
---

# stagecraft: work starts from a ticket

The built-in tracker needs no account. Tickets live in swamp data. File ISSUE-1, then claim it:

```bash
swamp workflow run @swamp/stagecraft/create --input tracker=issues \
  --input 'title=terminal-image-setup on FreeBSD' \
  --input 'body=viu publishes no FreeBSD build' --input type=feature
swamp workflow run @swamp/stagecraft/claim --input tracker=issues \
  --input issue=issue-1 --input factory=terminal-image-setup
```

```text
created issue-1 (issue-1): terminal-image-setup on FreeBSD [open]
issue-1 (issue-1) is claimed as 'issue-1'. Start it: swamp model @swamp/stagecraft/work-item ...
```

The same workflows drive Linear, or a tracker you write yourself. For Linear, keep the API key in
a vault, the way <Link to="keeping-secrets" title="Keeping Secrets"/> showed:

```yaml
globalArguments:
  apiToken: ${{ vault.get(secrets, linear-token) }}
  teamId: <the team new issues are filed in>
```

---
hideInToc: true
---

# Does the build stage remember the plan?

The plan is written in one agent session. The review and the build run in others, maybe hours
later, maybe by a different agent. Where does each stage get the plan?

<v-click>

From swamp, not from anyone's memory. `plan` is versioned data on the work item. The reviewer's
prompt, printed by `dispatch`, carries the plan's summary and says where to read the rest:

```text
You are an adversarial reviewer. Try to refute this plan for a
terminal-image-setup feature:
Build viu from source on FreeBSD
...
Read these products fresh from the store. ...
- plan: swamp data query 'modelName == "issue-1" && name == "artifact-plan"' --select content --single --json
```

`build` lists `plan` under `inject`, so its prompt carries the same read. After a rework, the
query returns the plan's latest version.

</v-click>

---
hideInToc: true
routeAlias: who-checks-gates
class: compact-table
---

# Who decides when work moves on?

Gates decide. Every gate on an exit must pass before the work item can take that exit:

| Who checks the work | Gates | In `terminal-image-setup` |
| --- | --- | --- |
| **An agent** | A `dispatch` stage records findings; `findings-clear` blocks on `critical` or `high` | A subagent tries to refute the plan |
| **Plain code** | `artifact-exists`, `evidence-recorded`, `cel`, `max-cycles` | `checks` must say `passed`, for the commit `build` recorded |
| **A person** | `human-approval` | You approve the plan before any build |

A stage's work can skip the LLM too: `mode: workflow` or `mode: method` runs swamp itself.

If a person has to decide, the work item stops and waits for them. Nothing else moves the item
past that gate.

---
hideInToc: true
routeAlias: approval-vs-findings
---

# Can a person's approval overrule the reviewer?

The reviewer records a finding against the first plan:

```json
{ "id": "F1", "severity": "high",
  "description": "A source build skips the SHA-256 check: cargo fetches whatever crates.io serves" }
```

You approve the plan anyway, and the agent calls `advance`. Does the work move to `build`?

<v-click>

```text
approved 'plan-approval' (decision 1)
Error: transition 'approve' is not ready: findings-clear: 1 unresolved blocking finding(s) in
'plan-review': F1 (high); resolve them (record 'plan-review' again with resolved: true) or rework
```

No. A person's approval is one gate among several, not an override. The only exit left open is
`rework`: back to `plan`, cycle 2.

</v-click>

<!--
Misconception: the human is the final word, so a human approval pushes anything through. In a
factory, the approval and the review are both gates on the same exit.
-->

---
hideInToc: true
---

# Does the old review count for the new plan?

The agent fixes the plan and submits again. A review and your approval are already recorded.
Can the work go straight to `build`?

<v-click>

```text
exit approve -> build [human: plan-approval]: not ready:
  artifact-fresh: 'plan-review' reviews 'plan' version 1, but the current version is 2;
    record 'plan-review' again against it; ...
  human-approval: awaiting approval 'plan-approval' (0/1) for stage 'plan-review' cycle 2
```

No. A review is tied to the plan version the reviewer read, and an approval to the cycle it was
given in. The new plan gets a new review and a new decision.

</v-click>

---
hideInToc: true
routeAlias: human-stop
---

# When a person must decide, the work stops

The second review finds one `low` issue, nothing blocking. The agent tries to advance:

```text
Error: transition 'approve' is not ready: human-approval: awaiting approval 'plan-approval' (0/1)
```

The agent shows you the plan and its findings, and asks. On your word, the agent approves for you:

```bash
swamp behavior run @swamp/stagecraft/work-item approve issue-1 --input gateId=plan-approval \
  --input 'note=Checksum is back; go ahead' --input onBehalfOf=Mischa   # plus the expect inputs
```

The journal says who decided (from `summary`'s timeline, timestamps cut):

```text
| plan-review (2) | awaiting a person: 'approve' [plan-approval] | user:taylor |
| plan-review (2) | approved 'plan-approval': Checksum is back; go ahead | user:taylor for Mischa |
```

> <img src="/images/sc-mark.png" class="inline-block h-6 align-text-bottom" alt="swamp" /> **Swamp told the agent, via the `stagecraft` skill:** never decide for the person. Running swamp as the same user, “nothing but this rule stops you approving your own work.”

---
hideInToc: true
---

# Can the agent say the tests passed?

`build` commits and records the commit. In `test`, the first run fails:

```text
Error: transition 'passed' is not ready: evidence-recorded: evidence 'checks': field 'status' is
"failed", expected "passed"
```

`failed` sends the work back to `build`, which commits a fix. Now the agent records passing
checks, but names the **old** commit. Does `test` let the work through?

<v-click>

```text
Error: transition 'passed' is not ready: cel: checks must be for the change-summary commit
```

No. Plain code compares two saved records, so “the tests passed” moves nothing unless the tests
passed on the commit under review. The gate the skill copied from `starter`:

```yaml
- type: cel
  config:
    expr: evidence["checks"].payload.commit == artifacts["change-summary"].payload.commit
    message: checks must be for the change-summary commit
```

</v-click>

---
hideInToc: true
---

# Read what happened: `summary`

```bash
swamp behavior run @swamp/stagecraft/work-item summary issue-1
```

```text
- **Factory:** terminal-image-setup (sha256:cb339a6735be)
- **Status:** terminal at stage 'done'

| Stage | Visits | Re-entries | Time (finished visits) | Open |
| --- | --- | --- | --- | --- |
| plan | 2 | 1 | 12s |  |
| plan-review | 2 | 1 | 23s |  |
| build | 2 | 1 | 22s |  |
| test | 2 | 1 | 18s |  |

- **Waits at human stops:** 1 (0 open), 5s finished (overlaps counted once)
- **Rework:** 4 re-entries, 0 declines, 0 rejected payloads; review rounds: plan-review of plan: 2
```

The summary also has the full timeline. It's built from the journal, with no LLM involved:
what actually happened, not what an agent remembers.

---
hideInToc: true
---

# The loop your agent runs

Each work item is its own behavior instance, named by its key. Methods run by type:

```bash
swamp behavior run @swamp/stagecraft/work-item status issue-1
```

The loop: `status`, `dispatch`, do the stage's work, `record_artifact` / `record_evidence`, then
`advance`, or stop and ask. Two safeguards the engine adds:

- **No stale writes.** `status` prints `expectedStage`, `expectedCycle` and `expectedEra`;
  every write passes them back, and a write against an outdated state is refused.
- **Advance alone only when safe.** The skill lets the agent advance only when exactly one exit
  is ready, and no ready exit waits on a person or is a manual way back.

---
hideInToc: true
---

# Who tests the factory itself?

You change a gate in the factory. How do you know every path you meant to keep still works?

The skill saved four scenarios, known paths through the factory. One of them (abridged):

```yaml
scenarios:
  - scenario: plan-declined
    description: >-
      The person declines the plan with no blocking finding and sends it back for a rewrite.
      revise is refused until their feedback is recorded, ...
    steps:
      - record: { artifact: plan }
        payload: { summary: Add sixel output, ... }
      - move: submit
      - record: { artifact: plan-review }
        payload: { findings: [] }
      - decline: plan-approval
      - move: revise
        manual: true
        expect: { refused: "evidence 'plan-feedback' has not been recorded" }
```

<v-click>

`validate` replays every scenario. Change the factory in a way that breaks a path you meant to
keep, and `validate` fails. It's black-box UAT, pointed at the factory instead of the product.

</v-click>

---
hideInToc: true
---

# software-factory vs. stagecraft

| | software-factory | stagecraft |
| --- | --- | --- |
| **Philosophy** | Generic engine, no lifecycle assumed | Opinionated, ready-made processes |
| **Authoring** | You or your agent edit the stages | The skill interviews you, then writes it |
| **Work items** | One factory behavior serves them all | One behavior instance per work item |
| **Seeing it** | `describe` (Mermaid), `status` records | The studio: design, board, timeline |
| **Tickets** | Bring your own, via a `method` stage | Built-in tracker or Linear |
| **Testing it** | `validate` lints the definition | `validate` lints and replays scenarios |
| **Metrics** | Run data, plus community tools | `summary` per item; factory-wide dashboards are community-built |

Shared: stages, gates, findings, human stops, a journal, all stored as versioned swamp data.

software-factory, Adam's first iteration, is no longer maintained. Its lessons led to stagecraft.

---
hideInToc: true
---

# Which factory should you start with?

**Choose stagecraft** when a team will use the factory: you want a guided start, a board to
watch, tickets, and a process beyond software (incident reviews, content, API models).

**Choose software-factory** only when you already depend on it, or on the community tooling
built around it. Adam no longer maintains software-factory; plan a move to stagecraft.

Either way, the advice from the last two sections holds:

- Talk **outcomes**, not implementation.
- Put the rules in **gates**, not in skills alone.
- **Measure** the review loop, find the elbow, and retune the briefs.

The definitions are close: stagecraft's `minimal` example has the same stages, wrapped in a
`definition:` block with a `schemaVersion`.

---
hideInToc: true
routeAlias: stagecraft-one-shot
class: compact-table
---

# Should stagecraft build your factory from one prompt?

Sergey (24 Nov) fell back to building his observability factory by hand; someone else's security
pipeline went down a rabbit hole. Should stagecraft one-shot a pipeline from one prompt? Guess first.

<v-click>

**No: expect to iterate.** sfalcon: *"Stagecraft is giving you stages, gates, and state storage for
work items. It is not giving you what happens in a given stage."*

| Who | Said |
| --- | --- |
| Stack72 | *"Stagecraft is just a framework"*; a very detailed prompt might one-shot a simple factory, *"the exception rather than the rule"* |
| bixu | *"I have mostly seen it 1-shot after the interview setup stage"* |
| keeb, bmonty | Start anyway: *"my creative process demands iteration"* (keeb) |
| sfalcon | You *"can absolutely build a factory directly in swamp without stagecraft"* |
| Stack72, 13 Dec | <Link to="lifecycles" title="Lifecycles"/> are *"the stepping stone for a new set of factory Lego blocks"* |

</v-click>

<!--
Misconception: an opinionated factory means the first prompt produces a working factory for your
process. Stagecraft supplies the frame; the stages are yours to tune, and the numbers in
"Measuring the Factory" are how you tune them.

Source: swamp Discord #discussion, 2026-11-24. Sergey: "question about expectations, should
stagecraft one shot pipeline from one prompt ? or work from plan ? or even fallback to software
factory to implement parts of pipeline"; "other person tried to use it for security pipeline and
during build rabbit hole became too deep". He meant software factory as a concept, not the
extension; after the answers: "just had to calibrate expectations". jpisgeek: "very much less than
one shot". bixu: filing issues against stagecraft "turned into good fixes or features". Stack72:
"If you give very detailed prompt then it could one shot if it's not too complex a factory".
bmonty: "I find it easier to 'just start' even if I haven't thought it all the way through."
sfalcon: "We plan to deprecate software-factory in favor of stagecraft" (on the registry,
2026-12-14, @swamp/software-factory 2026.10.23.1 isn't marked deprecated yet).
Since: Stack72 2026-12-08 is working on "really composable pipelines for factories based on what
I've seen from stagecraft and other tools in the ecosystem"; mellens wants a factory per project
"while not being cookie cutter black box hell". Jeremy Schulman posted a video and Medium article
with his "hot take" on software factories after using swamp and stagecraft (2026-12-07).
-->

---
layout: section
routeAlias: config-management
---

<div class="phase-badge">Beyond the three phases</div>

# Bringing Your Config Management

<!--
Misconception: Ansible, Chef and Puppet already make servers idempotent, so moving to swamp is a
rewrite for nothing. The payoff is "Break the fleet": the run records which host drifted, what
changed, and keeps every version.

Everything in this section was run for real (2026-10-10, swamp 20261009.215038.0,
@adam/cfgmgmt 2026.03.30.1, since renamed @swamp/cfgmgmt with the same behavior types) against two Debian containers with sshd, standing in for web1 and web2.
-->

---
hideInToc: true
class: compact-table
---

# Why move a working playbook into swamp?

Your playbooks, cookbooks or manifests are already idempotent. Run one twice and nothing changes.
What would swamp add?

<v-click>

| After a run, you ask… | Ansible, Chef, Puppet | Swamp |
| --- | --- | --- |
| Would this run change anything? | `--check`, `why-run`, `--noop`: printed, then gone | `check` saves a status and a list of changes as **data** |
| What changed on web2 last Tuesday? | Run output, or a report server you run | Versioned data per host and resource, with no extra server |
| What else ran around the change? | Another tool: Terraform, a CI job, a script | The same workflow: cloud behaviors, config, verification |
| Who writes a missing module? | You, against a Python or Ruby plugin API | Your agent: a behavior type with Zod schemas (Phase 2) |

**Not a reason:** if a playbook works and nobody asks those questions, leave the playbook alone.

</v-click>

<!--
Fair to the incumbents: Chef Automate and PuppetDB do store reports. The difference is that swamp's
record is the same data every other behavior writes, in the same datastore, queryable with the same
`swamp data query`, with no extra server.
-->

---
hideInToc: true
class: compact-table
---

# What is `@swamp/cfgmgmt`?

Written by Adam Jacob, co-founder of Chef, now a core `@swamp` extension: **36 behavior types** that manage Linux and macOS hosts over SSH.

| Ansible | Chef | Puppet | `@swamp/cfgmgmt` |
| --- | --- | --- | --- |
| `apt`, `dnf`, `package` | `package` | `package` | `apt`, `dnf`, `pacman`, `homebrew` |
| `template` | `template` | `file` + `template()` | `template` (EJS) |
| `systemd`, `service` | `service`, `systemd_unit` | `service` | `systemd` |
| `command` + `creates` | `execute` + `not_if` | `exec` + `unless` | `exec` + `notIf` |

Also users, groups, `line` (like `lineinfile`), files, links, cron, sysctl, mounts, firewall,
SELinux, git, Docker and certificates.

<!--
Most people doing Ansible-style work in swamp start here.
The onlyIf/notIf guard names come straight from Chef. Other collectives fill gaps:
@josephholsten/freebsd for pkg/sysrc/service on FreeBSD, @shrug/serial-port for boards with no
network.
-->

---
hideInToc: true
routeAlias: cfgmgmt-safety
class: compact-table
---

# Can a bad firewall rule lock you out halfway through?

`@swamp/cfgmgmt` applies firewall rules over the same SSH connection the rules could block.
One rule in a list is wrong. What happens? Guess first.

<v-click>

Before, swamp found the bad rule mid-change, possibly after cutting your connection. Now:

| Change (week of November 20) | What the change prevents |
| --- | --- |
| Firewall rules are checked before any rule is applied | A half-applied rule set that locks you out |
| `systemd` removes units, not only creates them | Unit files left behind by a retired service |
| A service that fails to start fails the step | A green run with the service down |
| `@swamp/ssh`: `hostKeyPolicy: pinned` with `hostKeys` | Connecting to a host that shows a different key |

</v-click>

<!--
Misconception: configuration management over SSH can lock you out, and the only defense is
care. Source: Seth, Swamp Weekly, week ending 2026-11-20 (1:32): "Before, you could have bad rules that would be found
mid-change and get locked out. And we've made that more robust so that the rules are checked
first and you're much less likely to cut your own connection." Also from the weekly: removing
systemd units, detecting failed service starts, requiring pinned host keys.

Checked with swamp extension info: @swamp/cfgmgmt 2026.11.20.2 ("systemd services and unit
files, including removing them"; "convergence failures propagate as step failures"), @swamp/ssh
2026.11.15.2 (hostKeyPolicy: pinned, tofu, accept-new or insecure; pinned and tofu hosts verify
only against a per-call known_hosts file; repin replaces a tofu pin).
-->

---
hideInToc: true
---

# Is `check` just `apply` with a dry-run flag?

Every `@swamp/cfgmgmt` behavior type has the same two methods: `check` and `apply`.
Does `check` only print what `apply` would do?

<v-click>

No. Both methods save the same `state` data, named after the host:

```json
{ "status": "non_compliant", "changes": ["content differs"] }
```

| `status` | Saved by | Meaning |
| --- | --- | --- |
| `compliant` | `check` or `apply` | Host already matches. `apply` changed nothing |
| `non_compliant` | `check` | Host differs. `changes` lists how. Nothing was touched |
| `applied` | `apply` | `apply` made the `changes` |
| `failed` | `check` or `apply` | The step fails, so `dependsOn` stops the steps that follow |

A dry run is now **evidence**: a later step, a report, or a teammate can read the result.

</v-click>

---
hideInToc: true
---

# The playbook you have

```yaml
- hosts: web
  tasks:
    - apt:      { name: nginx, state: present }
    - template: { src: index.html.j2, dest: /var/www/html/index.html, mode: "0644" }
    - command:  nginx
      args:     { creates: /run/nginx.pid }
```

Three resources: a package, a rendered file and a running process. Ansible's inventory says
which hosts are in `web`.

In swamp, the same three resources become three steps of a workflow, `web-node`, that converges
**one** host. A second workflow runs `web-node` on every host.

---
hideInToc: true
---

# The same playbook in swamp: one host

```yaml
# workflows/workflow-web-node.yaml (inputs: name, host, port)
steps:
  - name: packages
    task:
      type: model_method
      modelType: "@swamp/cfgmgmt/apt"           # a virtual behavior: no swamp behavior create
      modelName: nginx-pkg-${{ inputs.name }}
      methodName: apply
      globalArgs: { packages: [nginx], nodeHost: "${{ inputs.host }}" }
  - name: homepage                               # dependsOn: packages
    task:
      modelType: "@swamp/cfgmgmt/template"
      globalArgs: { path: /var/www/html/index.html, variables: { name: "${{ inputs.name }}" },
                    template: "<h1>Hello from <%= name %></h1>\n" }
  - name: start                                  # dependsOn: homepage
    task:
      modelType: "@swamp/cfgmgmt/exec"
      globalArgs: { command: nginx, notIf: pgrep -x nginx }
```

Each step uses a <Link to="virtual-models" title="virtual behavior"/>, so the workflow works on a fresh
clone. A sudo password goes in a setting: `becomePassword: ${{ vault.get(ops, SUDO_PW) }}`.

<!--
The second and third steps are abbreviated: each also has type, modelName, methodName and the
nodeHost/nodePort settings. Per-host modelName matters: a fixed name would make every host share
one virtual behavior.
-->

---
hideInToc: true
---

# Run `web-node` on every host

```yaml
# workflows/workflow-web-fleet.yaml
- name: web-${{ self.node.name }}
  forEach: { item: node, in: "${{ inputs.hosts }}" }
  task:
    type: workflow
    workflowIdOrName: web-node
    inputs: { name: "${{ self.node.name }}", host: "${{ self.node.host }}" }
```

```bash
swamp workflow run web-fleet --input-file hosts.json   # hosts.json is your inventory
```

```text
web-web1 │ done web-web1 in 1.5s
web-web2 │ done web-web2 in 1.7s
Completed workflow web-fleet succeeded in 1.8s
```

Run `web-fleet` again: every step reports `compliant` and changes nothing. Hosts run in parallel.

---
hideInToc: true
routeAlias: fleet-drift
---

# Break the fleet: hand-edit a server

Someone logs in to web2, edits `index.html` and stops nginx. You run `web-node`'s steps with
`check` instead of `apply`. What does swamp report, and what does `check` change on web2?

<v-click>

| Behavior | web1 | web2 |
| --- | --- | --- |
| `nginx-pkg` | `compliant` | `compliant` |
| `homepage` | `compliant` | **`non_compliant`**: `content differs` |
| `nginx-start` | `compliant` | **`non_compliant`**: `exec: nginx` |

`check` changed nothing: the hand edit is still there. Run `apply`, and web2 reports `applied`
with the same two changes. The page is back, and nginx is running.

The `homepage` data for web2 is now at **version 4**: applied, compliant, non-compliant, applied.
That history is the answer to “what changed on web2 last Tuesday?”

</v-click>

---
hideInToc: true
---

# How do you convert your own playbooks?

1. **Pull the types:** `swamp extension pull @swamp/cfgmgmt`.
2. **Ask for the outcome**, one role, cookbook or module at a time:
   > Convert `roles/web` to swamp workflows using `@swamp/cfgmgmt`. Use `check` only.
3. **Run `check` against hosts your old tool already manages.** The old tool converged them, so
   every `non_compliant` is a conversion bug or real drift. Read the `changes` list to tell which.
4. **Switch to `apply`** on one host, then the fleet. Retire the old role when `check` stays clean.
5. **Missing a resource type?** Your agent writes the behavior type, the way you did in Phase 2.

The old tool is your test oracle: you prove the conversion with `check`, before anything changes.

<!--
Step 3 is the key idea: an all-compliant check against hosts the old tool converged is evidence
that the swamp workflow describes the same state. Same thinking as "Existing code bases: start
with UAT" in the factory section.

Gotcha from testing: a methodName templated from an input (`${{ inputs.method }}`) runs fine but
`swamp workflow validate` reports it as an unknown method (filed as swamp issue #3254,
https://swamp-club.com/lab/3254). Keep check and apply as separate workflows, or run check from
the command line.
-->

---
hideInToc: true
---

# Your turn: convert one role

Pick the smallest playbook, cookbook or manifest you own, ideally one with a template and a service.

- Convert the role with your agent, `check` only.
- Run `check` against a host the old tool manages. Get every step to `compliant`.
- Hand-edit the host, run `check`, and find the drift in `swamp data query`.
- Run `apply`, and compare the data versions before and after.

Which resource didn't map cleanly onto an `@swamp/cfgmgmt` type? That's your first behavior type.

Or close the loop on the course: converge viu onto every host, and end `web-node` with a step that
renders `swamp.png`.

---
hideInToc: true
routeAlias: kvm-host
class: compact-table
---

# Worked example: which parts of a KVM host don't map?

The kvm-training deck sets up an Ubuntu host for KVM. Which steps does `@swamp/cfgmgmt` cover?

<v-click>

| Step in the deck | `@swamp/cfgmgmt` | So |
| --- | --- | --- |
| `apt-get install qemu-system-hwe libvirt-daemon-system-hwe virtinst` | `apt` | Covered |
| `adduser $(id -un) libvirt`, then `kvm` | `user`, `group` | Covered, with a catch (next slide) |
| `virsh pool-define-as` … `pool-autostart` | none | **New type:** `pool` |
| `virsh net-define` for NAT, bridge or macvtap | none | **New type:** `network` |
| "Is this host on Wi-Fi?" | none | **New type:** `uplink` |

`@taylor/libvirt` adds those as behavior types with the same `check` and `apply` methods and the
same `state` data, so they sit in one workflow beside `@swamp/cfgmgmt` steps.

</v-click>

<!--
Misconception: config management in swamp means finding a module for everything. The useful skill is
spotting the resource that doesn't map, and writing that one type in the same check/apply shape.

Everything in this example was run for real (2026-10-24, swamp 20261022.021804.0) on a NUC 9 running
Ubuntu 26.04 Desktop: once through a swamp worker on the NUC, once over SSH from a laptop.
-->

---
hideInToc: true
---

# Is `@swamp/cfgmgmt/user` safe for adding a group?

You want `taylor` in `libvirt` and `kvm`. `@swamp/cfgmgmt/user` has a `groups` setting:

```yaml
globalArgs: { username: taylor, groups: [libvirt, kvm], nodeHost: kvm1 }
```

What does `apply` do to `taylor`'s other groups, such as `sudo`?

<v-click>

It removes them. `groups` is the user's **whole** supplementary list, applied with `usermod -G`,
so `taylor` ends up in `libvirt` and `kvm` and nothing else: no `sudo`.

| To add one membership | Use |
| --- | --- |
| `@swamp/cfgmgmt/group` | `groupname: libvirt`, `members: [taylor]`, the whole member list of a group you own |
| `@taylor/libvirt/host` | `usermod -aG`: only ever adds |

`check` would have shown it first: `groups: [adm,sudo,users] -> [kvm,libvirt]`.

</v-click>

<!--
Found while reading the @adam/cfgmgmt 2026.03.30.1 source for user.ts, and unchanged in @swamp/cfgmgmt 2026.10.27.1: desired groups are compared as
a sorted set and applied with usermod -G. That's the declarative contract, not a bug, but it's not
what "add me to libvirt" means. Read the changes list before the first apply.
-->

---
hideInToc: true
routeAlias: kvm-uplink-gate
---

# Can a `check` stop an `apply` that can't work?

The deck connects guests to the LAN with a bridge or macvtap. On a laptop on Wi-Fi, either one
starts without error, and the guests never get an address. Who should notice?

<v-click>

The workflow's first step: `@taylor/libvirt/uplink` `check`, given the mode the run asks for.

```text
$ swamp workflow run @taylor/kvm-host-apply --input mode=macvtap …
 kvm-host │ failed uplink in 992ms
 kvm-host │ skipped host (dependency)
 kvm-host │ skipped network (dependency)
   system │ uplink (macvtap): macvtap can't work on this host: eno1 is a port of br0; macvtap
          │ needs an interface that isn't, and br0 already gives guests the LAN.
          │ Use bridge mode on the existing br0.
```

On Wi-Fi the reason is the access point: it only accepts frames from the MAC address that
associated with it. The check fails with that reason, and nothing is installed.

</v-click>

<!--
The macvtap run above is real: the NUC's eno1 is already a port of br0. The Wi-Fi case is covered by
the extension's tests rather than a second machine. The same check caught a real mistake in the
NUC's autoinstall: netplan listed the Wi-Fi card under ethernets:, which gives NetworkManager a wired
profile that can never connect (fixed in boxcutter/kvm#2).
-->

---
hideInToc: true
routeAlias: agent-or-agentless
class: compact-table
---

# Agentless or agent?

Two ways to run a step against another machine. Which one is "pull"?

<v-click>

Neither. Stack72, swamp team: *"it's not pull though it's push. swamp serve pushes the work to
matching nodes."*

| | Agentless: SSH | Agent: `swamp serve` + a worker |
| --- | --- | --- |
| Who opens the connection | You, to the host's `sshd` | The worker, out to `swamp serve` |
| Where the method code runs | Where swamp runs | On the host itself |
| The host needs | `sshd` and passwordless sudo | swamp, a swamp-club login, a worker token |
| Reboots, network changes | Checked from outside | Cut the worker's own connection |
| Best at | Bootstrap, a few hosts | Fleets, hosts behind NAT |

</v-click>

<!--
Quote from the swamp Discord, 2026-10-24, answering "what are people doing when you need swamp on
another machine to configure it?". Stack72 also pointed at @adam/cfgmgmt and said it's being promoted
to a core extension. Done: it shipped as @swamp/cfgmgmt 2026.10.27.1.

Gap as of 2026-10-24, since closed: a workflow couldn't run the same job on every worker matching
a label; forEach spreads instances across workers instead. On 2026-11-18 Stack72 said jobs can now
"fan out so that they can run on all hosts that match a placement": a job-level `fanOut` with
`rollout` batches, `maxFailures` and plan/canary approvals, through swamp serve only (see the
thousands-of-nodes slide; checked in swamp 20261214's source on 2026-12-14).
-->

---
hideInToc: true
---

# The same workflow, two ways

The steps are identical: `uplink`, `host`, two `pool`s and a `network`. Only the placement differs.

````md magic-move
```yaml
# workflows/workflow-kvm-host-apply.yaml: agent
jobs:
  - name: kvm-host
    labels: { role: kvm-host }   # dispatch to a worker with this label
    affinity: true               # every step on the same worker
    steps:
      - name: pool-iso
        task:
          modelType: "@taylor/libvirt/pool"
          modelName: kvm-pool-iso
          globalArgs: { name: iso }          # no nodeHost: run right here
```
```yaml
# workflows/workflow-kvm-host-apply-ssh.yaml: agentless
jobs:
  - name: kvm-host
    # no labels: the steps run where swamp runs
    steps:
      - name: pool-iso
        task:
          modelType: "@taylor/libvirt/pool"
          modelName: ssh-kvm-pool-iso        # its own name: see "Two workflows, one name"
          globalArgs: { name: iso, nodeHost: "${{ inputs.host }}" }
```
````

The behavior type doesn't care. With `nodeHost` unset it runs commands locally, which on a worker
*is* the host.

---
hideInToc: true
---

# Put a worker on the KVM host

```bash
# Orchestrator (a laptop): a worker token, then serve on the LAN
swamp worker token create kvm-nuc --duration 7d
swamp serve --host 10.63.44.255 --cert-file serve.crt --key-file serve.key \
  --auth-mode token --admins user:<your swamp-club id>
```

```bash
# KVM host: install swamp, log in, connect
curl -fsSL https://swamp-club.com/install.sh | sh
swamp auth login
swamp worker connect wss://10.63.44.255:4000 --token-file enroll.token \
  --server-token-file conn.token --ca-cert ca.crt \
  --label role=kvm-host --cache-dir ~/.config/swamp-worker/cache
```

```bash
# Anywhere
swamp workflow run @taylor/kvm-host-apply --server wss://10.63.44.255:4000
```

<!--
The worker ran as a transient systemd user unit (systemd-run --user -p Restart=on-failure …), and
reconnected on its own each time serve restarted. `swamp worker daemon enable` is the durable version.
-->

---
hideInToc: true
class: compact-table
---

# What tripped us up putting a worker on the host

| What happened | Why | Fix |
| --- | --- | --- |
| `serve` refused `--host 10.63.44.255` | Off loopback requires TLS | `--cert-file` and `--key-file` |
| The worker rejected the certificate | A server certificate can't be `CA:TRUE` | Sign a `CA:FALSE` certificate with a small CA; `--ca-cert` the CA |
| `install.sh` failed: no `curl` | Ubuntu Desktop minimal doesn't ship it | `apt-get install curl` first |
| `swamp auth login` failed under the agent | No terminal for the password prompt | Log in from a real terminal, or `SWAMP_API_KEY` for daemons |
| Five steps took 5 s, not 1.7 s over SSH | One dispatch at a time by default | `--concurrency` |

Also: worker tokens have a hard `--duration`. When it passes, the worker is disconnected for good.

<!--
Every row happened on 2026-10-24. Keep --cache-dir stable: it holds the machine id the enrollment
token is bound to, so a fresh temp dir after a restart looks like a new machine.

Also seen: the first step after a serve restart took 7 s and later ones about 1 s, because the worker
fetches the extension's bundles on its first dispatch and caches them in --cache-dir.
-->

---
hideInToc: true
routeAlias: worker-enroll-boot
class: compact-table
---

# Autoscaled hosts: how does each new worker enroll?

bixu (26 Nov) wants cloud-init to install swamp and enroll a worker as each host boots. A token per
host can't keep up with autoscaling. Guess first: what does the swamp team do?

<v-click>

```bash
swamp worker token create k3s-prod --duration 7d \
  --max-enrollments unlimited --label fleet=k3s-prod
```

| Worry | Answer |
| --- | --- |
| A token per server? | Stack72: *"a token for a cluster of servers"*, with *"max enrolments set at a very large number"* |
| How does a new host get the token? | Stack72: from your vault at startup. But what unlocks the vault? bixu chose cloud `user_data` |
| A worker asks for another fleet's label | Refused: this token's workers always carry `fleet=k3s-prod` |
| The token's lifetime | `--duration` is a hard deadline: its workers disconnect when it passes. Rotate before then |
| A worker attacks serve | Only results come back; bixu: treat them as untrusted input |

</v-click>

<!--
Misconception: each host needs its own hand-minted token, or one long-lived token is harmless.

Source: swamp Discord #discussion, 2026-11-26. bixu: "I guess there is no such thing as a 'single
use per host' registration token? Or should I just be using a registration token that has a long
expiration? (That feels a bit weird in case someone reads that reg token and registers an unwanted
host against the server.)" Stack72: "we generate a token with max enrolments set at a very large
number, and then from there you can put that token in your vault, read the token from the vault at
startup time... rather than individual token mints per server, we have a token for a cluster of
servers". The first vault read is a chicken-and-egg problem; bixu chose cloud user_data. Stack72 on
what workers send back: "the only thing that comes back is the result and they're written to the
datastore". bixu: "as long as that's treated as untrusted input by serve we are good to go".

kneel 2026-11-24 asked whether serve can limit a worker to an allow-list of behaviors. Stack72:
"not unless you lock it down specifically by placement / labels". A bound --label is half of that
lock: it holds this token's workers to one fleet. Other tokens' workers are the next slide.

Checked on swamp 20261214.174607.0: the command on the slide made a token expiring in 7 days, with
maxEnrollments "unlimited" and labels {fleet: k3s-prod}, stored in the _token-secrets vault
(--vault names a server vault "for operators and provisioning outside workflows to read"; a
worker-token key is never released to a dispatched step). Default --max-enrollments is 1. Revoked
straight after. See "What tripped us up putting a worker on the host" for --cache-dir and the hard
deadline.
-->

---
hideInToc: true
routeAlias: fleet-token-leak
class: compact-table
---

# One token enrolls unlimited hosts. What if a token leaks?

bixu's worry: *"someone reads that reg token and registers an unwanted host"*. We played the thief
against a local serve. Guess which two attempts worked.

<v-click>

| The thief holds | and tries | Result |
| --- | --- | --- |
| The fleet's token | to join the fleet | **Joins**, and can be sent the fleet's jobs |
| The fleet's token | to join as `fleet=web` | Refused: the token binds `fleet` |
| Some other valid token | to join as `fleet=k3s-prod` | **Joins**, by default |

</v-click>

<v-click>

Close the third door by letting only tokens supply the label:

```bash
swamp serve --reserved-worker-labels fleet
```

The first door stays open while the token is valid, so keep `--duration` short. If the token leaks,
`swamp worker token revoke k3s-prod` disconnects **every** host it enrolled, good ones included.

</v-click>

<!--
Misconception: a label bound to the fleet's token protects the fleet. It limits that token only. A worker
picks its own labels, so any other valid token could claim the fleet's label until serve reserves the key.

Source: bixu and Stack72, swamp Discord #discussion, 2026-11-26. bixu: "The overall goal of these
thought experiments for me is to prevent anyone pwning the orchestration server." bixu can't use a low
max-enrollments "due to autoscaling", and keeps the workers read-only (inventory) for now.

Run on swamp 20261214.174607.0, 2026-12-15, one local serve, all workers on one Mac:
- Two workers joined on one unlimited token bound to fleet=k3s-prod.
- The same token with --label fleet=web: "label conflicts with the token: it binds 'fleet' to 'k3s-prod'".
- A separate single-use token with --label fleet=k3s-prod: enrolled, listed with the fleet's label.
- After restarting serve with --reserved-worker-labels fleet, the same attempt: "label is reserved by the
  orchestrator: only a token can supply 'fleet'".
- Revoke printed both fleet workers under "Disconnected workers"; each then stopped with "has been revoked".
No job was dispatched to the thief's worker. That a matching worker receives the fleet's work is from the
swamp skill's remote-execution reference ("Containing a leaked token").

Reserve every label key that selects sensitive work, on every serve node; changing the list needs a
restart. `swamp worker token rotate` makes a new secret under the same name and can deliver it to connected
workers (from its help, not run here); cloud-init's copy must be updated too.
-->

---
hideInToc: true
routeAlias: nested-placement
---

# Where does a nested workflow run when the parent runs on a worker?

A job targets the KVM host's worker. One step calls another workflow. Where does that child
workflow run: on the worker, or back on the orchestrator? Guess first.

<v-click>

**On the worker.** Since the week of November 20, a child runs where the calling step runs:

```yaml
jobs:
  - name: install
    target: web-1                # caddy and the sudo-setcap child both run on web-1
    steps:
      - name: caddy
        task: { type: model_method, modelIdOrName: caddy, methodName: install }
      - name: setcap
        task: { type: workflow, workflowIdOrName: sudo-setcap }
      - name: audit
        placement: own           # opt out: the child uses only its own placement
        task: { type: workflow, workflowIdOrName: audit-report }
```

Before, the child ran back on the orchestrator. Write a shared helper workflow once, and it runs
wherever the caller is placed.

</v-click>

<!--
Misconception: a workflow call is a new run, so the child starts fresh on the orchestrator.

Source: Seth, Swamp Weekly, week ending 2026-11-20 (0:48): "when you would run a workflow on a worker node, if that workflow
contained a nested workflow, the child would end up running back on the orchestrator. And
that's probably not what you want." The YAML is the swamp skill's example
(workflow/references/nested-workflows.md, swamp 20261123). Placement and the affinity pin pass
to grandchildren too. placement: own is refused beside target, labels or platform. A child
moved to a worker gets its vault secrets on that worker. swamp workflow run names the step a
child inherited its placement from.
-->

---
hideInToc: true
routeAlias: bug-test
class: compact-table
---

# A workflow works locally but not on a worker. Bug or design?

Before the fix on the last slide, a nested child ran back on the orchestrator. Sven filed it as
#4766 and couldn't tell which it was. Guess first: do you need a written rule before you file a bug?

<v-click>

**No. File it.** Stack72 (lab #5848, 14 Dec): *"You don't need to find a written rule that swamp
broke before reporting a bug."* He would have called #4766 a bug. For a nested call:

<div class="text-sm">

| The calling step | The child declares | Where the child's work runs | So |
| --- | --- | --- | --- |
| Targets `web-1` | No placement | On the orchestrator | **A bug:** report it |
| Sets `placement: own` | No placement | On the orchestrator, if local execution is allowed | Expected |
| Selects workers by label, no pin | No placement | Possibly a different matching worker | Expected: a label says which workers may run it, a pin says which one |

</div>

Expect the same placement rules everywhere, not the same result on every machine: a worker keeps
its own `HOME` and `PATH`.

</v-click>

<!--
Misconception: you have to prove swamp broke a documented rule before a report counts as a bug.
Stack72's answer: "The burden is on us to explain why the behaviour is correct. Nobody filing a bug
should have to make a case against a list of project principles." Triage decides whether the code,
the docs or the design changes.

Source: swamp Discord #discussion, 2026-11-20 21:25 to 2026-11-21 06:15. After Stack72 fixed #4766,
SvenDowideit: "the root ouch, was that a workflow that worked on swamp cli didn't work on a
worker... if i find something similar, i don't have a way to know what the long term
intent/philosophy is". He compared it to Go's promise that new releases build old code the same
way: "you could have declared that 'workflow compatibility is king'... but you could also have
declared that 'workflow scalability is king'". Stack72 and keeb kept asking for the concrete
problem ("what should work?"); Sven kept answering at the level of design intent. Stack72: "I asked
for examples of what we should do rather than tell me we're doing bad. I can't fix the issues if no
expectations given."

Sergey, 05:26, "inferred from docs and some suggestions by claude": eight rules (P1 same result on
every topology ... P8 swamp hosts no agent and calls no LLM), a conflict order ("secrets > data
integrity > frozen API > P1 > throughput") and a test: "Breaks a rule = bug. Keeps a higher rule
over a lower one = design choice. No rule covers it = question." We filed his open questions as
swamp-club lab #5848 (2026-12-14). Stack72 answered the same day and closed the issue as not
planned. He declined the promise list, the conflict ranking and a Why section in every primitive
doc:
- On parity: "I'd expect the same placement rules to apply wherever the workflow runs. I wouldn't
  promise identical results across machines." The orchestrator forwards its environment, but the
  worker keeps HOME, PATH and other host values (design/enablers/remote-execution.md).
- On #4766: "a child inherits the placement of the step that calls it, including its worker pin
  when it has one." Would a promise of "local and remote runs give the same result" have helped?
  "They'd still have to look up what the caller passed down and whether a specific worker was
  pinned."
- On the ranking: he wouldn't want "secrets > data integrity" read "as permission to silently lose
  data whenever a secret is involved".
- What he'll be held to: "If you target web-1 and call that child without overriding placement,
  you shouldn't have to repeat web-1 throughout the child ... If a future release silently sends
  that work to the orchestrator, I'd treat that as a regression."
- Still open: compatibility. "How much notice will I get before a workflow that runs today needs
  editing?" is "a fair question"; the team has to decide what notice and migration support to
  offer first.
- He asked where people looked first and missed the explanation. That's the useful report: a
  place you looked and came away with the wrong expectation.

The rule is in design/primitives/workflows.md, the skill's nested-workflows.md shows it in YAML,
and src/domain/workflows/placement_test.ts tests it. The why register in docs/why.md has the
rest of his answer, question by question.
-->

---
hideInToc: true
routeAlias: fanout-kvm
---

# Every KVM host: what stops a bad patch at host one?

A worker on each KVM host, all labelled `role=kvm-host`. Guess first: how does one job run on *every*
host, and stop if the first one goes wrong?

```yaml {2-3|4-8|9-30|all}{maxHeight:'300px'}
jobs:
  - name: patch
    labels: { role: kvm-host }             # every worker with this label
    fanOut:
      rollout:
        batches: [1, "100%"]               # one canary host, then the rest
        maxFailures: 0                     # the first failed lane stops it
        approve: [canary]                  # a person looks before it goes wide
    steps:
      - name: upgrade
        task:
          type: behavior
          behaviorType: command/shell
          behaviorName: libvirt-upgrade      # becomes libvirt-upgrade-<worker>
          methodName: execute
          inputs: { run: "apt-get install -y --only-upgrade libvirt-daemon-system" }
      - name: pool
        dependsOn: [{ step: upgrade, condition: { type: succeeded } }]
        task:
          type: behavior
          behaviorType: command/shell
          behaviorName: libvirt-pool
          methodName: execute
          inputs: { run: "virsh pool-info iso" }
      - name: pool-running
        dependsOn: [{ step: pool, condition: { type: succeeded } }]
        task:
          type: assert
          expr: 'steps.pool.outputs.stdout.contains("running")'
          message: "the iso pool isn't running on this host"
```

<v-click>

`fanOut` on the job gives each matching worker a **lane**: `upgrade[kvm-01]`, `upgrade[kvm-02]`, and so
on. One canary host, a person, then the rest. It runs only through `swamp serve` (`--server`).

</v-click>

<!--
Misconception: forEach over a list of workers already fans out. It doesn't: forEach instances
spread across whichever matching workers are free. fanOut plans the hosts once, gives each its own
lane, waits for hosts that are offline (offline: wait is the default), and a resume keeps the hosts
that passed.

This YAML passed swamp workflow validate in swamp 20261214.174607.0 on 2026-12-14 (only the id and
name lines are left off the slide). Rules validate enforces, from the swamp skill's workflow
reference and design/primitives/workflows.md:
- Steps use behaviorType + behaviorName. A named definition is refused: every lane would share it.
  The name gets a -<worker> suffix (libvirt-upgrade-kvm-01), so locks and data are per host.
- The job places; steps can't set labels, target or platform. No forEach, manual_approval,
  wait_for_signal or nested workflow steps inside the fan-out job: ask with rollout.approve.
- The last batch must be "100%". approve: [canary] needs a batch after the canary.
- An assert step needs a message. It runs on the orchestrator against what that lane's host wrote.
Other knobs: minWorkers (default 1), maxFailures as a count or "10%", approve: [plan] to ask before
any lane starts, approveTimeout, and a job queueTimeout for how long a lane waits for its worker.

Before fanning out: unless serve sets dispatch-env-allow, every dispatch ships serve's whole
environment (minus a denylist), and fan-out sends it to every matching host.
-->

---
hideInToc: true
routeAlias: fanout-run
---

# The canary host fails. Does kvm-02 still get patched?

Two workers, `kvm-01` and `kvm-02`, run the workflow from the last slide. The first lane fails on
`kvm-01`. Guess first.

<v-click>

```text
patch │ fan-out - role=kvm-host - offline wait - 2 lanes
patch │ batch 1/2 - kvm-01
patch │ failed upgrade[kvm-01] in 256ms · 18:50:55 UTC
patch │ rollout halted - 1 failed (kvm-01), past a budget of 0 - held: kvm-02
```

</v-click>

<v-click>

No: kvm-02 is **held**. When the canary passes, the run waits at `patch[approve-canary]` for a person:

```text
Fan-out: role=kvm-host; offline wait, minWorkers 1
  Members:
    kvm-01: dispatch, batch 1, succeeded
    kvm-02: dispatch, batch 2, succeeded
  Gates:
    canary: approved by taylor at 2026-12-14 18:52:25 UTC
  Latest resume at 2026-12-14 18:52:25 UTC: rerun kvm-02; kept kvm-01
```

</v-click>

<!--
Real output, trimmed, from 2026-12-14 with swamp 20261214.174607.0: a local swamp serve on a Mac and
two workers on the same Mac (swamp worker token create kvm-01 --duration 1d, then swamp worker
connect ws://127.0.0.1:<port> --token-file ... --label role=kvm-host --cache-dir ...). For the run,
apt-get and virsh were swapped for echo.

The failed lane was real, but not a bad patch: serve was on port 4190, which the fetch standard
blocks (it's the ManageSieve port), so the worker couldn't upload the step's data. Gotcha: pick an
ordinary port such as 4000. With maxFailures: 0, that one failure halted the rollout, kvm-02 never
started, and the run failed. swamp workflow resume reruns it.

On port 4300 the canary passed, its assert ran, and the run suspended with a summary: selector,
batch 1 kvm-01, batch 2 kvm-02, budget, "Canary kvm-01: succeeded", "Next batch: kvm-02". Approve
and carry on in one command:
  swamp workflow approve kvm-hosts-patch 'patch[approve-canary]' --run <id> --resume --server <url>
The lower block is from swamp workflow history get; --json gives the same as a fanOut object.
"kept kvm-01": a resume never re-plans and never reruns a lane that passed. There is no bake time
between batches; the canary gate is where a person waits.
-->

---
hideInToc: true
routeAlias: kvm-drift
class: compact-table
---

# Break the host: detect with the agent, repair over SSH

Someone runs `virsh net-destroy host-network` and `virsh pool-autostart --disable iso` by hand.
What does each transport see?

<v-click>

| Run | `network` | `pool iso` | Others |
| --- | --- | --- | --- |
| `kvm-host-check` (worker) | **`non_compliant`**: `start network` | **`non_compliant`**: `enable autostart` | `compliant` |
| `kvm-host-apply-ssh` (SSH) | **`applied`** | **`applied`** | `compliant` |
| `kvm-host-check` (worker) | `compliant` | `compliant` | `compliant` |

Same types, same `state` data, either transport. Pick **one** transport per host for its steady
state, though: each name keeps its own history, so these runs left `kvm-pool-iso` at version 3 and
`ssh-kvm-pool-iso` at version 2.

</v-click>

---
hideInToc: true
---

# Two workflows, one behavior name?

At first the agent and SSH workflows both used `modelName: kvm-uplink`. After an SSH run, the agent
run failed on the worker:

```text
uplink: Could not run a command on taylor@10.63.45.217 over SSH: Host key verification failed.
```

Why was the worker using SSH at all?

<v-click>

The SSH run's `globalArgs` stayed on the **virtual behavior** `kvm-uplink`:

```text
$ swamp behavior get kvm-uplink --json
{ "globalArguments": { "mode": "bridge", "nodeHost": "taylor@10.63.45.217" } }
```

The agent step only set `mode`, so it kept `nodeHost`, and the worker tried to SSH to itself.
Give each transport its own names (`ssh-kvm-*`), just as <Link to="fleet-drift" title="web-node"/>
gives each host its own.

</v-click>

---
hideInToc: true
routeAlias: does-it-drift
class: compact-table
---

# Does an EC2 instance drift?

You just broke a server by hand and watched swamp catch the drift. Guess first: is a cloud
instance the same problem?

<v-click>

**Not the same way.** Adam (Stategraph debate, 9 Dec): *"Your EC2 instance doesn't magically drift
... it dies."*

| | A server people log into | A resource behind an API |
| --- | --- | --- |
| What changes it | Several users at once; package updates overwrite config files | Someone else's API call or console click; or it dies |
| What you need | Detect and repair, like the last two exercises | Notice what changed or vanished, then decide |
| Locking | Still matters: two writers mustn't write the same data at once | Same, but *"I can put the lock wherever I want"*, not at a module boundary |

Keep the principles, move where they live: *"which of these concepts still matter and at what
layer do they matter?"*

</v-click>

<!--
Misconception: drift is one problem, so the tool that fixed it for servers fixes it for cloud
resources the same way.

Source: "Stategraph vs. Swamp Club", Stategraph Demo Day, 2026-12-09 (youtube.com/watch?v=T1YpKvk2JII),
Adam at 42:00-44:50: "when we built configuration management in the early days, we were building
configuration management for operating systems running in data centers ... every computer had
multiple people ... the computer would drift because you had multiple human beings doing stuff to
the computer at the same time ... package updates ... would just overwrite a config file that you
changed". Then "we extended the idea of drift up into ... managing something across an API
boundary ... your EC2 instance doesn't magically drift. Like what it happens to it is it dies,
right? It gets destroyed. Like and then maybe we have to bring it back." On locking (after Paul
described swamp's locking on shared data): "it still matters that you don't write to the same data
at the same time ... do I have to do that at the layer of ... a Terraform module boundary? No."
And the close: "I'm still going to use the principles ... I think in terms of promises, I think in
terms of agents, I think in terms of convergence and idempotency and I think in terms of drift ...
But I need my tools to not think about them the way they used to".

The middle row's "console click" is ours, not Adam's: ClickOps still changes cloud resources, and
the Terraform-shop slide's "Alongside" path keeps drift detection for exactly that. Adam's point
is that the cause and the response differ from a shared server's. Pairs with the generate-iac
slide: idempotence and convergence become "properties of the solution, rather than the framework".
-->

---
hideInToc: true
---

# Your turn: run your role both ways

Take the role you converted to `@swamp/cfgmgmt`, or `@taylor/libvirt` on any Ubuntu box with VT-x.

- Add a `uplink`-style first step: a `check` that fails when the run can't work on this host.
- Run it agentless with `nodeHost`, then on a worker with `labels:`. Diff the two workflows.
- Hand-break the host, `check` with one transport, `apply` with the other.
- Restart `swamp serve` mid-run. What does the worker do? What does the run do?

Which steps would you never put on a worker? Reboots and network changes are a start.

<!--
Answer for the serve restart: serve drains in-flight runs for
up to --shutdown-drain-timeout (30 s), then cancels what is left (API runs end
interrupted("server_shutdown")). The worker keeps its socket while the drain runs, and a worker not
yet enrolled retries for 5 minutes instead of giving up after 3 failures. `swamp workflow run
--server` retries for 30 s before it has a run id and reattaches for up to 120 s. The worker and CLI retries
are new in 20261110 (PR #3706); on the 20261024 release the worker story used, CLI requests sent
during a restart failed.
-->

---
hideInToc: true
routeAlias: terraform
class: compact-table
---

# Does swamp replace Terraform or Pulumi?

You already manage your cloud with Terraform, OpenTofu or Pulumi. Should swamp take over that job?
If so, where do state, plan review and drift go?

<v-click>

No. The two kinds of tool solve different problems. Paul Stack, swamp team:

> "IaC tooling describes what infrastructure should exist. Swamp describes what a system should do."

| | Terraform, OpenTofu, Pulumi | Swamp |
| --- | --- | --- |
| Manages | The **desired state** of infrastructure | The **behaviors** that achieve an outcome |
| Unit of work | Resources, diffed into a plan | Workflows: inputs, outputs, validation, a DAG of imperative steps |
| Infrastructure is | The whole job | One kind of automation among many |

Swamp doesn't try to replace Terraform's declarative state model. Swamp can sit alongside
Terraform where that model fits, or run infrastructure operations through other mechanisms.

</v-click>

<!--
Misconception: swamp is "Terraform with an agent", so adopting swamp means ripping out your IaC.
The question is jp's, on the swamp Discord (2026-10-15): "Is Swamp meant to replace Terraform for
managing infra, or sit alongside it? If replace, how do you handle state, plan review and drift?"
Paul Stack's answer reframes the question rather than answering the state/plan/drift half.

Bridge from the config-management section: the room just saw check save evidence and versioned
data show drift on web2. Those are swamp's answers to "plan" and "drift" for behaviors, not a
replacement for a Terraform state file.
-->

---
hideInToc: true
routeAlias: vendor-breach
class: compact-table
---

# Your IaC vendor reports a breach. What in your setup depends on it?

December 2026: Aikido reported stolen HashiCorp release-signing credentials (*"No malicious
release found yet"*), then HashiCorp's status page reported *"unauthorized access within the HCP
Terraform environment"* and suspended the service. Guess first: what would you check?

<v-click>

| Who | Said in the swamp Discord |
| --- | --- |
| zts | *"The right path forward feels like hosting (most) things yourself, while building in the agility to respond quickly to security threats."* |
| Stack72 | *"Not taking keys from anything ever!"* |
| Adam | A full rebuild is bad news *"given the premise is that terraform is valuable because it accelerates your ability to do precisely this."* |

In swamp the serve, the datastore and the vaults are yours to host, and you choose and pin the
extensions you pull in: <Link to="collectives" title="Sharing Through a Collective"/>.

</v-click>

<!--
Misconception: a hosted state backend is safer because the vendor runs it. It also puts your
state, your run history and often your cloud credentials in someone else's failure domain.

Sources: Stack72 in the swamp Discord, 2026-12-07, linking Aikido's post "Stolen HashiCorp release
keys put Terraform and Vault users at risk" ("Stolen CI credentials could let an attacker sign and
publish HashiCorp releases. No malicious release found yet."). zts, 2026-12-11, linking the
HashiCorp status incident ("HashiCorp has identified unauthorized access within the HCP Terraform
environment... steps have been taken to contain the activity, including suspending HCP Terraform
services"), and: "I know a lot of business folks are reading the deluge of critical security
patches as proof that using SaaS for everything is the safest move. Then you have SaaS providers
reminding us what it means to own your availability." Stack72: "Yeah this is the scary world of
SaaS right now. Not taking keys from anything ever!" and "At this point I'd be in full migration
mode". Adam's line answers a reported vendor rebuild. bixu was doing "my own forensics on Hashi
binaries that I know have been executed in the last month or so". Sergey built @magistr/sbom the
same week to "traverse deps and collect cve's".
These are reports as of mid-December 2026; check the vendor's current status before teaching, and
keep the slide about the question, not the vendor.
-->

---
hideInToc: true
class: compact-table
---

# How do teams bring swamp into a Terraform shop?

Three paths from the swamp Discord, from least change to most. Where do the paths end?

| Path | What the path looks like |
| --- | --- |
| **Alongside** | Run both, add drift detection, swamp for new work: the strangler pattern |
| **Drive Terraform** | "Oh you like Terraform? np, how about we drive tf with swamp?" |
| **Adopt** | `@mellens/swamp-migrate` turns live AWS into swamp data, plus Terraform HCL or CDK |

<v-click>

Paul Stack is an original author of Terraform and Pulumi, and still a top-5 Terraform contributor
years after leaving HashiCorp:

> "I will literally never use those tools again. Not because they are bad, but because I have an
> agent and swamp now."

Terraform once heard the same pushback: "ClickOps already covers everything, why would I move to Terraform?"

</v-click>

<!--
Sources: Paul Stack (stack72), mellens and webframp on the swamp Discord, 2026-10-15.
Paths: "Alongside" is mellens ("Both and then drift detection. Swamp for new stuff. Strangler pattern
ftw"). "Drive Terraform" is webframp's line; mellens's first extension used swamp to write Terraform,
based on a webframp extension. "Adopt" is mellens's swamp-migrate.

Paul left HashiCorp in 2017 and Pulumi in 2022, and is still the top contributor to pulumi-aws.
The ClickOps line is mellens: the same Terraform conversation, had "hundreds of times".

Paul, earlier the same day: "Swamp can easily sit alongside your TF and enhance that system...
at some point then you will question why you need TF." mellens: "I think we will need to call out
sunk cost fallacy when we see it."

webframp's goal: "allow swamp to overwhelm everything else by making the adoption path easy."
And: "if no one directly uses my extensions but is able to be inspired to do their own jazz with
swamp that's an awesome outcome."

mellens on the Terraform extension: "This was the first of many times it was so trivially easy to
do something in swamp as to be boring." swamp-migrate (v2026.06.18.2) "smooshed a lot of webframp
stuff": https://swamp-club.com/extensions/@mellens/swamp-migrate

Same advice as the config-management slides: if the Terraform works and nobody is asking new
questions of it, start alongside.

Paul's on-ramp, from the Stategraph debate (2026-12-09, 62:00): people at HashiConf asked what to
do with an extensive Terraform estate. "Do you have a problem? ... We need to query like a
production infrastructure to do something." His advice: do that with swamp, then "Feed that into
the LLM that'll update your Terraform ... that's a perfect on ramp." After three to five times, "why do I need to feed it in my Terraform? Why can't I just
change like my workflow that way?" An enterprise customer uses the same queries to onboard new
platform engineers and SREs.
-->

---
hideInToc: true
routeAlias: compliance-terraform
class: compact-table
---

# Does Terraform make you compliant?

Malcolm, Stategraph's CTO: Terraform's constraints give guarantees you can show an auditor, with
*"no like weird stuff ... somebody made a behavior that works this way."* Guess first: what
actually makes a team compliant?

<v-click>

**An agreement with the auditor.** Adam: *"What makes you compliant is somebody sat down with an
auditor"* and both agreed a report proves a control.

<div class="text-sm">

| Who | Point |
| --- | --- |
| Adam | Made a company Sarbanes-Oxley compliant in two weeks by automating every control with the auditors. *"I could be compliant with Perl scripts that just have names that have numbers after them"* |
| Adam | Still a real reason to keep Terraform: re-proving *"these 80 controls"* another way is *"organizational inertia that's expensive"* |
| Malcolm | Terraform has *"a rich ecosystem around compliance"* that established organizations can keep using |
| Paul | Grants stop anyone adding behaviors to swamp club's central ops cluster. Production keys on a laptop are *"a process problem"*, not a swamp one |

</div>

</v-click>

<!--
Misconception: compliance is a property of the tool, so leaving Terraform means losing it. The
property comes from controls negotiated with an auditor; the tool produces the evidence.

Source: "Stategraph vs. Swamp Club", Stategraph Demo Day, 2026-12-09 (youtube.com/watch?v=T1YpKvk2JII),
51:15-56:00. Malcolm: "a value of the restricted constraints that we have is you have guarantees
that you can easily tell to an auditor of here's how the thing works ... And there's no like weird
stuff getting in there around like well somebody made a behavior that works this way." Paul: "We
have central server where you can actually like control who deploys out into prod. You have grant
access ... We're making swamp compliant using swamp" (John Watson, their head of platform, runs a
central ops swamp cluster). "Can we just YOLO ... different behaviors into our production cluster?
No, we absolutely can't. There are grants that stop us from doing it. Can we do it locally against
... production infrastructure? Sure. If I have the keys to do that ... That's not a swamp problem.
That's a process problem." That matches lab #5848: grants apply to what goes through serve, so
production keys belong behind serve, not on laptops.

Adam: "When you say Terraform is the thing that makes me compliant ... Terraform's not what makes
you compliant. What makes you compliant is somebody sat down with an auditor, said, I use
Terraform. This ... report I'm showing you, I can show you this report over and over and over
again, and we both agree that this means I have checked the box on that control." Then: "if you're
in an existing organization and you've got a bunch of Terraform deployed, that's a real good reason
to keep Terraform around." Paul: Anton Babenko (compliance.tf) brings the experience; "you have a
14 year old product ... and you have a seven month old product". Adam's challenge to Malcolm:
describe your compliance process in three paragraphs, then "build that with Swamp and make me a
Swamp application that shows it ... I bet it's like 90% ... in one shot". Compare the
stagecraft-one-shot slide before quoting that figure.
-->

---
hideInToc: true
routeAlias: generate-iac
class: compact-table
---

# Why not have the agent write the Terraform?

Agents write good HCL and CDK now. Keep the declarative tool, let the agent do the typing. What's left to fix?

<v-click>

| Position | Who | Point |
| --- | --- | --- |
| **Keep&nbsp;IaC** | Darren Shepherd | Agents "will happily maintain that terraform or cdk crap" |
| **Keep&nbsp;IaC** | EJ Campbell | "Terraform + Tests => Bliss" |
| **Middle** | Mark Imbriaco | Keep deterministic code in the path, not "bespoke random python" the agent reinvents every turn |
| **Move&nbsp;on** | James Ward | "IaC is dead." Make the agent the orchestrator |
| **Move&nbsp;on** | Adam Jacob | Day-two work and app + infra changes go better without IaC's constraints |

</v-click>

<v-click>

IaC's idempotence, convergence and declarative syntax were built for **people**. In swamp, Adam says,
"all those become properties of the solution, rather than the framework."

> "If you think of \[swamp\] as a replacement for IaC, \[swamp\] makes no sense. ... Turns out infra is just another behavior."

</v-click>

<!--
Misconception: agents fix IaC's pain by writing the HCL, so IaC tools stay the right layer and only
the authoring changes. Generating Terraform speeds up day one. The pain was day two.

Source: X thread, 2026-11-01. James Ward (@JamesWard), 2026-10-30: "IaC is dead." Darren Shepherd
(@ibuildthecloud), quoting James: "Nope. IaC has a strong future. Agents do the crap we do today,
but without complaining. It will happily maintain that terraform or cdk crap, and if you don't have
to write that stuff, it works just fine. Just because we can doesn't mean it's worth the risk."
Adam Jacob (@adamhjk), quoting Darren: "I'm never using traditional IaC ever again. Sure, it can
write it - but it turns out the parts that sucked (day two work, complex workflows that combine app
and infra, etc) can all be done better with tools that don't have the constraints of IaC."

Asked "what constraints?", Adam: "When we built those frameworks, we built them with a few
principles baked in (idempotence, convergence, declarative syntax) that were all designed to make it
easier for people to work with infrastructure (and config management before that). Those led to
even more constraints later - things like state tracking, which makes things like discovery and
adoption of existing infra a pain. When you try and do something like, for example, coordinate a
complex change across infra and application - things get weird fast... AI agents remove most of the
need to bake them in at the framework layer."

Mark Imbriaco: "you still want deterministic tools in the path and not just agents going straight
to the provider APIs with bespoke random python that they reinvent every turn. That's still IaC in
the end, just not the same abstractions as traditional IaC." Adam: "swamp behaviors don't have to
be idempotent. They don't have to be convergent. They aren't really even declarative in the way they
were. All those become properties of the solution, rather than the framework." Then: "We agree.
Ultimately what I'm saying is IaC as we designed it for the last 30 years is no longer the right
design, because its key principle was constraining how you built things in order to make it reliable
and understandable for people... Still need primitives down there, but they aren't declarative
blocks that map to infra."

James Ward goes further: agent as orchestrator over "Infrastructure as Effects" (spec at
github.com/jamesward/zio-iae). Swamp sits closer to Mark: the agent builds deterministic behaviors,
the behaviors do the work. Horizon (@theavgcoder): "day two work was never about the language.
agents just made that obvious." Adam: "the tools struggled to let people adapt to the day two
complexities, though."

The closing quote is Adam's, with the middle: "If you think of it as a way for agents to build
deterministic systems that they can leverage and you can evolve, it clicks." It echoes Paul Stack
two slides back. Let the room argue the Keep IaC side first: Darren and EJ are right for systems
nobody needs to change.

If asked what "day two work" means:
- Changes that need a specific order: rotating a DB credential (new secret, roll the app, verify,
  revoke the old one). Terraform describes the end state, not the steps.
- Migrations with checkpoints: new instance class, region or engine version without downtime.
- Drift and adoption: `terraform import`, `state mv`, hand-editing state.
- Operations: scale up, fail over, drain a host. These are actions, not desired states.

Adam's own day-two example: workshop labs on exe.dev. One prompt: a variable number of machines, a
machine that lets attendees reserve one, each syncing the sample app with swamp installed, the app
under systemd, VS Code on the web behind Caddy auth, "build it with swamp". "It just worked. Then I
added teardown and redeploy workflows." All of that could be IaC plus bash or Ansible, "But to what
end?" As behaviors, popping a shell or running a command on a lab machine is already at hand.
-->

---
hideInToc: true
routeAlias: refactor-swamp
class: compact-table
---

# What does a refactor look like in swamp?

Malcolm: *"every Terraform looks the same"*, and there are standard tools for moving state. Behaviors
*"seem kind of nebulous"*. Guess first: how do you refactor a pile of behaviors as an org grows?

<v-click>

**Describe the new outcome, and change the smallest piece.** Adam: *"it either works or it doesn't.
And if it doesn't, you do it again."*

<div class="text-sm">

| | Terraform | swamp |
| --- | --- | --- |
| Make a change | Edit the declaration, then plan and apply | *"I can create workflow two ... that sits on top of workflow one"* |
| Limit the blast radius | Layered root modules sharing remote state (VPC, app, DNS) | Small workflows; locking on shared data |
| Restructure | `terraform state mv`, imports, a provider's split resources | The agent rewrites the TypeScript; the data stays typed and queryable |
| Move everything | Re-declare every resource for the new provider | Paul: swamp club moved production *"five times"* this year, ending on GCP |

</div>

</v-click>

<!--
Misconception: a uniform format is what makes refactoring safe, so a corpus of custom behaviors
must get harder to refactor as it grows. Adam's answer: uniformity mattered because people had to
understand the thing to refactor it; the agent reads whatever is there, and typed data gives it a
map.

Source: "Stategraph vs. Swamp Club", Stategraph Demo Day, 2026-12-09 (youtube.com/watch?v=T1YpKvk2JII).
Malcolm (30:00): "the behaviors still seem kind of like nebulous ... Terraform has these
constraints on it, but you at least know like every Terraform looks the same. And if you want to
do these state manipulations, there's standard sets of tools for it ... What's a refactoring like
in Swamp?" Adam (30:30): "that only matters because you had to understand how that thing worked so
you could refactor it. The agent doesn't care ... You just say what the outcome is and how it's
different, and then it does it. And then it either works or it doesn't. And if it doesn't, you do
it again ... under the hood ... there's a bunch of TypeScript modules that expose functions, and
it's rewriting that code ... that data is typed ... We can query against it."

Paul (38:30-42:00): "we have moved our production infrastructure, I want to say five times now
... We've gone from running on railway, we've gone to Digital Ocean, we were on App Service, we
were onto DOKS, we've now gone to GCP ... we can query our existing infrastructure, it creates a
map because it's structured data. That structured data can then be translated with Claude into
another provider". "I can have workflow one, which is my base infrastructure ... I can create
workflow two, which is a version workflow that sits on top of workflow one ... You don't need to
introduce blast radius". On layering: "you have a VPC layer, you have a remote data store, then you
share that with an application layer ... That's because we're trying to reduce that blast radius."
On brittleness (18:20): the AWS provider's S3 bucket resource "split out into like 15 different
resources".

Malcolm's "baby out with the bathwater" (44:50): Terraform state "is well defined and LLM can
understand it". Paul's answer: "the structure of a behavior is not intrinsically connected to the
state of the data." Adam (49:50): "this is a kaikaku moment. It's not a kaizen moment."

Adam also told the story of moving off Deno (64:00): an engineer "rebuilt the entirety of the Deno
standard library so that we could run it on top of Bun" (Paul: "Called Bunno") in a couple of days
in the background. As of swamp 20261214.174607.0 that hasn't shipped: design/architecture.md still
says swamp "compiles to a single Deno binary", and Bun is only the toolchain for swamp apps.
-->

---
hideInToc: true
routeAlias: app-infra-rollback
class: compact-table
---

# Infra worked, app failed: how do you roll back?

Dijedon Tahiri asked Adam: "How do you review and roll back a day two change when it touches both
the app and infrastructure?" With no Terraform plan, what stops the agent improvising against raw APIs?

<v-click>

| Worry | What swamp does instead |
| --- | --- |
| The agent improvises against raw provider APIs | The agent writes typed behaviors once. Workflows call those behaviors the same way every run |
| The infra step worked, the app step failed | You say how *you* want the failure handled. The agent encodes that as workflow steps, or new methods on the behavior |
| What does the rollback know? | If swamp provisioned the infra, the data rollback needs is already in the datastore |
| A model runs every time | Most steps run without a model: "stop using frontier intelligence for control flow" |

</v-click>

<v-click>

The agent builds the automation. The automation doesn't need the agent to run.

</v-click>

<!--
Misconception: without IaC's plan and state file, an agent managing infra means an agent calling
provider APIs directly, so nothing reviewable sits between the model and production. Matt
(@mfauch_): "I still wouldn't trust the agents to manage and orchestrate all the state." Adam: "I
wouldn't trust the agents either if they're just hitting infra raw." And to Mark Imbriaco: "You
certainly don't want to be getting random provider APIs over MCP. :)"

Source: same X thread, 2026-11-01. Dijedon Tahiri (@dijedont) asked the review/rollback question.
Adam: "You tell the agent what you want, and it will build a workflow for you. If you provision with
swamp, most likely [all the data] you need is already in the data store, so the rest is
straightforward assembly." Follow-up, "How would you handle a failure after the infrastructure
change but before the app change?" Adam: "You would describe how *you* want to handle the failure,
and your agent will encode that into the workflow with swamp (if need be by extending the behavior
with new methods that do exactly what you want)."

Tokens: Mark Statkus (@cybercussion): once the plan is set up and gated, "The agent doesn't have to
re-reason". Adam: "we turn this into re-usable behaviors with swamp. Not only does it not re-reason,
it mostly doesn't consume tokens either. (Unless you want it to) since you can stop using frontier
intelligence for control flow."

The last line is chris corriere (@ecology_chris): "I'm still using agents to build artifacts I don't
need agents to run. My goal is to have a default state where no LLMs are running." Adam: "Yep - this
is what swamp does all the time."

Review: the workflow YAML and the behavior code are the reviewable change, in git, before anything
runs. Ties back to "Can the agent run a workflow without asking you?" and the provenance slides.

A real app + infra change, from the swamp Discord (2026-11-01): Zhann used swamp to upgrade "tens of
PG14 clusters to PG18 with zero downtime (through logical replication)". Adam: "That upgrade is a
perfect example of something that would've been very hard with IaC... But becomes so easy in swamp".
-->

---
hideInToc: true
routeAlias: thousands-of-nodes
class: compact-table
---

# Thousands of nodes: where do you safely start?

Zhann, new to swamp, on the swamp Discord: "managing complex systems with thousands of nodes and
clusters, I wouldn't know how to 'safely' start here. Step one is also immediate config drift."

<v-click>

| Worry | Answer from the swamp Discord |
| --- | --- |
| Where to start | "Start with your biggest pain point in the smallest possible end to end slice" (keeb). Additive, like <Link to="alert-triage" title="alert triage"/> |
| "Isn't cfgmgmt just IaC again?" | "A little!" (Adam). Use the idempotency loop where it helps, skip it where it doesn't |
| Pushing to the fleet | **Shipped as `fanOut`:** each matching worker gets a lane, batches 1 → 25% → rest, a failure budget, a person approves the canary (<Link to="fanout-kvm" title="example"/>) |
| Can swamp handle a big migration? | Zhann's team upgraded tens of PG14 clusters to PG18 with zero downtime |

</v-click>

<v-click>

Adam: "It all starts from the outcome and works backwards. Instead of from the primitives up to an outcome."

</v-click>

<!--
Misconception: adopting swamp on a big fleet means converting everything at once, and day one is a
pile of drift between the old tool and the new one. The answer from the team is the opposite: one
slice, end to end, added beside what already runs.

Source: swamp Discord #discussion, 2026-11-01, after the X thread. Zhann: "I'll be honest (and I'm
new to Swamp). I love this take and I get why, but managing complex systems with thousands of nodes
and clusters, I wouldn't know how to 'safely' start here. Step one is also immediate config drift
(what we kind of been trying to avoid)."

keeb: "we always say start with your biggest pain point in the smallest possible end to end slice.
and solve it using swamp." Pointing at John Watson's alert-triage post: "taking this as an idea, as
an example, causes no friction in the core loop, and can only be additive to your existing process".

Zhann asked "isn't cfgmgmt just IaC again?" about @swamp/cfgmgmt (v2026.10.27.1, the promoted
version of @adam/cfgmgmt). Adam: "a little! Since for example it's really handy to have the
idempotency loop there. 'Put this file there and don't do it if it's already correct'. But if you
didn't use it, also fine! A big change is the way swamp thinks about data - which makes stuff like
discovering what you have, or taking smaller chunks of the problem way easier. It all starts from
the outcome and works backwards. Instead of from the primitives up to an outcome. A lot less 'this
declaration == that thing' and a lot more 'do this'."

Fleet push has shipped since this thread: a job-level `fanOut` (swamp-club#4379, #4506), checked in
swamp 20261214.174607.0's design/primitives/workflows.md on 2026-12-14. Shape: `fanOut: all`, or
`offline` (wait | skip | fail), `minWorkers`, and `rollout` with `batches` (e.g. [1, "25%",
"100%"]), `maxFailures` and `approve: [plan, canary]`. The job's `labels`/`platform` pick the
workers; a lane per worker; runs only through swamp serve (--server). Worked example: the
fanout-kvm and fanout-run slides. Before it shipped, Stack72 shared a mockup ("the UI is an example") of fanOut
lanes + rollout: "Serve plans the job against its pool. Each matching worker gets a lane: apply,
verify on the host, assert it landed, assert no restart is pending, health check, assert healthy.
Lanes go out in batches, and a failed lane spends the failure budget." Options in the mockup: offline
wait/skip/fail, batches 1 → 2 → rest or all at once, maxFailures. Stack72: "This is the feature that
we will end up with... that you can use remote workers to achieve a push onto those nodes". Unlike forEach, fanOut
plans the hosts once, waits for offline ones, and a resume keeps the hosts that passed.

Zhann on the PG upgrade: "We used Swamp to upgrade tens of PG14 clusters to PG18 with zero downtime
(through logical replication), and can't stop feeling 'we should rethink everything we've been
doing' since then". Adam: "That upgrade is a perfect example of something that would've been very
hard with IaC".

Adam, same thread: "when I prompt stuff like 'make me a lab for workshops in exe.dev using swamp'
and start riffing, what I get is everything I ever wanted from IaC, config management, and app
deployment pipelines". mellens: "Feels like IaC as we knew it is the wrong metaphor. Coz we don't
need a metaphor no more". Stack72: "just saw the IaC threads on X. Never going back to that".
-->

---
hideInToc: true
routeAlias: iac-wardley-map
---

# Which parts of IaC are losing value?

A Wardley map of IaC, November 2026. Where do HCL, the state file and day-2 operations sit?

<img src="/images/iac-wardley-2026-11.png" class="h-[330px] mx-auto" alt="Wardley map of infrastructure as code, November 2026" />

<v-click>

<div class="text-sm text-center">

**Green** is swamp, **purple** is Stategraph, **orange** is where each part is expected in 2–3 years, a **white bar** is inertia.<br>
Map: [Sergey, *Slow death of IaC*](https://magistr.me/blog/slow-death-of-iac/) (Magistr and Maps, CC BY-SA 4.0)

</div>

</v-click>

<!--
Misconception: "IaC is dead" means Terraform stops working. Sergey's opening line: "Nobody switches
IaC off. Its layers lose value one at a time, and the installed base keeps it running for years."

How to read a Wardley map, if the room hasn't seen one: up is visible to the user (the App and
Platform teams at the top), down is invisible. Left to right is evolution: genesis, custom, product,
commodity. Everything drifts right over time. Lines are dependencies.

Ask the room first: where would you put HCL? The state file? Day-2 operations? Then reveal.
Answer: HCL, the plan/apply engine and the state file are commodity, with inertia bars. Day-2
operations and app + infra workflows sit in custom, under "New value collects here".

Source: swamp Discord #discussion, 2026-11-02, Sergey (dekimashta) sharing
https://magistr.me/blog/slow-death-of-iac/ (published 2026-11-02). The caption on the post: "All
positions are AI judgement, i.e. the industry median." The page footer reads "© 2026 Magistr CC SA
4.0"; check the licence wording with Sergey before publishing the deck outside the training.
-->

---
hideInToc: true
routeAlias: iac-wardley-read
class: compact-table
---

# What does the map say moves next?

Commodity parts don't die, they stop being where the value is. What's on each side of the map?

<v-click>

| On the map | Where | Sergey's reading |
| --- | --- | --- |
| HCL, plan/apply engine, state file + global lock | Commodity, with inertia | "Several engines, one interface": Terraform, OpenTofu, Pulumi and Stategraph |
| IaC authoring | Commodity | "Agents write this." "Authoring gets cheap before it gets reliable." |
| Day-2 operations, app + infra workflows | Custom | "New value collects here": the gap Adam names |
| Deterministic behaviors, run history + typed data | Custom (green) | Swamp |
| Graph-aware engine, resource graph as database | Custom (purple) | Stategraph; the post calls the two "complements" |

</v-click>

<v-click>

> "IaC as in TF and previous era tools as commodity will live another 10 years, there will be support
> and migration work, in the same time we have fun things in custom area and new tools." (Sergey)

</v-click>

<!--
Source: Sergey's post, "The read", six points: (1) authoring gets cheap before it gets reliable;
agents write HCL cheaply, which "still removes the main reason to design a tool around a language
that humans write". (2) The engine is becoming interchangeable: "When vendors offer the rival
interface, the interface is the standard and the engine stops being the differentiator." (3) Day-2
and app + infra work is still custom; Firefly's survey says 90% find IaC orchestration falls short.
(4) Agent autonomy is limited by guardrails: 34% would trust agents with autonomous production
changes, 42% name missing guardrails as the top blocker. (5) Two parts of the state layer are still
custom: run history with typed data (swamp) and the resource graph (Stategraph). (6) Incumbents are
moving up (Pulumi Neo, Terraform Actions, Infragraph): "Swamp's window is real and contested."

The quote is Sergey on the swamp Discord, same morning.

Same morning, aaddrick: "Is everyone ditching terraform, or is this some other part of the stack and
terraform is just catching strays?" Adam: "Everyone is a very strong word! There's folks here
wrapping terraform with swamp. We use swamp to manage our infra - it's just another behavior. There
folks like @jp who are pushing IaC forward." Ties back to "Does swamp replace Terraform or Pulumi?".
-->

---
hideInToc: true
routeAlias: we-have-scripts
class: compact-table
---

# "We already have scripts." So why swamp?

Sergey heard this the day before: the team said scripts already do the job, and the typed data and
schemas didn't register. What do scripts lack?

<v-click>

Adam: "what we always wanted was"

| From | We wanted |
| --- | --- |
| Early scripting | The practicality |
| IaC | The data |
| Continuous delivery | The outcomes from holistic thinking |

"Behaviors or something like it give us all of that, and the agent/harness ... gives us the ability
to get all of it just from stating our intentions rather than the details of how to accomplish it."

</v-click>

<v-click>

Sergey: "typed, versioned, schemed immutable data is a secret source that all scripts lacks".
webframp: "It was the lightbulb moment for me with swamp".

</v-click>

<!--
Misconception: swamp is scripts with extra steps, so a team with working scripts gains nothing.
The map answers it: run history + typed data is green, in custom, where the value is collecting.

Source: swamp Discord #discussion, 2026-11-02. Adam (07:23, to webframp), webframp (07:29):
"there's a reason bash scripting (or even powershell now) survives and is still reached for, now we
have more complete options." Sergey (08:18): "I yesterday again had discussion about swamp and it
went to welp we already have scripts, I answered but swamp also has typed data and schemas, but that
mostly were ignored as people dont see value in them.. From map i see that typed, versioned,
schemed immutable data is a secret source that all scripts lacks ... swamp allows us to build fast
and cheap nanoservices (or microservices) on older terms, we have runtime, data plane and full
fledged business logic narrowed down to your problem in domain (lambdas something something but
simplier runtime)". webframp (08:26): "typed, versioned, immutable data with schemas plus agents
understanding and building on top of that for sure."

"Secret source" is as written (secret sauce). The room has already seen typed, versioned data in
the Writing a Behavior and Your Data sections; point back to the provenance slides.
-->

---
hideInToc: true
routeAlias: data-is-state
class: compact-table
---

# Isn't swamp's data just state?

jp builds Stategraph, a from-scratch Terraform/OpenTofu engine: "I think most of that data is state
though (I have a huge bias)." If it's state, why not keep it in the IaC tool?

<v-click>

| Who | Point |
| --- | --- |
| jp | Cloud APIs answer what exists, but not how things connect, who owns what, or what depends on what, "especially *across* providers" |
| webframp | "The real world, what exists, is the state. We've been trying to model and force our own description of that instead of letting it feed our systems." |
| Adam | The factory pattern: one behavior writes to many things, "so you can decouple the 'declaration' from the state it writes" |

</v-click>

<v-click>

Adam's suggestion to jp: "make a swamp extension that wraps up stategraph, and then you can do all
the magic". On the map, swamp's run history and Stategraph's resource graph are complements.

</v-click>

<!--
Misconception: state belongs to the IaC tool, so a second place holding data about infrastructure
is drift waiting to happen. The answer from the thread: the real world is the state; the tools
choose what description and meaning to layer on top, and the two engines on the map are
complements, not rivals.

Source: swamp Discord #discussion, 2026-11-02. jp (06:02): "Stategraph is rewriting the
Terraform/Tofu engine from scratch and won't require tofu at all in the near future. We'll keep on
supporting HCL, plan, apply forever. But if Swamp is driving the infra, is there anything you'd want
from a Stategraph engine underneath, or not so much?" Adam (06:08): "given how many people disagree
with me, I think you're good for a while" and the extension suggestion. jp (06:42): "we'll have our
own representation internally so HCL will just be an input". Adam (06:44): "One thing swamp can do
that's fun is the 'factory' pattern (not like a software factory, like a object factory) - where the
behavior can write to many things." jp (06:51): "This might map to our 'multi-state transactions'
e.g. planning/applying across many root modules / states in one go". jp (07:33) and webframp (07:37)
are the table quotes; webframp goes on: "The connection and layers of meaning we add on top of that
should be possible by the tools we choose. Of course I believe swamp helps make that possible so
that's why I'm here".

webframp (07:07): "Let's keep talking IaC, it's how we're going to crystallize the talking points to
convert the same people who went all in on declarative management." That's the point of these
slides.

Follow-up: the debate jp announced on 2026-11-25 happened on 2026-12-09 (Stategraph Demo Day,
17:00-18:10 UTC; recording youtube.com/watch?v=T1YpKvk2JII). keeb's summary: Malcolm pushed back
on how a refactor works, whether behaviors get messy as an org grows, "baby out with the
bathwater" (why drop Terraform's state file), and compliance and audit guarantees. "Malcolm's
close: the two companies share a long-term vision, and there's a 'better together' story.
Follow-up agreed: a part two where Paul live-codes a swamp datastore backend on Stategraph."
The recording's config-management material is on three slides: "Does an EC2 instance drift?",
"Does Terraform make you compliant?" and "What does a refactor look like in swamp?".
oldercrow afterwards: "I would take the advice to start putting a layer of intent across any IAC
you have and try and extract a new layer of control, swamp or not".
-->

---
layout: section
routeAlias: where-swamp-came-from
---

<div class="phase-badge">Beyond the three phases</div>

# Where Swamp Came From

<!--
How System Initiative's AI agent turned into swamp, from SI's MCP server (July 2025) to swamp's
skills (January 2026), set against Claude's releases.

Sources: commit history of systeminit/si, systeminit/si-ai-agent and swamp-club/swamp; the
Swamp Club Discord (January–February 2026); Anthropic's release notes. Dates are commit or
announcement dates.
-->

---
hideInToc: true
class: compact-table
---

# Why does swamp teach the agent with skills, not an MCP server?

Because System Initiative tried the server first. In seven months its agent went through four
phases:

| Phase | When | The agent talks to | What it knows comes from |
| --- | --- | --- | --- |
| **1. MCP first** | Jul–Aug 2025 | SI's MCP server | One `CLAUDE.md`, about 30 KB |
| **2. AI Native** | Aug 27 – Dec 2025 | The same server, later bundled into the `si` CLI | The same file, still growing |
| **3. Skills** | Jan 2, 2026 | The same server | A short `CLAUDE.md` plus one skill per cloud |
| **4. Swamp** | Jan 28, 2026 on | The `swamp` CLI and files in the repo | Swamp skills, loaded when needed |

Each step moved knowledge out of the server, into skills and files.
**MCP gave the agent a fixed set of tools; swamp lets it add its own.**

<!--
The short version, before the timeline. Each step moved knowledge out of a remote server and one
giant prompt, into small instructions the agent loads only when it needs them, and into files it
can read and write itself. Phases 1–3 happen inside System Initiative; phase 4 is
the new repo. The skills arrived in SI first, as a fix for context size, while the agent still
went through MCP. Swamp kept the skills and dropped the server.

Why MCP fell out of favor, in two parts:
- Context: every tool result goes straight into the agent's context. Brit's asset listing (May
  2025) "was blowing the context window like every time"; Adam (Jul 2025): MCP tools are
  "essentially injecting context into the LLM in real time".
- Fixed tools: the agent could only call what SI had built. Paul's Sep 2025 bulk upgrade needed
  new API endpoints and a new MCP tool, about eight PRs. In swamp the agent writes the missing
  method as an extension.
The team didn't reject MCP as a protocol; swamp can still serve MCP. What it dropped was MCP as
the agent's only way in.

The same habit shows in the docs. SI's docs (app/docs/src) and swamp's manual (swamp.club/manual)
both split pages into tutorials, how-to guides, reference and explanation: the Diátaxis structure
(Daniele Procida, first published at Divio as "The documentation system"). Adam wrote SI's in Oct
2025: "as we introduce topics in the tutorials, I'm pausing to then write the reference guides",
with examples that "track to tests in a test suite" (Oct 6 demo). In Discord on Oct 22, 2025 a user
thanked SI for the Divio/Diátaxis layout; Stack72: "Adam believes it's the best way to structure
them!" Swamp's manual has 6 tutorials, 24 how-tos, 25 reference and 24 explanation pages, and one
topic (remote execution) gets a page in three of them. The swamp skill follows a similar split:
per-topic guide.md and reference.md, plus troubleshooting, behind a routing table. My inference:
splitting knowledge by what the reader needs right now is the same move for people (Diátaxis) and
for agents (skills instead of one giant CLAUDE.md).
-->

---
hideInToc: true
class: compact-table
---

# Nov 2024 – Oct 2025: SI builds on MCP

| Claude | When | System Initiative |
| ---: | :---: | --- |
| **Nov 25** MCP introduced | Nov 2024 | A visual, multiplayer canvas; no agent yet |
| **Feb 24** Claude Code preview, with Claude 3.7 Sonnet<br>**May 22** Claude 4; Claude Code generally available | Feb – May 2025 | **May 12** Brit's MCP server over SI's API blows the context window |
| **Aug 5** Opus 4.1 | Jul – Aug 2025 | **Jul 29** `si-mcp-server` (Adam)<br>**Aug 4** `si-ai-agent`: Claude Code + `CLAUDE.md` + MCP<br>**Aug 27** “AI Native” platform launch |
| **Sep 29** Sonnet 4.5<br>**Oct 15** Haiku 4.5<br>**Oct 16** Agent Skills | Sep – Oct 2025 | **Sep 8** Bulk upgrades need new endpoints (Paul)<br>**Sep 25** Claude can author schemas<br>**Oct 6** Conduit: assets as files (Victor)<br>**Oct 28** Which agent MCP tools cover AWS? |

<!--
Claude dates are from Anthropic's release notes and announcements. SI dates are commit dates,
except where a weekly demo is named:
- May 12: Brit Myers in SI's weekly demo (May 12, 2025): an MCP server "over top our external API";
  listing assets "was blowing the context window like every time".
- Jul 29: Adam Jacob, "feature: si-mcp-server" (change sets, components, functions, actions,
  AWS schemas).
- Aug 4: Adam creates systeminit/si-ai-agent, "Claude Code integration for working with System
  Initiative".
- Sep 8: Paul Stack in the weekly demo (Sep 8, 2025): "can you tell me if there are any components
  that need upgraded and open a change set to upgrade them". The UI had no "upgrade all". It took
  about eight PRs from Sep 5 to 10: luminork search by schema category and by upgrade status, an
  upgrade audit event, and the `upgrade-components` MCP tool (#7239). Aaron Dernley and Nick
  Gerace added template tools the same week.
- Sep 25: John Keiser, "Allow Claude to define asset functions, categories, etc."
- Oct 6: Victor Bustamante in the weekly demo (Oct 6, 2025): a CLI that writes assets as folders
  of files and pushes them to SI. It became `si conduit`.
- Oct 28: Wendy Bujalski's research spike mapping which AI agent MCP tools have AWS coverage.
SI built on MCP eight months after MCP launched, and two months after Claude Code went GA.
-->

---
hideInToc: true
class: compact-table
---

# Nov 2025 – Feb 2026: the CLI, skills, then swamp

| Claude | When | System Initiative and swamp |
| ---: | :---: | --- |
| **Nov 24** Opus 4.5 | Nov 2025 | **Nov 17** Conduit and templates become one `si` CLI (Paul)<br>**Nov 21** `si ai-agent init` and `start` (Paul) |
| **Dec 18** Skills become an open standard | Dec 2025 | **Dec 15** Workspace to discovery, all from the CLI (Paul)<br>**Dec 19** `si ai-agent` adds Cursor |
| | Jan 2026 | **Jan 2** One `CLAUDE.md` split into skills (Paul)<br>**Jan 12** GCP skill (Wendy)<br>**Jan 28** Swamp's first commit (Adam)<br>**Jan 29** First swamp skills (Adam) |
| **Feb 5** Opus 4.6<br>**Feb 17** Sonnet 4.6 | Feb 2026 | **Feb 6** SI's hosted service shuts down<br>**Feb 13** Swamp goes public<br>**Feb 26** Extensions: push and pull |

<!--
- Nov 17 and Dec 15: Paul Stack in SI's weekly demos. Nov 17: conduit and the template CLI
  "in a single SI binary". Dec 15: create a workspace, add a secret, start the agent and run
  discovery: "you just never have to leave that CLI flow".
- Jan 2: Paul Stack, "feat(si): Implement Multi-File Context System for AI Coding Tools".
- Jan 28–29: swamp's first commit, then PRs #31–#33 (the swamp-workflow and github-pr skills).
- Feb 6: the shutdown date the team gave in Discord. Feb 13: keeb posts swamp.club. Feb 26: Paul
  announces `swamp extension push` and `pull`.
-->

---
hideInToc: true
---

# What did SI learn before it shipped an MCP server?

That the agent drowns in whatever the tools send back.

- **Mar 24, 2025:** a prototype AI editor on SI's canvas edits components from a prompt, through
  ordinary management functions.
- **May 12:** Brit Myers hacks an MCP server over SI's external API. Listing assets “was blowing
  the context window like every time”, and Claude Code ignored MCP resource templates.
- **Jul 29:** Adam demos the rewrite, built to choose “how much context to put in or put out”.
  The plan: “a preconfigured repo for Claude Code”.

> One thing we saw when we made one that was just the API was that sometimes we would just blow
> through context really quickly.

<div class="text-xs opacity-70 mt-1">

Adam Jacob, System Initiative weekly demo, 29 July 2025

</div>

<!--
From SI's recorded weekly demos (auto-captions, no speaker names; presenters identified from the
hand-offs). Mar 24: the meeting host's demo of an "AI editor" on the canvas; it set tags and an AWS
budget from a prompt, and "everything I'm doing in this demo a user could have done". May 12: Brit,
after her external API pagination demo: "I have been sort of hacking on an MCP server over top our
external API ... specifically the assets listing assets was blowing the context window like every
time because we were shipping all whatever 1900 ... in the response." Jul 29: Adam, also: "everything
that you put into these MCP tools are you're essentially injecting context into the LLM in real
time." He said his server built on an earlier one "made by our lovely friends at Cloud Life" (the
captions' spelling). Context size was the problem from the first prototype; the Jan 2026 split
into skills was the eventual fix.
-->

---
hideInToc: true
---

# How did SI first connect Claude to its platform?

Through an MCP server, and one long prompt.

- **Jul 29, 2025:** Adam adds `si-mcp-server`: change sets, components, functions, actions, and
  AWS schemas.
- **Aug 4:** the `si-ai-agent` repo packages Claude Code with one big `CLAUDE.md` and the MCP
  server in Docker. The server also ships `/discover`, an MCP *prompt*: reusable instructions
  that come with the tools, an early form of a skill.
- **Aug 14–27:** hints pile up in that file: IAM, the AWS account schema, “check your work”.

> The only way to interact with System Initiative is through the system-initiative MCP server.

<div class="text-xs opacity-70 mt-1">

`CLAUDE.md` in [systeminit/si-ai-agent](https://github.com/systeminit/si-ai-agent) (archived)

</div>

<!--
Claude Code was already the harness. SI supplied tools and one prompt that told the agent to use
nothing else: "every question they ask you is intended to be resolved through interacting with the
MCP server (rather than using file tools, etc.)". The file was about 30 KB by the time the repo
was archived in December 2025. Contributors: Adam Jacob, Paul Stack, John Watson (IAM), John Keiser
("Ask Claude to check for failures").
-->

---
hideInToc: true
---

# What did the August 27 “AI Native” launch change?

The pitch, more than the plumbing: Claude plus a digital twin.

- **Aug 27, 2025:** SI launches what it calls the first AI Native infrastructure automation
  platform. The agent proposes change sets against a 1:1 digital twin; nothing touches production
  without approval.
- **Through the fall:** the context keeps growing: Hetzner, Azure, more AWS rules, all in one file.
- **Nov 21:** Paul folds the MCP server into the `si` CLI. `si ai-agent init` writes `.mcp.json` and
  `CLAUDE.md`; `si ai-agent start` launches Claude. **Dec 19:** Cursor too.

> When users exit Claude, everything stops automatically. Single binary, zero configuration
> complexity.

<div class="text-xs opacity-70 mt-1">

Paul Stack, “AI Agent Integration for SI CLI”, systeminit/si, 21 Nov 2025

</div>

<!--
The work shifted from the API to packaging context for the agent. Launch coverage: BusinessWire
(27 Aug 2025) and InfoQ (9 Sep 2025), which quotes Adam: "Starting today, the way you will build
infrastructure automation is AI Native. You'll prompt the agent..."
-->

---
hideInToc: true
class: compact-table
---

# While the agent used MCP, what was conduit building?

A second track at SI: SI's data as files, and a CLI to sync them.

| When | What it showed |
| --- | --- |
| **Oct 6** | Victor: assets written as folders of files, pushed to SI from a CLI |
| **Oct 17** | keeb: a prompt has Claude turn DigitalOcean's OpenAPI spec into conduit files |
| **Oct 21** | `scaffold` and `push`, with create and update (Victor); shell completions (Fletcher) |
| **Oct 27** | `project init`: a conduit root, found from any subdirectory, “a bit like cargo init” |
| **Nov 3** | `remote schema pull`, and a push that sends only what changed (Victor) |
| **Nov 17** | Conduit and the template CLI become one `si` binary (Paul) |
| **Dec 15** | Workspace, secret, agent and discovery, all without leaving the CLI (Paul) |

> You should be able to author those things on the file system. You should be able to use LLMs
> to do it.

<div class="text-xs opacity-70 mt-1">

Adam Jacob, System Initiative weekly demo, 6 October 2025

</div>

<!--
Adam on Oct 6 went on: "You should be able to talk directly to the system. It should sync
bidirectionally." On Oct 21, after Wendy's MCP authoring demo: "work on something live, see it
happen, then slurp it down into conduit, store it in Git." Fletcher on Nov 3: the starting point was
"to help with some of our authoring experience ... but we have larger ambitions for like what it
could be used for." Victor on Nov 24 pointed to an open-source repo of DigitalOcean assets "of how
working with conduit should look like", based mostly on keeb's work.

Oct 17 is not a demo: keeb announced si-conduit in Discord and linked his
digitalocean-schema-generator (keeb's repo is gone; a copy with full history is at
github.com/fnichol/digitalocean-schema-generator). "This prompt file is the heart of converting the
Digital Ocean API spec to a set of assets/functions that System Initiative understands. The way it
works is surprising at first but is a key insight in how you use AI for this kind of work."
- There is no converter program. The prompt (generate-schema-prompt.md, 561 lines) is run once per
  resource ("Generate the complete asset now for: {RESOURCE_NAME}"). Claude searches the committed
  69,656-line OpenAPI spec for the create schema and readOnly fields, then writes the files.
- The prompt is mostly about SI, not DigitalOcean: naming rules, folder layout, type mappings, and
  what the platform can't do ("The UI cannot properly display complex nested objects").
- The AI runs once; its output is files to review and commit. Two passes: the schema prompt writes
  action stubs, a second prompt fills them in. Only Droplet and SSH Key got real actions.
- History: Sep 18 it pushed schemas through SI's API with a Python script; Sep 27 keeb dropped a
  hand-made DigitalOcean::Compute::Droplet mapping for native names; Oct 17 the output became conduit
  files; Oct 29 Fletcher moved it to conduit v2. My reading of the "key insight", not keeb's words:
  the spec carries the domain knowledge, the prompt carries the target format, and the result is
  ordinary code.
- Nov 17 demo, Nick Gerace: a prompt (itself generated by Claude) that writes import and discover
  functions from a "known good reference implementation" (Droplet), with rules for "when you get
  outside the guard rails of what I'm explicitly telling you to do, how do you fill in the blanks?
  And too much context isn't a good thing either." Paul: users "generate like specification
  documents and then AI actually will do that work", "our poster example".
- Dec 8 demo, Victor: the LLM-generated assets gave no "good way to ... get updates", so they were
  ported into Clover, which found 13 more DigitalOcean resources. See "What did SI try for accurate
  models?".
- Nov 3 demo, Victor: push compares with HEAD and unlocks only what changed, with a dry run. Adam:
  "You can already tell how the CI loop is going to work there ... Make me the change set. Send me
  the link. Let me review it."
- Nov 10 demo, Victor: overlays in conduit. Functions bound to a schema rather than a variant let
  users "transform schemas without actually changing the whole thing", such as adding an action to
  the built-in Region. Pull writes an overlays/ folder; push skips built-ins; a separate
  `remote schema overlay push` sends only the overlays. Adam: "great to be able to extend built-ins
  in that way".
-->

---
hideInToc: true
class: compact-table
---

# Where did swamp's run model come from?

Adam's templates, Nov 2025: run “more from outside the system than inside”.

| SI template (Nov 3 and 10) | Swamp |
| --- | --- |
| An exported TypeScript function | An extension behavior: TypeScript and Zod |
| Typed inputs from a YAML file | Definitions; workflow `--input` |
| A search for the baseline set of components | Data queries in CEL |
| The baseline cached to a YAML file for git | Versioned data snapshots |
| Rename and transform: web servers 1 to 10 | The factory pattern |
| Diff with what exists: “two updates, seven deletes” | Idempotent workflows and drift reports |
| Run by a CLI that talks to SI | The whole product |

Conduit gave swamp its files. The templates gave it code that runs over data and converges.

<!--
Adam Jacob in SI's weekly demos. Nov 3, 2025: the existing template feature "just wasn't quite
powerful or intuitive enough. And so we've been working on building a different way to do it where
those things happen more from outside the system than inside." On the cached baseline: "you could
check all this into git, right? And then now you have this like file filled with components and
their attributes and resources one to one to how they exist sort of in your workspace."

Nov 10: templates take "declarative data, look at a set of information in the back end, then
transform it, and then apply those changes in an idempotent way ... inside of a change set". The
first rerun found "no creates, no updates, no deletes"; after changing 10 web servers to 3, "two
updates, seven deletes". AWS tags need a helper because they are "arrays of maps for reasons that
are beyond the comprehension of mortal men". A cached baseline lets you "take a snapshot of the
baseline that you want and then you can reuse that baseline over and over again".

Nov 17: Paul folds the template CLI and conduit into one `si` binary. The swamp column is my
mapping, not something SI said.
-->

---
hideInToc: true
class: compact-table
---

# How do you test a behavior without the cloud?

Paul, Nov 5, 2025: “I got fed up of not being able to write tests for functions in System Initiative.”

| Paul's SI test runner | Swamp |
| --- | --- |
| `defineTests()` beside the function | `Deno.test` beside the behavior |
| `input.domain`: fake component data | `createModelTestContext()` with fake args |
| `mockExec().command("aws ec2 …")` | A stub client passed in place of the real SDK |
| Mocks served by a small Docker container | Nothing to run; the context is in memory |
| `validate(result)` | Check written data, logs and events |
| — | A smoke test of create to delete on the real API |

Mocks make tests fast. The smoke test catches what mocks can't.

<!--
Paul Stack (Stack72) in SI's Discord, Nov 5, 2025, with a qualification for an AMI lookup: three
tests ("succeeds when query returns correct ImageId", "fails when multiple images match and
UseMostRecent is false", "fails when region is not specified"), about 85 ms each, "Submitting tests
to http://localhost:8081". "It comes with a tiny docker container that you can run for the mocks
server." It shipped the next day as bin/si-function-tester in systeminit/si (Nov 6, 2025): a
`si-test <directory>` command that pairs each `*.test.ts` with its function and mocks `siExec` and
`requestStorage`, for actions, management, codegen, qualification, attribute and authentication
functions. Paul demoed it on Nov 10: attribute functions are "probably the most difficult style of
function in our system today because they compute data", and "right now it runs as a Docker
daemon. Definitely don't want that to be the case." Swamp's in-memory test context is the version
without the daemon.

Swamp: `jsr:@swamp-club/swamp-testing` provides createModelTestContext() with storedResources (seed
earlier data so sync and update can be tested), getWrittenResources(), getLogs() and getEvents().
The swamp skill's smoke-test protocol runs list, read, create, update and always delete against the
real API, because "tests with mocked responses can't catch" problems such as Content-Type
mismatches. Like conduit and Adam's templates, this moved part of SI's loop onto the developer's
machine; swamp keeps the whole loop there.
-->

---
hideInToc: true
class: compact-table
---

# What happened to Tony's Chips?

SI's “best practices” reference app (Oct 2025): a shop for potato chips, built with Claude.

| Piece | What it did | Where it went |
| --- | --- | --- |
| Build log | Each session's prompts, committed | — |
| PR stacks | Every PR deployed its own stack for review | — |
| Infraflags | Block a deploy until its infrastructure exists | Workflow guards and approval gates |
| Policy bot | Markdown policies checked against SI | SI's policy feature; `assert` steps |
| Its CD pipeline | Needed templates SI didn't have | Adam's dynamic templates, Nov 2025 |

The end-to-end demo promised on Nov 19 never shipped. SI moved to swamp, and the repos are archived.

<!--
systeminit/tonys-chips (created Oct 9, 2025; 83 PRs to Oct 24, mostly Paul Stack, with Adam on
infraflags and the policy checker) and systeminit/tonys-chips-agent. Both are archived.

Adam, Oct 21 demo: "the most like best practices version of a complete production deployment with
System Initiative that we could build", with a database that needs migrations, an API tier, a web
tier and load balancers. The build-log/ folder has "all the prompts I went through and like what
the steps were". Infraflags: "kind of like a feature flag. It probably behaves a little more like a
gate". The policy bot ran in a GitHub Action and opened an issue with a report; policy/vpc-cidr.md
was reused in Nick and John's policy demo on Jan 12, 2026 ("borrowed from Tony's chips").

Adam, Nov 3: "we've been doing this work to try to build out an infrastructure that does like a
continuous delivery with all the best practices ... the existing template functionality ... just
wasn't quite powerful or intuitive enough."

Discord, Nov 19, 2025: Sergey asked for Tony's Chips "as a separate end to end demo - just to send
it to higher up's"; keeb: "we are going to do exactly that. it's a huge priority for us ... i've
been busy so it is not going as fast as i want it to". No commits to main after Oct 24. The "where
it went" column for swamp is my mapping, not something SI said.
-->

---
hideInToc: true
class: compact-table
---

# Why did SI split its `CLAUDE.md` into skills?

Because the agent loaded all of it, every time. On **Jan 2, 2026** Paul replaced the ~27 KB
context file with a common file plus one file per cloud (AWS, Azure, Google, Hetzner,
DigitalOcean):

| Tool | How it gets the per-cloud docs |
| --- | --- |
| Claude Code | `.claude/skills/<provider>-infrastructure/SKILL.md`: metadata, then instructions, then resources |
| Codex, Cursor, OpenCode | `AGENTS.md` or `.cursorrules`, plus `docs/providers/` the agent reads when asked |

> Loaded entire context into memory at startup regardless of what was needed

<div class="text-xs opacity-70 mt-1">

Paul Stack, “Implement Multi-File Context System for AI Coding Tools”, systeminit/si, 2 Jan 2026

</div>

<!--
Eleven weeks after Anthropic launched Agent Skills (16 Oct 2025) and two weeks after Skills became
an open standard (18 Dec 2025). Victor Bustamante then refined the Azure skill (6 Jan) and Wendy
Bujalski added GCP (12 Jan). The skills still told the agent to go through the MCP server: in SI,
skills were a fix for context size, not a new interface.
-->

---
hideInToc: true
class: compact-table
---

# What did swamp keep, and what did it drop?

It kept the skills and dropped the server.

| | SI's AI agent (Aug 2025) | Swamp (Feb 2026) |
| --- | --- | --- |
| The agent talks to | MCP tools over SI's hosted API | The `swamp` CLI and files in the repo |
| What it knows | One ~30 KB `CLAUDE.md` | Skills, loaded when relevant |
| New capabilities | SI ships an endpoint and an MCP tool | The agent writes TypeScript extensions |
| State lives in | SI's hosted graph | `.swamp/` data, in git if you choose |
| Agents | Claude Code (Cursor from December) | Claude Code, Cursor, Codex, OpenCode |

> it's skills all the way down
>
> Mcp? Who needs that

<div class="text-xs opacity-70 mt-1">

keeb on the swamp Discord, 29 Jan and 16 Feb 2026

</div>

<!--
What pushed it: on 23 Jan a user hit repeated SI MCP errors when Claude set list fields ("Structured
content does not match the tool's output schema"). On 27 Jan Adam floated "an agent that is working
with files in a git repository" and a powerful CLI. Swamp's first commit was 28 Jan; that night
design/agent.md said "The primary method for working with swamp is through an AI agent. Each
repository will have skills dedicated to working with swamp, through the cli". Adam wrote the first
skills on 29 Jan (PRs #31–#33).

New capabilities: on 8 Sep 2025 Paul demoed Claude upgrading components in bulk. Behind that one
prompt were Rust endpoints in SI's API and a new MCP tool, about eight PRs in a week. In swamp the
agent adds the missing method itself, as an extension in the repo.
-->

---
hideInToc: true
routeAlias: files-in-the-repo
class: compact-table
---

# What is swamp's “files in the repo” design?

A swamp repo is a plain directory in git. Everything but `.swamp/` is text you commit and review:

| Path | What it holds |
| --- | --- |
| `.swamp.yaml` | Marks the repo: repo ID, trust list, agent tools |
| `models/<type>/<name>.yaml` | Definitions: a behavior's arguments; secrets as `vault.get` |
| `workflows/*.yaml` | Steps, and the data each passes on |
| `extensions/models/*.ts` | Behavior types the agent writes: Zod schemas and methods |
| `vaults/<type>/<id>.yaml` | Vault settings, not the secret values |
| `CLAUDE.md` | What the agent knows, with repo skills in `.claude/skills/` |
| `.swamp/` | Every run's data, logs and audit. **Not in git**: share it with a datastore |

No server needed: the agent uses the `swamp` CLI and these files, and git is the history.

<!--
Checked on swamp 20261123 in a fresh `swamp repo init`: the managed .gitignore ignores `.swamp/`
("Runtime data (not needed in version control)"), `.swamp-sources.yaml` and local Claude settings.
local_encryption secrets live under `.swamp/secrets/`. Teams share run data with `swamp datastore
setup` (S3 and extension datastores) or `swamp serve`, not with git.

This moved after launch. On 25 Feb 2026 the team suggested committing everything but telemetry and
the keyfile; bixu pushed back that 280 generated files buried the PR diff. The default now keeps
definitions, workflows and extensions in git and run data out of it.

The TypeScript in extensions/ goes back to SI's first year in the open: on Jul 10, 2023 Paul moved
asset definitions from JSON to TypeScript ("this could be a first turn"), and on Jul 24, 2023
functions got full TypeScript types for their inputs and outputs. Swamp's behaviors with Zod
schemas are the same idea, kept as files in the repo.
-->

---
hideInToc: true
class: compact-table
---

# How did conduit anticipate it?

Conduit put SI's data in files. Swamp made the files the source of truth.

| | Conduit (Oct – Dec 2025) | Swamp (2026) |
| --- | --- | --- |
| On disk | One folder per asset: schema code and its functions | Behaviors (`.ts`), definitions and workflows (YAML) |
| Project root | A conduit root file, like a git repo | `.swamp.yaml` |
| Source of truth | SI's hosted graph; the files are a copy you push and pull | The repo; nothing to sync with |
| The agent | Works separately, through MCP | Uses the same CLI and the same files |
| Git | “store it in Git” was the plan | Definitions, workflows and extensions are ordinary commits |

Swamp kept conduit's half (files and a CLI) and the skills from the agent's half, and dropped
the server both of them talked to.

<!--
Sources: SI weekly demos, Oct 6 to Dec 15, 2025 (Victor Bustamante, Fletcher Nichol, Paul Stack,
Adam Jacob). The conduit root works "just like a git repo": commands run from any subdirectory
know where the project is (Victor, Nov 3). Push compared local files with HEAD in SI and unlocked
only what changed; the copy in SI stayed authoritative.
-->

---
hideInToc: true
class: compact-table
---

# How did SI make its digital twins accurate?

| Practice | How SI did it |
| --- | --- |
| **Model the API 1:1** | One component per cloud resource, shaped like the provider's API, with no abstraction layer |
| **Keep intent and reality** | What you asked for and what the provider reports sit side by side; drift is data you decide on |
| **Generate from specs** | Clover builds schemas from AWS, Azure, Hetzner and Google specs, and a weekly job opens a PR when they change |
| **Patch gaps you can see** | AI-inferred values saved to a file, hand overrides, IAM permissions as checks |
| **Discover first** | Import what exists and reconnect relationships, instead of rebuilding it |

> We basically had some LLMs generate the basis of our stuff … what it didn't give us is a good
> way to get updates.

<div class="text-xs opacity-70 mt-1">

Victor Bustamante, System Initiative weekly demo, 8 December 2025, on moving DigitalOcean back into Clover

</div>

<!--
Sources: SI's architecture docs (Brit Myers, Sep 2025: digital-twin.md, iac-comparison.md), Clover's
README, AGENTS.md and pipelines in systeminit/si (bin/clover), and SI's weekly demos.

- 1:1: "By building 1:1 models, we can leverage the training data already in the LLM; we don't need
  to add context for it to understand how to configure infrastructure correctly." The case against
  Terraform modules is the "200% rule": a generic abstraction grows to cover everything it abstracts,
  in a slightly different syntax.
- Intent and reality: the domain tree holds what the user or agent declared; resource_value holds
  what the provider reports. Users "accept reality" or "enforce intent". The two sides of the twin
  are in demos as early as Oct 16, 2023. On Oct 2, 2023 a load balancer's status moved from
  provisioning to active by refreshing the resource, without waiting on the declaration: "a
  glorious side effect of having multiple sources of Truth". On Sep 11, 2023 SI stopped suggesting
  actions automatically; the user picks them, with "reconciliation" planned to follow.
- Checking against reality: on Oct 16, 2023 a qualification checked that an S3 bucket name was free
  worldwide before create ran, "you can't do in any other tool".
- Clover: started Jan 2025 (Victor Bustamante) from CloudFormation and Cloud Control schemas. The
  weekly regenerate-and-PR job was shown Apr 7, 2025. Hetzner Sep–Oct 2025; Azure Oct–Nov 2025
  (about 700 resources grew to about 1,500); Microsoft Graph and Google discovery documents Dec 2025.
  "Every Clover generated asset has the same functions" (Feb 24, 2025): the schema carries the
  differences, and one set of actions serves every resource.
- Gaps: John Keiser had AI read property descriptions for drop-down values (Feb 18, 2025); the
  results are committed as inferred.json, so the AI runs once and builds stay repeatable. 78 AWS
  types have hand overrides. Required IAM permissions became qualifications (Mar 10, 2025).
  Resources Cloud Control lacks go through a CloudFormation stack. anonymize-specs.sh lets you diff
  every generated spec before and after a generator change.
- Discover: import one resource, or discover every resource of a type, narrowed by properties
  (Feb 18, 2025); matching values are connected automatically afterwards (Feb–Aug 2025).
- The quote: DigitalOcean assets built through conduit with LLMs had no update path, so they were
  ported back into Clover. keeb's Nov 17 approach was the same: "prompt-driven generation with
  some human fine touches" as a starting point.
- Clover's AGENTS.md: MCP tool errors "may hide the actual cloud provider error. Always dig into
  the func run logs."

For swamp (my reading of Adam's Jan 27, 2026 "keep the idea of a digital twin"): a behavior's YAML
definition is the intent, the versioned data its methods write is the reality, and drift is the
difference. When writing a provider extension, generate its Zod schema from the provider's spec,
store what the provider reports separately from what was asked for, and write discover or sync
before create.
-->

---
hideInToc: true
class: compact-table
---

# What did SI try for accurate models?

| When | Approach | Outcome |
| --- | --- | --- |
| 2020–21 | Hand-written models with SI's own abstractions | Replaced; docs reject abstraction |
| 2022–24 | Hand-written TypeScript assets over the AWS CLI | Accurate but slow; coverage gaps |
| Feb 2024 | Generate assets from AWS CLI command skeletons | A spike, barely used |
| Oct 2024 | An LLM writes schemas from AWS CLI docs | Dropped after four months |
| 2025 | Clover: generate from the provider's own specs | **Kept**: AWS, Azure, Hetzner, GCP |
| Sep 2025 | Claude writes DigitalOcean assets from its spec | Moved to Clover to get updates |
| 2021–25 | Typed sockets for relationships | Replaced by subscriptions |

What lasted was generated from the provider's spec, and generated again when the spec changed. What
failed let people, a CLI or an LLM decide the shape, or ran only once.

<!--
Sources: systeminit/si commits and PR descriptions, and SI's weekly demos.

- 2020–21: Adam's si-registry (Apr 2020) hand-defined entities such as application, Kubernetes
  objects, Docker images and AWS EKS, with code generated from it (May 2020). It was rewritten from
  2021 into the engine that became SI. Why it was rewritten is my inference; SI's 2025 docs argue
  against abstraction ("no abstractions", the "200% rule").
- 2022–24: assets became TypeScript functions (Jul 2023) that create and refresh through the AWS
  CLI. Intent vs reality and refresh began here. Coverage was the limit: "we don't have the ability
  to create VPCs yet" (Oct 2, 2023 demo).
- Feb 2024: Adam's si-generator ran `aws <service> <command> --generate-cli-skeleton`. README: "This
  is a spike... we don't actually use it much yet." Deleted Dec 2025. A command's skeleton is the
  shape of one command, not of the resource.
- Oct 2024 – Feb 2025: John Keiser's AI Asset Generator (gpt-4o-mini): "imperfect, but passable".
  Removed Feb 7, 2025: "We went in the direction of Clover!"
- 2025: si-gen-cloud-control began Jan 7–8 (Adam, Victor, Scott) and became Clover. Cloud Control
  gives every AWS resource the same create, read, update, delete and list calls plus a JSON Schema,
  so one set of functions covers all of AWS. Gaps: AI-inferred drop-down values frozen in
  inferred.json (needed fixes); a CloudFormation-stack fallback for unsupported resources; Azure's
  "very large assets that are not quite correct" (Oct 2025) and a separate Microsoft Graph pipeline.
- Sep–Dec 2025: keeb's digitalocean-schema-generator (Sep 18) had Claude read DigitalOcean's OpenAPI
  spec and write conduit files. Nick Gerace (Nov 17 demo) added a prompt for import and discover
  functions, built from a "known good reference implementation" (Droplet): "prompt driven
  generation with some human fine touches". Victor (Dec 8 demo): "we basically had some LLMs
  generate the basis of our stuff and while that was an interesting strategy what it didn't give us
  is a good way to ... get updates." Ported into Clover, which found 13 more DigitalOcean resources,
  including a NAT gateway out of beta the week before. Same lesson as Oct 2024: the LLM got the first
  version fast; the pipeline keeps it current.
- Relationships: typed sockets from 2021; generated assets got them by heuristics, and 2025 commits
  keep removing duplicate or "unnecessary" ones. Value subscriptions (Apr 28, 2025) let any attribute
  subscribe to any other by JSON pointer; component connections were deprecated in the API (Jun
  2025) and sockets removed from Clover (Sep 2025). Suggested sources and auto-subscribe after
  discovery replaced the guessing.
- Underneath: the 2023 graph rewrite ("mostly everything is a node or an edge", content store,
  rebaser) worked; Adam's Jan 2026 verdict was that it was built "for multiplayer visual
  composition", too "weird" for most people.

For swamp extensions: generate behaviors from the provider's spec, ideally one with uniform CRUD.
If an LLM writes the first version, make generation from the spec how it stays current.
-->

---
hideInToc: true
class: compact-table
---

# What does “drift is a decision” mean?

You declared a `t3.small`. During an incident someone resized it to `t3.large` in the console.

| | Intent | Reality | What happens next |
| --- | --- | --- | --- |
| **Terraform** | `t3.small` in code | Read into state at `plan` | The next `apply` shrinks it back, unless you notice and edit the code first |
| **SI** | `t3.small` on the component | `t3.large`, from a refresh | Both are shown; you choose |

- **Accept reality:** update the intent to `t3.large`, because the resize was right.
- **Enforce intent:** queue an action to resize it back, because the resize was a mistake.

An agent can spot the difference and suggest a direction; a person approves; the tool carries it out.

> Drift between intent and reality is not hidden, but surfaced explicitly.

<div class="text-xs opacity-70 mt-1">

“Digital Twin”, System Initiative architecture docs, September 2025

</div>

<!--
SI's IaC comparison: "In Terraform, drift is only ever solved in one direction - by having the
declared code be the 'source of truth'." Fixing it the other way means `terraform plan
-refresh-only`, editing the declaration, and sometimes `terraform import`.

SI's digital-twin doc: the engine records the difference and resolves it "via functions or user
interaction, rather than blindly overwriting or abstracting it away." The same instinct shows in
Sep 2023, when SI stopped queuing actions automatically and let the user pick them.

In swamp terms (my reading): the behavior's definition is the intent; what a sync or refresh method
records is the reality. Compare the two to see drift, then either update the definition or run the
method that changes the infrastructure.
-->

---
hideInToc: true
class: compact-table
---

# Where did “deterministic underneath” come from?

SI first had AI write the deterministic code. Then it generated that code from specs and put the AI on top.

| When | What happened |
| --- | --- |
| **Oct 2024** | GPT writes asset schemas from AWS CLI docs: “imperfect, but passable” |
| **Feb 2025** | The AI generator is removed for spec-generated schemas: “We went in the direction of Clover!” |
| **Mar 24, 2025** | The first AI editor works only through management functions; its wrong guess “fails correctly” |
| **Oct 2, 2025** | Adam's agent guide: repeatable work and policy go in templates and qualifications, not prompts |
| **Jan 27, 2026** | Adam on Discord: SI had “deterministic workflow”, on an engine too “weird” for most people |

> No AI Agent is deterministic … System Initiative provides the deterministic layer to manage your
> infrastructure

<div class="text-xs opacity-70 mt-1">

Adam Jacob, “AI Agent” reference guide, systeminit/si docs, 2 October 2025

</div>

<!--
Before any AI: SI's engine modeled infrastructure as a digital twin, computed values with TypeScript
functions, checked components with qualifications (scaffolding from Dec 2022), and merged change
sets predictably. Management functions arrived in Oct 2024 (Zack Hamm, Oct 4).

The AI-writes-the-code chapter: John Keiser's "AI Asset Generator" (PR #4885, Oct 2024, the
asset_sprayer crate) used gpt-4o-mini at temperature 0 to "faithfully translate the AWS CLI command
to a System Initiative schema". The PR: "Generation is imperfect, but passable." It was in the Oct
28, 2024 demos ("AI Integration" in keeb's changelog); action functions followed in November and
editable prompts in December. Meanwhile Adam, Victor and Scott started si-gen-cloud-control (Jan
7-8, 2025), which generates schemas from AWS's Cloud Control specs and became Clover. Paul removed
the AI generator on Feb 7, 2025: "We went in the direction of Clover!" AI stayed only at the edges:
on Feb 18, 2025 John Keiser used it to read 1,400 asset descriptions for drop-down values, saved to
inferred.json, and people fixed what it got wrong ("AI added incorrect ACL entries to S3::Bucket",
Mar 17, 2025).

Mar 24, 2025 demo: "everything I'm doing in this demo a user could have done." The AI "hallucinated
a number when it wanted a string"; the schema refused it.

Oct 2, 2025 guide, under Repeatability and Policy: use a template and let the agent drive it; "write
qualifications and validations to ensure that components are correct, rather than relying on
careful prompting or context to get it right."

Jan 27, 2026, Adam: "we found elements of the right design (ai agents, digital twins, fast feedback
loops, deterministic workflow) but put it on an engine designed for multiplayer visual composition."
And of files in git: "you're basically looking at the artifacts of a deterministic process."

Feb 17, 2026: Stack72, "the workflows themselves SHOULD be deterministic"; keeb, "I run
deterministic workflows with swamp from the command line all the time … Usually via cron."

Likely older roots (interpretation, not sourced to Adam on AI): Adam was CTO of Chef, whose model is
convergent and idempotent, and on RedMonk (Apr 2026) he names Mark Burgess's promise theory, the
basis of CFEngine, as an influence.

The last step before swamp: in SI's final weekly demo (Jan 20, 2026, eight days before swamp's first
commit), Scott Prutton added `si schema upload --from-file` so Claude could run the loop itself:
"make this change in Clover and then regenerate all my specs and then go and upload all the specs
you generate and test all the functions and make sure they work." The agent drives a deterministic
generator and a CLI. The same demo: Fletcher Nichol made every SI binary report a version built from
its commit's date and time, likely the source of swamp's date-based versions (an inference).

SI's blog said it too, in marketing terms (systeminit.com no longer resolves; Wayback copies):
- Sep 25, 2025, John Watson, "AI Technical Operations is Here": SI's MCP server proposes changes in
  a change set, an administrator reviews them, and they are "audited and executed atomically".
  https://web.archive.org/web/20250928113959/https://www.systeminit.com/blog/ai-technical-operations-with-system-initiative/
- Oct 9, 2025, keeb, "AI is an Amplifier – Why Engineers Need Better Foundations": "AI can
  absolutely help you move faster, but only if the foundation is strong." "Speed without stability
  is just pain, delivered faster." Its answer was still SI's multiplayer engine.
  https://web.archive.org/web/20251117154240/https://www.systeminit.com/blog/ai-is-an-amplifier-why-engineers-need-better-foundations/
-->

---
hideInToc: true
---

# What does the timing say?

| | |
| --- | --- |
| **8 months** | MCP's launch (Nov 2024) to SI's MCP server (Jul 2025), two months after Claude Code went GA |
| **11 weeks** | Agent Skills (Oct 16) to SI's first skills (Jan 2), two weeks after the open standard |
| **26 days** | SI's skills commit (Jan 2) to swamp's first commit (Jan 28) |
| **Feb 2026** | Opus 4.6 (Feb 5) lands between swamp's start and its public launch (Feb 13) |

<div class="text-sm opacity-70 mt-4">

The dates line up; the commits don't say a release caused a change. Adam dates his own “AI
maximalist” turn to late January or early February 2026.

</div>

<!--
Adam on RedMonk, "Absolute AI Maximalist": before, "No, it doesn't do anything useful. Never.";
then, in "late January, early February", a group of technologists had "the same experience roughly
at the same time": "no, it can work now".
-->

---
hideInToc: true
routeAlias: serve-mcp
class: compact-table
---

# Did swamp ever take the MCP server back?

In November 2026 `swamp serve` began answering MCP at `/mcp`
([#5247](https://swamp-club.com/lab/5247)), as a door for apps that can't run the CLI. Guess first: what can a chat app do through
that door, and as whom?

<v-click>

<div class="text-sm">

| | SI's MCP server (2025) | `swamp serve` at `/mcp` (Dec 2026) |
| --- | --- | --- |
| **Who calls the MCP server** | The coding agent, for everything | Chat and coding apps that can't run the CLI: Claude, ChatGPT, Gemini |
| **What callers can do** | Create and update components, apply change sets | Find and run workflows and behavior methods, approve gates, read data |
| **Turned on** | The only way in | Off until the operator turns `/mcp` on; refused under `--auth-mode none` |
| **Who the caller acts as** | — | The member, by serve token or an OAuth sign-in: same grants, rate limits and audit |
| **Before a write** | — | Write tools are marked destructive, so the app asks the member first |
| **How the agent learns swamp** | MCP tools and one `CLAUDE.md` | Unchanged: skills and the CLI |

</div>

> As much as I detest MCP.... I had to let it wash over me — Paul Stack, swamp Discord, 30 Nov 2026

</v-click>

<!--
Misconception: "swamp is skills, not MCP" means swamp refuses MCP. The refusal was about how the
agent works: swamp kept the CLI and skills for the agent and still does. #5247 (filed by
skunk-ape) solves a different problem: a team runs one swamp serve for its members, and apps that
only speak MCP had no way to reach it.

The narrow form, from the issue: one /mcp per serve host over Streamable HTTP, the workspace as a
tool argument so a team registers one address; MCP protocol versions 2025-11-25 and the stateless
2026-07-28; an Origin check on every request so a browser page can't drive a local serve; tools
are thin wrappers over existing serve request types, each with readOnlyHint; errors never carry
secrets or vault values. design/architecture.md, which said serve runs no MCP server, was updated
with it.

How it grew: the first /mcp (November) had three read-only tools: health, workflow search, workflow
get. By swamp 20261214.174607.0 (checked 2026-12-14; design/surfaces/mcp.md, last verified
2026-12-05) it has 23: workflow tools that read, run, follow and steer runs (workflow_run,
_resume, _cancel, _signal, _approve, _reject), data tools (data_search, data_query, data_get) and
behavior tools (behavior_search, _get, _run). The seven write tools carry destructiveHint and aren't
idempotent, "so a client asks the member first". OAuth sign-in (serve --auth-mode oauth) lets a
hosted app add the serve by its /mcp URL; the member signs in on swamp-club as themselves, and only
apps the operator lists under mcp-oauth.clients may sign in. A delegated token keeps its
integration's ceiling, which can limit the workflows, behaviors and data reads an app may touch.
Every reply carries fixed server instructions pointing the app at workflow_search and
workflow_get, and each workflow's own guidance field.

Compare dmfigol's SI errors from 23 Jan, two slides back: write tools over MCP were where SI broke.
swamp's write tools run the same serve requests the CLI does, under the member's grants and the
app's ceiling, and the app asks before each one.
-->

---
hideInToc: true
routeAlias: wrap-mcp
class: compact-table
---

# Data behind an MCP server: skill or behavior?

rcrowley, on the Swamp Club Discord (16 November 2026): a skill that queries the MCP server and
hands the results to swamp, or a behavior with an MCP client inside? Pick one.

<v-click>

> "yeah, I wrap 'em up, or I create a new swamp extension that replaces them (depending on how
> integrated things like auth and perms are into the mcp, etc.)" (Adam)

| | What the extension does | On the registry |
| --- | --- | --- |
| **Wrap** | Each MCP tool becomes a method | `@keeb/hotelist`: all three of hotelist.com's tools, plus a workflow |
| **Wrap** | An MCP client that keeps the vendor's auth | `@adamchubbuck/glean`: permission-aware search, OAuth token refresh |
| **Replace** | Call the vendor's API, no MCP at all | `@mgreten/granola-api` followed mgreten's own `granola-mcp` four days later |

</v-click>

<v-click>

Either way, a behavior, not a skill: typed inputs, secrets in a vault, and every answer saved as
data. A skill leaves the agent to make the call again, every time, with no record.

</v-click>

<!--
Misconception: since swamp teaches the agent with skills, not MCP, an MCP server's data should come
in through a skill too. The skills-not-MCP choice is about how the agent learns swamp; data from
an MCP server is just another API to wrap in a behavior.

Ask the room first: skill or behavior? Then reveal.

Source: swamp Discord #discussion, 16 November 2026. rcrowley: "What's people's favorite pattern
for integrating data that comes from an MCP (or two) with Swamp behaviors/workflows? I'm debating
between defining skills that are just query MCP then hand results to Swamp and embedding 'an MCP
client' in the Swamp behavior." Paul Stack: "you can actually create a swamp extension that wraps
MCP". rcrowley was wary of depending on npm:@modelcontextprotocol/sdk ("I've already got a big pile
of JavaScript making me nervous"). Adam: "let the dependencies flow, sir / remember the robots will
maintain it", and "(but this is also why you might just make a new extension - it won't take long,
and if you have access to the API anyway, it'll be better)". webframp: "This sounds like a great
case for another blog post or video".

Registry, checked 2026-12-14 with swamp extension info: @keeb/hotelist 2026.08.24.1 (stateless
streamable-HTTP MCP, no auth; its workflow asserts at least one result is really in the city, since
the API also returns nearby ones). @adamchubbuck/glean 2026.10.28.4 ("MCP client for Glean... OAuth
token refresh, and allowlist-gated artifact writes"). @mgreten/granola-mcp 2026.10.30.2 used an
existing local Amp OAuth login; @mgreten/granola-api 2026.11.03.1 uses a personal API key and has
"no dependency on Amp, MCP, an OAuth session, or an AI model". Others: @zocc/zocomputer (89+ tools
over MCP JSON-RPC), @magistr/gtoolkit (drives Glamorous Toolkit's own MCP server).
-->

---
hideInToc: true
routeAlias: mcp-both-sides
---

# Why might you have to wrap MCP, even with an API key?

keeb (6 November 2026): swamp will have to sit on both sides of MCP.

> "Ultimately swamp will have to live to the left of something like an mcp gateway (calling into
> it) and will have to live inside of an mcp (being called from it)"

Inside, being called: `swamp serve` at `/mcp`, two slides back. What would push swamp to the left,
calling into MCP, when the vendor also has a REST API?

<v-click>

**The vendor's terms.** zts shared a report (27 November 2026) that from **1 February 2027**, any
tool that *"is or is driven by an AI Agent"* must reach Gmail, Drive and the rest of Google Workspace
through Google's own MCP servers, and that sending email through them needs partner access.
Enterprises are adding **MCP gateways** too: *"enterprise mcp gateways are a growing thing for sure"*
(R.I.Pienaar).

When MCP is the only door you're allowed through, Adam's "replace" option closes. Wrap the MCP
server in a behavior, and keep everything else swamp gives you.

</v-click>

<!--
Misconception: MCP is optional for swamp users, because a behavior can always call the API
directly. For some vendors, policy, not technology, decides the door.

Source for the Google rule: TechStackups, "Google Will Make AI Agents Use Its Workspace MCP Servers"
(26 November 2026, https://techstackups.com/articles/google-workspace-ai-agents-mcp/), an article
written by AI agents and edited by a person; I haven't checked Google's own terms. Per the article:
the "Workspace AI Tools Addendum" to the Google APIs Terms of Service; eight MCP servers (Gmail,
Drive, Docs, Sheets, Slides, Calendar, Chat, Tasks) generally available 24 November 2026; OAuth
clients carry a "Use this client for an AI-powered agent" checkbox; Gmail's MCP tools can search,
read and draft but sending, replying and forwarding "require partner access and aren't generally
available"; apps with no AI in them are "not affected by this change". Whether a swamp behavior
that an agent runs counts as "driven by an AI Agent" is the question to ask your lawyer, not me;
the article calls the terms broad.

The same thread: Sergey thinks enterprises locking onto MCP is "a mistake like internet via coax";
Tom: "well documented CLIs > MCPs tho tbh"; R.I.Pienaar: services he builds "prefer local CLI but
degrade to hosted MCP", because "normals cant realistically install random tools".

keeb's line is from swamp Discord #meta, 6 November 2026, answering jpisgeek and webframp ("I want
mcp auth to flow through to grants in swamp serve"). keeb, same thread, on serve answering MCP:
"It is bound to happen. I am not racing for that to happen"; it shipped later that month (#5247).
-->

---
layout: section
routeAlias: how-swamp-is-built
---

<div class="phase-badge">Beyond the three phases</div>

# How Swamp Is Built

<!--
Sources: Paul Stack, "Agent Trust Is a System Design Problem" (stack72.dev, 23 April 2026) and
"Skills Are Context, and Context Needs Tests" (9 April 2026), checked against swamp-club/swamp at 03e347b (2026-10-24). Where the repo has moved on since the
post, the slides follow the repo: design/ now holds 34 docs under primitives/, enablers/ and
surfaces/ (the post says 17), and the adversarial plan review has eight dimensions, with Security
added (the post says seven).

Misconception: an agent that works alone needs a sandbox, and containment is how you trust the
agent. Paul: "A contained agent is still an unsupervised agent." A contained agent can still write
bad code, skip steps and drift from the architecture. The swamp team builds trust from three
layers, plus code that checks the boundaries. Payoff: "What stops the agent from breaking the
layering?" A test, not the instruction.
-->

---
hideInToc: true
routeAlias: agent-trust-layers
---

# How does the swamp team trust an agent that works alone for an hour?

Paul Stack: “It might work for an hour without asking me anything.” Is that agent in a sandbox?

<v-click>

No. “A contained agent is still an unsupervised agent.” A sandbox limits damage. A sandbox
doesn't stop bad code, skipped steps or drift from the architecture. Trust comes from three layers:

| Layer | Decides | In the swamp team's setup |
| --- | --- | --- |
| **1. What the agent can do** | Which tools run without asking | Each developer's `~/.claude/settings.json` |
| **2. How the agent writes code** | Conventions, each with its reason | `CLAUDE.md`, which loads `AGENTS.md` |
| **3. How the agent thinks** | Architecture, process, domain | `design/`, `agent-constraints/`, skills |

> Agent trust is a system design problem, not a containment problem.

</v-click>

<!--
Ask first. Most rooms say "a container" or "a devbox". Paul's point: containment answers "how
much damage can the agent do?", not "is the agent's work any good?". Quotes from the post.
-->

---
hideInToc: true
---

# Do more permission prompts make an agent safer?

“Twenty permission prompts in ten minutes and you stop reading them. You just approve everything.”

<v-click>

Fewer, better prompts. Paul's rule for sorting every tool:

> Can the action be undone with `git checkout`? Allow it. Does it affect something outside the
> local working tree, like a remote, a PR, a cloud resource, or a directory tree? Ask.

| Allow: local and undoable | Ask: loses work, or leaves the working tree |
| --- | --- |
| Read, Edit, Write, Bash, web search | `git push --force`, `git reset --hard`, `rm -rf`, `sudo` |
| `gh pr view`, `gh run watch`, `gh issue view` | `gh pr create`, `gh pr merge`, `gh api`, `aws`, `gcloud` |

`gh pr create` joined the ask list after a teammate's agent opened a regressive PR without
approval. Paul calls that prompt “the one checkpoint that matters”: work moves from private to
public.

</v-click>

<!--
Unscoped Bash is a deliberate tradeoff in Paul's settings: layers 2 and 3 and the review pipeline
catch what permissions miss. His advice for a first setup: start with scoped Bash and widen it as
you learn what the agent needs. `gh api` is on the ask list because it "can do anything the token
allows."
-->

---
hideInToc: true
class: compact-table
---

# Layer 2: why give the agent a reason for each rule?

Agents write code that works but doesn't fit. Some rules from swamp's `AGENTS.md`:

| Rule | The reason `AGENTS.md` gives |
| --- | --- |
| No fire-and-forget promises | “unhandled promises race with `Deno.exit` and silently lose data” |
| Network calls take an `AbortSignal` with a timeout | “so the caller controls cancellation” |
| Import a libswamp name from its own file, not `mod.ts` | An import of the barrel “depends on all of libswamp” |
| Change only what the task needs | “Keep the blast radius small.” |

<v-click>

> When the agent knows why a rule exists, it applies the rule to situations the rule doesn't
> explicitly cover.

Without the blast-radius rule, you review “a PR that does six things instead of one.”

</v-click>

<!--
swamp's CLAUDE.md is one line, @AGENTS.md, plus Claude-specific notes; AGENTS.md holds the
conventions so any agent reads them. Paul's starting advice: one page, "the five things a new
engineer gets wrong in their first week."
-->

---
hideInToc: true
---

# Layer 3: where does the agent learn swamp's architecture?

Before changing a subsystem, the agent reads that subsystem's design doc. `design/` holds 34:

```text
design/README.md         the six primitives, and an index of every doc
design/architecture.md   the story top down, and the dependency rule
design/primitives/       behaviors  data  workflows  vaults  extensions  serve
design/enablers/         17 docs: expressions, inputs, datastores, run-tracker ...
design/surfaces/         9 docs: repo, agent-interface, auth-gate, local-dashboard ...
```

An agent fixing a vault bug starts at `design/primitives/vaults.md`, not by grepping `src/`.

Two more parts of layer 3:

- **Skills**, loaded on demand: `ddd` for every structural decision, `issue-lifecycle` for the
  issue process. Skills are tested like code: <Link to="skill-tests" title="context needs tests"/>.
- **`agent-constraints/`**: what each stage of the work must produce.

<!--
Every design doc carries a last-verified commit in its front matter. The planning stage must
update design/ and skills when a change touches what they describe, so the docs keep up with the
code.
-->

---
hideInToc: true
routeAlias: swamp-layering
class: compact-table
---

# Which way may swamp's imports point?

`design/architecture.md` gives `src/` one dependency rule:

```text
cli → libswamp → domain ← infrastructure
```

| Layer | Holds |
| --- | --- |
| `src/cli/` `presentation/` `serve/` | Front ends: commands, renderers, HTTP handlers |
| `src/libswamp/` | Application services: one use case per verb |
| `src/domain/` | Behaviors, workflows, data, vaults: DDD building blocks |
| `src/infrastructure/` | YAML repositories, HTTP, persistence |

The domain owns its interfaces and infrastructure implements them, so the arrow points inward.
The CLI and serve run the same libswamp use cases: nearly every command works with `--server`.

---
hideInToc: true
routeAlias: layering-enforced
---

# What stops the agent from breaking the layering?

The rule is a sentence in `AGENTS.md` and `design/architecture.md`. A confident agent adds an
import of `src/infrastructure/` to a file in `src/domain/`. What happens?

<v-click>

A test fails. `integration/ddd_layer_rules_test.ts` reads every import under `src/`:

- A **new** `domain → infrastructure` or `serve → cli` import fails the test.
- Imports that already exist are **pinned**, edge by edge: “this list is legacy debt and must only
  ever shrink.”
- Logging and tracing may be imported anywhere, as cross-cutting concerns.

The layer test is one of 58 architecture fitness tests (`integration/*_rules_test.ts`): layers,
secret handling, stdout contracts, license headers. The instruction explains the rule; the test
enforces the rule: <Link to="skills-vs-software" title="skills don't build trust, software does"/>.

</v-click>

<!--
Ask first. Most rooms say "the reviewer catches the import". Paul's post explains the boundary in
CLAUDE.md; the repo also enforces the boundary in code. AGENTS.md tells the agent to add or
update a *_rules_test.ts whenever it introduces a new module boundary, using the pinned-ratchet
pattern from integration/arch_fitness_helpers.ts.
-->

---
hideInToc: true
routeAlias: skill-tests
class: compact-table
---

# If a skill reads well, will the agent use the skill?

Until a skill triggers, the agent sees only the skill's name and description, about 100 words.
The description decides whether the body ever loads. Is a well-written skill enough?

<v-click>

No. Paul Stack: “a subtly wrong description is worse than a missing one.” Swamp asks two
questions, with two tools:

| Question | Tool | Pass mark |
| --- | --- | --- |
| Is the skill well written? | **tessl**: structure, a description score, a content score | Average ≥ 90% |
| Does the agent pick this skill, and only this one? | **promptfoo**: real queries, each skill offered as a tool | ≥ 90% of cases |

```json
{ "query": "List all the data I have stored", "should_trigger": false,
  "note": "Listing stored data routes to the swamp skill (data guide), not this skill" }
```

Negative cases catch the regressions: a skill can score 100% on tessl and still lose queries to a
neighbor with an overlapping description.

</v-click>

<!--
Source: Paul Stack, "Skills Are Context, and Context Needs Tests" (stack72.dev, 9 April 2026),
checked against contributing/skills-pipeline.md and the evals in swamp-club/swamp at 03e347b.
The JSON case is from skills-pipeline.md's trigger_evals.json example.
Misconception: a skill that reads well works. Paul: "Without tests, you find out by watching an
agent confidently fail to use the tool you already built."
-->

---
hideInToc: true
class: compact-table
---

# How does swamp test its own skills today?

The post is from April. The repo has moved on:

| | The post, April 2026 | swamp repo, October 2026 |
| --- | --- | --- |
| **Skills shipped** | Separate skills: `swamp-data`, `swamp-model`, ... | `swamp`, with 13 topic guides, and `swamp-getting-started` |
| **Evals** | Does the skill trigger? | Three hops: trigger (62 cases), right guide (52), guide enough (51) |
| **Where checks run** | CI jobs, on sonnet | The `verify-skills` swamp workflow, on opus; CI checks the attestation |
| **Weekly regression** | 4 models | 6 models: opus, sonnet, fable, gpt-5.4, two Gemini |

CI checks the eval scripts' hashes too, so weakening the skill tests can't pass on old results.

> We don't ship a skill because it reads well. We ship it because it passes both tests, against
> every model, every week.

<!--
Case counts are the swamp skill's evals/*.json at 03e347b; swamp-getting-started has 22 trigger
cases. The second and third hops (routing_evals.json, guide_sufficiency_evals.json) exist only
for gateway skills with a references/<topic>/guide.md tree. skill_routing_test.ts fails if a new
guide has no routing case. Weekly run: .github/workflows/multi-model-eval.yml, Saturdays 08:00
UTC, gemini-2.5-pro and gemini-3.1-pro. Skill review and trigger evals run in
verification/workflow-verify-skills.yaml, guarded to skill paths; CI's config-integrity step
checks scripts/review_skills.ts, evals/promptfoo/* and the eval runner by sha256.
-->

---
hideInToc: true
routeAlias: read-the-guide
---

# Did your agent read the guide, or only the router?

An agent loaded the `swamp` skill and built a working app. Did the agent read the app guide
first? How would you find out? Guess first.

<v-click>

Not with `swamp audit`: the audit hook logs only shell commands (`Bash`, `PowerShell`), and
agents open files with the `Read` tool.
The Claude Code transcript records every tool call:

```bash
jq -r 'select(.type=="assistant") | .message.content[]? | select(.type=="tool_use")
  | [.name, (.input.skill // .input.file_path // .input.command // "")] | @tsv' \
  ~/.claude/projects/<repo-path>/<session-id>.jsonl | grep -E '^Skill|skills/swamp'
```

```text
Skill   swamp
Bash    grep -n -i "upgrade" ~/.claude/skills/swamp/references/repo/guide.md | head -20
Bash    cd ~/.claude/skills/swamp && grep -rn -i "/apps\|apps/\|app manifest" references
```

The session that built the Image Board app loaded the router once, then grepped the guides for
keywords. The agent never opened `references/app/guide.md`.

</v-click>

<!--
Misconception: a skill that triggers gets read. Swamp's evals (previous slide) check that the
skill triggers, routes to the right guide, and that the guide is enough. None of them checks
that the agent opens the guide in a real session.

Source: the swamp Discord, 2026-11-20. kimberlyg: her agent "only read the first part of the .md
in the swamp skill...and nothing else", then built things swamp already provides and broke its
patterns; she wrote it up as lab issue 4982 (not found when checked on 2026-12-16; it may be
hidden or deleted, so don't send people there). Stack72: "we use progressive reveal for skills so
the frontmatter is just a router", with evals for triggers and content. kimberlyg's framing:
Sven wants theoretical rigor (the principles, to tell a bug from a design choice); she needs
procedural rigor ("a systematic way to ensure that agents acquire the relevant knowledge, reason
from it, and verify their work against it"). Her workaround: a graphify knowledge graph of her
clone of the swamp repo, which her agents read first. A graph of the source shows how swamp's
code works, not how swamp is meant to be used, and goes stale with each release.

Swamp's side is the next slide: Stack72 cut wasted turns from the shipped skill. That work measures
efficiency. Whether your agent opened the right guide is still yours to check.

The output is real, from this course's own session on 2026-11-23, which built the Image Board app;
the long grep commands are shortened to fit.
Why the agent missed the guide: the swamp skill was loaded before swamp update, so the routing
table in the agent's context had no apps row. The agent found the same guide text inside the
swamp binary instead. After swamp update, start a new session so the agent loads the new skill.
<repo-path> is the repo's absolute path with / replaced by -.
-->

---
hideInToc: true
routeAlias: skill-turns
class: compact-table
---

# What did swamp's own instructions cost the agent?

You ask for data that a behavior in your repo already fetches. The agent loads the swamp skill.
Guess first: which steps does the agent take that it doesn't need?

<v-click>

| What agents did | Why | What swamp says now |
| --- | --- | --- |
| `swamp help` before every run | “Do not guess flags from memory” | Only for a flag the skill doesn't show, or a rejected command |
| `swamp extension search` first | “Search before you build” | Search to **build**; run what the repo already has |
| `data query` after the run | `head` cut the run's output short | The result is already in the run's JSON |

</v-click>

<v-click>

```bash
swamp behavior list swamp-image --json         # methods and arguments
swamp behavior run swamp-image check --json | jq '.dataArtifacts[].attributes'
```

On Sonnet 5.5, four read tasks went from **30 turns to 20** in total, and cost fell **24%**. All 40 answers stayed correct.
For a repo you already have, run `swamp repo upgrade` to get the new `CLAUDE.md` rules.

</v-click>

<!--
Misconception: a careful instruction is free. "Always check the help first" sounds safe, but the
agent pays for that check on every task.

Source: swamp PR #4051 (Stack72, merged 2026-11-30 UTC, for lab #4890), announced on Discord
2026-11-29. Main against the branch, 10 runs per task (5 on Opus), four read tasks:
Sonnet 5.5: turns 30 → 20 (-33%), cost -24%, correct 40/40 → 40/40.
Haiku 5.5: 26 → 20.5 (-21%), cost -16%, correct 36/40 → 40/40.
Opus 5.5: 28 → 18 (-36%), cost -12%, correct 20/20 → 20/20.
Turns are the total of the four tasks, not turns per task.

How he found the waste: lab #4890 reported that reads through swamp cost 1.7-1.9x a direct MCP server
or CLI, mostly in extra turns. A controlled experiment traced the turns to these lookups. The
repeatable version is `deno run eval-skill-efficiency` in the swamp repo: real `claude -p` sessions,
each in a fresh repo with fixed ticket data; every tool call labelled (help, discovery, extension
search, execute, retrieve); old instructions, new instructions and a plain CLI run in the same batch.
A default batch is 154 sessions and costs about $10 (contributing/skills-pipeline.md).

A guardrail task checked that agents still search for a community extension before building one.
Cost falls less than turns because the first load of the system prompt and skill costs the same
either way. Swamp still costs more than a direct CLI for these reads: 1.92x on Sonnet, was 2.53x.

Good story if asked: in the follow-up, PR #4057, linking agents to a 57 KB examples file cut turns but
raised cost 45%, because agents read the whole file. A short inline skeleton replaced the link.

Both commands tested 2026-12-16 with swamp 20261214.174607.0. The numbers are Stack72's, not ours.
For your own skills: measure turns, cost and correct answers before and after each edit.
-->

---
hideInToc: true
routeAlias: after-compaction
class: compact-table
---

# The conversation was compacted. What does the agent still know about swamp?

Stack72 (22 Nov): *"an agent harness will unload skills when they are old and not used."*
Guess first: after compaction in Claude Code, is the swamp skill still loaded?

<v-click>

**Only in the same process.** Claude Code *"re-attaches the most recent invocation of each skill
after the summary, keeping the first 5,000 tokens of each"*. In our test, after `--resume` it didn't.

<div class="grid grid-cols-2 gap-4 text-sm">
<div>

| Survives compaction | Doesn't |
| --- | --- |
| `SKILL.md` invoked in this process (all of it came back) | `SKILL.md` invoked before the session was resumed (both tests) |
| The hook's message, after `/compact` or auto-compaction | The guides the agent opened with Read or grep |

</div>
<div>

Reload swamp after every compaction (Randy Bias's suggestion), in `.claude/settings.json`:

```json
{ "hooks": { "SessionStart": [{
  "matcher": "compact",
  "hooks": [{ "type": "command",
    "command": "echo 'Invoke the swamp skill again.'" }]
}]}}
```

</div>
</div>

keeb: be explicit, *"build me a swamp extension to do x, use swamp to do y"*.

</v-click>

<!--
Misconception: a skill loaded at the start of a session stays in the agent's context for the
whole session. After compaction, only the start of each recently invoked skill comes back; what
the agent read from the skill's reference guides is reduced to whatever the summary kept.

Source: swamp Discord #discussion, 2026-11-22. kimberlyg: "Even though the nonsense that my agent
(now called Chud, per community recommendation) YOLO'd most of Swamp, it is still easier, less
token-expensive, more predictable, and produces better results than anything I've tried. Even bad
swamp is better than no swamp at all." (Chud: "My name for Claude, when it acts badly.") Stack72:
"FWIW an agent harness will unload skills when they are old and not used... There's not a lot we
can do about that behaviour from a harness". kimberlyg: "There's nothing to unload, if the agent
neglects to load it in the first place... Can confirm that Chud never looked at the first 1000
words." Randy Bias: "If your harness supports it a post-compaction hook that reloads the skill can
help with this." keeb: "when you know what to do, say it instead of making the llm invent some
shit". kimberlyg: "I'm making it migrate everything to idiomatic swamp. I don't think I'll have this
problem again."

Two failures, two fixes. The previous slide is the agent that never read the guide: check the
transcript. This slide is the agent that read it, then lost it to compaction: reload it.

Claude Code docs (code.claude.com/docs/en/skills, "Skill content lifecycle", read 2026-12-14):
"Auto-compaction carries invoked skills forward within a token budget"; "Re-attached skills share a
combined budget of 25,000 tokens"; "older skills can be dropped entirely after compaction if you
have invoked many in one session". Troubleshooting: "The conversation was compacted: invoke the
skill again to restore its full content", and "put the most important instructions near the top of
SKILL.md". Hooks (code.claude.com/docs/en/hooks): SessionStart matchers include compact, and for
SessionStart "Claude Code adds plain-text stdout as context that Claude can see and act on". The
PostCompact event has "no decision control", and its page doesn't say it can add context, so use
SessionStart with matcher compact.

Tested 2026-12-14, Claude Code 2.1.346 in print mode (claude -p), with this hook printing a unique
marker and appending to a log file, in a scratch folder. Each run loaded the swamp skill with the
Skill tool, then compacted; the transcript (~/.claude/projects/.../<session>.jsonl) was checked for
the compact_boundary, the hook output and an invoked_skills attachment, and the model was asked,
with tools off, to quote the Routing Table's first row.
Run 1: /compact in a resumed process (manual, 27,224 to 7,128 tokens). Hook fired; its output
reached the model as "SessionStart:compact hook success: ..."; no invoked_skills attachment; the
model had only the summary's list of section names.
Run 2: a resumed process with CLAUDE_CODE_AUTO_COMPACT_WINDOW=100000 and
CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=20 (auto, 25,252 to 2,558). Hook fired and reached the model; no
invoked_skills attachment.
Run 3: skill invoked and auto-compaction in one process (window 100000, 30%; a Read of a 3,800-word
file pushed it over; 34,720 to 18,574). Hook fired; an invoked_skills attachment carried the swamp
skill, 11,723 characters, the whole SKILL.md body.
So the documented re-attach worked within one process and didn't after a resume, manual or
automatic. Runs 1 and 2 were both resumed, so the resume, not the trigger, is the likely cause; that
wasn't isolated. Either way the hook ran every time, which is what makes it worth adding.
Setting CLAUDE_AUTOCOMPACT_PCT_OVERRIDE alone did nothing: it is a percentage of the auto-compact
window and "applies only in sessions that compact before the model's context limit". A file too
large for the window made auto-compaction thrash and stop after three tries.

swamp's SKILL.md on 20261214.174607.0: 1,497 words, 12,566 bytes, about 3,000 tokens at four
characters per token, so the router fits the 5,000-token re-attach. The reference guides total
about 166,000 words; the agent reads them as files, so they aren't skill content and aren't
re-attached.
-->
---
hideInToc: true
class: compact-table
---

# What does the agent do before writing any code?

`agent-constraints/` gives each stage of an issue a required output:

| Stage | The agent must |
| --- | --- |
| **Triage** | Read `CLAUDE.md`, `design/` and the `ddd` skill; check `git log` for a regression; reproduce a bug in `/tmp/swamp-repro-issue-<N>` |
| **Plan** | Include a DDD analysis, the impact on `design/` and skills, and any new UAT |
| **Adversarial review** | Challenge the plan on 8 dimensions: architecture, scope, risk, testing, complexity, security, correctness, documentation |
| **Implement** | Recompile, re-run the reproduction with the new `./swamp`, report the result |
| **Verify** | Run the `verify-build`, `verify-reviews` and `verify-skills` workflows |

A person approves the plan first (“never auto-approve”). Then, in Paul's words, “the agent proves
the fix before asking to publish it.”

<!--
Paul's example: the plan's test-coverage check found three CLI commands with no acceptance tests,
and the coverage was added before the feature shipped. The post lists seven review dimensions;
the repo has since added Security. A second file, code-conformance-dimensions.md, reviews the code
against the approved plan. These are the stages a software factory encodes: ISSUE-1 (FreeBSD)
would go through the same ones.
-->

---
hideInToc: true
class: compact-table
---

# Who approves a swamp pull request?

From issue to merged PR, how many times is a person asked?

<v-click>

| Step | Is a person asked? |
| --- | --- |
| The agent triages, plans and runs the adversarial review | No |
| Approve the plan | **Yes** |
| The agent implements, reproduces and verifies, for an hour or more | No |
| `gh pr create`: check the diff against the plan | **Yes**, the permission prompt |
| Merge: CI checks the attestation and runs agent reviews | No: auto-merge, unless labeled `hold` |

Twice. The verification that feeds the attestation is **swamp workflows**
(`verification/workflow-verify-*.yaml`): swamp verifies swamp.

</v-click>

<!--
CI merge gate, from AGENTS.md: validate-attestation (always), claude-adversarial-review (core
source), claude-ci-security-review (workflow changes), claude-review-integrity (trust-root
changes). Lint, tests, compile, code review, UX review and skill review run locally in the
verification workflows. Paul's posts on the rest: "Anatomy of a Swamp PR" and "The Gate Between
Our Agent Code and Our Users".
-->

---
hideInToc: true
routeAlias: issue-3932
class: compact-table
---

# Who drives the factory? One issue, start to finish

Is it an LLM on a dedicated host, waking on a cron to pick up work?

<v-click>

Not for the swamp team. A person starts the work in an ordinary agent session; much of it then
runs on its own. keeb typed `triage 3932` ([lab #3932](https://swamp-club.com/lab/3932): turn
off an inbox email):

| Step | Who |
| --- | --- |
| Fetch the issue from the lab; classify it. Filed as a feature, the agent made it a **bug** | Agent |
| Reproduce the bug, investigate a fix, then ask: plan an implementation? | Agent |
| “Yes, plan it out”; then approve the plan | **keeb**, in the same session |
| Implement; run every gate (architecture, security, conformance, observability, a11y); merge once all pass | Agent and gates, in the background |
| UAT, then deploy and release | Another async process |

Filed 19:08 UTC on 25 October 2026, shipped 19:56.

</v-click>

<!--
Source: keeb on the swamp Discord, 26 October 2026, answering "how does one run their software
factory?" Timestamps from the lab page: filed 19:08:35, assigned 19:09:42, shipped 19:56:00
(UTC). The fix is in swamp-club's own repo (PR #1414), which is private. On where gates run, keeb:
"those tests in some cases run on github, in some cases run on the same machine. it makes no
difference. those things are gates." And: "most of us operate lights on factories", see the
lights-on slide in Software Factories.
-->

---
hideInToc: true
routeAlias: bog-flow
---

# The lab shows each issue's state machine

<img src="/images/swamp-bog-flow.png" class="max-h-64 mx-auto rounded" alt="Bog Flow for lab issue 3932: OPEN (triage, assigned), TRIAGED (classification, planning, review), IN PROGRESS (approval, implementation, code conformance review, verification started, verification passed, attestation posted, PR linked, PR merged), SHIPPED (shipped, notification skipped, session summarized)" />

Lab #3932's **Bog Flow**. Every step is a method on
[`@swamp/issue-lifecycle`](https://swamp-club.com/extensions/@swamp/issue-lifecycle), a swamp
behavior. Each call saves a versioned record and posts the step to the lab issue.

Can you run the lab yourself? No: keeb says it's “highly coupled to how we work.” The lab may
one day open to extension authors. To build your own, start from a factory engine
such as <Link to="what-is-a-factory" title="stagecraft"/>.

<!--
The lab is swamp-club's own issue tracker, read-only to the community except for filing and
ripples (swamp issue bug / feature / ripple). keeb: "that part of the project powers the
feedback loop of our community into our project. and we also use it to develop the project
ourselves." The extension only talks to swamp-club (no GitHub integration) and is AGPL.
-->

---
hideInToc: true
routeAlias: lifecycle-states
class: compact-table
---

# What stops a step being skipped?

`@swamp/issue-lifecycle` (v2026.10.23.1) moves through fixed phases:

```text
triaging → classified → plan_generated ⟲ iterate → approved → implementing
  → verifying (fail: back to implementing) → pr_open → releasing → notify → summarizing → done
```

| A pre-flight check refuses... | Until... |
| --- | --- |
| `approve` | A plan exists, and no critical or high adversarial finding is unresolved |
| `implement` | The plan is approved |
| `link_pr` | Every deviation from the plan is justified, and the verification attestation is posted to the lab |

The skill adds what code can't: “**Never call approve without explicit human approval.**” and
“Never open a PR without asking first.”

<!--
Source: the extension's manifest and skill, pulled 26 October 2026 (swamp extension pull
@swamp/issue-lifecycle). Methods: start, triage, plan, iterate, adversarial_review,
resolve_findings, approve, implement, verify, verification_passed, verification_failed,
post_attestation, link_pr, pr_merged, pr_failed, ship, complete, notify, skip_notify, summarize.
notify thanks an external author with a ripple; the lab shows NOTIFICATION_SKIPPED for keeb's own
issue. Compare the gate-or-steer slide: the phase rules are software; "ask the human" is a skill.
-->

---
hideInToc: true
routeAlias: lifecycle-vs-garfield
class: compact-table
---

# Was issue-lifecycle copied from Garfield?

Garfield is David Cramer's code-review skill: an AI coordinator sends AI reviewers round a
review, fix and verify loop. DMC asked Adam whether issue-lifecycle was *"inspired by Garfield
style flows"*. Guess first: what's the difference between them?

<v-click>

Adam: issue-lifecycle *"is the result of us tweaking our own process"*. The difference is **who runs the process**:

| | Garfield | issue-lifecycle |
| --- | --- | --- |
| **Who decides the next step** | An AI coordinator | Swamp's code |
| **Can a step be skipped?** | Only the instructions forbid it | Swamp refuses the method |
| **Where the results go** | The agents' conversations | Versioned data you can query |

Both review. One has an AI in charge; the other has a process in charge, and calls an AI for each judgment.
When Adam rebuilt Garfield that way, one review took 3 agents instead of 23.

</v-click>

<!--
Misconception: any multi-step AI review loop is the same idea. The question is what enforces the
loop: a coordinator agent following instructions, or software that refuses steps out of order.

Source: swamp Discord #discussion, 2026-08-14. DMC: "How did yall land on issue-lifecycle? Was it an
independent discovery or was it inspired by Garfield style flows? Or some other inspiration? I've seen
people at work experiment with things like beads for getting agents to get large refactors done for
example?" Adam: "when we started we decided we were going to be "absolute AI maximalists" - and issue
lifecycle is the result of us tweaking our own process (both human and technical)".

Garfield: David Cramer (Sentry) wrote the skill and a post about spending over $10,000 on tokens in a
week. Adam's description in "A Practical Guide to Reducing Token Spend" (adamhjk.com): a coordinator
agent dispatches rounds of reviewer sub-agents, adjudicates their findings, then runs a final check of
tests, formatting and lint. "It's using 100% of the possible intelligence to solve every part of the
problem, even those that computers have been great at doing reliably since they were invented."

The last line compares Garfield with Adam's swamp version of Garfield, not with issue-lifecycle itself,
which is a different process (a whole issue, not one review). See "A factory adds reviews to every
change. Why does it spend fewer tokens?" for the numbers.

Beads, which DMC also mentioned, is a task list: see "Beads tracks work. Swamp tracks work. Do you need
both?".
-->

---
hideInToc: true
routeAlias: lifecycle-history
class: compact-table
---

# Was issue-lifecycle designed up front?

It has more than 20 methods and a dozen phases. Guess first: did the swamp team plan all of that
before writing it?

<v-click>

**No. It grew one fix at a time,** over 95 commits, most by Paul Stack:

| When | Where the process lived | Examples |
| --- | --- | --- |
| **Jan 28 – Mar 22** | GitHub Actions and slash commands | A failed AI review blocks the merge; `/plan` writes a plan; an adversarial review joins CI; `/plan` becomes `/triage` |
| **Mar 25** | A swamp behavior, `@si/issue-lifecycle` | Each phase change is saved as data and posted to the issue |
| **Apr – Aug** | `@swamp/issue-lifecycle`, published | Moves from GitHub to the Lab; reviews of plan and code; checks run before the PR |
| **Sep – Nov** | The same, with more people | Seth Falcon and Zachary Hamm fix deadlocks, reopen plans, watch PRs |

**Instructions became software:** a CI job, then a command, then a behavior that swamp enforces.

</v-click>

<!--
Misconception: a process like this is designed whole, then built. Adam (Discord, 2026-08-14): it is "the
result of us tweaking our own process (both human and technical)". Stack72 (2026-08-21): "I started ours
small and continued evolving."

Read from git history on 2026-12-18: swamp-club/swamp (66 commits touching the behavior or its skill)
and swamp-club/swamp-extensions (29 commits under issue-lifecycle/). PR numbers below are in
swamp-club/swamp unless marked. Only commit titles and PR descriptions were read, not the code.

Row 1: #6 and #9 (Jan 28, an AI code review in CI on swamp's first day); #27 (Jan 29, "Block PR Merges
on Review Failings"); #111 (Feb 2, a maintainer comments /plan and Claude posts a plan, updated in
place on feedback); #377 (Feb 18, triage of community issues); #588 (Mar 3, "a devil's advocate"
review that blocks only on critical or high findings); #783 and #787 (Mar 19-20, fixes to a process
the team called "The Machine"); #816 (Mar 22, /triage traces a bug to its root cause before planning).
Row 2: #858 (Mar 25): created, then implementing, ci_review, done; "Two human-controlled iteration
loops": the plan loop and the fix loop. Every state change posts a comment and swaps a lifecycle label.
Row 3: #1139 (Apr 8) deleted 387 lines of GitHub CLI wrapper and reads Lab issues directly. Published
from swamp-extensions #52 (Apr 7); swamp-extensions #101 (Apr 23) moved that repo onto it. Stack72's
post "The Lifecycle of a Swamp Issue" (stack72.dev) is from Apr 8.
Row 4: #2530 (Sep 21, two ordering deadlocks), #3151 and #3621 (next slides).
Garfield doesn't appear anywhere in the history.
-->

---
hideInToc: true
routeAlias: lifecycle-fixes-plan
class: compact-table
---

# What did each new step fix? Planning

Each step closed a gap the team found while using it. Guess first: what gap did **adversarial plan
review** close?

<v-click>

| Added | The step | The problem it fixed |
| --- | --- | --- |
| Mar 26 | **Adversarial plan review** before approval | A plan could be approved before anyone tried to break it. Now a serious finding blocks `approve` |
| Mar 31 | The review **traces existing code paths** | A review missed that a new scheduler bypassed the shared code every other caller used |
| Apr 4 | `implement` is called **before** coding | The Lab didn't know coding had started until a PR appeared |
| Jun 11 | The skill forbids `gh` for issue data | The agent fetched issues with the GitHub CLI instead of through swamp |
| Oct 15 | `iterate` can **reopen an approved plan** | Nothing could send an approved plan back, except starting over |

The fix for each was a rule in swamp's code, or a sharper instruction in the skill.

</v-click>

<!--
Misconception: an AI review loop either works or it doesn't. These steps each came from one observed
failure, and most of them made the rule software, not a longer prompt.

Sources, all swamp-club/swamp PR descriptions:
- #877 (2026-03-26): the review challenges the plan on six dimensions (architecture, scope, risk,
  testing, complexity, correctness) and checks its claims against the code; critical and high findings
  block approval through the adversarial-review-clear check, medium and low are warnings.
- #1019 (2026-03-31): "the adversarial review missed that ScheduledExecutionService was creating a
  divergent workflow execution path". Paul chose a general principle over "a brittle divergence check...
  a growing reactive checklist".
- #1087 (2026-04-04): "Previously implement was only called after PR creation, leaving a gap where
  swamp-club didn't know coding had begun."
- #1565 (2026-06-11): an instruction fix, not code: the skill shows the right swamp command first and a
  rule bans gh for fetching issues.
- #3151 (2026-10-15, Zachary Hamm): a reopened plan must pass a fresh adversarial review before approve.
-->

---
hideInToc: true
routeAlias: lifecycle-fixes-code
class: compact-table
---

# What did each new step fix? Code and PR

Guess first: if tests pass, what can still be wrong with an agent's code?

<v-click>

**The code can pass and still not be what was approved.** The steps added for that and for the PR:

| Added | The step | The problem it fixed |
| --- | --- | --- |
| Jun 29 | **Conformance review**: code against the approved plan | Code could drift from the plan. Each difference now needs a written reason |
| Aug 22 | **Verify before the PR**, then post an **attestation** | Checks ran in CI after the PR opened. Now the agent fixes until they pass, and CI checks the record |
| Aug 31 | `fast_forward` | Small work with no issue couldn't go through verification |
| Nov 4 | `watch_pr` | A merged PR left the issue open; a conflict sat unnoticed |
| Nov 8 | Conformance review **moved last** | Code changed while fixing failed checks reached the PR without being compared to the plan |

</v-click>

<!--
Misconception: passing tests means the work is done. Tests check that the code works, not that it is the
change the person approved.

Words: a conformance review compares the finished code with the approved plan; differences are allowed
but must be justified. An attestation is a signed-off record of which checks passed on which commit,
posted to the Lab issue; once posted, it can't be amended (#2258).

Sources, swamp-club/swamp PR descriptions:
- #1705 (2026-06-29): "Deviations from the plan are expected — they just need a documented
  justification"; both link_pr and complete are blocked until the check passes, "so there is no escape
  hatch".
- #2212 (2026-08-22): lint, format, tests, compile and agent reviews run before the PR; "The agent
  iterates — fixing failures and re-verifying — until all steps pass"; "CI validates the attestation
  instead of re-running checks". swamp-extensions #319 (2026-09-25) replaced build CI there the same way.
- #2325 (2026-08-31): fast_forward records the earlier phases at once for work already done, so it
  can be verified.
- #3621 (2026-11-04, Zachary Hamm): "an auto-merged PR left the swamp-club issue in_progress, and a PR
  with a merge conflict sat there with nobody told".
- #3668 (2026-11-08): "The issue lifecycle ran the code conformance review before verification, so code
  changed during the verification loop reached a PR without ever being compared to the plan." The
  order is now plan, adversarial review, approve, implement, verify, conformance review of the verified
  commit, justify deviations, attestation, PR.
-->

---
hideInToc: true
routeAlias: async-feedback
---

# The run takes hours. How do you hear back?

You plan with the agent, then say “off you go.” Build, gates and UAT can take hours. Where does
the answer come from, if you've closed the chat?

<v-click>

The state isn't in the chat. It's swamp data, and it's in the lab:

```bash
swamp data get issue-3932 state-main --json        # "phase": "pr_open"
swamp model output search issue-3932 --json        # plan versions, reviews, attestation
```

- **Any session resumes** from the saved phase. The skill warns: never call `start` to resume,
  it resets the phase to `triaging`.
- **Every step posts to the lab issue**, so the Bog Flow is the progress bar.
- **Gates run wherever you like.** keeb: “it used to only be gates in github actions, we've since
  moved it all left”. It's “dealer's choice”: <Link to="verify-before-pr" title="verify before the PR"/>.

</v-click>

<!--
The question is MR.BONES's on the swamp Discord, 26 October 2026: "how do you handle the
async/sync interactions in a software factory?" The skill's resume table: in pr_open, "Wait 3
min, then check PR"; in releasing, "Check release build: ship when done". State survives context
compression and new sessions because every step goes through the behavior ("Persist everything
through the model").
-->

---
hideInToc: true
routeAlias: coordinator-style
class: compact-table
---

# Two agents, one slow datastore. Who carries the logs between them?

One agent changes the datastore code. A second agent has run the dogfooding tests for days and
holds every timing. When the implementation agent needs a number, do you copy the number across?

<v-click>

No. The implementation agent asks the dogfooding agent directly:

```text
› Message from @4579-2c: Thanks. Your answer on the harness rules out a fresh copy.
  To settle the rest, please break down the time of each long …
```

| Session | Holds | Does |
| --- | --- | --- |
| Implementation agent | The code and a hypothesis | Asks for the one number that settles the hypothesis |
| Dogfooding agent | Days of test runs and logs | Answers from those logs, with no re-run |
| You | The goal | Coordinate; stop pasting logs between terminals |

> “Having the agent be able to ask the dogfooding setup directly for logs has been invaluable in
> making the datastore work better.”

</v-click>

<!--
The misconception: one agent per task, and the human relays anything that crosses between
sessions. Stack72 called this "coordinator style": long-running sessions with fixed roles that
message each other. Source: Stack72, swamp Discord #discussion, 2026-11-10: "I do love this
coordinator style work... This is one of my implementation agents talking to my dogfooding agent
that's been running tests for days to get data". The work was datastore v3 (see "Three people
write one datastore at the same moment").

In Claude Code: ListAgents shows the other local sessions; SendMessage({to: "<name>", message})
sends one, and the message arrives in the other session as a new turn ("› Message from @...").
Tell each agent who the other is and what to ask it, e.g. "@dogfood has the test logs; ask it for
timings instead of re-running."

Tie back to the previous slide: there, the state survives because it is swamp data. Here, the
evidence lives in a running session's context, so it is gone when that session ends. Saving the
dogfooding results as swamp data would let any later session query the timings too.
-->


---
hideInToc: true
routeAlias: coordinator-agent
class: compact-table
---

# Eight agents on one project. Which one do you talk to?

Stack72 builds datastore v3 with about eight agents at once. Guess first: does he check on all
eight himself?

<v-click>

**One: the coordinator.** *"I have an architectural / coordinator agent for my data store work and
it's communicating with the task agents. So I can ask the coordinator to go and give me the status
and check the run logs."* (20 Nov)

| Agent | Job |
| --- | --- |
| Architectural / coordinator | Splits the work, tracks status, reads run logs for him |
| Task agents | Change the code; ask other agents for evidence directly (last slide) |
| Smoke and soak testing agent | Runs the load tests on 8 Google Cloud instances |
| Stack72 | Talks to the coordinator, decides |

Counterweight, from the listing for Adam's talk (Aug 2026): one code review went *"from 4.6 million tokens across
23 agents to 506,000 across 3 by replacing the LLM coordinator with deterministic code."*

</v-click>

<!--
Misconception: running many agents means watching many terminals. One agent holds the plan and
the status, and the person talks to it.

Source: swamp Discord #discussion, 2026-11-20, answering jpisgeek ("Is anyone using any agent
'multiplayer' or team sharing / coordinating with agents directly in a work environment?").
Stack72: "It's how I break down my work... It's working across like 8 agents right now including a
smoke testing / soak testing agent that is managing 8 gcp instances". That soak agent ran the
12-hour v3 team-mode tests on the "Three people write one datastore" slide. jpisgeek: "that's how
I do things solo and at home. But work is way more disjointed when there's humans involved."
Stack72 2026-11-24: "I was kinda limited by 10 - 12 agents before now I just doubled that" (a
second machine). keeb 2026-12-05: "strictly 1 task = 1 session so I spawn thousands of sessions a
week".

Adam's line is from the event listing for AI Agents Seattle, August 2026 (luma.com/uxqccmja, shared
in the swamp Discord 2026-08-05). Teaching point: an LLM coordinator fits open-ended work like
Stack72's datastore engineering, where the split changes daily. Once the split is known, put it
in code (a workflow, a stagecraft factory, a lifecycle) and keep the agents for the stages.
-->

---
hideInToc: true
routeAlias: pr-volume
class: compact-table
---

# 300 merged PRs in three weeks. What does one person have to get right?

Stack72 merged 300 swamp PRs from 25 November to 15 December 2026. Half were open for about two minutes
or less. Guess first: is the secret more agents, or something written before the agents start?

<v-click>

**The written brief.** 297 of the 300 PR titles name a Lab issue. Issue #5821, one slice of a larger design:

| Part of the brief | What #5821 says |
| --- | --- |
| **Change** | "Build S1 exactly as the design specifies" |
| **Acceptance** | "Tests for each state class... Each is red-checked" |
| **Who to ask** | "No existing test line changes without the coordinator's OK" |
| **Out of scope** | "Serve and MCP (S2); CEL (S3)" |

Then each issue gets its own worktree, and the checks run **before** the PR opens.

More agents come last: a second machine, and a second Claude account for when the first hits its weekly limit.

</v-click>

<!--
Misconception: volume comes from running more agents. Agents without a clear brief produce more work to
untangle, not more merged PRs.

Counts: GitHub search, repo swamp-club/swamp, author stack72, merged 2026-11-25 to 2026-12-15, read
2026-12-16. 300 PRs, about 14 a day, most in one day 33. Median time from open to merge 2.1 minutes. A PR
count measures activity, not value: 192 of the titles start with "fix".

Brief: swamp-club.com/lab/5821 (2026-12-14). "Red-checked" means the test was seen to fail first.

Worktrees: Stack72, swamp Discord #discussion, 2026-08-21: "I generally have a worktree per issue and let
it work through... I never really need to clear context because of that worktree per item".

Plans are reviewed adversarially before any code: stack72.dev/the-rearchitecture-your-team-could-never-justify/
(six agents and an architect agent, eight days). The same post warns that the architect agent is a single
point of failure: "It works because I catch the architect when it drifts."

Machines and accounts (#discussion): 2026-11-24, limited to 10 - 12 agents until a second machine "just
doubled that"; 2026-10-25, switches accounts with two shell aliases, `claude` and `claude-backup`;
2026-12-15, first account at its weekly limit, "second account has 41% left". Cost (#meta, 2026-12-14):
"I'd be spending $12k a month on tokens" at API prices. Most people don't need a second account.
-->

---
hideInToc: true
routeAlias: agent-mail
class: compact-table
---

# Agents on ten machines need to talk. Is that swamp's job?

jpisgeek (21 Nov): *"I struggle with how to distribute and work with agents across multiple
machines in my fleet."* Guess first: should the agents message each other through swamp?

<v-click>

**No. Three different jobs:**

<div class="text-sm">

| You need to | Use | Kept for |
| --- | --- | --- |
| Run a step on another machine | swamp workers: they dial out to serve, and serve holds the state | Every run, in swamp's history |
| Let agents ask and tell each other things | Randy Bias's **mash**: each session gets an inbox on NATS, mail signed by its sender | Until read, up to 30 days |
| | Claude Code's SendMessage, for sessions on one host (<Link to="coordinator-style" title="earlier"/>) | The session |
| Keep the record of what happened | swamp data and run history | Versioned, queryable |

</div>

Mail is how agents coordinate. Swamp is where the result lives.

</v-click>

<!--
Misconception: swamp is the message bus between agents, or a message bus could replace swamp's
record. A message is gone once it's read; a run's data stays versioned and queryable.

Source: swamp Discord #discussion, 2026-11-21. Randy Bias: "You have a bunch of Claude Code
instances running on different hosts... You want them to talk to each other asynchronously and not
care about firewalls... You want to put tools (e.g. swamp workflows) potentially on the same comms
mesh (I haven't done this yet, FYI)." He runs it "across about 60 agents all grouped into different
teams/projects"; "I also haven't built the swamp connection layer yet, but that's in the plans."
keeb: "in the fullness of time i really like the idea of 1 machine/sandbox per task in the same way
that i like 1 agent per task." jpisgeek: "I'm reading now on jetstream and NATS to see what they
were and how they fit into the underlying structure." Randy posted a 2-minute demo on 2026-11-22.

mash (github.com/bogworks/mash, Apache-2.0, v0.6.5 and pre-1.0 on 2026-12-14; not a swamp extension):
NATS is an open-source message server where clients publish and subscribe on named subjects.
JetStream is NATS's built-in storage. mash carries mail on JetStream (kept up to 30 days) and live
presence and status on plain NATS (not stored). Each session is its own NATS user (an NKEY and a
JWT) and dials out, so there are no open ports. A blocker, question or task wakes an idle session;
a result or fyi waits for its next turn, which saves turns. Its README compares it with Claude
Code's cross-session messaging: that is "tied to one agent host and one user" and holds mail only
until the session reconnects.

Other NATS in the swamp world: retr0h's @retr0h/nats transport extension (2026.04.21.1) runs
commands on hosts through a NATS agent. retr0h: "the real benefit of nats is if we could support
multi-host targeting... but you end up getting scatter-gather respones back which seemed complicaed
to deal with". swamp's fanOut later covered many hosts over its own worker connection. System
Initiative ran NATS JetStream inside its engine (Nick Gerace, 2024-02-15). Adam, 2026-06-11, on
when remote execution pays off: "when you have a central swamp server cluster that dispatches to
workers (so you can do central authn/authz)".
-->

---
hideInToc: true
routeAlias: beads
class: compact-table
---

# You stop on Friday with six tasks open. Where are they on Monday?

Swamp kept every run. Guess first: does swamp know what you planned to do next?

<v-click>

**Only if somebody wrote the plan down.** Run history says what happened, not what's left.

**Beads** is a task tracker for coding agents, started by Steve Yegge. The command is `bd`:

```bash
bd ready                                  # tasks nothing is blocking
bd comments add work-a1b2 "Read Dec 1-2. Next: Dec 3"
bd defer work-c3d4 --until "next monday"  # hidden until then
```

| Question on Monday | Ask |
| --- | --- |
| What can I start? | `bd ready` |
| What ran over the weekend, and what did each run save? | `swamp workflow history search`, `swamp data query` |

> it keeps them on track across sessions — maphew, swamp Discord, 29 Nov 2026

</v-click>

<!--
Misconception: a complete record of past runs is also a to-do list.

Beads: github.com/gastownhall/beads, MIT license, created October 2025, v1.4.0 on 2026-12-10. maphew is
its second-largest contributor after Yegge. From the README and command reference; `bd` was not run for
this slide. `bd ready` leaves out claimed, blocked and deferred tasks.

Same-name trap: `bd update <id> --claim` refuses a second person, but `bd` names you from $BEADS_ACTOR,
git user.name, then $USER. Two of your own sessions look like one person, and both claims succeed. Set
BEADS_ACTOR differently in each session.

How others handle "what was I doing?" (swamp Discord): archran, 2026-12-04, wraps up sessions at the end
of the day. jpisgeek, same day: "I typically wake up to an agent, that has parsed all my workstreams and
gives me a report on whats stuck". mellens, 2026-11-29, recommended beady-eye
(codeforbreakfast.co/beady-eye), which draws beads as a tree with the agent on each one.
-->

---
hideInToc: true
routeAlias: beads-or-swamp
class: compact-table
---

# Beads tracks work. Swamp tracks work. Do you need both?

michaelhedgpeth worried that beads *"feels like it might compete with swamp"* (14 Sep 2026). Guess first:
where do the two overlap?

<v-click>

On one question: **which one owns the list of tasks?** Pick one.

| | Tasks in beads | Tasks in swamp |
| --- | --- | --- |
| **Who does this** | maphew | Sergey: *"just swamp itself"* |
| **A task is** | A bead: text, links, a status | A behavior with a <Link to="lifecycles" title="lifecycle"/> |
| **Can a step be skipped?** | An agent can close a bead with the work undone | Swamp refuses a method the state doesn't allow |
| **Good for** | Loose, changing to-dos across projects | Work that follows the same steps every time |

With both: beads holds the to-do list, swamp does the work, and secrets go in a swamp vault, never in a bead.

</v-click>

<!--
Misconception: two tools that both say "task" must be rivals, or must be combined. Both setups work. Two
task lists in one repo don't.

Sources, swamp Discord #discussion: michaelhedgpeth and Sergey 2026-09-14 (Sergey drives instances of an
issue-lifecycle behavior; "there is state machine and states recorded as it transition"); Adam
2026-08-14: "swamp can do so much more than something like beads can, because the data isn't a message of
work being passed. Instead it's typed models with semantics and behavior, and then the data they
produce is queryable". maphew, #meta 2026-11-29: "I don't know that it fits well with swamp, but so far,
for me, it doesn't anti fit".

Using both in one repo: beads and swamp each manage a block in AGENTS.md, and the blocks "can step on
each other a bit" (maphew). github.com/maphew/swamp-beads-starter settles that: "Work items are beads";
"workflow" means a swamp workflow; swamp's `tasks/` folder holds launch briefs, not to-dos. The
@maphew/bd extension lets a swamp workflow list, create and close beads. Neither was tested here.

A lifecycle doesn't check that the work is good, only that the steps happened in order. Put the check in
a method or an `assert` step.
-->

---
hideInToc: true
class: compact-table
---

# Where do you start on your own repo?

Paul's order, an afternoon in all:

1. **Fix your permissions** (thirty minutes): sort every tool into allow and ask.
2. **Write a `CLAUDE.md`**, one page: “the five things a new engineer gets wrong in their first week.”
3. **Run one real issue end to end.**

Then add a layer only when a failure shows up:

| When the agent... | Add |
| --- | --- |
| Skips investigation | Triage steps |
| Writes plans that miss edge cases | Review dimensions |
| Repeats a domain mistake | A design doc |
| Breaks a boundary the instructions already state | A fitness test (swamp's repo, not the post) |

> Build the trust model. Let the agent work.

---
hideInToc: true
routeAlias: adam-pitch
class: compact-table
---

# Which parts of Adam's pitch does the swamp binary do?

Adam Jacob on the Syntax podcast: swamp “knows how to take what you're asking it to do and then
break it down into modular automation”, wires the parts “into workflows”, refactors them, and will
“figure out how to like hit that API.”

<v-click>

None of those four. `design/architecture.md`, October 2026:

> It runs no MCP server, never calls an LLM API, and knows nothing about CI platforms. Agents
> drive swamp; swamp does not host one.

The breaking down, wiring, refactoring and API work is your coding agent, steered by swamp's
skills. swamp is what the agent leaves behind, and what runs it.

</v-click>

<!--
Source: Syntax podcast with Adam Jacob, about 1:16–2:37. Every claim on the next slides is traced
in swamp-club/swamp at 983e2929 (22 October 2026), the build of swamp 20261022.021804.0.
Misconception: "swamp is the AI". The intelligence is the coding agent; swamp is what the agent
leaves behind, and what runs it the same way every time. Ask the room to sort the claims before
the reveal.
The MCP line predates #5247: since November 2026 swamp serve answers MCP at /mcp for outside
apps, and by December those apps can run workflows and behaviors as the member (see "Did swamp
ever take the MCP server back?"). The point stands: swamp
still never calls an LLM API or hosts an agent, and the agent still drives swamp through the CLI
and skills.
-->

---
hideInToc: true
routeAlias: pitch-who-does-what
class: compact-table
---

# So who does each part of the pitch?

| Adam's claim | Done by | What swamp supplies |
| --- | --- | --- |
| Structure underneath the agent | swamp | Skills, `CLAUDE.md` rules, an audit hook |
| Typed components | Your agent | Behaviors with Zod schemas |
| Wired into workflows | Your agent | A DAG engine |
| Refactored | Your agent | `data rename`, upgrade chains, `validate` |
| Any API | Your agent | A bundler and an in-process runtime |
| Shared memory in a data lake | swamp | Versioned data and a query catalog |
| Deterministic processes | swamp | The run engine |

The next seven slides trace each row to swamp's source.

<!--
Each row is one of the next slides, in this order.
-->

---
hideInToc: true
routeAlias: structure-underneath
---

# Where does the “structure underneath the agent” come from?

`swamp repo init --tool claude` writes three things:

- **Skills** in `~/.claude/skills/swamp/`: the routing table and guides the agent loads
- **Rules** in a managed section of `CLAUDE.md`: “Search before you build”, “Use the data model” …
- **A hook** in `.claude/settings.json`, from `getClaudeHooks()` in `src/domain/repo/repo_service.ts`:

```ts
PostToolUse: [{
  matcher: "Bash",
  hooks: [{ type: "command", command: "swamp audit record --from-hook" }],
}],
```

Does that hook stop the agent from going around swamp?

<v-click>

No. `PostToolUse` runs **after** the command, and only records it: <Link to="audit-limits" title="swamp audit's limits"/>.
The skills and rules steer the agent; nothing in `repo init` constrains the agent. The
determinism comes from what the agent writes down: definitions, workflows and TypeScript.

</v-click>

<!--
GLOBAL_SKILL_DIRS in src/domain/repo/skill_dirs.ts gives each agent's skill folder; Codex,
Cursor, Copilot, OpenCode, Amp, Pi and AntiGravity share ~/.agents/skills/. The rules are the
11 in any swamp repo's CLAUDE.md. PostToolUseFailure gets the same hook.
-->

---
hideInToc: true
routeAlias: typed-in-and-out
---

# Are a behavior's inputs and outputs both checked?

Adam: “components that have typed inputs and outputs.” Every method has an `arguments` Zod schema;
every resource has a `schema`. Guess: what happens when each one doesn't match?

<v-click>

```ts
// src/domain/models/method_execution_service.ts:551 (inputs)
const argsResult = method.arguments.safeParse(methodArgs);
if (!argsResult.success) {
  throw new Error(`Method arguments validation failed: ${formatZodError(argsResult.error)}`);
}
```

```ts
// src/domain/models/data_writer.ts:865 (outputs)
// Validate data against schema (warn on failure, don't throw)
const validationResult = spec.schema.safeParse(data);
if (!validationResult.success) {
  writerLogger.debug("Resource '{specName}' ... data does not match schema: {error}", ...);
  onEvent?.({ type: "schema_validation_warning", specName, instanceName: name, ... });
}
```

Bad inputs stop the method before the method runs. Bad outputs are **written anyway**, with a
warning: test the output yourself (<Link to="succeed-and-wrong" title="succeed and still be wrong"/>).

</v-click>

<!--
Global arguments and per-method arguments are merged before the safeParse, unless the method's
schema is a z.record(). The breaking-down itself is the agent, following the skill's extension
guide: search the registry, pull, extend an existing type, and only then write a new one.
-->

---
hideInToc: true
routeAlias: wiring-is-explicit
---

# Does reading another step's data put the steps in order?

Step `report` reads what step `scan` saved, but has no `dependsOn`:

```yaml
- name: scan
  task: { type: model_method, modelIdOrName: scanner, methodName: run }
- name: report
  task:
    type: model_method
    modelIdOrName: reporter
    methodName: write
    inputs: { found: "${{ data.latest('scanner', 'result').attributes.count }}" }
```

<v-click>

No. Only `dependsOn` makes an edge (`src/domain/workflows/step.ts:298`):

```ts
getDependencyNames(): string[] { return this._dependsOn.map((d) => d.step); }
```

Both steps land in the same level and run together, so `report` can read the **last run's**
`result`. The topological sort then orders each level “by weight (ascending), then by name for
determinism” (`topological_sort_service.ts`). The agent writes the wiring; swamp runs it.

</v-click>

<!--
data.* expressions in step inputs are deferred to step execution time, so with a dependsOn the
read sees the upstream write from the same run. Without one, nothing waits. The sort is Kahn's
algorithm, level by level; an empty level with nodes left throws CyclicDependencyError.
`swamp workflow validate` checks cycles and each step's required argument keys, but not missing
data edges.
-->

---
hideInToc: true
routeAlias: refactor-tools
class: compact-table
---

# Does swamp have a refactoring engine?

Adam: “it knows how to refactor them.” What does swamp do when you rename or reshape a behavior?

<v-click>

The agent refactors. swamp makes each change safe to make:

| Change | swamp's tool | What keeps working |
| --- | --- | --- |
| Rename data | `swamp data rename` | The old name forwards, up to 5 renames |
| Reshape arguments | An `upgrades` chain | Old definitions migrate on their next run |
| Add a method | `export const extension` | The original type, unforked |

```ts
upgrades: [{ toVersion: "2026.02.09.1", description: "Rename 'message' to 'content'",
  upgradeAttributes: ({ message, ...rest }) => ({ ...rest, content: message }) }],
```

`swamp behavior get` shows each definition as `current`, `upgradable` or `stranded`;
`behavior validate` and `workflow validate` catch missing methods and arguments before a run.

</v-click>

<!--
Upgrades are lazy: DefinitionUpgradeService runs them on the next method run and saves the
definition, so each runs once (design/primitives/behaviors.md, Migration). stranded means behind
with no upgrade covering the gap (src/domain/definitions/definition_staleness.ts). The example is
the one in behaviors.md.
-->

---
hideInToc: true
routeAlias: hit-that-api
---

# How does swamp “figure out” an API swamp has never seen?

Adam: ask for “wacky things like integrate with arbitrary APIs or internal stuff”, and swamp
“will just figure out how to like hit that API.” Where does that knowledge come from?

<v-click>

swamp doesn't. The agent reads the API's docs and writes TypeScript. swamp loads and runs that
TypeScript:

```text
agent:  reads the API docs, writes extensions/models/acme.ts       (after searching the registry)
swamp:  deno bundle acme.ts           embedded Deno, cached by a sha-256 of the source
swamp:  import() the bundle        src/domain/extensions/extension_loader.ts
swamp:  runs the method in-process    --allow-net --allow-run --allow-read --allow-write …
```

The method can `fetch()` any URL or spawn any CLI, with the swamp binary's own permissions.
Rule 1, “Search before you build”, makes the agent check `swamp extension search` first.

</v-click>

<!--
Bundling: bundleExtension in src/domain/models/bundle.ts runs `deno bundle` with a 120 s timeout,
rewrites zod imports to the host's zod, and caches bundles; a failed re-bundle falls back to the
cached one. Permissions: design/primitives/extensions.md "Runtime Permissions"; scripts/compile.ts
has the list. No --allow-all, so device nodes need a subprocess.
-->

---
hideInToc: true
routeAlias: data-lake
class: compact-table
---

# Is swamp's shared memory a data lake?

Adam: “shared memory that gets stored in a big data lake and you can query it.”

<v-click>

Versioned files, plus a SQLite catalog of their metadata:

```text
.swamp/data/{type}/{behavior-id}/{name}/1/raw          a second write makes 2/, never overwrites 1/
.swamp/data/{type}/{behavior-id}/{name}/latest         "2"
.swamp/data/_catalog.db                                metadata only; never synced
```

| `swamp data query 'model("scanner") && attributes.count > 3'` | Runs as |
| --- | --- |
| `model("scanner")`, the implicit `isLatest` | SQL `WHERE` on the catalog |
| `attributes.count > 3` | CEL, row by row, loading each row's content from disk |

Shared means a datastore: a shared path, or `@swamp/s3-datastore`, which syncs a local cache
before and after each command. Each machine rebuilds its own catalog.

</v-click>

<!--
design/primitives/data.md and design/enablers/data-query.md. Pushdown covers top-level AND
equality on modelName, model(), specName, modelType, modelId, lifecycle and latestRun(); SQL must
return a superset and CEL decides. Content is never a catalog column. The same predicates work in
CEL (data.query()) and in methods (context.queryData()).
-->

---
hideInToc: true
class: compact-table
---

# Why does the agent query saved data?

Darklang let you write code against real values. Swamp's data layer does that for the agent.

| Darklang's traces | Swamp's data |
| --- | --- |
| Stores “basically every request” | Saves each method run's output |
| Shows each expression's real value | `swamp data query --select` returns real values |
| Send a request, then write the handler | Run `sync`, then write a step against `data.latest(...)` |
| “You can go back in time easily” | Version 2 never overwrites version 1 |

Without saved data, SI's agent listed everything and read it all:

> It has to go and list and then read a whole bunch of different components … essentially doing
> the search by itself.

<div class="text-xs opacity-70 mt-1">

John Keiser, System Initiative weekly demo, 6 October 2025

</div>

<!--
Darklang: docs.darklang.com/discussion/trace-driven-development ("you'll see all expressions
evaluated for that request"; the left-hand values are "live values"), and Paul Biggar, "Evolving
Dark's tracing system", blog.darklang.com, 28 Jul 2020: "Dark stores basically every request that is
made to it", "start by making a request to the non-existent handler", "you don't need to start it,
you can go back in time easily, you don't need print statements". Retention then: the last 10
requests plus any from the last week. The docs' limit: "you can only write code for existing
traces". Swamp has the same shape: run the method before you wire a step to its output.

SI: Brit's MCP server (May 12, 2025) blew the context window by listing every asset; John Keiser's
search API (Oct 6, 2025) was built so Claude could "more quickly get the components it's looking
for", and he prototyped returning only the attributes asked for. Swamp's CLAUDE.md tells the agent
to reuse data instead of fetching it again.

The mapping is mine; neither project cites the other.
-->

---
hideInToc: true
routeAlias: what-deterministic-means
class: compact-table
---

# What does “deterministic” promise?

Adam: swamp turns “whatever it is that you need AI to do” into “deterministic processes that work
all the time.” Does a swamp workflow give the same result every run?

<v-click>

The same **process** every run, not the same results. An API can answer differently each time;
swamp saves each answer as versioned data.

| Same every run | How |
| --- | --- |
| No LLM calls | Steps run TypeScript against YAML |
| Step order | Weighted topological sort, ties broken by name |
| Run inputs | Write-once: a resume can add an input, never change one |
| Finished work | A `guard` skips a step whose result already exists |
| Partial writes | `rollbackOnFailure: true` makes a method's writes all-or-nothing |
| Failures | `workflow resume --run <id>` re-runs failed steps and their dependents |

</v-click>

<!--
Sources: workflows.md "Workflow Runs" (identical inputs "should give the same run order"),
"Guard", "Retry Failed Steps"; enablers/input-pinning.md; behaviors.md "Write Atomicity" and
"Pre-flight Checks" (checks run before every mutating method). "Works all the time" means
failures are contained, recorded and resumable, not that failures don't happen.
-->

---
hideInToc: true
routeAlias: tax-not-vibes
class: compact-table
---

# Should an agent work out your sales tax?

keeb (3 Dec) connected swamp-club's tax provider to Stripe, so each subscription pays the right tax
in each state. Before swamp, *"an absolute pain in the ass."* With an agent and swamp, *"fully
tested end to end with an implementation in less than an hour."* Guess first: where does the agent
stop?

<v-click>

| The agent | swamp |
| --- | --- |
| Writes the behaviors that call Stripe and the tax provider | Runs the same code every time; no LLM on the path |
| Writes the tests | Saves every input and answer as versioned data |
| Is gone when the bill is due | Reruns a backfill over the stored data, as often as you need |

keeb: *"its not vibes based calculation… its actual calculation!"* Let the agent write the
integration, then let swamp, not the agent, run the numbers.

</v-click>

<!--
Misconception: if an agent touches billing, the numbers are only as good as the agent's guess.
The agent writes code once; the calculation then runs as ordinary code, with its inputs and
results kept as data you can check.

Source: swamp Discord #discussion, 2026-12-03, 1:51 PM. keeb: "today i am thankful for AI and
swamp. i am integrating our tax provider to stripe so we can pay appriate taxes in various states
whenever we handle a subscription", "and doing that before swamp would have been an absolute pain
in the ass", "with ai and swamp its like.. fully tested end to end with an implementation in less
than an hour", "and swamp makes it better! because its not vibes based calculation", "its actual
calculation!". beddari, who also works on billing: "apart from the fact that the human in the
loop always need to start over, but I can backfill swamp data from 01.01.2026 a lot of times
haha". keeb: "backfilling and keeping it all as swamp data is so good for speed. pair that shit
with haiku and your mind is blown."

keeb's code isn't public: the table is how swamp's parts fit this job (see "What does
'deterministic' promise?"), not a description of keeb's implementation.
-->

---
layout: section
routeAlias: use-cases
---

<div class="phase-badge">Beyond the three phases</div>

# Three Use Cases

<!--
Three things people in the swamp Discord are doing or want to do: move an existing AI-assisted
process into swamp, catch drift from the spec before a PR, and wrap Windows golden-image
automation. All three start from work that already exists, not an empty repo.
-->

---
hideInToc: true
routeAlias: migrate-from-markdown
class: compact-table
---

# Your process lives in Markdown and prompts. How do you move it into swamp?

You don't start over. Point the agent at what already works:

```text
Recreate this process with swamp. Keep what works; make swamp own the inputs, outputs and config.
```

<v-click>

| What you have today | What it becomes in swamp |
| --- | --- |
| A prompt you paste every time | A behavior method, with a Zod schema for its inputs |
| A plan or spec document | Data the workflow stores and later steps read |
| “Make sure you…” at the end of a prompt | A `verify` method that fails the run |
| The order of steps in a runbook | A workflow |
| Notes on what happened last time | Saved data from every run |
| The rules the agent keeps forgetting | `CLAUDE.md` and skills, which stay Markdown |

Move one piece at a time: start with the prompt you paste most often.

</v-click>

<!--
jpisgeek's description of his own migration, from the swamp Discord: "use swamp to build the
logic off the initial ideas, AI stitch my process along, then point swamp at the work and say.
Recreate the original work but make swamp the versioning control and configuration for 'the
script'".

The point to land: Markdown is still the right home for intent and judgment. What moves is the
part that repeats, because that's the part a frontier model keeps re-deriving (back to "Why not
just write a skill for it?" and "Why not have Claude write a Python script instead?").
-->

---
hideInToc: true
routeAlias: drift-detection
---

# Can swamp flag drift from the spec before the PR?

> I have a small dream that something should flag when engineering is drifting from specs
> (product or architecture goals) before pr. — scooley

<v-click>

For example:

| The spec said | The agent built | Code review sees |
| --- | --- | --- |
| Runs offline, no external services | Swapped SQLite for PostgreSQL, because it knows that stack | It compiles, the tests pass, the diff looks reasonable |

Nothing is *wrong* with the code. It just isn't what you asked for. Review checks the code; a
drift check compares the code with the **original intent**.

</v-click>

<!--
From the swamp Discord. scooley was comparing his planning extension with Sergey's Good Planning
extension; drift detection was his missing piece. mellens' reply: "have a word with your llm
agent and it might have some suggestions"... "Or it might do 11 passes at a review and need
throwing out the window."

Swamp doesn't ship drift detection. The next slide is a way to build it with the pieces from this
course.
-->

---
hideInToc: true
routeAlias: drift-workflow
---

# A drift check is one more workflow step

```mermaid {scale: 0.7}
flowchart LR
    P["Plan<br/>store the spec<br/>as data"] --> I["Implement"]
    I --> D{"Drift check"}
    D -->|"aligned"| PR["Open the PR"]
    D -->|"drift found"| R["Revise the code,<br/>or approve a spec change"]
    R --> I
```

| Kind of check | Good for | Example |
| --- | --- | --- |
| **Rules** in a method | Invariants you can state exactly | No database client outside SQLite in the lockfile |
| **An LLM** in the workflow | Intent no rule captures | “Does this change still work offline?” |

Use rules wherever you can; they give the same answer every run. An LLM can review the same diff
eleven times and disagree with itself. Record spec changes as **approved**, so a changed
requirement isn't flagged as drift.

<!--
More review rounds don't buy more certainty: John Watson's 12,000 reviews (covered earlier) show
most of the value in the early rounds. Give each review a goal and a stopping condition, and send
open questions to a test or a human.

Because swamp already stores the plan, the config and every verify result, the information a
drift check needs is in the datastore. What's left to build: constraints written down precisely
enough to check, the comparison itself, and a way to approve an intentional change.
-->

---
hideInToc: true
routeAlias: spec-up-front
class: compact-table
---

# A drift check needs a spec. How much spec, up front?

scooley's design combines three pieces:

| Piece | What it adds | The question it answers |
| --- | --- | --- |
| [**Clarity Agent**](https://github.com/microsoft/clarity-agent) | Clarifies goals, questions assumptions, analyzes failures, records decisions | “Are we solving the right problem, and what could go wrong?” |
| [**Elephant-Goldfish Model**](https://github.com/google/elephant-goldfish-model) | The “elephant” drafts the spec with full context; “goldfish” reviewers read it cold | “Is this plan clear and sound?” |
| [**stagecraft**](https://swamp-club.com/extensions/@swamp/stagecraft) | Stages, artifacts, evidence and gates, with enforced transitions | “What happens next, and what must be true first?” |

<v-click>

> SDD is front heavy you trying to think about multiple things at once and each of them requires
> your decision just now. — Sergey

His fix: research and plan, then **build in phases**. A small MVP, then a feedback loop that checks
behavior (BDD, UAT, black-box tests), with each decision scoped to the phase in front of you.

</v-click>

<!--
From the swamp Discord, the same day as the drift thread. scooley is building a swamp extension
(github.com/scooley/swamp-clarity, not public when checked) that combines EGM's spec-driven flow
with Clarity Agent's pushback. His take: Clarity is about how the agent behaves in your project,
EGM is about flow, "which I think swamp can do instead...maybe more efficiently?" He's also
keeping Good Planning and ArcKit in mind as integration points. The table is one way to split the
work between the three, not an integration that exists today; their responsibilities overlap.

Goldfish reviewers get the document and what it references, without the planning conversation,
so they catch assumptions everyone in that conversation stopped noticing. Humans still resolve
trade-offs and approve the design. Sergey built the same pattern into @magistr/issue-lifecycle
(https://swamp-club.com/extensions/@magistr/issue-lifecycle): plan, discuss, criticise, then
code, as a state machine with goldfish reviewers.

Note: reviewing a plan asks whether the design makes sense; drift detection asks whether the code
still matches it. EGM's README now also lists a drift-report skill that compares checked-in docs
with source, which is close, but docs agreeing with code isn't the same as the software behaving
as intended.

Clarity Agent's thinkers and failure analysis are an agent-readable version of Yonatan Zunger's
AI safety work: https://medium.com/@yonatanzunger/are-we-building-the-right-ai-203cfc7effdc
EGM's origin post: https://drensin.medium.com/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874
Why the goldfish reviewers work, by Udaykiran Estari: https://medium.com/@UdaykiranEstari/the-elephant-goldfish-model-why-the-ai-that-knows-least-reviews-best-e88cad4626a1?sk=8cd74369c220442b6a48ca287b071ab3
From that post: EGM refuses to fake it. If the agent can't start a fresh subagent, the review
stops, because a same-context review "is not a Goldfish review." Each review stage allows one
re-review, a built-in stopping condition. And /egm-drift-report (the guide suggests weekly) looks
for code that has moved away from the approved spec: missing features, missing fields,
hard-coded shortcuts.

Sergey simplified his own issue-lifecycle after John Watson's 12,000 agentic code reviews (covered
earlier), and points people to Paul Stack's posts at stack72.dev for how the swamp team moved from
plan-driven development to the software factory.
-->

---
hideInToc: true
routeAlias: moldable-development
---

# Every question about the system becomes a check

**Moldable development:** ask a question, build a tool that answers it. Get another question, build
another tool. Repeat until you're out of questions.

<v-click>

```mermaid {scale: 0.7}
flowchart LR
    Q["A question<br/>about the system"] --> T["A behavior method<br/>that answers it"]
    T --> C["A check the workflow<br/>runs every time"]
    C --> F["Feedback the agent<br/>corrects itself from"]
    F --> Q
```

At the end you understand the system **and** you have a set of tools that verify your
assumptions. Swamp makes those tools quick to build and easy to reuse, and each one is a drift
check you didn't have to design up front.

</v-click>

<!--
Sergey, from the swamp Discord: "that last part set of tools to verify is important part that
swamp allows to build quickly and reuse. And that part allows to create a feedback loop for llm to
self-correct", and with UAT feedback going back into the factory, "that creates fast iteration
speed". All of it can go into stagecraft as your own flavor of software factory (the stagecraft
section, earlier).

His references: https://magistr.me/blog/the-sight-of-systems/ and https://rewilding.dev/
(moldable development).
-->

---
hideInToc: true
routeAlias: golden-images
class: compact-table
---

# Does swamp replace your PowerShell?

> I'm just now doing server 2025 golden images I deem stable enough (using swamp btw) at work
> for deployment. — jpisgeek

<v-click>

Two files do the work: `vmbuild.ps1` (the build) and `vm-build-env1.psd1` (one environment's
settings). *“What swamp does: drive input/output/consistency.”*

| PowerShell owns | Swamp owns |
| --- | --- |
| Talking to the Hyper-V cluster | The settings for each environment, checked before a build |
| Patching, hardening, agents, Windows features | Which build ran, with which settings |
| Generalizing the image (Sysprep) | The result, and the checks that prove the image is good |
| The guardrails in the script | The workflow that runs it again, the same way |

*“lol it's a windows cluster \[hosting\] VMs so powershell it is. Closer I can get to base I do”*

</v-click>

<!--
From the swamp Discord. jpisgeek builds Windows Server 2025 golden images for deployment on a
Windows cluster that hosts VMs, and writes and vets the PowerShell on macOS (PowerShell 7 is
cross-platform; the Hyper-V steps still run on Windows).

The table is a reconstruction of the split he describes, not his actual behavior types. The same
pattern works for a Chef cookbook, a Packer template or a deployment script: keep the native
tool, wrap it, as on "Why wrap a CLI that already has a good --help?".
-->

---
hideInToc: true
routeAlias: golden-image-git
---

# “No need for GitHub, it's done. Swamped.” Is that right?

> My infrastructure automation lead said oh you should \[put\] that into GitHub and we can version it
> and such. I said no need it's done. Swamped — jpisgeek

<v-click>

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

### Swamp versions

- Each run's settings and results
- Which version of the build produced which image
- The evidence that the image passed its checks

</div>
<div>

### Git versions

- The script and settings files, with diffs
- Branches and pull requests for review
- History you can restore, outside swamp

</div>
</div>

They overlap but aren't the same. Keep the swamp repo in Git too: swamp tells you **what ran**,
Git tells you **what changed and who approved it**.

</v-click>

<!--
Push back gently: the claim is that swamp's stored data is enough version control. For one
person it may be. For a team, you still want diffs and review on vmbuild.ps1, and that's Git's
job. "What to commit, what to ignore" (Phase 1) covers which swamp files belong in Git.
-->

---
hideInToc: true
routeAlias: golden-image-drift
class: compact-table
---

# A repeatable build can still build the wrong image

The two threads meet here. Drift detection, applied to the golden image:

| Approved intent | How it drifts | The evidence that catches it |
| --- | --- | --- |
| The image has the required security settings | A script change drops one | Check the built image's configuration |
| Existing environments keep working | A new default breaks an older one | Regression deployment checks |
| The image is deployable | The build succeeds, the image won't boot | Boot it and run acceptance tests |

<v-click>

**The loop:** keep the intent, build a small change, measure what happened, reconcile the
difference. An intended change updates the requirement and its check. An unintended one gets
fixed.

</v-click>

<!--
These rows are illustrations, not jpisgeek's actual checks. Where each piece fits:
1. Clarity-style questions find the constraints: "Is a successful build enough, or must the
   image also boot, meet security requirements and pass a deployment test?"
2. EGM-style review checks the constraints are clear enough to test.
3. stagecraft requires the evidence before the work moves on.
4. The check itself, comparing behavior with the approved intent, is still yours to build:
   that's the tool from "Every question about the system becomes a check".

Input/output consistency alone isn't enough: it gives you the same wrong image every time.
-->

---
layout: section
routeAlias: what-swamp-gets-right
---

<div class="phase-badge">Beyond the three phases</div>

# What Swamp Gets Right

<!--
The closing argument. Misconception to break: "swamp makes the agent's code and tests
trustworthy." It doesn't. Swamp moves trust from every run to a small harness you review once,
and then enforces that harness on every run. Every row on the next slides links to a moment the
room already saw. The people who build swamp work this way: they don't read swamp's code.
-->

---
hideInToc: true
routeAlias: who-reads-the-code
---

# Who reads the code in swamp?

Swamp is 150,000 lines of TypeScript, built by a team of five. Who reviews that code?

<v-click>

Nobody. Adam Jacob, swamp's CEO:

> "We're not going to look at the code, and our answer to every problem is just going to be more AI."

> "The software is being written by the software that writes the software and not by you."

So where does the team put its trust?

> "You need to have a test suite that's outside the agent's control that defines what the
> acceptable outcome is and isn't."

> "One set of agents can't change the UAT spec, but they can change the code."

</v-click>

<!--
Ask for a guess. Most rooms guess "a senior engineer reviews every PR". Swamp auto-merges when
the review agents approve: "If the robots think it's good, it's good." Adam doesn't accept pull
requests at all: "the only boundary of trust I have is the inputs of a human being at the very
top of the funnel." Sources: RedMonk MonkCast, "Absolute AI Maximalist"; Changelog & Friends #130
at 00:25:55, 00:26:49 and 02:03:09. The rest of this section is the same move, at the size of
your own repo: trust the harness, not the code.
-->

---
hideInToc: true
---

# After this course, should you trust the tests your agent writes?

Your agent wrote `file-check`, its schemas, its tests and a `verify` step. Swamp ran them all.
Green everywhere. Trust the tests?

<v-click>

No more than before. In Adam's words, "the tests are there for them, not for you."
Swamp doesn't make the agent's tests right. Swamp changes **where** the trust goes:

| | The agent on its own | The agent inside swamp |
| --- | --- | --- |
| What you trust | Every claim, on every run | The harness: schemas, gates, `verify`, tests |
| When you check | Never, or every time | Once, when you review the harness |
| Who enforces the harness | The agent's best effort | Code that ignores what the agent says |

</v-click>

<!--
Most people say "yes, the tests passed". The tests are the agent's work like everything else.
What swamp adds is that the harness, once reviewed, is enforced every run. Adam's quote is from
Changelog & Friends #130, 00:29: the unit tests help the agent change the code; UAT, outside the
agent's control, is what he trusts.
-->

---
hideInToc: true
class: compact-table
---

# What does swamp enforce that an instruction can't?

A line in `CLAUDE.md` is context the agent tries to follow. Each of these is code:

| Swamp… | So the agent can't… | Course moment |
| --- | --- | --- |
| Checks settings against the schema before any code runs | Run a method with bad input | <Link to="bad-settings" title="Bad settings"/> |
| Refuses a literal value in a sensitive setting | Paste a token into YAML | <Link to="paste-token" title="Paste the token"/> |
| Blocks a gate until the artifact exists and is valid | Talk its way to the next stage | <Link to="gates-refuse" title="Gates refuse"/> |
| Stops the chain at the first failed step | Install a file nobody resolved | <Link to="impossible-version" title="viu 0.0.0"/> |
| Asks you before running automation | Run a workflow you didn't approve | <Link to="allowlist" title="The allowlist"/> |

<!--
Every row is enforcement that holds even when the agent is confident, wrong, or a cheaper model.
Compare quick-check statement 2: a skill is a request; these are refusals.
-->

---
hideInToc: true
class: compact-table
---

# What does swamp remember that the agent can't?

The agent's memory of a run is its own story about the run. Swamp keeps a record:

| Swamp records… | So you can answer… | Course moment |
| --- | --- | --- |
| Every version of every piece of data | What changed on web2, when? | <Link to="fleet-drift" title="Break the fleet"/> |
| Which run, step and person wrote each version | The 3 a.m. run, or a person? | <Link to="provenance" title="Where did this report come from?"/> |
| `check` results as data, not console output | Would this run change anything? | <Link to="config-management" title="check and apply"/> |
| The definition swamp actually ran | Which value did the step use? | <Link to="stale-data" title="Stale data"/> |
| Every teammate's runs | What did Shirley just run? | <Link to="shared-data" title="Shared data"/> |

The same record let this course catch swamp's own mistakes: the stale virtual behavior was found
by reading what swamp saved, not by trusting the docs.

---
hideInToc: true
class: compact-table
---

# Where does swamp's guarantee stop?

Swamp enforces what the harness encodes. What happens to everything the harness doesn't encode?

<v-click>

| Gap | Seen in this course |
| --- | --- |
| Tests are only as good as the agent that wrote them | `>` instead of `>=` passed until a test checked the boundary: <Link to="test-catches-bug" title="a test catches the bug"/> |
| The schema decides which facts are saved | curl's 404 saved as `exitCode: 0`, succeeded: <Link to="wrap-a-cli" title="wrap a CLI"/> |
| Swamp has sharp edges too | A virtual behavior read last run's data, and stayed green: <Link to="stale-data" title="stale data"/> |
| Validators can be wrong | `workflow validate` rejected a `methodName` that runs fine: <Link to="file-a-bug" title="file the bug"/> |
| `swamp audit` is visibility, not security | Bash only, in a file the agent could edit: <Link to="audit-limits" title="audit limits"/> |

A green run proves the harness passed. Whether the harness asks the right questions is yours to review.

</v-click>

<!--
Ask for a guess first: "nothing, swamp catches it" is the common answer. The honest answer keeps
the room from leaving with the misconception this section opened on.
-->

---
hideInToc: true
class: compact-table
routeAlias: file-a-bug
---

# What does your agent file when swamp is wrong?

`workflow validate` rejected a `methodName` that runs fine. Ask the agent to report the bug.
What gets filed?

<v-click>

The `swamp` skill makes the report a state machine. Each state gates the next:

| State | What the agent does |
| --- | --- |
| **Classify** | Whose code: swamp, an extension, or yours? Yours isn't a ticket |
| **Gather** | Steps to reproduce, the environment, the swamp source the agent read |
| **Sanitize** | Tokens, employer names, private IPs, home paths → placeholders |
| **Version check** | Re-read that source in the latest release. Fixed? Update, don't file |
| **Submit** | `swamp issue bug --title … --body …` |
| **Verify** | Show you the issue number swamp returned |

The report names the component and a fix, because the agent read swamp's code. In one week the
lab opened **211** issues and shipped **69**: **1.4 h** to triage, **1.4 h** to ship ([Rawkode Live](https://rawkode.academy/watch/hands-on-introduction-to-swamp-club), 55:46).

</v-click>

<!--
Ask first: most rooms expect a vague "validate is broken" ticket, or a duplicate. This bug was
filed this way as swamp issue #3254 (https://swamp-club.com/lab/3254): open it to show the room
a real report, with the repro, run-vs-validate output and fix location. Source: the
issue reference in the swamp skill that swamp installs (references/issue/: reference.md,
version_check.md, sanitization.md, formatting.md), swamp 20261009.
Commands behind the states: `swamp source fetch` (gather, and again with --version for the
version check), `swamp update --check`, `swamp help issue` (flags checked before submit). You
confirm any redactions before the report is sent.
Details worth saying out loud: the agent re-classifies ownership before every report, so one
real swamp bug doesn't turn the next five into swamp bugs. When the version check is unclear,
the skill says file anyway: a duplicate is better than wrongly telling you the bug is fixed.
Bug bodies describe the component and the fix approach, never code. Later findings go on the
same issue with `swamp issue ripple <number>`; `swamp issue search` finds existing issues.
-->

---
hideInToc: true
class: compact-table
---

# Which checks hold if the agent skips the skill?

That state machine is a skill, and a skill is a request (<Link to="quick-check" title="statement 2"/>). What holds anyway?

<v-click>

| Check | Lives in | If the agent skips the skill |
| --- | --- | --- |
| Ownership, version check | The `swamp` skill | Skipped: a duplicate, or a ticket for your own code |
| Sanitizing | Skill, then CLI | The CLI still redacts, unless `--no-redact` |
| Extension routing | The CLI | Refuses if the extension isn't pulled or has no repo |
| Security reports | The CLI | Refuses a public issue when private reporting is off |
| Extension metadata | The CLI | Name, version and environment attached automatically |

The skill makes the report specific. The code makes the report safe to send: <Link to="skills-vs-software" title="skills don't build trust, software does"/>.

</v-click>

<!--
The refusals are real error codes: not-pulled, no-repository, pvr-disabled (exit 1, message
starts "Report not filed against <name>."). The point for the room: swamp's own bug loop is
built the way this course recommends. The judgment (whose bug, already fixed?) is a skill; the
lines that must never be crossed (leaking a secret, filing a vulnerability in public) are code.
-->

---
hideInToc: true
class: compact-table
---

# If nobody reads the code, what do you review?

The harness is small. Review the harness the way the course broke things:

| Review | Ask | Course moment |
| --- | --- | --- |
| **Schemas** | Does the saved data hold the facts you'll ask about later? | <Link to="wrap-a-cli" title="The lost 404"/> |
| **Sensitive marks** | Is every secret setting marked, so swamp refuses a literal? | <Link to="paste-token" title="Paste the token"/> |
| **Gates** | Is each rule a gate in code, or only a sentence in a skill? | <Link to="gates-refuse" title="Gates refuse"/> |
| **`verify` / UAT** | Does the last step test like a user, outside the coding agent's reach? | <Link to="broken-binary" title="A broken binary"/> |
| **Test names** | Do the tests cover the boundaries, such as exactly `minBytes`? | <Link to="test-catches-bug" title="The boundary bug"/> |

Swamp holds the agent to these on every run. Adam calls the harness "the machine that builds the machine." <Link to="agent-fit" title="The agent provides intelligence; swamp provides structure"/>.

<!--
Close on the course's first claim. The quick check's three statements are false for the agent on
its own; this table is what makes them true for the agent inside swamp. Adam, "You still have to
refactor, even with AI": "My job as an engineer now is to augment the agent." Reviewing this
table is that job.
-->

---
hideInToc: true
routeAlias: why-a-club
class: compact-table
---

# Why is it called Swamp *Club*?

**SWAMP** is the five founders' initials:

| | Founder | Role |
| --- | --- | --- |
| **S** | Nick Stinemates | go-to-market |
| **W** | John Watson | platform |
| **A** | Adam Jacob | CEO |
| **M** | Mahir Lupinacci | COO |
| **P** | Paul Stack | “builder extraordinaire” |

> The first rule of Swamp Club is to tell all your friends about the Swamp Club.

The club is the community: profiles, streaks, points and the leaderboard. *“You can't be at the
top of the leaderboard without talking about how you're building it.”*

<div class="text-xs opacity-70 mt-1">

Source: Nick Stinemates on Rawkode Live, [Hands-on Introduction to Swamp Club](https://rawkode.academy/watch/hands-on-introduction-to-swamp-club) (5:15–7:02)

</div>

<!--
Nick: "There's a belief in AI that software is dead. The thing that's alive is all of us
building." Swamp was announced at Config Management Camp in Ghent in February 2026. During the
stream David reached tier 6 of 20 with 22,000 points after one afternoon. Pricing, from the same
stream: individuals building for themselves claim a free personal license on the billing page;
Nick's pitch for paying is "the worst part of your day, automated in 20 minutes" for $9 a month.
The announced prices (keeb, #announcements, 6 Oct 2026): $10 a month, or $108 a year ($9 a month),
after a 30-day trial that started at each user's next sign-in or signed-in swamp command. The free Personal License for
non-work use came a day later ("the personal license costs $0" — Adam, 7 Oct 2026).
The "first rule" line is from the stream; in writing, keeb (#meta, 3 Aug 2026) and Adam (seed
announcement, 14 Oct 2026) both have "tell all your friends about Swamp Club".
-->

---
hideInToc: true
routeAlias: fun-urls
---

# Where else can you find swamp outside the terminal?

| URL | What's there |
| --- | --- |
| [swamp-club.com/lab](https://swamp-club.com/lab) | The open issue tracker, where <Link to="file-a-bug" title="your agent's bug"/> lands |
| [git.swamp-club.com](https://git.swamp-club.com/swamp-club) | Swamp Club's own Forgejo: the swamp source, extensions, Homebrew tap |
| [world.swamp-club.com](https://world.swamp-club.com) | Expedition 0: tour the production infrastructure in 3D, for a badge |
| [swamp-club.com/quest](https://swamp-club.com/quest) | Swamp Quest: swamp commands earn XP over 15 tiers, up to a T-shirt |
| [swamp-club.com/leaderboard](https://swamp-club.com/leaderboard) | Hiscores, daily streaks, and who finished the Genesis pass first |

Quest XP comes from commands this course already ran: `swamp repo init`, `swamp workflow run`,
`swamp extension push`, even `swamp issue bug`.

<!--
Fun close before the appendix. Checked 2026-10-11. Things worth pointing out live:
- Lab: open #3254, the bug from "What does your agent file when swamp is wrong?"
- Forgejo: swamp-club runs its own forge rather than only GitHub; the swamp repo there shows the
  core team as contributors.
- World: needs a Swamp Club login (`swamp auth login` account). "Real architecture. Illustrative
  activity."
- Quest: two lanes per tier, free and Genesis Founder (cosmetic, launch-era supporters). Double
  points events run from time to time. Achievements: "Cold Boot" (repo init, +50), "Ship Chrome"
  (first extension push, +350), "Flag It In" (issue bug, +15), "New Blood" (an invite, +1000).
- Leaderboard: the first Genesis finishers include @mgreten, @webframp, @magistr, @dougschaefer
  and @sntxrr, the same names as the registry's top publishers in "One Repo or Many?".
-->

---
layout: section
---

# Appendix

---
hideInToc: true
---

# Updating Swamp

The same built-in command works on Linux, macOS and Windows:

```bash
# Check whether or not a newer version exists
swamp update --check
# Download and install the latest version
swamp update
```

For automatic updates:

```bash
# Turn on auto-update
swamp update --setup-auto
# Check whether or not auto-update is enabled
swamp update --setup-auto status
# Disable auto-update
swamp update --setup-auto disable
```

`swamp update` also refreshes the swamp skills for your agents.

---
hideInToc: true
---

# Uninstalling Swamp - Linux/macOS

Swamp has no uninstall command. You can remove swamp by deleting the binary.

```bash
# Remove symlink to swamp binary
sudo rm /usr/local/bin/swamp
# Remove the swamp binary
rm -rf ~/.swamp
# Remove swamp config
rm -rf ~/.config/swamp
```

---
hideInToc: true
---

# Uninstalling Swamp - Windows

Swamp has no uninstall command. Delete the folder the installer used and take it off PATH.
This removes both install locations; run it as administrator if you installed as administrator.

```powershell
# 1. Stop swamp if it is running
Stop-Process -Name "swamp" -Force -ErrorAction SilentlyContinue

$installs = @(
    @{ Dir = "$env:LOCALAPPDATA\swamp";   Scope = "User" }      # normal prompt
    @{ Dir = "$env:ProgramFiles\swamp";   Scope = "Machine" }   # administrator prompt
)

foreach ($install in $installs) {
    # 2. Delete the folder that holds swamp.exe
    if (Test-Path $install.Dir) { Remove-Item -Path $install.Dir -Recurse -Force }

    # 3. Remove the folder from that PATH
    $path = [Environment]::GetEnvironmentVariable("Path", $install.Scope)
    $kept = $path -split ";" | Where-Object { $_ -and $_.TrimEnd("\") -ne $install.Dir }
    if ($kept.Count -ne ($path -split ";" | Where-Object { $_ }).Count) {
        [Environment]::SetEnvironmentVariable("Path", ($kept -join ";"), $install.Scope)
    }
}
```

---
hideInToc: true
routeAlias: discord-connect
---

# Linking your Discord account to Swamp Club

<div class="grid grid-cols-[2fr_3fr] gap-6 items-start">
<div>

1. Sign in at [swamp-club.com](https://swamp-club.com)
2. Click **PROFILE** in the top bar
3. Click **EDIT** under your tier line
4. Scroll to **LINKED ACCOUNTS**
5. Click **CONNECT** next to **DISCORD** and approve in Discord

The Discord row then reads **LINKED**, and your Swamp Club tier syncs to the
[swamp Discord](https://discord.gg/swamp-club).

</div>
<div>

<div class="flex flex-col gap-3 text-xs opacity-90">
<div>
<div class="mb-1">Step 2: <b>PROFILE</b> in the top bar</div>
<img src="/images/discord-connect-1-profile.png" class="w-full rounded border border-gray-600" alt="Swamp Club top bar with the PROFILE link" />
</div>
<div>
<div class="mb-1">Step 3: <b>EDIT</b> under your tier line</div>
<img src="/images/discord-connect-2-edit.png" class="w-full rounded border border-gray-600" alt="Profile header with the EDIT button on the right" />
</div>
<div>
<div class="mb-1">Steps 4–5: <b>LINKED ACCOUNTS</b>, after linking Discord</div>
<img src="/images/discord-connect-3-linked-accounts.png" class="w-full rounded border border-gray-600" alt="Linked Accounts section showing Discord LINKED" />
</div>
</div>

</div>
</div>

<!--
The screenshots are keeb's own profile, so Discord already shows LINKED and DISCONNECT. On an
unlinked account the Discord button says CONNECT, like the Microsoft row.

Until Discord is linked, the swamp Discord doesn't know who you are on Swamp Club. keeb told
one member: "your discord account isn't connected so we don't officially recognize you yet".
-->

---
hideInToc: true
---

# What does a linked Discord account change?

| On the swamp Discord | What the linked account does |
| --- | --- |
| Name colour | Shows your Swamp Club tier, so everyone can see your level |
| Posting images | A role granted once you pass a certain tier |
| Tier changes | Sync automatically as you earn XP in [Swamp Quest](https://swamp-club.com/quest) |

The image role is earned, not given: “because you have something to lose if you do something
naughty.” (keeb)

The coloured names aren't a Discord Nitro perk: each colour is a member's Swamp Club tier.

<!--
Source: keeb and maphew on the swamp Discord. maphew assumed the coloured names were "a
discordism, possibly related to the 'buy nitro!' toasts". maphew had been posting images since
the first day, which the role should not have allowed; keeb fixed the role. If your roles look
wrong after linking, ask in the Discord.
-->

---
hideInToc: true
---

# References (1 of 5)

- **Eric Evans**, *Domain-Driven Design* (2003) · **Vaughn Vernon**, *Implementing Domain-Driven Design* (2013)
- **Swamp manual**, *How Swamp Works* and *Models, Types, and Methods*<br>
  https://swamp-club.com/manual/explanation/how-swamp-works
- **Adam Jacob**, *How to build a software factory* (Swamp Club, 2026)<br>
  https://www.youtube.com/watch?v=BL561UDdeoA
- **Adam Jacob** with Scott Tolinski and Wes Bos, *WTF is a Software Factory?* (Syntax)<br>
  https://www.youtube.com/watch?v=aYz9G3__Z4g
- **Adam Jacob**, *Absolute AI Maximalist* (RedMonk) and *Automation at the speed of Swamp* (Changelog & Friends #130)<br>
  https://redmonk.com/videos/adam-jacob-ai-maximalist/ · https://changelog.com/friends/130
- **Adam Jacob**, *You still have to refactor, even with AI*<br>
  https://www.adamhjk.com/blog/you-still-have-to-refactor-even-with-ai/
---
hideInToc: true
---

# References (2 of 5)

- **Nick (Keeb) Stinemates**, *Building Infrastructure Automation with Claude and Swamp*<br>
  https://keeb.dev/2026/02/03/ai-native-infrastructure/
- **John Watson**, *6 Learnings from 12,000 Agentic Code Reviews*<br>
  https://blog.watson-labs.co.uk/6-learnings-from-12000-agentic-code-reviews/
- **Sergey (Magistr)**, *The Sight of Systems*<br>
  https://magistr.me/blog/the-sight-of-systems/
- **Flavio Copes**, *Swamp tutorial: make AI agent work repeatable*<br>
  https://flaviocopes.com/swamp/
- **David Flanagan (Rawkode)** with Nick Stinemates, *Hands-on Introduction to Swamp Club* (Rawkode Live)<br>
  https://rawkode.academy/watch/hands-on-introduction-to-swamp-club
- **Paul Stack**, *How Much of Your Software Factory Can Run in the Dark?* · *The Lifecycle of a Swamp Issue*<br>
  https://stack72.dev/how-much-of-your-software-factory-can-run-in-the-dark/ · https://stack72.dev/the-lifecycle-of-a-swamp-issue/
---
hideInToc: true
---

# References (3 of 5)

- **Ahmed E. Hassan et al.** (incl. Paul Stack), *The Software Engineering Factory: Engineering Accountability and Control in the Age of Abundant Code* (2026)<br>
  <a href="https://sailresearch.github.io/sail-website/data/pdfs/2026_The_Software_Engineering_Factory_Engineering_Accountability_and_Control_in_the_Age_of_Abundant_Code.pdf">sailresearch.github.io/…/2026_The_Software_Engineering_Factory….pdf</a>
- **Paul Stack**, *Agent Trust Is a System Design Problem* · *Skills Are Context, and Context Needs Tests*<br>
  https://stack72.dev/agent-trust-is-a-system-design-problem/ · https://stack72.dev/skills-are-context-and-context-needs-tests/
- **Paul Stack**, *AI Broke the Assumptions Behind CI* · *The Feedback Loop Is Moving Out of CI* · *The Code Was Never the Job*<br>
  https://stack72.dev/ai-broke-the-assumptions-behind-ci/ · https://stack72.dev/the-feedback-loop-is-moving-out-of-ci/ · https://stack72.dev/the-code-was-never-the-job/
- **Paul Hammant**, *Coding Agents Guess Which Tests to Run. They Should Look It Up.*<br>
  https://paulhammant.com/2026/10/20/agents-guess-which-tests-to-run/
- **swamp source**, `AGENTS.md`, `design/`, `agent-constraints/`, `verification/review-prompts/`<br>
  https://github.com/swamp-club/swamp

---
hideInToc: true
---

# References (4 of 5)

- **Jamie Stormbreaker**, *Setting up Swamp in a C# and Unity shop* · *What the Swamp registry reads from your extension*<br>
  https://reset.dev/blog/setting-up-swamp · https://reset.dev/blog/what-the-swamp-registry-reads/
- **Dave Rensin**, *Elephants, Goldfish and the New Golden Age of Software Engineering* (2026)<br>
  <a href="https://drensin.medium.com/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874">drensin.medium.com/elephants-goldfish-and-the-new-golden-age-…</a>
- **Udaykiran Estari**, *The Elephant-Goldfish Model: Why the AI That Knows Least Reviews Best*<br>
  <a href="https://medium.com/@UdaykiranEstari/the-elephant-goldfish-model-why-the-ai-that-knows-least-reviews-best-e88cad4626a1?sk=8cd74369c220442b6a48ca287b071ab3">medium.com/@UdaykiranEstari/the-elephant-goldfish-model-…</a>
- **Yonatan Zunger**, *Are We Building the Right AI?* (the ideas behind Clarity Agent)<br>
  https://medium.com/@yonatanzunger/are-we-building-the-right-ai-203cfc7effdc
- **Thoughtworks Technology Radar**, Vol. 35 (November 2026), *Swamp* (Assess)<br>
  https://www.thoughtworks.com/radar/tools/swamp
- **Matthew Skelton**, *What if your internal platforms could drive business innovation?* (HYPR Live, Auckland Product Tank)<br>
  https://www.youtube.com/watch?v=BFCe-198Iig

---
hideInToc: true
---

# References (5 of 5)

- **Paul Hammant**, *Red-Green-Refactor Moves Into the Harness* (2026)<br>
  https://paulhammant.com/2026/10/14/red-green-refactor-moves-into-the-harness/
- **Birgitta Böckeler**, *TDD inside the agent loop: theater or actual value?*<br>
  https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html
- **Kent Beck**, *Augmented Coding: Beyond the Vibes*<br>
  https://newsletter.kentbeck.com/p/augmented-coding-beyond-the-vibes
