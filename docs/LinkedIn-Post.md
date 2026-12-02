# LinkedIn Post — Prapul-SOAREDR

Copy-paste ready. Attach the workflow image (`assets/soar-edr-workflow.png`) and/or screenshots 14–15 (rule editor + test result) when posting.

---

🚨 I built an EDR detection from scratch — and it caught a real credential-access tool in action.

Here's my SOAR-EDR Automation Lab (Parts 1–3) 👇

**The problem:** Credential theft tools like LaZagne can dump stored passwords from browsers, email clients, and databases in seconds. How do you *detect* that reliably — and respond fast?

**What I built:**

1️⃣ **Playbook first (Part 1)**
Designed the full SOAR workflow in draw.io before touching any tool:
LimaCharlie detects → Tines alerts Slack + Email → analyst approves → LimaCharlie isolates the host.

2️⃣ **EDR deployment (Part 2)**
Created LimaCharlie org `Prapul-SOAREDR`, generated an installation key, and installed the Windows sensor via PowerShell:
`.\lcore.exe -i <key>` → ✅ Agent installed successfully
Verified live telemetry in Timeline, Live Feed & Network views.

3️⃣ **Detection engineering (Part 3)**
Executed LaZagne v2.4.7 in an isolated lab VM, found the `NEW_PROCESS` event in the Timeline, and wrote a custom Detection & Response rule:

→ Event is NEW_PROCESS / EXISTING_PROCESS on Windows
→ AND (file path ends with `lazagne.exe` OR command line contains `lazagne` OR hash matches)

Tested it with LimaCharlie's Test Event feature:
✅ **4 operations evaluated — all TRUE**

Then re-ran LaZagne… and the detection fired live in the Detections tab. 🎯

**Skills I practiced:**
🛡️ EDR operations (LimaCharlie) | 🧠 Detection engineering (YAML rules) | 🔗 SOAR design (Tines-ready playbook) | 🔍 DFIR pivoting (Timeline, hashes, process trees) | 💻 PowerShell

**Biggest lesson:** Don't build detection rules from scratch. Copy an existing rule, understand its field names, then modify it. It saves hours and teaches you the format faster.

Full walkthrough with screenshots, the rule in YAML, and my test event is on GitHub 👇
[INSERT YOUR GITHUB LINK HERE]

Next up: Parts 4–5 — wiring this detection to Tines → Slack automation with one-click host isolation.

What tool or rule are you building in your lab right now? Let's connect! 🤝

#SOC #DFIR #EDR #LimaCharlie #DetectionEngineering #SOAR #CyberSecurity #BlueTeam #ThreatDetection #SIEM #IncidentResponse #CyberAnalyst #InfoSec #PenTesting #CredentialAccess #MITREATT&CK #T1003

---

## Shorter version (if you prefer)

I just completed Parts 1–3 of my SOAR-EDR lab 🚀

✅ Designed a LimaCharlie → Tines → Slack playbook in draw.io
✅ Deployed the LimaCharlie EDR sensor on a Windows VM
✅ Wrote & tested a D&R rule that detects LaZagne credential access — 4/4 test operations passed

Full project + screenshots + rule YAML on GitHub: [INSERT LINK]

Next: Slack automation + auto-isolation. Stay tuned! 🔒

#SOC #DFIR #EDR #DetectionEngineering #SOAR #CyberSecurity
