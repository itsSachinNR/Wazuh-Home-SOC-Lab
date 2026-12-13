# Wazuh Home SOC Lab: Detection, Triage and Automated Response

A hands-on SOC lab built to practise the daily work of an L1 analyst: collect logs, detect attacks, triage alerts and respond. Built with Wazuh, Sysmon and Kali Linux.

> All attacks were run only against lab machines I own or have permission to use, on a private home network.

## What this lab shows

- A full pipeline: attack, log, detection, alert, automated response
- 5 custom detection rules mapped to MITRE ATT&CK
- Automated IP blocking with Wazuh Active Response, followed by an automatic unblock
- File integrity monitoring (FIM) on a lab folder
- A triage dashboard: top alerts, alerts by severity, ATT&CK techniques, failed logons, FIM events
- A short L1 triage playbook for the SSH brute force alert

## Architecture

```mermaid
flowchart LR
  subgraph Mac["MacBook Air (Apple Silicon), VirtualBox"]
    K["Kali Linux<br/>attacker"]
    W["Ubuntu Server 24.04<br/>Wazuh manager, indexer, dashboard"]
  end
  subgraph Laptop["Windows laptop, VirtualBox"]
    V["Windows 11 victim<br/>Wazuh agent + Sysmon"]
  end
  K -- "SSH brute force (Hydra)" --> W
  V -- "agent logs" --> W
  W -- "Active Response: firewall-drop" --> K
```

| Machine | Role | Software |
|---|---|---|
| MacBook Air, VirtualBox | SIEM server | Ubuntu Server 24.04 (ARM64), Wazuh 4.14 (manager, indexer, dashboard) |
| Same Mac, VirtualBox | Attacker | Kali Linux (ARM64) |
| Windows laptop, VirtualBox | Victim endpoint | Windows 11, Wazuh agent, Sysmon |

All VMs use bridged networking on the same LAN. Build steps are in [docs/setup-guide.md](docs/setup-guide.md).

The Windows victim (`Soc-Windows`) reporting as an active agent:

![Soc-Windows agent active](screenshots/02-agents-active.png)

## Log sources

- Windows Security log and Sysmon (Operational) from the Windows agent
- File integrity monitoring on `C:\Impdata`
- `sshd` logs on the Ubuntu server (read from journald by the manager's local agent)

![Windows and Sysmon logs in Wazuh](screenshots/03-windows-sysmon-logs.png)

## Custom detection rules

Rules are in [`rules/local_rules.xml`](rules/local_rules.xml). Test commands for each are in [`attacks/test-commands.md`](attacks/test-commands.md).

| Rule ID | Detects | MITRE ATT&CK | How I tested it |
|---|---|---|---|
| 100001 | SSH brute force: repeated failed logins from one source IP | T1110 Brute Force | Hydra from Kali with a 10-password list |
| 100002 | New local user account created (Windows event 4720) | T1136 Create Account | Created a test local user on the victim VM |
| 100003 | Windows Security log cleared (event 1102) | T1070.001 Clear Windows Event Logs | `wevtutil cl Security` |
| 100004 | Suspicious PowerShell command line (encoded command) | T1059.001 PowerShell | `powershell -enc <base64 of whoami>` |
| 100005 | Monitored file modified (FIM) | T1565.001 Stored Data Manipulation | Edited a file in `C:\Impdata` |

The Windows tests (100002 to 100004) were run locally on the victim VM to simulate activity after a compromise.

### Evidence

**100002: new user created**

![Rule 100002](screenshots/04-rule-100002-new-user.png)
![net user commands on the victim VM](screenshots/04b-windows-net-user.jpeg)

**100003: audit log cleared**

![Rule 100003](screenshots/05-rule-100003-log-cleared.png)

**100004: suspicious PowerShell** (the encoded command line is visible in `data.win.eventdata.commandLine`)

![Rule 100004](screenshots/06-rule-100004-powershell.png)

## File integrity monitoring

Added to the Windows agent's `ossec.conf` (real-time monitoring of one folder). See [configs/windows-agent-fim-snippet.xml](configs/windows-agent-fim-snippet.xml).

```xml
<directories realtime="yes">C:\Impdata</directories>
```

![FIM added and deleted](screenshots/07-fim-added-deleted.png)

## Automated response (Active Response)

Rule 100001 triggers Wazuh's `firewall-drop` script on the Ubuntu server. The attacker's IP is blocked for 180 seconds, then unblocked automatically. See [configs/manager-active-response-snippet.xml](configs/manager-active-response-snippet.xml).

```xml
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>100001,5763</rules_id>
  <timeout>180</timeout>
</active-response>
```

### Test: SSH brute force from Kali (192.168.1.117) against the Ubuntu server

| Time (UTC) | Event |
|---|---|
| 16:55:17 | Hydra starts (10 passwords, 4 tasks) |
| 16:55:31 to 16:55:34 | Failed SSH logins from Kali; rule 100001 fires (T1110) |
| 16:55:35 | `firewall-drop` adds the block; Kali's ping to the server shows 100% packet loss |
| 16:55:35 | A second alert for the same IP is aborted, because the IP is already blocked |
| 16:58:35 | `firewall-drop` deletes the block 180 seconds later (rule 652, Host Unblocked) |

The dashboard shows times in IST (UTC+5:30); the Wazuh logs use UTC.

![Hydra and ping loss](screenshots/09-hydra-ping-loss.png)
![Alert timeline: brute force, blocked, unblocked](screenshots/10-alert-timeline.png)
![active-responses.log](screenshots/11-active-responses-log.png)
![Rule 652 host unblocked](screenshots/13-rule-652-unblocked.png)
![Active response configuration](screenshots/14-active-response-config.png)

How an L1 analyst would handle this alert: [docs/triage-playbook-ssh-brute-force.md](docs/triage-playbook-ssh-brute-force.md).

## Dashboard

Panels: top alerts by rule description, top 10 MITRE ATT&CK techniques, alerts by rule level, agent status, failed logon activity (with source IP), Windows account changes over time, failed Windows logons, FIM events.

![Dashboard overview](screenshots/15-dashboard-overview.png)
![Failed logon activity](screenshots/16-dashboard-failed-logons.png)
![Windows account changes and FIM](screenshots/17-dashboard-windows-fim.png)

## Limitations and next steps

- Not tested yet: detection of network scans (Nmap) and brute force against Windows services (RDP, SMB). Network scans leave no host log by default, so they would need firewall logging or a network sensor.
- The Windows rules were triggered by local activity on the victim VM, not by a remote attack from Kali.
- Active response only blocks for 180 seconds; repeat offenders could get longer blocks.
- Next: incident investigation reports from public PCAPs, then phishing email analysis.

## Challenges and fixes

- **ARM64 images:** The Mac is Apple Silicon, so every VM image had to be ARM64.
- **Windows on Apple Silicon:** The Windows 11 ARM VM in VirtualBox had no working network adapter (Code 10), so the victim moved to a separate x64 laptop.
- **Networking:** NAT isolates VMs from each other. Bridged networking on one LAN fixed it, though bridged Wi-Fi occasionally drops and the VM's IP can change after a reconnect.
- **macOS Local Network permission:** The browser could not open the dashboard until it was allowed under Privacy and Security, Local Network.
- **Stuck services:** After a restart the Wazuh manager failed (wazuh-apid) and the Windows agent service hung (Error 1053); restarting the stuck services fixed both.
- **Dashboard MITRE panel:** It showed 100% "Missing" because of a wrong field and a leftover filter; fixed by using `rule.mitre.id` and removing the filter.

## Repo layout

```
.
├── README.md
├── rules/local_rules.xml
├── configs/
│   ├── manager-active-response-snippet.xml
│   └── windows-agent-fim-snippet.xml
├── attacks/test-commands.md
├── docs/
│   ├── setup-guide.md
│   └── triage-playbook-ssh-brute-force.md
├── media/          # demo GIFs
└── screenshots/
```

## Demo recordings

Short screen recordings (converted to GIFs) of the lab in action.

**Windows endpoint overview: agent active, MITRE tactics, vulnerability detection and CIS configuration assessment**

![Endpoint overview](media/00-endpoint-overview-agent-active.gif)

**File integrity monitoring: a deleted-file alert in real time mode, with hashes, owner and permissions**

![FIM deleted event detail](media/01-fim-deleted-event-detail.gif)

**Rule 100002: new user created, followed by related alerts (account discovery with `net.exe`, group change, account deleted)**

![Rule 100002 alert chain](media/02-rule-100002-new-user-alert-chain.gif)

**Dashboard walkthrough: top alerts, MITRE ATT&CK techniques, severity, agent status, failed logons, FIM**

![Dashboard walkthrough](media/03-dashboard-walkthrough.gif)

## Author

Sachin N R, B.Tech CSE student, preparing for SOC Analyst (L1) roles.
[LinkedIn](https://www.linkedin.com/in/sachin-n-r-5498742bb)
