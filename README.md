<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/whats-new-dark.svg">
  <img alt="Agent Rung desktop v3.56.1, released 2026-12-25, 1 version in testing" src="assets/whats-new-light.svg" width="880">
</picture>

# Agent Rung desktop releases

Installers for the Agent Rung desktop app, and the update feed
\(`latest.json`\) that installed apps read to update themselves\.

## Download v3\.56\.1

Released 2026-12-25\. The app needs an Agent Rung account to do anything\.

| Platform | Installer |
| --- | --- |
| macOS · Apple silicon | [Agent\.Rung\_3\.56\.1\_aarch64\.dmg](https://github.com/panalogy-lab/agent-rung-desktop/releases/download/v3.56.1/Agent.Rung_3.56.1_aarch64.dmg) |
| Windows · installer | [Agent\.Rung\_3\.56\.1\_x64\-setup\.exe](https://github.com/panalogy-lab/agent-rung-desktop/releases/download/v3.56.1/Agent.Rung_3.56.1_x64-setup.exe) |
| Windows · MSI | [Agent\.Rung\_3\.56\.1\_x64\_en\-US\.msi](https://github.com/panalogy-lab/agent-rung-desktop/releases/download/v3.56.1/Agent.Rung_3.56.1_x64_en-US.msi) |

## What's new in v3\.56\.1

### 🐛 Fixes

- **model**: a call is one writer, an extraction is bounded, 290
- **model**: a call Rung cannot read writes its operands, 290
- **model**: a plain coil on a latch is told, 290

## In testing

Newer builds being tested before one becomes the download above, newest first\.

<details>
<summary>v3.57.0 · 2026-12-28 · 23 features, 15 fixes</summary>

#### ✨ Features

- **release**: sign and publish from Son's Mac, 305
- **release**: build Windows on the lab laptop, 305
- **release**: run every suite with one command, 305
- **model**: say which tags no address is given for, 302
- **model**: read what a call is given and writes, 302
- **model**: cut a program at its machines, 301
- **model**: the page tells both counts, 300
- **model**: count each move both ways, 300
- **model**: show how often effects followed, 299
- **model**: outputs one rung switches together, 299
- **foresight**: a capture counts its relations, 299
- **foresight**: read the pairs, count each scan, 299
- **model**: count how each effect followed, 299
- **model**: give the modeler its outputs' rungs, 298
- **model**: read what I/O points are called, 298
- **model**: the modeler says what outputs move, 298
- **model**: answers say what a tag moves, 298
- **model**: what an output moves, held and stored, 298
- **tools**: sheets answer who writes a tag, 296
- **model**: the map reads function block sheets, 296
- **parser**: function block sheets are read, 296
- **model**: a new document is read whole, 293
- **model**: a map of the whole plant, 291

#### 🐛 Fixes

- **release**: empty the laptop's build folders whole, 305
- **model**: give a map's store a hold of its own, 302
- **model**: read text's bits and copied inputs, 302
- **model**: hold the plant's page to its bytes, 301
- **model**: cut small machines apart, end cleanly, 301
- **model**: an alias and its target are one tag, 298
- **tools**: a tag's uses are told by the logic, 297
- **model**: a cut block names its routine's type, 296
- **foresight**: a departure is cited by its id, 295
- **runner**: no setting undoes the threshold, 294
- **docs**: a search answers whole passages, 293
- **model**: devices leave a program its room, 293
- **runner**: a chat run keeps what it read, 294
- **model**: a tag is found as its rungs spell it, 291
- **model**: a tag the map lacks is not called absent, 291

_13 other changes \(chores, docs, tests, refactors\)\._

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.57.0)

</details>

## Earlier versions

<details>
<summary>v3.56.0 · 2026-12-25 · 2 features, 2 fixes</summary>

#### ✨ Features

- **foresight**: a run names the machines it did not judge, 290
- **engine**: JSON of the engine's own, 289

#### 🐛 Fixes

- **model**: the sweep ends an extraction past its bound, 290
- **model**: defects told only where no write gives a way, 290

_2 other changes \(chores, docs, tests, refactors\)\._

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.56.0)

</details>

<details>
<summary>v3.55.2 · 2026-12-23 · 0 features, 1 fix</summary>

#### 🐛 Fixes

- **shells**: a closed tour stays closed, 287

_2 other changes \(chores, docs, tests, refactors\)\._

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.55.2)

</details>

<details>
<summary>v3.55.1 · 2026-12-23 · 0 features, 1 fix</summary>

#### 🐛 Fixes

- **desktop**: only a press on the write read approves, 288

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.55.1)

</details>

<details>
<summary>v3.55.0 · 2026-12-23 · 2 features, 1 fix</summary>

#### ✨ Features

- **rag**: Rung sends its own vectors, 286
- **config**: settings from the environment alone, 286

#### 🐛 Fixes

- **desktop**: no file turns a stand\-in PLC on, 286

_1 other change \(chores, docs, tests, refactors\)\._

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.55.0)

</details>

<details>
<summary>v3.54.0 · 2026-12-23 · 4 features, 5 fixes</summary>

#### ✨ Features

- **io\-list**: Rung reads workbooks itself, bounded, 284
- **rag**: Rung reads PDFs itself, within limits, 282
- **foresight**: a run is told what missed means, 281
- **scan**: a PLC with no mode is asked, put back, 280

#### 🐛 Fixes

- **chat**: no message freezes or empties a page, 285
- **foresight**: a missed scan is no change, 281
- **preflight**: faults null is not read, mode fault is a fail, 280
- **foresight**: a scan that read nothing new wakes no run, 280
- **scan**: a PLC with no mode is asked, its faults not read, 280

_7 other changes \(chores, docs, tests, refactors\)\._

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.54.0)

</details>

<details>
<summary>v3.53.0 · 2026-12-22 · 4 features, 9 fixes</summary>

#### ✨ Features

- **engine**: a new socket gets the writes still waiting, 278
- **lab**: read an S7 CPU that lists no blocks by address, 184
- **lab**: lab\_bridge\.py brings up and reads the lab
- **relay**: \-\-reads\-only, \-\-connect\-only, \-\-sidecar\-log, secret

#### 🐛 Fixes

- **engine**: a rig's own force is no longer a PLC force, 279
- **web**: only a refused sign\-in signs the user out, 278
- **release**: pin the relay as the lab bridge leaves it, 184
- **sidecar**: a turn the AI service refused says why, 276
- **lab**: read a siemens row over S7comm on 102 by default, 184
- **sidecar**: guard every request on the lab's controller list, 243
- **relay**: \-\-connect\-only bounds every call naming an address, 243
- **relay**: a timing capture and the logic signature are reads, 184
- **relay**: \-\-connect\-only lists loopback for the rehearsal

_5 other changes \(chores, docs, tests, refactors\)\._

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.53.0)

</details>

<details>
<summary>v3.52.0 · 2026-12-22 · 2 features, 1 fix</summary>

#### ✨ Features

- **web**: a controller that stopped answering shows Unhealthy, 275
- **sidecar**: a dropped S7 or SLMP link reopens at the next read, 275

#### 🐛 Fixes

- **sidecar**: a reset as a connection opens is named, not raw, 275

_1 other change \(chores, docs, tests, refactors\)\._

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.52.0)

</details>

<details>
<summary>v3.51.0 · 2026-12-22 · 1 feature, 5 fixes</summary>

#### ✨ Features

- **consent**: a Select all box grants every listed system, 273

#### 🐛 Fixes

- **desktop**: an update on Windows ends the old sidecar first, 274
- **e2e**: the chat check reads a verdict label with a scope, 272
- **meter**: a run is priced at its model's own rates, 272
- **foresight**: the check is told the time the run's bound leaves, 271
- **foresight**: a check pass gets the calls its candidate cites, 271

_2 other changes \(chores, docs, tests, refactors\)\._

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.51.0)

</details>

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

<details>
<summary>v3.49.1 · 2026-12-13 · 0 features, 1 fix</summary>

#### 🐛 Fixes

- **sidecar**: an answered listing reads MB0 before a green lamp, 265

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.49.1)

</details>

[Every release, with all its files](https://github.com/panalogy-lab/agent-rung-desktop/releases)

## Signed updates

Every update is signed with Agent Rung's key; an installed app refuses
any file that key did not sign\. This repository holds releases only\.
