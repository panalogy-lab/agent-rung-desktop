<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/whats-new-dark.svg">
  <img alt="Agent Rung desktop v3.57.0, released 2026-12-28, 1 version in testing" src="assets/whats-new-light.svg" width="880">
</picture>

# Agent Rung desktop releases

Installers for the Agent Rung desktop app, and the update feed
\(`latest.json`\) that installed apps read to update themselves\.

## Download v3\.57\.0

Released 2026-12-28\. The app needs an Agent Rung account to do anything\.

| Platform | Installer |
| --- | --- |
| macOS · Apple silicon | [Agent\.Rung\_3\.57\.0\_aarch64\.dmg](https://github.com/panalogy-lab/agent-rung-desktop/releases/download/v3.57.0/Agent.Rung_3.57.0_aarch64.dmg) |
| Windows · installer | [Agent\.Rung\_3\.57\.0\_x64\-setup\.exe](https://github.com/panalogy-lab/agent-rung-desktop/releases/download/v3.57.0/Agent.Rung_3.57.0_x64-setup.exe) |
| Windows · MSI | [Agent\.Rung\_3\.57\.0\_x64\_en\-US\.msi](https://github.com/panalogy-lab/agent-rung-desktop/releases/download/v3.57.0/Agent.Rung_3.57.0_x64_en-US.msi) |

## What's new in v3\.57\.0

### ✨ Features

- Rung keeps a map of the whole plant: each controller's logic cut into its machines, what each one reads and drives, and the devices beside them\.
- The map says what an output moves on the machine and, while Foresight is on, how often live readings showed it follow\.
- Rockwell function block sheets are now read, in searches, in the map and in answers to "what writes this tag"\.
- Calls in structured text are followed: Rung reads what a block or timer is given and what it writes\.
- What a Rockwell project calls its I/O points is used to name what they are\.
- A short document you add is read whole when the map is updated, and a longer one is searched; devices that only a document names are marked as not confirmed by the program\.

### 🐛 Fixes

- "What uses this tag" now goes by the logic itself, so it leaves out other tags with similar names and finds writes it used to miss\.
- An alias and the tag it stands for are treated as one tag\.
- A program's own tag is found by its short name, and Rung no longer calls a tag unused when its map only lacks it\.
- A document search returns the whole passage, so the last rows of a long table are no longer cut off\.
- A long question in chat keeps three times as much of what it has read before summarising it\.
- Foresight can now report equipment that departs from its map; such findings were being refused\.

## In testing

Newer builds being tested before one becomes the download above, newest first\.

<details>
<summary>v3.58.0 · 2026-12-29 · 6 features, 3 fixes</summary>

#### ✨ Features

- Foresight now looks for six kinds of plant problem on every run: the process, the whole line, what people changed, states the plant rarely enters, lost inputs and outputs, and one fault on many controllers\.
- The Foresight panel lists findings under those six, each with a line that says what the last run found, that nothing was shown, or why it was not checked\.
- Each run asks your connected Rockwell controllers whether the I/O modules their programs use are missing or faulted\.
- The same fault on controllers that run copies of one program is told once, for all of them\.
- Chat and a connected Claude can tell you which problem a finding shows and what the last run answered for each of the six\.
- Program faults, security and savings keep headings of their own, and findings from before this version stand under "Not sorted" until a run sees them again\.

#### 🐛 Fixes

- What Foresight could not read is no longer listed as a finding; the run's own line says it instead\.
- A finding stands under a problem only when values Rung read during that run show it\.
- The last run stays readable while Foresight is off, also after Rung's service restarts\.

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.58.0)

</details>

## Earlier versions

<details>
<summary>v3.56.1 · 2026-12-25 · 0 features, 3 fixes</summary>

#### 🐛 Fixes

- **model**: a call is one writer, an extraction is bounded
- **model**: a call Rung cannot read writes its operands
- **model**: a plain coil on a latch is told

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.56.1)

</details>

<details>
<summary>v3.56.0 · 2026-12-25 · 2 features, 2 fixes</summary>

#### ✨ Features

- **foresight**: a run names the machines it did not judge
- **engine**: JSON of the engine's own

#### 🐛 Fixes

- **model**: the sweep ends an extraction past its bound
- **model**: defects told only where no write gives a way

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.56.0)

</details>

<details>
<summary>v3.55.2 · 2026-12-23 · 0 features, 1 fix</summary>

#### 🐛 Fixes

- **shells**: a closed tour stays closed

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.55.2)

</details>

<details>
<summary>v3.55.1 · 2026-12-23 · 0 features, 1 fix</summary>

#### 🐛 Fixes

- **desktop**: only a press on the write read approves

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.55.1)

</details>

<details>
<summary>v3.55.0 · 2026-12-23 · 2 features, 1 fix</summary>

#### ✨ Features

- **rag**: Rung sends its own vectors
- **config**: settings from the environment alone

#### 🐛 Fixes

- **desktop**: no file turns a stand\-in PLC on

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.55.0)

</details>

<details>
<summary>v3.54.0 · 2026-12-23 · 4 features, 5 fixes</summary>

#### ✨ Features

- **io\-list**: Rung reads workbooks itself, bounded
- **rag**: Rung reads PDFs itself, within limits
- **foresight**: a run is told what missed means
- **scan**: a PLC with no mode is asked, put back

#### 🐛 Fixes

- **chat**: no message freezes or empties a page
- **foresight**: a missed scan is no change
- **preflight**: faults null is not read, mode fault is a fail
- **foresight**: a scan that read nothing new wakes no run
- **scan**: a PLC with no mode is asked, its faults not read

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.54.0)

</details>

<details>
<summary>v3.53.0 · 2026-12-22 · 2 features, 7 fixes</summary>

#### ✨ Features

- **engine**: a new socket gets the writes still waiting
- **relay**: \-\-reads\-only, \-\-connect\-only, \-\-sidecar\-log, secret

#### 🐛 Fixes

- **engine**: a rig's own force is no longer a PLC force
- **web**: only a refused sign\-in signs the user out
- **sidecar**: a turn the AI service refused says why
- **sidecar**: guard every request on the lab's controller list
- **relay**: \-\-connect\-only bounds every call naming an address
- **relay**: a timing capture and the logic signature are reads
- **relay**: \-\-connect\-only lists loopback for the rehearsal

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.53.0)

</details>

<details>
<summary>v3.52.0 · 2026-12-22 · 2 features, 1 fix</summary>

#### ✨ Features

- **web**: a controller that stopped answering shows Unhealthy
- **sidecar**: a dropped S7 or SLMP link reopens at the next read

#### 🐛 Fixes

- **sidecar**: a reset as a connection opens is named, not raw

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.52.0)

</details>

<details>
<summary>v3.51.0 · 2026-12-22 · 1 feature, 4 fixes</summary>

#### ✨ Features

- **consent**: a Select all box grants every listed system

#### 🐛 Fixes

- **desktop**: an update on Windows ends the old sidecar first
- **meter**: a run is priced at its model's own rates
- **foresight**: the check is told the time the run's bound leaves
- **foresight**: a check pass gets the calls its candidate cites

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.51.0)

</details>

<details>
<summary>v3.50.0 · 2026-12-14 · 6 features, 5 fixes</summary>

#### ✨ Features

- **agent**: the modeler reads its tools' shapes from the tools
- **agent**: preflight drops get\_rung and the scan's own rules
- **knowledge**: the Siemens controller check scans first
- **engine**: get\_fsm says it carries dominant\_condition\_checks
- **agent**: the hypothesis prompt keeps rules, tools say their use
- **engine**: the model tools say their own rules

#### 🐛 Fixes

- **foresight**: the engine's new names name no shell
- **panel**: Foresight says the desktop is on another site
- **foresight**: the desktop on another site is not this site's
- **session**: a Foresight request reaches only its own site
- **foresight**: a citation's detail may name its statement

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.50.0)

</details>

[Every release, with all its files](https://github.com/panalogy-lab/agent-rung-desktop/releases)

## Signed updates

Every update is signed with Agent Rung's key; an installed app refuses
any file that key did not sign\. This repository holds releases only\.
