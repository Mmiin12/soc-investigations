# SOC338 – Lumma Stealer & ClickFix Investigation

## What this is
My notes from investigating alert **SOC338** (*Lumma Stealer - DLL Side-Loading via Click Fix Phishing*, EventID `316`, triggered `2025-03-13T09:44:00+03:00` for `dylan@letsdefend.io`). I went through the alert, mail logs, endpoint data, and containment steps to see what happened and close the alert properly.

## What I looked at
- Alert fields, MITRE ATT&CK mappings, and trigger reason
- The phishing email headers and message text
- Raw Exchange logs for the sending IP
- Host info, browser history, terminal history, and processes on `Dylan`
- Containment status, artifacts added, and final playbook result

## Main takeaways
- The lure email came from `update@windows-update.site` (IP `132.232.40.201`) to `dylan@letsdefend.io` with subject `Upgrade your system to Windows 11 Pro for FREE` and was marked `Allowed`.
- Exchange logs show `132.232.40.201:23542 -> 172.16.20.3:25` at `2025-03-13 07:44:32` with action `Allowed`.
- On endpoint `Dylan` (`172.16.17.216`, Windows 10), `https://windows-update.site/` shows up in browser history at `2025-03-13 23:26:08`, followed by `powershell.exe` and `mshta.exe` activity referencing `https://overcoatpassably.shop/Z8UZbPyVpGfdRS/maloy.mp4` and a fake reCAPTCHA ID (`3824`).
- I contained the host (`Host Contained`), added the key indicators as artifacts, and closed the alert as **True Positive** (`20` / `100% success rate`).

## Order of events
1. Phishing email from `update@windows-update.site` (`132.232.40.201`) came through and was allowed.
2. Host `Dylan` (`172.16.17.216`) visited `https://windows-update.site/`.
3. Terminal and process logs showed `powershell.exe` and `mshta.exe` activity tied to `https://overcoatpassably.shop/Z8UZbPyVpGfdRS/maloy.mp4`.
4. The host was contained, artifacts were logged, and the alert was closed as **True Positive**.

---

## Walkthrough

### 1. Alert details
Started here to check timestamp, rule details, and which indicators were already flagged.

![SIEM Alert Details](../01-alert-details-soc338.png)

- **In the screenshot:** EventID `316`, `2025-03-13T09:44:00+03:00`, rule `SOC338 - Lumma Stealer - DLL Side-Loading via Click Fix Phishing`, type `Data Leakage`, difficulty `Medium`, MITRE ATT&CK tags (`T1059`, `T1059.001`, `T1204`, `T1204.001`, `T1574`, `T1574.002`, `T1027`, `T1105`), SMTP IP `132.232.40.201`, action `Allowed`, subject `Upgrade your system to Windows 11 Pro for FREE`, source `update@windows-update.site`, destination `dylan@letsdefend.io`.
- **My take:** Since the action was `Allowed`, I couldn't treat it as automatically blocked – I needed to check mail logs and the endpoint to see if the user interacted with it.

### 2. The phishing email
Checked the email itself to see sender info, date, and how it tried to trick the user.

![Phishing Email Details](../02-phishing-email-details.png)

- **In the screenshot:** `From: update@windows-update.site`, `To: dylan@letsdefend.io`, `Subject: Upgrade your system to Windows 11 Pro for FREE`, `Sender IP: 132.232.40.201`, `Date: 2025-03-13 07:44:00`, `Action: Allowed`, plus body text pitching a free Windows 11 Pro upgrade with no downloads or complicated steps.
- **My take:** Fake update lures from a domain like `windows-update.site` are classic bait to get someone clicking or running instructions on their machine.

### 3. Mail log search
Searched raw logs for the sending IP to verify the mail server side.

![Log Management Exchange Search](../03-log-management-exchange.png)

- **In the screenshot:** Searching `Raw Log contains "132.232.40.201"` gave `1 events found`: `2025-03-13 07:44:32 | Exchange | 132.232.40.201:23542 -> 172.16.20.3:25 | SMTP Address: 132.232.40.201, Device Action: Allowed, ...`.
- **My take:** Confirms the SMTP IP and `Allowed` status in Exchange logs (`172.16.20.3:25`).

### 4. Host & browser history
Checked endpoint `Dylan` to see if the phishing site was actually opened.

![Endpoint Browser History](../04-endpoint-browser-history.png)

- **In the screenshot:** Host `Dylan` (domain `LetsDefend`, IP `172.16.17.216`, 64-bit `Windows 10`, primary user `Dylan`, containment off at this point) with a browser history hit at `2025-03-13 23:26:08` for `https://windows-update.site/`.
- **My take:** The user did visit `https://windows-update.site/`, so the next step was checking terminal and process activity on that host.

### 5. Terminal history
Looked at command lines around `23:26` to see what ran after the browser visit.

![Endpoint Terminal History](../05-endpoint-dylan-terminal-history.png)

- **In the screenshot:** Three commands between `Mar 13 2025 23:26:19` and `23:26:32` running `PowerShell.exe` / `powershell.exe` (`-w 1`, `-replace` string building `mshta.exe` with `https://overcoatpassably.shop/Z8UZbPyVpGfdRS/maloy.mp4`, and `"I am not a robot - reCAPTCHA Verification ID: 3824"`).
- **My take:** That fake reCAPTCHA text combined with PowerShell and `mshta.exe` hitting `overcoatpassably.shop` lines up cleanly with ClickFix behavior.

### 6. Processes
Checked the process list on `Dylan` to see PIDs, parent processes, and timing.

![Endpoint Process Tree](../06-endpoint-dylan-processes.png)

- **In the screenshot:** `chrome.exe` (PID `5188`, parent `explorer.exe`), `powershell.exe` (PID `624`, parent `explorer.exe` at `23:26:31`; PID `7308`, parent `powershell.exe` at `23:26:32`), and `mshta.exe` (PID `7284`, parent `powershell.exe` at `23:26:20`).
- **My take:** Seeing `powershell.exe` and `mshta.exe` active right around `23:26` shows script/lolbin execution happened on the machine, not just a page load.

### 7. Containment
Turned on host containment on `Dylan` to isolate the endpoint.

![Endpoint Contained](../07-endpoint-dylan-contained.png)

- **In the screenshot:** Host `Dylan` (`172.16.17.216`, Windows 10) showing `Containment` toggled on (`Host Contained`).
- **My take:** Isolating the host cuts off further network/C2 activity while wrapping up the rest of the investigation.

### 8. Artifacts
Added the observed indicators to the playbook artifacts.

![Playbook Add Artifacts](../08-playbook-add-artifacts.png)

- **In the screenshot:** Entries for `https://windows-update.site/` (`ClickFix phishing URL`, `URL Address`), `https://overcoatpassably.shop/...` (`Malicious payload/C2`, `URL Address`), `132.232.40.201` (`Source IP delivering p...`, `IP Address`), and `172.16.17.216` (`Compromised endpo...`, `IP Address`).
- **My take:** Good to keep the URLs, sender IP, and host IP together in one place for follow-up.

### 9. Closing the alert
Checked the closed alert view to verify the final result and playbook score.

![Closed Alert True Positive](../09-closed-alert-true-positive-100.png)

- **In the screenshot:** Under `CLOSED ALERTS`, EventID `316` (`SOC338 - Lumma Stealer - DLL Side-Loading via Click Fix Phishing`, `Critical`, `Data Leakage`) shows `Result: True Positive`, `Playbook Score: 20 (100% success rate)`, with playbook steps like `Containment` (`Next`) and `Check If Someone Opened the Malicios File/URL?` (`Opened`) completed.
- **My take:** `True Positive` fits here given the delivered lure email, site visit, and PowerShell/MSHTA activity on the endpoint.
