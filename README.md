<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/whats-new-dark.svg">
  <img alt="Agent Rung desktop v3.60.0, released 2026-12-31, 1 version in testing" src="assets/whats-new-light.svg" width="880">
</picture>

# Agent Rung desktop releases

Installers for the Agent Rung desktop app, and the update feed
\(`latest.json`\) that installed apps read to update themselves\.

## Download v3\.60\.0

Released 2026-12-31\. The app needs an Agent Rung account to do anything\.

| Platform | Installer |
| --- | --- |
| macOS · Apple silicon | [Agent\.Rung\_3\.60\.0\_aarch64\.dmg](https://github.com/panalogy-lab/agent-rung-desktop/releases/download/v3.60.0/Agent.Rung_3.60.0_aarch64.dmg) |
| Windows · installer | [Agent\.Rung\_3\.60\.0\_x64\-setup\.exe](https://github.com/panalogy-lab/agent-rung-desktop/releases/download/v3.60.0/Agent.Rung_3.60.0_x64-setup.exe) |
| Windows · MSI | [Agent\.Rung\_3\.60\.0\_x64\_en\-US\.msi](https://github.com/panalogy-lab/agent-rung-desktop/releases/download/v3.60.0/Agent.Rung_3.60.0_x64_en-US.msi) |

## What's new in v3\.60\.0

### ✨ Features

- Rung on the web and Rung on this computer now show the same conversation: open a chat, start one or ask a question in either, and the other shows it at once, with its progress and its answer\.
- Opened later, Rung starts on the chat you last had open, on either\.
- What you typed or attached but had not sent stays with the chat you wrote it in\.

### 🐛 Fixes

- A chat opens at its latest messages\.
- Rung no longer says an untouched Rockwell controller runs logic that differs from its file when the controller lists certain add\-on instructions\.
- Foresight's line about its last run no longer names the AI model\.

## In testing

Newer builds being tested before one becomes the download above, newest first\.

<details>
<summary>v3.61.0 · 2026-12-31 · 0 features, 8 fixes</summary>

#### 🐛 Fixes

- After you upload a program, a tag export or an I/O list, Rung says so on that card, with any tip, instead of opening a window over the app\.
- A question about a file you picked, a typed name or an error stays with the site it belongs to: change site and the cards start afresh\.
- Typing a company, site or controller name now narrows the list to the names that match, a whole name included\.
- When a file cannot be removed, the card says why and the file stays listed\.
- When the connection drops, the app says "Rung could not be reached" instead of the browser's own error\.
- Screen readers read the chat field by one steady name, and Foresight's panel has a single control for closing it\.
- On Windows, a Rung installed with the setup file now updates itself without asking for an administrator\.
- If you installed 3\.57\.0 to 3\.60\.0 with the setup file, run this version's setup file once, and if an update has asked for an administrator, have one uninstall Agent Rung first\.

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.61.0)

</details>

## Earlier versions

<details>
<summary>v3.59.0 · 2026-12-29 · 8 features, 1 fix</summary>

#### ✨ Features

- Foresight now asks your connected Siemens and Mitsubishi controllers, too, whether their I/O modules and remote stations are missing or faulted\.
- On a Siemens S7\-300 or S7\-400, Rung reads the controller's own list of racks, stations and modules: working, faulty, not connected or switched off\.
- On a Siemens S7\-1200 or S7\-1500, Rung reads the status lists your program fills with DeviceStates or ModuleStates, found in the TIA Portal export you upload\.
- On a Mitsubishi Q, L or iQ\-R, Rung reads the controller's own module and fuse error flags\.
- A controller that gives no such list is named as not read, with the reason and, on Siemens, what to add to its program\.
- Chat and a connected Claude can ask for the module list of a Siemens or Mitsubishi controller, as they already could for Rockwell\.
- Rung reads the data blocks in a TIA Portal export: each block's number and, where it is not optimized, the address of each value in it\.
- The Siemens and Mitsubishi readings are tested against simulated controllers, not yet on real ones: check a first result on the controller itself\.

#### 🐛 Fixes

- A finding that names a Siemens tag in quotes, or a tag with spaces in its name, is no longer refused\.

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.59.0)

</details>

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

<details>
<summary>v3.57.0 · 2026-12-28 · 6 features, 6 fixes</summary>

#### ✨ Features

- Rung keeps a map of the whole plant: each controller's logic cut into its machines, what each one reads and drives, and the devices beside them\.
- The map says what an output moves on the machine and, while Foresight is on, how often live readings showed it follow\.
- Rockwell function block sheets are now read, in searches, in the map and in answers to "what writes this tag"\.
- Calls in structured text are followed: Rung reads what a block or timer is given and what it writes\.
- What a Rockwell project calls its I/O points is used to name what they are\.
- A short document you add is read whole when the map is updated, and a longer one is searched; devices that only a document names are marked as not confirmed by the program\.

#### 🐛 Fixes

- "What uses this tag" now goes by the logic itself, so it leaves out other tags with similar names and finds writes it used to miss\.
- An alias and the tag it stands for are treated as one tag\.
- A program's own tag is found by its short name, and Rung no longer calls a tag unused when its map only lacks it\.
- A document search returns the whole passage, so the last rows of a long table are no longer cut off\.
- A long question in chat keeps three times as much of what it has read before summarising it\.
- Foresight can now report equipment that departs from its map; such findings were being refused\.

[Release page and every file](https://github.com/panalogy-lab/agent-rung-desktop/releases/tag/v3.57.0)

</details>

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

[Every release, with all its files](https://github.com/panalogy-lab/agent-rung-desktop/releases)

## Signed updates

Every update is signed with Agent Rung's key; an installed app refuses
any file that key did not sign\. This repository holds releases only\.
