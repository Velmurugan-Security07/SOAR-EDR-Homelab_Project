# Shuffle workflow: edr-auto-isolation-workflow

Secrets are replaced with placeholders. Never commit real values.

## Node order

`LimaCharlie Detection (Webhook)` → `Http 1 (Slack)` → `Email 1` → `Isolation detection (User Input)` → `Get jwt` → `Isolate Host`

## 1. Webhook trigger

Create a Webhook trigger, start it, and copy its URL into a LimaCharlie **Output** (stream: Detections, type: Webhook).

## 2. Slack node (Http app)

- Method: `POST`
- Url: `<SLACK_INCOMING_WEBHOOK_URL>`
- Header: `Content-Type: application/json`
- Body: `{"text": "LimaCharlie ALERT - $exec.cat - rule $exec.source_rule - severity HIGH - check your email for details"}`
- Leave **Username / Password / Proxy** empty

## 3. Email node

Subject: `SOAR-EDR Alert - $exec.cat`

```
SOAR-EDR ALERT

Title: $exec.cat
Rule: $exec.source_rule
Severity: $exec.detect_mtd.level
Description: $exec.detect_mtd.description

Computer: $exec.routing.hostname
Internal IP: $exec.routing.int_ip
External IP: $exec.routing.ext_ip
User: $exec.detect.event.USER_NAME
File Path: $exec.detect.event.FILE_PATH
Command Line: $exec.detect.event.COMMAND_LINE
Sensor ID: $exec.routing.sid

Detection Link: $exec.link

Please review this alert. You will receive a second message asking whether to isolate this machine.
```

## 4. User Input node ("Isolation detection")

- Information: `## SOAR-EDR Alert  Do you want to isolate Target-pc? credential dumping was detected.`
- Input option: **Email** → `<ANALYST_EMAIL>`

## 5. Get jwt (Http, POST)

- Url: `https://jwt.limacharlie.io`
- Body: `oid=<ORG_ID>&secret=<API_KEY_SECRET>`
- Header: `Content-Type: application/x-www-form-urlencoded`

## 6. Isolate Host (Http, POST)

- Url: `https://api.limacharlie.io/v1/$exec.routing.sid/isolation`
- Body: `{}`
- Header, on **one line** with one space after `Bearer`:

  `Authorization: Bearer $get_jwt.body.jwt`

- Username / Password / Http proxy / Https proxy: **empty**

A `200` with an empty body means success. To undo, send `DELETE` to the same URL or click **Rejoin Network** in LimaCharlie.
