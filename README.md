<div align="center">

# 🛡️ mcp-threatintel v2

**Threat intelligence and autonomous incident response, decided by a local LLM**

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%2B-E95420?logo=ubuntu&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-28_tools-6E56CF)
![LLM](https://img.shields.io/badge/LLM-local_(llama.cpp)-222222)
![License](https://img.shields.io/badge/License-MIT-green)

[Quick start](#-quick-start) · [Architecture](#-architecture) · [Demo](#-demo-scenarios) · [MCP tools](#-mcp-tools-28) · [Guardrails](#-guardrails)

</div>

---

## Overview

A lightweight **SOAR** (Security Orchestration, Automation and Response) for a protected Ubuntu server.

A host agent watches for attacks 24/7 using threat feeds and behavioral detection. Clear-cut cases are handled instantly by deterministic rules. Everything else is investigated by a **local language model** (Qwen on llama.cpp) using the tools of an **MCP server**.

> **Every action is validated, audited and reversible.**

### Highlights

- ⚡ **Rules first, AI second:** known threats are stopped without waiting for the model.
- 🔒 **Local model:** alerts are analyzed by an LLM running on your own PC.
- 🔌 **Keeps working when the PC is off:** detection and rules live on the server.
- 🧑‍💻 **Human in control:** cancel, roll back, or require approval for AI decisions.
- 💻 **Modest hardware:** tested on an RTX 2050 with 4 GB of VRAM.

> [!NOTE]
> Fork of [pete-builds/mcp-threatintel](https://github.com/pete-builds/mcp-threatintel), a threat intelligence MCP server for Claude Code. v2 adds host detection, response, the AI responder and the analyst dashboard.

---

## 🏗 Architecture

```mermaid
flowchart LR
    subgraph PC["Analyst PC (Windows)"]
        LLM["llama-server + WebUI<br/>Qwen :8080"]
        AI["AI responder"]
        MCP["MCP server :3707<br/>28 tools"]
        POLL["Feed poller<br/>abuse.ch, OTX, CISA"]
        DASH["Dashboard :3720"]
    end

    subgraph SRV["Ubuntu server (protected)"]
        AGENT["threatintel-responder<br/>systemd, root, always on"]
        RESP["nftables block · DNS sinkhole<br/>quarantine · kill process · lock user"]
    end

    LLM --> MCP
    AI <--> LLM
    AI --> MCP
    MCP -- "TLS :3712 (agent)" --> AGENT
    POLL -- "push intel, TLS :3712" --> AGENT
    DASH -- "TLS :3713 (admin)" --> AGENT
    AGENT --> RESP
```

### Why this split?

| Design choice | Benefit |
|---|---|
| Detection and rules run on the server | The server keeps protecting itself when the PC is off |
| Tools, API keys and model stay on the PC | A compromised server never holds them |
| TLS with the agent certificate pinned on the PC, one token per channel | Each channel is encrypted and authenticated separately |
| nftables and the agent accept only the analyst PC | Smaller attack surface |

### What the agent detects

| Threat feeds | Behavior |
|---|---|
| C2 connections, malicious DNS, files and command lines, SSH | Port scans, reverse shells, new listening ports, account and system file changes, SSH brute force |

---

## 🧠 Who decides

```mermaid
flowchart TD
    E["Detection"] --> R{"Clear-cut case?"}
    R -- Yes --> A["Rule acts at once"]
    R -- No --> Q["Queued for the AI responder"]
    A -- "refused, failed or attack persists" --> Q
    Q --> I["Qwen investigates with MCP tools<br/>and writes a report"]
    I --> D{"resolve_alert"}
    D --> X["Execute"]
    D --> M["Dismiss"]
    D --> S["Escalate"]
```

1. **Rules.** Threat-feed matches, SSH brute force, port scans and reverse shells are blocked, killed or quarantined immediately.
2. **AI.** New listening ports, account or system file changes, suspicious command lines, refused or failed rule actions and persistent attacks go to the AI responder. Each alert gets a fresh conversation.
3. **Analyst.** The dashboard shows every alert, incident, decision and report. Pending actions can be cancelled and executed ones rolled back. The **"Who decides"** switch toggles between AI and Human approval.

---

## 🔐 Guardrails

Enforced by the agent, **whatever the model says**:

- ✅ Every action and its target is validated.
- ✅ The analyst PC, gateway, DNS and loopback can never be blocked.
- ✅ Root and PID 1 are protected.
- ✅ AI actions are rate limited per hour (`AUTONOMY_MAX_PER_HOUR`).
- ✅ No approve tool is exposed to the model.
- ✅ Full audit trail: who proposed, decided and executed each action, and when.
- ✅ Text from feeds, logs, file names and command lines is treated as data, never as instructions.

---

## 🚀 Quick start

### Requirements

| Component | Needs |
|---|---|
| Server | Ubuntu 22.04+ (tested in a VMware VM), sudo, nftables |
| Analyst PC | Windows 10/11, Python 3.11+, OpenSSH client |
| Model | [llama.cpp](https://github.com/ggml-org/llama.cpp) `llama-server` and a tool-calling GGUF model (tested: `Qwen3.5-9B-IQ4_XS.gguf`, RTX 2050 4 GB) |

### 1. Set up the server (once)

```bash
git clone https://github.com/WadiiZouaghi/mcp-threatintel.git ~/mcp-threatintel
cd ~/mcp-threatintel
sudo ANALYST_IP=<analyst PC IP> bash scripts/ubuntu/setup-ubuntu.sh
```

The script:
- installs the agent as a systemd service,
- creates a self-signed TLS certificate for the server's IP,
- loads nftables rules so the agent ports are reachable only from `ANALYST_IP`,
- writes the **console bundle** to `/etc/threatintel/console/`.

> [!IMPORTANT]
> The agent starts in **dry-run** mode. To execute responses for real:
> ```bash
> sudo sed -i 's/^RESPONDER_DRY_RUN=true/RESPONDER_DRY_RUN=false/' /etc/threatintel/responder.env
> sudo systemctl restart threatintel-responder
> ```

### 2. Set up the analyst PC (once)

```powershell
git clone https://github.com/WadiiZouaghi/mcp-threatintel.git
cd mcp-threatintel
python -m venv .venv
.venv\Scripts\pip install -e .
copy .env.example .env          # add ABUSECH_API_KEY (and OTX_API_KEY)
mkdir console
scp -i <ssh key> <user>@<server IP>:/etc/threatintel/console/* console\
```

`console\` and `.env` hold tokens, the pinned certificate and API keys. Both are git-ignored.

### 3. Start (each session)

```powershell
# Window 1: the model (adjust -ngl to your GPU memory)
.\llama-server.exe -m .\Qwen3.5-9B-IQ4_XS.gguf --jinja -c 8192 -ngl 18 --no-mmproj -fa on -ctk q8_0 -ctv q8_0 -ub 256 -b 512 --reasoning-budget 0

# Window 2: the console
powershell -ExecutionPolicy Bypass -File scripts\windows\start-console.ps1
```

`start-console.ps1` opens four windows: MCP server, feed poller, dashboard and AI responder.

| Interface | URL |
|---|---|
| Dashboard | `http://127.0.0.1:3720` |
| Model WebUI | `http://localhost:8080` |
| MCP endpoint | `http://127.0.0.1:3707/mcp` |

To chat with the model, open the WebUI, add the MCP endpoint, and paste [`docs/qwen-system-prompt.md`](docs/qwen-system-prompt.md) as the system message.

> [!TIP]
> The AI responder fits its prompts into 8192 tokens. Full investigations typed into the WebUI send all 28 tool definitions and the whole conversation, so use a larger `-c` for those.

<details>
<summary><b>The server or PC IP changed?</b></summary>

1. Delete `/etc/threatintel/agent.crt` and `agent.key`, so a certificate is issued for the new server IP.
2. Re-run `setup-ubuntu.sh` with the new `ANALYST_IP`.
3. Copy the console bundle to the PC again.

A static IP on the VM avoids this.
</details>

---

## 🎯 Demo scenarios

Run these **on the server**. First create the lab files:

```bash
cd ~/mcp-threatintel
python3 lab/create_test_files.py ~/threatintel-lab
```

| Scenario | Command | Expected result |
|---|---|---|
| Malicious domain | `getent hosts c2.threatintel-lab.test` | Alert, `sinkhole_domain` |
| C2 connection | `python3 ~/mcp-threatintel/lab/fake_c2_beacon.py` | CRITICAL, `kill_process` + `block_ip` |
| Malicious file | `cp ~/threatintel-lab/invoice_2026.pdf.exe.txt /tmp/update.bin` | Alert, `quarantine_file` |
| Backdoor port | `python3 -m http.server 8770 &` | HIGH "new listening port", AI decides |
| Privileged account | `sudo useradd -m labuser2 && sudo usermod -aG sudo labuser2` | CRITICAL, `lock_user` |
| Persistence | `echo '* * * * * root true' \| sudo tee /etc/cron.d/lab-test` | HIGH, `quarantine_file` |
| Reverse shell | `sh -c 'sleep 300; echo /dev/tcp/x' &` | HIGH, `kill_process` |
| SSH brute force | 6 wrong passwords from another host | Alert, `block_ip` (the analyst PC is allowlisted) |

**Check the proof:**

```bash
sudo nft list set inet threatintel blocklist
grep threatintel /etc/hosts
```

---

## 🧰 MCP tools (28)

| Family | Tools |
|---|---|
| **Threat intelligence** (8) | `lookup_ioc` `search_threats` `get_recent_threats` `lookup_cve` `get_feed_status` `search_pulses` `check_password_breach` `get_latest_breach` |
| **Host scans** (4) | `scan_network_connections` `scan_files` `check_auth_logs` `scan_host` |
| **Investigation** (7) | `list_alerts` `list_incidents` `investigate_host` `related_iocs` `resolve_alert` `save_alert_report` `incident_report` |
| **Response** (6) | `block_ip` `sinkhole_domain` `quarantine_file` `kill_process` `lock_user` `block_feed_c2` |
| **Action queue** (3) | `list_actions` `get_action_status` `rollback_action` |

Response actions are executed only after validation.

Tool results are compact JSON (no indentation or empty fields, identical entries counted), saving about 30% of the model's context with no information lost. Set `MCP_COMPACT=0` for indented output.

### Data sources

| Source | Provides | API key |
|---|---|---|
| [abuse.ch](https://abuse.ch/) (URLhaus, MalwareBazaar, ThreatFox, Feodo) | Malware URLs, hashes, C2s, botnet IPs | `ABUSECH_API_KEY` (free, **required**) |
| [AlienVault OTX](https://otx.alienvault.com/) | Community threat pulses | `OTX_API_KEY` (free, optional) |
| [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | Known exploited vulnerabilities | None |
| [HIBP Passwords](https://haveibeenpwned.com/Passwords) | Breached passwords (k-anonymity) | None |
| `lab/local_iocs.csv` | Lab indicators for the demos | None |

---

## 📁 Project layout

```
mcp-threatintel/
├── src/mcp_threatintel/
│   ├── server.py       # MCP server (28 tools)
│   ├── poller.py       # Feed sync and intel push to the agent
│   ├── slim.py         # Compact, lossless tool-result JSON
│   ├── clients/        # abuse.ch, OTX, CISA, HIBP
│   ├── responder/      # Host agent: detection, rules, actions, backends
│   ├── watch/          # AI responder (llama-server tool loop), notifications
│   └── console/        # Dashboard
├── scripts/
│   ├── ubuntu/         # Server setup
│   └── windows/        # PC setup and start-console.ps1
├── deploy/             # systemd unit and nftables ruleset
├── lab/                # Lab IOCs, test files, fake C2 beacon
├── docs/               # Run guides and Qwen system prompt
└── tests/              # pytest suite
```

---

## 🛠 Useful commands

**Server**

```bash
systemctl status threatintel-responder
sudo journalctl -u threatintel-responder -f
threatintel-approve list              # also: approve <id>, rollback <id>, mode
```

**Analyst PC** (in a window started by `start-console.ps1`)

```powershell
.venv\Scripts\threatintel-approve mode
.venv\Scripts\mcp-threatintel-poller --push-only   # re-send intel to the agent
```

**Tests**

```powershell
.venv\Scripts\pip install -e ".[dev]"
.venv\Scripts\python -m pytest
```

---

## 📚 Documentation

- [Split setup](docs/RUN-SPLIT.md)
- [Ubuntu guide](docs/RUN-UBUNTU.md)
- [Windows guide](docs/RUN-WINDOWS.md)

---

## ⚠️ Security notice

This project runs a **privileged agent** that blocks IPs, kills processes and locks accounts. Use it only in a lab or on servers you own. Keep it in dry-run mode until you have checked the allowlist.