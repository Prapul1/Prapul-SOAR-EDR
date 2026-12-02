# SOAR-EDR Playbook — Design Notes (Part 1)

**Project:** Prapul-SOAREDR
**Tool:** draw.io (free, quick to access)
**Status:** Design complete — automation build is Parts 4–5

## Objective

When LimaCharlie generates a detection for a hack tool, automatically:
1. Alert the SOC via Slack + Email with full context
2. Prompt an analyst to approve host isolation
3. Isolate (or not) and report the outcome back to Slack

## Workflow Steps

### 1. Detection
- LimaCharlie D&R rule fires: `Prapul - Hack Tool - LaZagne [SOAR EDR]`
- Detection contains: time, hostname, source IP, command line, file path, sensor ID, detection link

### 2. Alert (Tines)
- LimaCharlie Output → Tines webhook
- Tines sends **Slack message** with all detection details
- Tines sends **Email** with the same details (audit trail)

### 3. User Prompt (Tines)
- Prompt: *"Do you want to isolate this machine?"*
- Options: **Yes** / **No**

### 4a. If YES
- LimaCharlie isolates the host (network quarantine)
- Slack message: *"Computer has been isolated"* + isolation status (success/failure)

### 4b. If NO
- No isolation action
- Slack message: *"Computer was not isolated, please investigate"*

## Message Templates

**Slack / Email — Detection Alert:**
```
🚨 Detection: Prapul - Hack Tool - LaZagne [SOAR EDR]
Time: <event_time>
Hostname: <hostname>
Source IP: <ext_ip>
Command Line: <command_line>
File Path: <file_path>
Sensor ID: <sid>
Detection Link: <link>
```

**Slack — Isolation Success:**
```
🔒 Isolation Status: SUCCESS
Computer has been isolated.
Hostname: <hostname>
```

**Slack — Not Isolated:**
```
⚠️ Isolation Status: NOT ISOLATED
Computer was not isolated, please investigate.
Hostname: <hostname>
```

## Design Principles (from Part 1)

- Workflows don't need to be pretty — clarity first, polish later
- Define the *decision points* (Yes/No) before writing any automation
- Include every field an analyst needs in the first alert — no back-and-forth
- Always report the *outcome* of the response action, not just that it was requested

## Diagram

See `../assets/soar-edr-workflow.png` for the cleaned-up workflow diagram and `../assets/drawio-playbook-original.png` (also `../screenshots/00-drawio-playbook-workflow.png`) for the original draw.io screenshot.
