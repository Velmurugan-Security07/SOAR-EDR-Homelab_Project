# 🛡️ SOAR-EDR-Homelab – LaZagne Detection & Automated Isolation (LimaCharlie + Shuffle)

A hands-on SOC automation lab that detects the **LaZagne credential-dumping tool** on a Windows endpoint and automates the response: **LimaCharlie** (EDR) detects it with a custom D&R rule, **Shuffle** (SOAR) receives the detection over a webhook, alerts the analyst on **Slack and email**, asks "isolate this machine?", and on approval calls the LimaCharlie API to **network-isolate the host**.

This project follows the [MyDFIR](https://www.youtube.com/@MyDFIR) SOAR-EDR methodology, with Shuffle in place of Tines and a documented troubleshooting log, based on problems I actually hit while building it.

```mermaid
flowchart LR
    A[LaZagne.exe on Windows VM] --> B[LimaCharlie sensor]
    B -->|D&R rule fires| C[Detection output: Webhook]
    C --> D[Shuffle workflow]
    D --> E[Slack #alerts]
    D --> F[Email: alert details]
    D --> G[Email + form: isolate? yes / no]
    G -->|TRUE| H[Get JWT]
    H --> I[POST /isolation]
    I --> J[Sensor isolated]
```

---

## 📌 Project Objectives

- Build an EDR + SOAR response pipeline using free tiers only
- Detect a real adversary technique (MITRE ATT&CK **T1003 – OS Credential Dumping**) with a custom D&R rule
- Automate alerting to Slack and email with no manual steps
- Add a **human-in-the-loop** decision before any containment action
- Isolate the endpoint through the LimaCharlie REST API
- Document everything, including what went wrong, so the lab is reproducible

---

## 🧱 Lab Architecture

| Component | Role |
| --- | --- |
| **Windows 10 VM** (`target-pc.vel.local`) | Monitored endpoint, runs the LimaCharlie sensor (Sysmon-style telemetry) |
| **LimaCharlie** | EDR: telemetry, D&R rules, detections, network isolation |
| **Shuffle** (cloud) | SOAR: webhook trigger, Slack, email, user-input form, HTTP calls |
| **Slack** | Instant alert in `#alerts` |
| **Gmail** | Alert details + isolate / don't isolate prompt |
| **LaZagne** | Adversary tool (lab only) |

**Host:** VirtualBox on a Windows laptop.

### Workflow

1. `LaZagne.exe` runs on the VM
2. The LimaCharlie sensor reports `NEW_PROCESS` / `EXISTING_PROCESS` events
3. The custom D&R rule matches and raises a **high** severity detection
4. A LimaCharlie **Output** posts the detection JSON to the Shuffle webhook
5. Shuffle sends a **Slack message** and an **email** with the details
6. Shuffle emails a **yes / no prompt** ("Do you want to isolate Target-pc?")
7. On **yes**, Shuffle gets a JWT from LimaCharlie and calls the isolation API
8. The sensor shows **Isolated**; afterwards it is rejoined to the network

![Workflow canvas](images/10-shuffle-workflow-canvas.png)

---

## 🧰 Tools & Technologies

| Category | Tool |
| --- | --- |
| Virtualization | VirtualBox |
| EDR | LimaCharlie (free tier), sensor 5.5.1 |
| SOAR | Shuffle (cloud) |
| Notifications | Slack incoming webhook, Gmail via Shuffle Email app |
| Adversary tool (lab only) | LaZagne |
| Target OS | Windows 10 |

---

## 📊 Project Status

| Stage | Status | Evidence |
| --- | --- | --- |
| LimaCharlie sensor on Windows VM | ✅ Working | [02](images/02-sensor-installed.png) |
| Custom D&R rule (T1003) | ✅ Working | [03](images/03-dr-rule.png), [04](images/04-dr-rule-test.png) |
| Detection of LaZagne | ✅ Working | [06](images/06-detections-list.png), [07](images/07-detection-detail.png), [08](images/08-timeline-lazagne.png), [09](images/09-timeline-lsass-access.png) |
| LimaCharlie → Shuffle webhook | ✅ Working | [11](images/11-limacharlie-webhook-output.png), [12](images/12-shuffle-runtime-argument.png) |
| Slack alert | ✅ Working | [13](images/13-slack-alert.png) |
| Email alert | ✅ Working | [14](images/14-email-alert.png) |
| Analyst decision prompt (yes / no) | ✅ Working | [15](images/15-email-isolate-prompt.png), [16](images/16-shuffle-form.png) |
| Host isolation via API | ✅ Working | [17](images/17-before-isolation.png), [18](images/18-sensor-isolated.png), [19](images/19-sensors-list-isolated.png), [22](images/22-isolate-host-200.png) |
| Rejoin network | ✅ Working | [20](images/20-rejoin-network.png), [21](images/21-after-rejoin.png) |
| IOC enrichment (VirusTotal) | 🔜 Planned | — |
| Auto-rejoin / timed isolation | 🔜 Planned | — |

---

## 🔧 Build Walkthrough

### 1. Install the LimaCharlie sensor

Created an organization, generated an installation key, and installed the Windows sensor on the VM from an elevated PowerShell prompt (`*** Agent installed successfully!`). The VM then appeared in **Sensors → Sensors List**.

![Sensor installed](images/02-sensor-installed.png)

---

### 2. Custom D&R rule – LaZagne (MITRE ATT&CK [T1003](https://attack.mitre.org/techniques/T1003/))

The rule watches process events on Windows and fires if the file path ends with `LaZagne.exe` **or** the command line contains `LaZagne`. Full file: [`configs/lazagne-dr-rule.yaml`](configs/lazagne-dr-rule.yaml).

```yaml
# Detect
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
        value: LaZagne.exe
      - case sensitive: false
        op: contains
        path: event/COMMAND_LINE
        value: LaZagne
```

```yaml
# Respond
- action: report
  name: HackTool - Lazagne
  metadata:
    author: Vel
    description: Detects LaZagne usage
    falsepositives:
      - Unlikely
    level: high
    tags:
      - attack.credential_access
```

I validated the rule with LimaCharlie's **Test Rule** feature before running the real tool.

![D&R rule](images/03-dr-rule.png)
![Rule test passing](images/04-dr-rule-test.png)

---

### 3. Attack simulation and detection

Ran `.\LaZagne.exe` from `C:\Users\vel\Downloads`. It found no saved passwords (the VM is clean), but the **detection does not depend on a successful dump**: the rule fires on execution. LaZagne did dump local account hashes and access LSA secrets.

> ⚠️ Run offensive tools only on systems you own, inside an isolated lab.

![LaZagne run](images/05-lazagne-run.png)

LimaCharlie raised **HackTool - Lazagne** detections on `target-pc.vel.local`. The Timeline also shows what LaZagne did, including `THREAD_INJECTION` and a `SENSITIVE_PROCESS_ACCESS` event against **`lsass.exe`**, which is the classic credential-dumping behavior.

![Detections list](images/06-detections-list.png)
![Detection detail](images/07-detection-detail.png)
![Timeline](images/08-timeline-lazagne.png)
![LSASS access](images/09-timeline-lsass-access.png)

---

### 4. LimaCharlie → Shuffle (webhook)

Created a **Webhook** trigger in Shuffle and pointed a LimaCharlie **Output** (stream: Detections) at its URL. Each detection arrives in Shuffle as the `$exec` payload (rule name, severity, routing info, sensor ID, link back to LimaCharlie).

![Webhook output](images/11-limacharlie-webhook-output.png)
![Shuffle runtime argument](images/12-shuffle-runtime-argument.png)

---

### 5. Alerts: Slack and email

Two notification nodes run on every detection.

- **Slack:** an incoming webhook posts a one-line alert to `#alerts`
- **Email:** the Shuffle Email app sends the details using `$exec` variables (title, rule, severity, host, IPs, user, file path, command line, sensor ID, detection link)

![Slack alert](images/13-slack-alert.png)
![Email alert](images/14-email-alert.png)

---

### 6. Human-in-the-loop decision

A Shuffle **User Input** node emails the analyst two links: *TRUE* (isolate) and *FALSE* (don't). The workflow pauses until one is clicked, so no host is isolated without an analyst decision.

![Isolate prompt email](images/15-email-isolate-prompt.png)
![Shuffle form](images/16-shuffle-form.png)

---

### 7. Automated isolation (LimaCharlie REST API)

On **yes**, two HTTP nodes run:

1. **Get jwt** – `POST https://jwt.limacharlie.io` with body `oid=<ORG_ID>&secret=<API_KEY_SECRET>` (header `Content-Type: application/x-www-form-urlencoded`)
2. **Isolate Host** – `POST https://api.limacharlie.io/v1/$exec.routing.sid/isolation` with header `Authorization: Bearer $get_jwt.body.jwt`

The sensor changed from **On network** to **Isolated**.

![Before isolation](images/17-before-isolation.png)
![Isolate Host returns 200](images/22-isolate-host-200.png)
![Sensor isolated](images/18-sensor-isolated.png)
![Sensors list](images/19-sensors-list-isolated.png)

After testing, the host was returned to the network with **Rejoin Network**.

![Rejoin dialog](images/20-rejoin-network.png)
![After rejoin](images/21-after-rejoin.png)

---

## 🗺️ Attack Chain Summary

| Stage | MITRE ATT&CK | Action | Detected / Handled Via |
| --- | --- | --- | --- |
| 1 | T1003 – OS Credential Dumping | `LaZagne.exe` executed on Windows 10 | LimaCharlie D&R rule (`HackTool - Lazagne`, high) |
| 2 | T1003.001 – LSASS Memory | Access to `lsass.exe` | LimaCharlie `SENSITIVE_PROCESS_ACCESS` telemetry |
| 3 | n/a | Alerting | Webhook → Shuffle → Slack + email |
| 4 | n/a | Containment | Analyst approves → LimaCharlie API → host isolated |

---

## 🧠 Skills Demonstrated

- **EDR operations:** sensor deployment, telemetry review, detections, network isolation
- **Detection engineering:** wrote and tested a custom D&R rule, mapped to MITRE ATT&CK
- **SOAR automation:** Shuffle workflow with webhook trigger, Slack, email, user-input and HTTP actions
- **API integration:** JWT authentication and REST calls to LimaCharlie
- **Human-in-the-loop design:** containment gated on analyst approval
- **Troubleshooting:** diagnosed 404 / 401 API errors, header formatting, proxy and autofill problems (see [docs/troubleshooting.md](docs/troubleshooting.md))
- **Security hygiene:** redacted tokens and IDs, rotated credentials exposed during the build
- **Documentation:** reproducible, evidence-backed write-up

---

## ⚠️ Known Issues & Lessons Learned

- **Duplicate detections:** the rule watches `NEW_PROCESS` and `EXISTING_PROCESS`, and LaZagne spawns child processes, so one run produces several detections and alerts. Add suppression or deduplication in a production setup.
- **Filename / command-line based:** renaming `LaZagne.exe` evades the file-path condition. A hash or behavior-based rule (LSASS access) is stronger.
- **Short-lived JWT:** the token expires, so **Get jwt** must run in the same execution right before **Isolate Host**.
- **Per-run links:** each yes / no link belongs to one execution; old emails do nothing. Use the newest email and click once.
- **Free-tier limits:** LimaCharlie sensor quota and Shuffle cloud run limits apply.
- **Testing note:** I verified isolation by running the HTTP nodes and confirming the sensor status. Re-run the full email-click flow end to end before relying on it.

---

## 🔒 Security Notes

- Screenshots have API keys, JWTs, webhook URLs, org / sensor IDs, IP addresses, MAC address and e-mail addresses redacted.
- Credentials that appeared on screen during the build (LimaCharlie API key secret, Slack webhook URL) were **rotated**.
- Never commit secrets. This repo's `.gitignore` excludes `.env` and key files; configs use placeholders such as `<ORG_ID>`.

---

## 📂 Repository Structure

```
.
├── README.md
├── LICENSE
├── .gitignore
├── configs/
│   ├── lazagne-dr-rule.yaml
│   └── shuffle-workflow-notes.md
├── docs/
│   └── troubleshooting.md
└── images/            # 21 screenshots (IDs, tokens, IPs and e-mails blurred)
```

---

## 🚀 Next Steps / Future Work

- Add **VirusTotal** hash enrichment before the analyst prompt
- Add a **timed isolation** or **auto-rejoin** step
- Detect **LSASS access** directly (`SENSITIVE_PROCESS_ACCESS`) instead of by file name
- Open a case in TheHive or Jira for each approved isolation
- Export the Shuffle workflow JSON into this repo
- Add a short demo video

---

## 📖 Credit

Based on the [MyDFIR](https://www.youtube.com/@MyDFIR) SOAR-EDR project. Shuffle used instead of Tines; troubleshooting notes, documentation and customizations by the repository author.

Related projects: [SOC Automation Lab – Mimikatz Detection with Email](https://github.com/Velmurugan-Security07/SOC-Automation-Lab-Mimikatz-Detection-with-Email), [Active Directory Home Lab](https://github.com/Velmurugan-Security07/Active-Directory-Home-Lab)

## 👤 Author

**Velmurugan A.** – Aspiring SOC Analyst · [GitHub](https://github.com/Velmurugan-Security07) · [LinkedIn](https://www.linkedin.com/in/velmurugan-anand)

## 📄 License

MIT License. See [LICENSE](LICENSE).
