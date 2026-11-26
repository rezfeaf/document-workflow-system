# DocPortal: document workflow and archiving system

A full stack system for archiving documents and routing them through approval chains. I built it on my own during an internship in Riyadh, and it was used as a real internal tool. This repo is the cleaned up portfolio version. Branding, internal addresses and credentials were removed. Some table names and example strings come from the original system.

It is not small. The backend is one Flask file of about 14,000 lines with 126 routes, the database has 25 tables, and the frontend is about 13,000 lines of vanilla JavaScript. I built it feature by feature as requests came in, which is why the last section of this README exists.

## What it does

* Archives documents with folders, custom department fields, simple and advanced search, QR codes, share links and bulk ZIP download
* OCR search over scanned files in English and Arabic (Tesseract and EasyOCR)
* Approval workflows: the sender picks one or more approvers, and every one of them has to approve. Each approver can approve, reject with a required reason, or forward the document to someone else. An admin setting can require a minimum number of approvers, and until it is met the last approver sends the document on to more people. Once fully approved, the document is archived automatically and gets its registration number. Drafts, comments, a full history and timeline, and expiry date alerts are included
* Group messaging with reactions, pins, search, file uploads and attached archive documents, live over Socket.IO
* A chatbot that searches the archive in English and Arabic
* Email notifications per user, over SMTP or Microsoft Graph, with credentials encrypted at rest
* Scanning from network scanners over eSCL, and from USB scanners through a small desktop agent that runs on the user's PC (the agent is not part of this repo)
* Audit log, user and access rights admin, English and Arabic UI with right to left layout, light and dark themes

## How it fits together

```mermaid
flowchart LR
    B["Browser: vanilla JS dashboard"] -->|"REST /api/*"| F["Flask app (server.py)"]
    B <-->|"Socket.IO"| F
    B -->|"USB scans"| A["Local scanner agent on the user's PC"]
    F --> DB[("SQL Server")]
    F --> O["OCR: Tesseract + EasyOCR"]
    F --> M["Email: SMTP or Microsoft Graph"]
    F -->|"eSCL"| N["Network scanners"]
```

The 126 routes group roughly like this: workflow (23), messaging (18), admin (15), documents (10), scanner (9), entities and departments (8), attachments (7), settings (6), notifications (5), folders (4), and a handful of others for OCR, the chatbot, stats and reports.

<!-- Screenshots section: uncomment once the images exist in docs/screenshots/

## Screenshots

Screenshots use fake data.

| Archive and search | Workflow inbox |
|---|---|
| ![Archive](docs/screenshots/archive.png) | ![Workflow inbox](docs/screenshots/workflow.png) |

| Workflow timeline | Arabic and dark mode |
|---|---|
| ![Timeline](docs/screenshots/timeline.png) | ![Arabic dark mode](docs/screenshots/arabic_dark.png) |

-->

## Tech stack

Python, Flask, Flask SocketIO, waitress, pyodbc with SQL Server, cryptography (Fernet) for stored credentials, Tesseract, EasyOCR, pdf2image, pypdf. Frontend is plain JavaScript, HTML and CSS with no framework.

## Running it

This repo needs a SQL Server instance. The app creates 19 of its 25 tables itself if they are missing: the audit log and workflow tables when `server.py` starts, and the messaging, access rights and department dropdown tables the first time each feature is used. Six tables have to exist first: `Adco_Folder`, `Adco_Transactions`, `Adco_Transactions_Attachments`, `Sys_User`, `Sys_Department` and `Sys_Notifications_Mang`.

1. Copy `.env.example` to `.env` and fill in your own values.
2. Create a virtualenv and run `pip install -r requirements.txt`.
3. Install the system packages listed in `requirements.txt`: `tesseract-ocr`, `tesseract-ocr-ara` and `poppler-utils`.
4. Point the `SQLSERVER_*` variables at your database.
5. Run `python server.py`.

Custom field labels and support contacts are kept in `data/field_labels.json` and `data/support_contacts.json`. That folder is not in the repo; the app uses empty defaults until an admin saves either one, and then creates it.

## What I would do differently

I would not ship this structure again.

* **Split `server.py`.** 126 routes in one file is hard to navigate and harder to review. I would use Flask blueprints for workflow, messaging, documents and admin, with one small database module.
* **Split `dashboard_ui.js` the same way.** 13,000 lines in one file should be ES modules.
* **Write tests, starting with the workflow engine.** The approve, reject, forward and resubmit transitions are where a bug does real damage, and right now this repo has no automated tests.
* **Fix resubmit.** Resubmitting a rejected document is broken for every workflow the app creates. Resubmit looks up step 1 of the workflow's template, but the app only creates workflows without a template, so the request fails with an error. A workflow test suite would have caught this.
* **Finish the template engine or remove it.** The database has tables for reusable workflow templates with ordered steps, but nothing in the app creates templates, so every workflow is built from the approvers the sender picks.
* **Hash passwords.** User passwords are stored and compared as plain text in `Sys_User`. They should be stored as salted hashes, with existing plain text passwords rehashed the next time each user logs in.
* **Add an admin password reset.** An admin can set a password only when creating a user. If someone forgets their password, there is no way to reset it from inside the app.
* **Ship the schema.** Letting the app create tables at runtime was quick, but a migration tool and a schema script would make the six required tables reproducible instead of described in a paragraph.

## Notes

Branding, internal addresses and credentials were removed. Some table names and example strings come from the original system. The project shows how I design and build a large application, and it is not meant as a drop in product for a specific organization.
