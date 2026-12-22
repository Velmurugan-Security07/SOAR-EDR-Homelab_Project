# Troubleshooting log

Real problems hit while building this lab, and how they were fixed.

| # | Symptom | Cause | Fix |
| --- | --- | --- | --- |
| 1 | Isolation never happened; sensor stayed **On network** | The workflow was still waiting at the User Input node (`clicked: false`); I had opened an old link | Use the **newest** email, click **TRUE** once. Each link belongs to one execution |
| 2 | Form says *"This form has been answered"* | The link had already been used, or belonged to an older run | Start a fresh run with `.\LaZagne.exe` and use the new email |
| 3 | Isolate Host returned **404 Not Found** | The sensor ID variable was empty when I tested the node by hand (no alert data), so the URL was incomplete | Paste the real sensor ID to test, then switch back to `$exec.routing.sid` for live runs |
| 4 | Isolate Host returned **401 "invalid jwt: token contains an invalid number of segments"** | The `Authorization` header was not a clean token: it was split over two lines, had no space after `Bearer`, or contained the whole `{"jwt": ...}` body | One line: `Authorization: Bearer $get_jwt.body.jwt` |
| 5 | Debug showed `Failed finding 'get_jwt.body.jwt'` | **Get jwt** had not run in the same execution, or Isolate Host was not connected after it | Connect **Get jwt → Isolate Host** and run them together |
| 6 | `get_jwt` missing from the variable picker | The nodes were not connected, so Shuffle did not list it | Draw the edge between the two nodes, save, reopen the node |
| 7 | HTTP nodes failed after a successful test of other nodes | A leftover **Http proxy** `http://192.168.0.1:8080` was set | Clear both proxy fields on every HTTP node |
| 8 | Username / Password fields refilled themselves after every save | Chrome's password manager autofilled the node fields | Use an **Incognito** window, or delete the saved shuffler.io entry |
| 9 | Debug output showed a password and a Slack webhook URL | Autofill leaked into a node and the URL appeared in results | Cleared the fields, regenerated the Slack webhook, **never screenshot node debug output** without redacting |
| 10 | LaZagne reported **0 passwords found** | Clean lab VM, no saved browser or app credentials | Not a problem. The rule fires on execution, not on successful extraction |
| 11 | Many alerts per single LaZagne run | The rule watches `NEW_PROCESS` and `EXISTING_PROCESS`, and LaZagne spawns child processes | Expected. Consider deduplication or a response-side suppression |
| 12 | Rule test showed no match on the example event | The sample event was for `evil.exe` | Edit `FILE_PATH` / `COMMAND_LINE` in the test event to `...\LaZagne.exe` |

## Useful checks

- **Did the detection reach Shuffle?** Open the run and inspect the `Runtime Argument` node: it should show `cat`, `routing`, `link`.
- **Did the user click register?** In the run, the `Isolation detection` node should show `clicked: true`.
- **Did isolation work?** `Isolate Host` returns `200`; LimaCharlie **Sensors List** shows the host as *Isolated*.
- **Tokens expire.** If you get a 401 hours later, run **Get jwt** again.
