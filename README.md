# 🛡️ SOAR-EDR Automation Lab — Detecting LaZagne Credential Access with LimaCharlie

<div align="center">

![LimaCharlie](https://img.shields.io/badge/LimaCharlie-EDR-2563EB?style=for-the-badge)
![SOAR](https://img.shields.io/badge/SOAR-Tines%20%2B%20Slack-7C3AED?style=for-the-badge)
![Windows](https://img.shields.io/badge/Windows-Server-0078D4?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge)
![DFIR](https://img.shields.io/badge/DFIR-SOC%20Analyst-red?style=for-the-badge)

**A hands-on EDR + SOAR project (Parts 1–3 of 5) — from playbook design to a working Detection & Response rule that catches a real credential-access tool in action.**

![SOAR-EDR Playbook Workflow](assets/soar-edr-workflow.png)

*Figure 1: The SOAR-EDR playbook designed in Part 1 — LimaCharlie detects LaZagne, Tines alerts Slack + Email, and prompts for host isolation.*

</div>

---

## 📋 Table of Contents

- [TL;DR](#-tldr)
- [Project Objectives](#-project-objectives)
- [Architecture & Workflow](#-architecture--workflow)
- [Tech Stack](#-tech-stack)
- [Lab Environment](#-lab-environment)
- [Part 1 — Playbook Design (draw.io)](#-part-1--playbook-design-drawio)
- [Part 2 — LimaCharlie Setup](#-part-2--limacharlie-setup)
  - [2.1 Create Organization](#21-create-organization)
  - [2.2 Create Installation Key](#22-create-installation-key)
  - [2.3 Install the EDR Agent](#23-install-the-edr-agent)
  - [2.4 Verify Sensor is Online](#24-verify-sensor-is-online)
  - [2.5 Explore the Sensor: Network & Live Feed](#25-explore-the-sensor-network--live-feed)
- [Part 3 — LaZagne Telemetry & Detection Rule](#-part-3--lazagne-telemetry--detection-rule)
  - [3.1 Research LaZagne](#31-research-lazagne)
  - [3.2 Execute LaZagne on the Endpoint](#32-execute-lazagne-on-the-endpoint)
  - [3.3 Find the Event in LimaCharlie Timeline](#33-find-the-event-in-limacharlie-timeline)
  - [3.4 Build the Detection & Response Rule](#34-build-the-detection--response-rule)
  - [3.5 Test the Rule — 4/4 True](#35-test-the-rule--44-true)
- [Detection Logic Explained](#-detection-logic-explained)
- [Results](#-results)
- [Skills & Tools Gained](#-skills--tools-gained)
- [Challenges & Lessons Learned](#-challenges--lessons-learned)
- [Future Work — Parts 4 & 5](#-future-work--parts-4--5)
- [How to Replicate This Lab](#-how-to-replicate-this-lab)
- [Repository Structure](#-repository-structure)
- [Ethical Use & Disclaimer](#-ethical-use--disclaimer)
- [Author](#-author)
- [References](#-references)

---

## ⚡ TL;DR

I built a **SOAR-EDR lab** where a Windows endpoint is enrolled into **LimaCharlie EDR**, a credential-access tool (**LaZagne**) is executed, and a custom **Detection & Response (D&R) rule** I wrote catches it in real time.

- ✅ Designed the full playbook first in draw.io (Part 1)
- ✅ Set up LimaCharlie org + installed the Windows sensor via PowerShell (Part 2)
- ✅ Generated LaZagne telemetry and verified it in the Timeline (Part 3)
- ✅ Wrote, tested, and validated a D&R rule — **4 operations evaluated, all `true`**

> This repo documents Parts 1–3 with real screenshots at every step, the exact rule in YAML, and the test event — so you can follow along or reuse the rule in your own lab.

---

## 🎯 Project Objectives

1. **Design before building** — create a SOAR playbook workflow that defines what the automation *should* do.
2. **Deploy an EDR** — install and enroll a Windows machine into LimaCharlie and confirm live telemetry.
3. **Generate adversary telemetry** — safely execute LaZagne in an isolated lab VM.
4. **Write a detection** — build a LimaCharlie D&R rule that detects LaZagne by file path, command line, and hash.
5. **Test rigorously** — use LimaCharlie's *Test Event* feature to validate the rule before going live.
6. **Prepare for automation** — structure the detection so it can be pushed to Tines → Slack + Email in Parts 4–5.

---

## 🏗️ Architecture & Workflow

```mermaid
flowchart TD
    A[User runs LaZagne.exe] --> B[Windows endpoint infected<br/>Windows lab VM]
    B --> C[LimaCharlie EDR Sensor<br/>NEW_PROCESS event]
    C --> D[LimaCharlie D&R Rule<br/>Prapul - Hack Tool - LaZagne]
    D --> E[Tines SOAR<br/>receives detection alert]
    E --> F[Slack message<br/>Time, Hostname, Source IP,<br/>Command Line, File Path,<br/>Sensor ID, Detection Link]
    E --> G[Email alert<br/>same details for SOC audit]
    E --> H{User prompt:<br/>Isolate machine?}
    H -- Yes --> I[LimaCharlie isolates host]
    I --> J[Slack: Computer has been isolated]
    H -- No --> K[Slack: Computer was not isolated<br/>please investigate]
```

**Color legend (from the original draw.io design):**
- 🔵 Blue = LimaCharlie EDR
- 🟣 Purple = Tines SOAR
- 🔴 Red = Slack
- 🟢 Green = Email
- 🟡 Yellow = User decision

The workflow image at the top of this README is the cleaned-up version of that draw.io diagram.

---

## 🧰 Tech Stack

| Component | Tool / Version | Purpose |
|---|---|---|
| EDR Platform | LimaCharlie (cloud) | Endpoint telemetry, detection & response, host isolation |
| SOAR (planned) | Tines | Automation playbook — alerts & user prompt |
| ChatOps (planned) | Slack | Real-time SOC alerts + isolation status |
| Endpoint OS | Windows Server / Windows 10 VM | Victim / target machine |
| Adversary Tool | LaZagne v2.4.7 | Open-source credential recovery — generates detection telemetry |
| Cloud / Lab Host | Vultr / VirtualBox VM | Isolated lab environment |
| Diagramming | draw.io | Playbook workflow design |
| Shell | PowerShell (Admin) | Agent install + LaZagne execution |
| Rule Format | LimaCharlie D&R YAML | Detection logic (`detect` + `respond`) |

---

## 🖥️ Lab Environment

| Item | Detail |
|---|---|
| LimaCharlie Org | `Prapul-SOAREDR` — Data residency: India region |
| Installation Key | `prapul-soaredr-project` *(actual key redacted — never publish keys)* |
| Target Host | Windows lab VM *(hostname redacted)* |
| Sensor ID | *[Redacted — visible only in your LimaCharlie console]* |
| Network | Isolated lab VM *(private/public IPs redacted)* |
| LaZagne Path | `C:\Users\<user>\Downloads\LaZagne.exe` |
| LaZagne Version | 2.4.7 |
| LaZagne Hash | See `rules/lazagne-detection-rule.yaml` — replace with your own binary's hash via `Get-FileHash` |

> All activity was performed in an isolated lab VM. No real credentials were targeted.
> **Privacy note:** Sensor IDs, IP addresses, and hostnames from the lab are intentionally redacted in this public repo. The LaZagne SHA256 in the rule file is the hash of the public open-source v2.4.7 binary — it is not a secret.

---

## 📐 Part 1 — Playbook Design (draw.io)

Before touching any tool, I mapped the automation on paper (well, draw.io):

1. **Trigger:** LimaCharlie detects a hack tool (LaZagne).
2. **Alert:** LimaCharlie sends the detection to Tines.
3. **Notify:** Tines sends a Slack message **and** an email containing:
   - Time of detection
   - Computer name (hostname)
   - Source IP (external IP)
   - Process command line
   - File path
   - Sensor ID
   - Link to the detection (if applicable)
4. **Decide:** Tines prompts the analyst — *“Do you want to isolate this machine?”*
   - **Yes** → LimaCharlie auto-isolates the host → Slack: *“Computer has been isolated”* + isolation status
   - **No** → Slack: *“Computer was not isolated, please investigate”*

**Key lesson from Part 1:** Workflows don't need to be pretty. The goal is to organize your thinking first, then build. You can polish the diagram later — especially if you're presenting to a client.

![Original draw.io Playbook Workflow](screenshots/00-drawio-playbook-workflow.png)

*Screenshot 0: My original draw.io playbook — `soar edr playbook` → PC detects hack tool → LimaCharlie → Detection → Tines → Slack + Email (message with details: time, computer name, source IP, cmd line, file path, sensor ID, link to detection) → User Prompt → Yes = LimaCharlie isolates machine / No = Slack "computer was not isolated, please investigate".*

The cleaned-up version of this diagram is shown in [Figure 1](#-architecture--workflow) at the top of this README and in `assets/soar-edr-workflow.png`. The original draw.io export is also saved as `assets/drawio-playbook-original.png`.

---

## 🔧 Part 2 — LimaCharlie Setup

### 2.1 Create Organization

Signed up at [limacharlie.io](https://limacharlie.io) and created a demo organization.

- **Name:** `Prapul-SOAREDR`
- **Data Residency Region:** India

![Create Organization](screenshots/01-create-organization.png)

*Screenshot 1: Creating the LimaCharlie organization `Prapul-SOAREDR` with India data residency. The demo org comes pre-loaded with sample rules and sample security events to explore.*

### 2.2 Create Installation Key

Under **Sensors → Installation Keys**, created a dedicated key for this project so the sensor enrollment is traceable and can be revoked later.

- **Description:** `prapul-soaredr-project`

![Installation Keys](screenshots/02-installation-key.png)

*Screenshot 2: Installation Keys page showing the `prapul-soaredr-project` key with Sensor Key, Chrome Key, and Adapter Key ready to copy.*

### 2.3 Install the EDR Agent

On the Windows target, downloaded the **Windows 64-bit EDR sensor** (`lcore.exe`) from LimaCharlie's Center Downloads, then installed it from an **Administrator PowerShell** in the Downloads folder:

```powershell
cd C:\Users\target\Downloads
.\lcore.exe -i <INSTALLATION_KEY>
```

![Agent Installed Successfully](screenshots/03-agent-installed-successfully.png)

*Screenshot 3: LimaCharlie Agent Installer output — `*** SUCCESS — Agent installed successfully!` The ASCII LimaCharlie logo confirms the installer ran cleanly.*

> 💡 The `-i` flag takes the installation key. Within a couple of seconds the agent registers itself with the org.

### 2.4 Verify Sensor is Online

Back in the LimaCharlie console → **Sensors → Sensors List**. The Windows machine `Windows lab VM` appeared and is **Online** (green tick), with Last Seen timestamp updating live.

![Sensors List](screenshots/04-sensors-list-online.png)

*Screenshot 4: Sensors List — `Windows lab VM` (Windows) is online. The other two entries (`ext-yara`, `demo-data-loader`) are LimaCharlie's built-in demo sensors.*

### 2.5 Explore the Sensor: Network & Live Feed

Once enrolled, I explored what telemetry the sensor provides — this is the data a SOC analyst pivots on during an investigation:

**Network view** — every listening / established connection with process, local IP/port, protocol, foreign IP/port, state, and process hash. Perfect for spotting a suspicious process talking to an external IP.

![Network View](screenshots/05-sensor-network-view.png)

*Screenshot 5: Sensor → Network. Examples: `svchost.exe` listening on 135/3389 (RDP), `lsass.exe`, `wininit.exe` — each with its process hash.*

**Live Feed** — real-time stream of events as they happen on the endpoint: `CODE_IDENTITY`, `NEW_PROCESS`, `DNS_REQUEST`, etc.

![Live Feed](screenshots/06-sensor-live-feed.png)

*Screenshot 6: Sensor → Live Feed showing live `NEW_PROCESS` and `DNS_REQUEST` events with timestamps — proof the sensor is generating events continuously.*

Other sensor views I verified during the lab (not all screenshotted): **Timeline, Processes, File System, AutoRuns (persistence), Packages, Services, Users, Console (remote commands), Integrity Monitoring (FIM), Drivers, Detections.**

---

## 🎯 Part 3 — LaZagne Telemetry & Detection Rule

### 3.1 Research LaZagne

LaZagne is an **open-source credential-recovery tool** by Alessandro Zanni. It extracts stored passwords from browsers, email clients, databases, Wi-Fi configs, and password managers across Windows, macOS, and Linux. It's widely used in penetration testing — and abused by threat actors for post-exploitation credential theft. That's exactly why it's a great detection target.

![LaZagne Research](screenshots/07-lazagne-research.png)

*Screenshot 7: Researching LaZagne — open-source credential-recovery tool, 30+ modules, standalone executable or in-memory Python script.*

![LaZagne GitHub](screenshots/08-lazagne-github-repo.png)

*Screenshot 8: Official GitHub repo `AlessandroZ/LaZagne` — Release v2.4.7 (latest). Downloaded `LaZagne.exe` from Releases.*

### 3.2 Execute LaZagne on the Endpoint

After disabling Windows Defender Real-time Protection (so the lab tool isn't blocked — standard practice in a controlled lab), I ran LaZagne from PowerShell:

```powershell
cd C:\Users\target\Downloads
.\LaZagne.exe
.\LaZagne.exe -v        # version check
```

![LaZagne Execution](screenshots/09-lazagne-execution-powershell.png)

*Screenshot 9: LaZagne execution in PowerShell — `The LaZagne Project ! BANG BANG !`, `[+] 0 passwords have been found` (expected on a clean lab VM), Version 2.4.7.*

> ⚠️ **Lab safety:** Run adversary tools only in an isolated VM with no real credentials, no shared folders, and host-only / NAT networking. Disable Defender only inside the lab.

### 3.3 Find the Event in LimaCharlie Timeline

In LimaCharlie → Sensor → **Timeline**, I searched for `laz` and immediately found the `NEW_PROCESS` events for `LaZagne.exe` (PID 604 / 8124), with full path, command line, and user `TARGET-PC\target`.

![Timeline Search](screenshots/10-timeline-search-lazagne.png)

*Screenshot 10: Timeline search for `laz` — `NEW_PROCESS` events for `LaZagne.exe` at `C:\Users\target\Downloads\LaZagne.exe`, user `TARGET-PC\target`.*

Clicking the event opened the full JSON detail — everything an analyst needs: file path, hash, parent process (`cmd.exe`), command line, memory usage, security ID, hostname, internal/external IP, and routing info.

![Timeline Event Details](screenshots/11-timeline-event-details.png)

*Screenshot 11: Full event detail for the LaZagne `NEW_PROCESS` — `FILE_PATH`, `HASH`, `COMMAND_LINE: "LaZagne.exe"`, parent `cmd.exe`, hostname `Windows lab VM`.*

**Key fields I extracted for the rule:**
- `event/FILE_PATH` → `C:\Users\target\Downloads\LaZagne.exe`
- `event/COMMAND_LINE` → `LaZagne.exe` (and `all` when run as `LaZagne.exe all`)
- `event/HASH` → SHA256 of the LaZagne binary (see rule file)
- Event type → `NEW_PROCESS`

### 3.4 Build the Detection & Response Rule

**Pro tip I used:** Don't build a rule from scratch. I copied an existing LimaCharlie GitHub rule for *Windows Process Creation / Credential Dumping*, then modified it to fit LaZagne. Following an existing rule teaches you the correct field names and format much faster.

The full rule is in [`rules/lazagne-detection-rule.yaml`](rules/lazagne-detection-rule.yaml). The `detect` block looks like this:

![Detection Rule Editor](screenshots/14-detection-rule-editor.png)

*Screenshot 12: LimaCharlie D&R rule editor — `Specify Events for Detection`. Events: `NEW_PROCESS` + `EXISTING_PROCESS`, `op: and`, Windows check, and the `or` block with 4 LaZagne criteria.*

```yaml
detect:
  events:
    - NEW_PROCESS
    - EXISTING_PROCESS
  op: and
  rules:
    - op: is windows
    - op: or
      rules:
        - case sensitive: false
          op: ends with
          path: event/FILE_PATH
          value: lazagne.exe
        - case sensitive: false
          op: ends with
          path: event/COMMAND_LINE
          value: all
        - case sensitive: false
          op: contains
          path: event/COMMAND_LINE
          value: lazagne
        - case sensitive: false
          op: is
          path: event/HASH
          value: dc06d62ee95062e714f2566c95b8edaabfd387023b1bf98a09078b84097d5268
respond:
  action: report
  metadata:
    author: Prapul
    description: Detects LaZagne - SOAR EDR tool
    severity: medium
    tags:
      - credential access
    name: Prapul - Hack Tool - LaZagne [SOAR EDR]
```

### 3.5 Test the Rule — 4/4 True

LimaCharlie lets you **test a rule against a real event** before saving. I pasted the copied LaZagne event JSON into *Test this rule → Try an event*:

![Test Rule - Paste Event](screenshots/12-test-rule-paste-event.png)

*Screenshot 13: Test this rule — pasted LaZagne event JSON (`FILE_PATH`, `HASH`, `COMMAND_LINE`, parent process).*

![Test Rule - Routing](screenshots/13-test-rule-event-routing.png)

*Screenshot 14: Same test event scrolled — routing block with `event_type: NEW_PROCESS`, hostname, internal IP `[redacted private IP]`, external IP `[redacted public IP]`.*

Then clicked **Test Event**:

![Test Event Result](screenshots/15-test-event-result-4-true.png)

*Screenshot 15: ✅ Match — 4 operations evaluated, all `true`: (1) is windows, (2) file path ends with lazagne.exe, (3) the OR block, (4) the full AND. The rule works.*

After the test passed, I saved the rule as **`Prapul - Hack Tool - LaZagne [SOAR EDR]`** and re-ran `LaZagne.exe all` on the endpoint. The detection fired in the **Detections** tab with the command line, file path, hash, hostname, external IP, and a link back to the event — exactly the fields the Tines playbook (Parts 4–5) will consume.

---

## 🧠 Detection Logic Explained

In plain English:

> **The event type must be `NEW_PROCESS` or `EXISTING_PROCESS` AND must be on Windows, AND at least one of these must be true:**
> 1. File path ends with `lazagne.exe` (case-insensitive)
> 2. Command line ends with `all` (e.g. `LaZagne.exe all`)
> 3. Command line contains `lazagne`
> 4. File hash equals the known LaZagne hash

| # | Operator | Path | Value | Why |
|---|---|---|---|---|
| 1 | `ends with` | `event/FILE_PATH` | `lazagne.exe` | Catches the binary wherever it's dropped |
| 2 | `ends with` | `event/COMMAND_LINE` | `all` | Catches `LaZagne.exe all` full-extraction runs |
| 3 | `contains` | `event/COMMAND_LINE` | `lazagne` | Catches renamed / argument variations |
| 4 | `is` | `event/HASH` | `<sha256>` | Precise match on the known binary |

**Why `case sensitive: false`?** Windows paths are case-insensitive — `LaZagne.exe`, `lazagne.exe`, and `LAZAGNE.EXE` are the same file. Without it, you'd miss detections.

**Known limitation (documented honestly):** Criterion 2 (`command line ends with all`) can false-positive on things like `ipconfig /all`. In a real SOC I'd tighten it to `command line contains lazagne AND ends with all`, or drop it in favor of the hash + file-path checks. For this lab it demonstrates the OR logic clearly.

---

## ✅ Results

| Check | Result |
|---|---|
| LimaCharlie org created | ✅ `Prapul-SOAREDR` (India) |
| Installation key created | ✅ `prapul-soaredr-project` |
| Agent installed | ✅ `Agent installed successfully!` |
| Sensor online & streaming | ✅ `Windows lab VM` — Live Feed + Network active |
| LaZagne executed | ✅ v2.4.7, `NEW_PROCESS` captured in Timeline |
| D&R rule tested | ✅ **4/4 operations `true`** |
| Detection fired live | ✅ Appears in Detections tab with full context |

---

## 🛠️ Skills & Tools Gained

- **EDR Operations** — LimaCharlie sensor enrollment, Timeline, Live Feed, Network, Processes, File System, AutoRuns
- **Detection Engineering** — Writing D&R rules in YAML, operators (`and`/`or`/`is`/`contains`/`ends with`), field paths (`event/FILE_PATH`, `event/HASH`, `event/COMMAND_LINE`)
- **Rule Testing** — LimaCharlie *Test Event* / test suite workflow
- **SOAR Design** — Playbook-first thinking with draw.io; designing alert → prompt → isolate flows
- **DFIR Fundamentals** — Process trees, parent/child relationships, hash analysis, timeline pivoting
- **Lab Safety** — Isolated VM, Defender handling, ethical adversary emulation
- **PowerShell** — Admin execution, directory navigation, agent installation

---

## ⚠️ Challenges & Lessons Learned

1. **Don't build rules from scratch.** Copying an existing GitHub D&R rule and modifying it is faster and teaches correct field names. This was the single biggest accelerator.
2. **Indentation is logic.** In LimaCharlie YAML, the lines under `op: or` define what belongs to that OR block. Misaligned indentation = a rule that silently never fires.
3. **Case sensitivity matters.** Always set `case sensitive: false` for Windows file paths.
4. **Test before you save.** The *Test Event* feature caught logic errors in seconds — use it every time.
5. **Design the playbook first.** 30 minutes in draw.io saved hours of confusion later. Ugly but clear beats pretty but vague.
6. **False positives are a design choice.** Document them (like `ends with all`) and plan how you'd tune them in production.

---

## 🔮 Future Work — Parts 4 & 5

This repo covers **Parts 1–3**. The natural next steps (from the original 5-part series):

- **Part 4:** Configure LimaCharlie **Outputs** to push detections to **Tines** via webhook; build the Tines story that sends Slack + Email with the 7 fields defined in Part 1.
- **Part 5:** Add the **user prompt** step in Tines — on *Yes*, call LimaCharlie's isolation API; on *No*, post the "please investigate" Slack message. Then run an end-to-end test: execute LaZagne → get Slack alert → approve isolation → verify host is quarantined.

The detection rule in this repo is already structured to feed that automation — every field Tines needs is present in the detection.

---

## 🚀 How to Replicate This Lab

1. **Sign up** at [limacharlie.io](https://limacharlie.io) → Create organization (choose your region).
2. **Create an installation key** under Sensors → Installation Keys.
3. **Prepare a Windows VM** (Vultr, VirtualBox, Hyper-V — any isolated VM with internet). Snapshot it first!
4. **Download the Windows sensor** from Center Downloads → install as Admin:
   ```powershell
   .\lcore.exe -i <YOUR_INSTALLATION_KEY>
   ```
5. **Verify** the sensor appears in Sensors List and Live Feed is streaming.
6. **Download LaZagne** from [github.com/AlessandroZ/LaZagne/releases](https://github.com/AlessandroZ/LaZagne/releases) (lab use only).
7. **Execute** `.\LaZagne.exe` in PowerShell and find the `NEW_PROCESS` event in Timeline.
8. **Create the D&R rule** — copy [`rules/lazagne-detection-rule.yaml`](rules/lazagne-detection-rule.yaml), update the hash to match your binary (`Get-FileHash .\LaZagne.exe`), paste it into Automation → D&R Rules.
9. **Test** with *Test Event* using your copied event JSON — aim for all `true`.
10. **Save & re-run** LaZagne — watch the detection fire in the Detections tab. 🎉

---

## 📁 Repository Structure

```
Prapul-SOAREDR/
├── README.md                              # This file — full project walkthrough
├── LICENSE                                # MIT License
├── .gitignore
├── assets/
│   ├── soar-edr-workflow.png              # Cleaned-up playbook workflow diagram (Part 1)
│   └── drawio-playbook-original.png       # Original draw.io screenshot
├── docs/
│   ├── playbook.md                        # Detailed playbook design notes
│   └── LinkedIn-Post.md                   # Ready-to-post LinkedIn write-up
├── rules/
│   ├── lazagne-detection-rule.yaml        # LimaCharlie D&R rule (import-ready)
│   └── test-event-example.json            # Sanitized test event used in Part 3
└── screenshots/
    ├── 00-drawio-playbook-workflow.png    # Original draw.io playbook (Part 1)
    ├── 01-create-organization.png
    ├── 02-installation-key.png
    ├── 03-agent-installed-successfully.png
    ├── 04-sensors-list-online.png
    ├── 05-sensor-network-view.png
    ├── 06-sensor-live-feed.png
    ├── 07-lazagne-research.png
    ├── 08-lazagne-github-repo.png
    ├── 09-lazagne-execution-powershell.png
    ├── 10-timeline-search-lazagne.png
    ├── 11-timeline-event-details.png
    ├── 12-test-rule-paste-event.png
    ├── 13-test-rule-event-routing.png
    ├── 14-detection-rule-editor.png
    └── 15-test-event-result-4-true.png
```

---

## ⚖️ Ethical Use & Disclaimer

This project uses **LaZagne**, a legitimate open-source security tool, **only inside an isolated lab VM** for detection-engineering education. Never run credential-recovery tools on systems you don't own or don't have explicit written permission to test. The goal is to learn how to *detect* credential access — not to perform it against others.

---

## 👤 Author

**Prapul** — SOC Analyst / DFIR learner
- Project: `Prapul-SOAREDR` — SOAR-EDR Automation Lab (Parts 1–3)
- Focus: EDR, Detection Engineering, SOAR, DFIR

If this project helped you, ⭐ the repo and connect with me on LinkedIn — feedback and collaboration welcome!

---

## 📚 References

- [LimaCharlie Documentation — Detection & Response Rules](https://doc.limacharlie.io/docs/detection-response-rules/)
- [LimaCharlie — Operator Reference](https://doc.limacharlie.io/docs/detection-response-rules/operators/)
- [LaZagne — GitHub (AlessandroZ)](https://github.com/AlessandroZ/LaZagne)
- [LaZagne — Releases](https://github.com/AlessandroZ/LaZagne/releases)
- [Tines — SOAR Platform](https://www.tines.com/)
- [draw.io](https://draw.io)

---

<div align="center">

**Stay curious and do things differently.** 🔍

*Built as a hands-on lab — Parts 1–3 of the SOAR-EDR series.*

</div>
