# Document Chaser

Client document collection on autopilot for small accounting and bookkeeping firms.

Every tax season, accountants lose days chasing clients for P60s, bank statements and receipts. Document Chaser sends each client a personal checklist and upload link, reminds them only about what is still missing, files every upload in the right folder, and flags the clients who need a phone call. The accountant approves every message before anything goes out.

[![Watch the 1-minute demo](docs/thumbnail.png)](https://youtu.be/c3VCUS2RGwg)

**[Watch the 1-minute demo](https://youtu.be/c3VCUS2RGwg)** (silent, with captions)

> This is a working demo build with fictional clients. It is not yet deployed at a firm, so no results are claimed here.

## How it works

```mermaid
flowchart LR
    A[Accountant ticks 'approved'<br/>in the tracker] --> W1[W1: Send checklist]
    W1 -->|personal upload link| C[Client]
    C -->|uploads a document| T[Tally form]
    T -->|webhook| W2[W2: Receive upload]
    W2 --> D[(Google Drive<br/>client folder)]
    W2 --> S[(Google Sheet<br/>tracker + log)]
    W2 -->|all documents in| E[Thank client<br/>+ tell accountant]
    W3[W3: Reminders<br/>scheduled] --> S
    W3 -->|still missing| C
    W3 -->|3 reminders, no reply| F[Status 'Call needed'<br/>+ alert accountant]
```

| Workflow | Trigger | What it does |
|---|---|---|
| **1. Send checklist** | Schedule | Finds approved clients that haven't been contacted, builds each one's personal upload link, emails their checklist, marks them `Waiting` and logs it. |
| **2. Receive uploads** | Tally webhook | Reads which document(s) the client sent (several can be ticked for one combined file), downloads the file, saves it to Drive as `C001 Sarah Okafor - P60 - file.pdf`, moves the documents from `missing` to `received`, and logs it. When nothing is missing, it thanks the client and emails the accountant. |
| **3. Reminders** | Schedule | For clients still `Waiting` and quiet for 3 days, sends a reminder that lists **only the documents still missing** and thanks them for what already arrived. After 3 reminders it stops emailing, sets `Call needed` and alerts the accountant. |

## Design decisions

- **Human approval first.** Nothing is emailed until the accountant ticks `approved`. Escalation goes to a person, not to a fourth automated email.
- **Reminders only ask for what's missing.** Clients are never told to "resend everything".
- **Data stays in the firm's own tools.** Google Sheets, Drive and Gmail here; the same design maps to Excel, OneDrive and Outlook.
- **Every action is logged** (checklist sent, file received, reminder N, call needed) so the firm can see what happened and when.
- **Unexpected uploads are kept, not lost.** A document that isn't on the client's checklist is saved and logged as `not on checklist`.
- **Clear failure on a bad link.** If the form is opened without a client ID, the workflow stops with an explicit error instead of guessing.

## Stack

n8n · Google Sheets · Google Drive · Gmail · Tally (form + webhook) · JavaScript (n8n Code nodes)

## Setup

1. **Sheet.** Create a Google Sheet with two tabs, `Clients` and `Log`, using the headers in [`docs/clients-template.csv`](docs/clients-template.csv) and [`docs/log-template.csv`](docs/log-template.csv). Make `approved` a checkbox column.
2. **Form.** Create a Tally form with hidden fields `client_id` and `name`, a multiple-choice question "Which document are you uploading?" (allow several answers) and a file upload field.
3. **Import** the three files in [`workflows/`](workflows) into n8n.
4. **Replace the placeholders.** `YOUR_GOOGLE_SHEET_ID` (all Sheets nodes), `https://tally.so/r/YOUR_FORM_ID` (W1 code), and `accountant@yourfirm.com` (W2 and W3 alert emails). Change the firm name in the email templates.
5. **Connect credentials** for Google Sheets, Google Drive and Gmail in each node, and pick a Drive folder in W2.
6. **Point Tally's webhook** at W2's production URL and activate all three workflows.

For a live demo, set `MINUTES_BETWEEN = 2` in W3's "Who needs what" node and run W3 every minute, so a full reminder cycle plays out in about 10 minutes.

## Built by

Damilola Akinbobola, [Automates It](https://automatesit.co). I build automations for small professional-services firms.
