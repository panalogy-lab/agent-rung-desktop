<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/whats-new-dark.svg">
  <img alt="Agent Rung desktop v3.49.1, released 2026-12-13, 1 version in testing" src="assets/whats-new-light.svg" width="880">
</picture>

# Agent Rung desktop releases

Installers for the Agent Rung desktop app, and the update feed
\(`latest.json`\) that installed apps read to update themselves\.

## Download v3\.49\.1

Released 2026-12-13\. The app needs an Agent Rung account to do anything\.

| Platform | Installer |
| --- | --- |
| macOS · Apple silicon | [Agent\.Rung\_3\.49\.1\_aarch64\.dmg](https://github.com/panalogy-lab/agent-rung-desktop/releases/download/v3.49.1/Agent.Rung_3.49.1_aarch64.dmg) |
| Windows · installer | [Agent\.Rung\_3\.49\.1\_x64\-setup\.exe](https://github.com/panalogy-lab/agent-rung-desktop/releases/download/v3.49.1/Agent.Rung_3.49.1_x64-setup.exe) |
| Windows · MSI | [Agent\.Rung\_3\.49\.1\_x64\_en\-US\.msi](https://github.com/panalogy-lab/agent-rung-desktop/releases/download/v3.49.1/Agent.Rung_3.49.1_x64_en-US.msi) |

## What's new in v3\.49\.1

### 🐛 Fixes

- **sidecar**: an answered listing reads MB0 before a green lamp, 265

## In testing

Newer builds being tested before one becomes the download above, newest first\.

<details>
<summary>v3.50.0 · 2026-12-14 · 6 features, 5 fixes</summary>

#### ✨ Features

- **agent**: the modeler reads its tools' shapes from the tools, 268
- **agent**: preflight drops get\_rung and the scan's own rules, 267
- **knowledge**: the Siemens controller check scans first, 267
- **engine**: get\_fsm says it carries dominant\_condition\_checks, 267
- **agent**: the hypothesis prompt keeps rules, tools say their use, 266
- **engine**: the model tools say their own rules, 266

#### 🐛 Fixes

- **foresight**: the engine's new names name no shell, 270
- **panel**: Foresight says the desktop is on another site, 270
- **foresight**: the desktop on another site is not this site's, 270
- **session**: a Foresight request reaches only its own site, 270
- **foresight**: a citation's detail may name its statement, 269

_12 other changes \(chores, docs, tests, refactors\)\._

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.50.0)

</details>

## Earlier versions

<details>
<summary>v3.49.0 · 2026-12-13 · 1 feature, 1 fix</summary>

#### ✨ Features

- **desktop**: a red PLC lamp shows its reason beside it, 265

#### 🐛 Fixes

- **sidecar**: a refused listing reads MB0 before the lamp goes red, 265

_3 other changes \(chores, docs, tests, refactors\)\._

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.49.0)

</details>

<details>
<summary>v3.48.2 · 2026-12-12 · 0 features, 3 fixes</summary>

#### 🐛 Fixes

- **desktop**: opening Rung again on Windows shows the running app, 259
- **erlang**: a site model is stored a thousand to a statement, 261
- **erlang**: a system's stored tier is the tier enforced on it, 260

_2 other changes \(chores, docs, tests, refactors\)\._

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.48.2)

</details>

<details>
<summary>v3.48.1 · 2026-12-11 · 0 features, 3 fixes</summary>

#### 🐛 Fixes

- **s7**: one CPU keeps one key however its address is written, 258
- **erlang**: a site model past 12,000 elements is refused, 257
- **engine**: name the bridge's app from config, never a shell, 254

#### Performance

- **erlang**: foresight indexes a machine's moves by from and to, 255

_20 other changes \(chores, docs, tests, refactors\)\._

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.48.1)

</details>

<details>
<summary>v3.48.0 · 2026-12-10 · 2 features, 1 fix</summary>

#### ✨ Features

- **desktop**: adopt a different controller at a saved place, 250
- **scan**: name a different controller at a saved place, 250

#### 🐛 Fixes

- **s7**: key a CPU naming no serial by its order code and address, 248

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.48.0)

</details>

<details>
<summary>v3.47.3 · 2026-12-10 · 0 features, 1 fix</summary>

#### 🐛 Fixes

- **sidecar**: name the release to the edge on the engine link, 245

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.47.3)

</details>

<details>
<summary>v3.47.2 · 2026-12-09 · 0 features, 1 fix</summary>

#### 🐛 Fixes

- **ab**: reopen a session the controller ended, 242

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.47.2)

</details>

<details>
<summary>v3.47.1 · 2026-12-09 · 0 features, 1 fix</summary>

#### 🐛 Fixes

- **cip**: read an array member's masked atomic type, 241

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.47.1)

</details>

<details>
<summary>v3.47.0 · 2026-12-09 · 3 features, 3 fixes</summary>

#### ✨ Features

- **foresight**: the prompt reads the statements, 239
- **foresight**: screen keeps a tool citation on a statement, 239
- **foresight**: the tools answer the engine's statements, 239

#### 🐛 Fixes

- **cip**: pair a connected reply by its connection, 240
- **foresight**: cite a statement by its id and rungs, 239
- **foresight**: cite a statement's rungs with its id, 239

_4 other changes \(chores, docs, tests, refactors\)\._

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.47.0)

</details>

<details>
<summary>v3.46.0 · 2026-12-08 · 12 features, 16 fixes</summary>

#### ✨ Features

- **box**: engine rebuilds the engine and web in the running box, 232
- **chat**: the thread shows a voice note's transcript, 232
- **chat**: the turn reads a voice note's transcript as data, 232
- **box**: box\.py provisions and checks the transcriber, 232
- **box**: a transcriber in the box, shut in, 232
- **upload**: audio goes to TRANSCRIBE\_URL when set, 232
- **foresight**: the agent leaves departures and timing to the engine
- **foresight**: the engine reports departures and step timing
- **box**: TLS 1\.3 front and the gateway's filter
- **box**: services, the egress lock and its checks
- **box**: build and provision the Rung box image \(230 step 1\)
- **dev**: SEAT\_VENDORS names the vendors a seat's engine has

#### 🐛 Fixes

- **box**: lang\-clips opens the build proxy past the lock, 232
- **box**: no OpenAI key in the box's engine, 232
- **box**: stt\-fuzz names a file as a browser does, 232
- **box**: the transcriber's memory read where its slice is, 232
- **box**: the front waits 290 s on a chat upload, 232
- **web**: a recording's upload waits 300 s, 232
- **foresight**: a response pair's machine is captured too, 234
- **foresight**: a mutual wait with an outside escape, 234
- **foresight**: capture a machine when none is timed, 234
- **foresight**: a NUL in a run's answer keeps its findings, 238
- **upload**: a name a vendor forbids still attaches
- **ws**: a refusal reaches the user as plain text
- **box**: vendor\-reach's recased beta carries a bad value
- **sidecar**: a turn runs on an engine with no OpenAI key
- **upload**: an attachment goes to the engine's configured vendors
- **updates**: the bar wraps its title, never cut

_10 other changes \(chores, docs, tests, refactors\)\._

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.46.0)

</details>

<details>
<summary>v3.45.0 · 2026-12-05 · 7 features, 4 fixes</summary>

#### ✨ Features

- **shells**: What's new in both headers, before Profile
- **shells**: What's new, one component in both shells
- **updates**: /updates keeps its header in view
- **updates**: the bar in amber, taller, sliding in
- **updates**: posts back to September; git in a node helper
- **web**: /updates, and a bar naming the newest update
- **web**: eleven plain\-language updates, and the plan overlap check

#### 🐛 Fixes

- **desktop**: panel\.css back in step with the web's
- **updates**: the bar's link loads /updates as a full page
- **web**: the opening still fits its first screen with the bar
- **release**: pin the relay as it is on main

_5 other changes \(chores, docs, tests, refactors\)\._

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.45.0)

</details>

[Every release, with all its files](https://github.com/panalogy-lab/agent-rung-desktop/releases)

## Signed updates

Every update is signed with Agent Rung's key; an installed app refuses
any file that key did not sign\. This repository holds releases only\.
