# HR-Payroll Automation Hub – GitHub setup (auto-update)

## A. One-time setup (10 minutes)
1. Make a free account at github.com (only YOU need this; your team needs nothing).
2. Click **+ → New repository**. Name: `hr-hub`. Choose **Public**. Create.
3. Unzip this package. In the repo click **Add file → Upload files** and drag in EVERYTHING inside the folder
   (`index.html`, `tools.json`, `tools` folder, `samples` folder, `assets` folder). Click **Commit changes**.
4. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main, folder: / (root) → Save**.
5. Wait 1–2 minutes. Your team link is:  `https://YOUR-USERNAME.github.io/hr-hub/`
   Share this link once. Never share HTML code again.

## B. Update ONE automation later
1. Repo → open the `tools` folder → click the automation file (e.g. `06-time-record-audit.html`).
2. Click the pencil ✎ (Edit), select all, paste the revised code, click **Commit changes**.
   * If the file is big (e.g. `04-time-record-sorting.html`) and the editor won't open it:
     use **Add file → Upload files** inside the `tools` folder and upload the new file with the SAME file name. It replaces the old one.
3. After ~1 minute everyone gets the new version the next time they click **Run Automation** or refresh the page.

| File in `tools` | Automation |
|---|---|
| 01-hrms-payslip.html | HRMS Payslip Engine / Generator |
| 02-attendance-ot-night-ed.html | Attendance, OT & Night-ED (v9) |
| 03-daily-basis-payment.html | Daily Basis Payment Tool (V3) |
| 04-time-record-sorting.html | Time Record Sorting – ID List Wise |
| 05-nil-attendance.html | Nil Attendance |
| 06-time-record-audit.html | Time Record Auto Add/Deletion – Audit |
| 07-lumens-payslip-v7.html | Lumens India Payslip Generator & Mailer (V7) |

## C. Replace a sample / template file
Upload a new file into the `samples` folder with the SAME file name. 

## D. Add a NEW automation
1. Upload `tools/08-my-new-tool.html` (and any sample files into `samples`).
2. Open `tools.json` → pencil ✎ → add a block before the last `]` (don't forget the comma after the previous `}`):
```
  ,{
    "id": "tool-h",
    "name": "My New Automation",
    "desc": "What it does",
    "html": "tools/08-my-new-tool.html",
    "files": [ { "name": "Sample.xlsx", "path": "samples/08-sample.xlsx" } ]
  }
```
3. Commit. It appears in the menu for everyone. To remove one, delete its block in `tools.json`.

## E. Password
* The hub asks for a password before it opens (same password as your original hub).
* To change it: open `set-password.html` on your site (`https://YOUR-USERNAME.github.io/hr-hub/set-password.html`), type the new password, click **Generate**, then copy the result into `config.json` in GitHub (pencil ✎ → replace all → Commit). Team must use the new password after ~1 minute.
* Note: this is a simple page-level lock. It keeps casual visitors out, but it is not bank-level security (the tool files are still public in the repo).

## F. Privacy – please read
* The link is PUBLIC: anyone who gets the link can open it, and anyone can view/download every file in the repo.
* NEVER upload real employee data (names, bank accounts, UAN, salary) to the repo. Use dummy samples only.
  (Tab 07 sample "Salary Sheet (SAMPLE).xlsx" is an anonymised copy: names, emails, bank accounts, IFSC, UAN and ESI numbers were replaced with fake values.)
* The automations run inside each person's own browser. The Excel files your team uploads into a tool are NOT sent to GitHub.
* This online version has no add/edit/delete buttons – all changes are made in GitHub.
