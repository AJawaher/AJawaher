# Hi, I'm Jawaher 👋

**Senior Odoo Developer** based in Tunis, Tunisia — 5+ years building and customizing ERP solutions with **Odoo (v10 → v20)** and **Python**.

🟢 **Available now** — open to remote roles and relocation.

---

## 🛠️ What I do

- **Custom Odoo modules** — models, business logic, views, reports and access rules tailored to real business processes
- **Multi-version Odoo work** — hands-on experience from v10 to v20, including adapting code across versions
- **ERP integrations** — connecting Odoo with external systems and APIs
- **Clean delivery** — Git workflows, automated tests and CI/CD pipelines (GitLab, GitHub Actions)
- **Python beyond Odoo** — currently working with speech recognition and machine translation models
- **AI automation for Odoo** — 10 Claude Code agents covering the project lifecycle: module porting, code review, automated tests, UAT, translation, release notes, data migration and end-user documentation

## 🧩 Odoo 19 modules

14 open-source repositories (LGPL-3), each with automated tests in GitHub Actions and French and Arabic translations.

**Integrations**

| Module | What it does | Tests |
|---|---|---|
| [odoo-rest-api](https://github.com/AJawaher/odoo-rest-api) | Versioned JSON REST API with OpenAPI docs, hashed API keys, whitelists and signed webhooks | 137 |
| [odoo-soap-connector](https://github.com/AJawaher/odoo-soap-connector) | No-code SOAP client: WSDL import, field mapping, controlled retries, masked call log, SSRF protection | 64 |
| [odoo-sms-whatsapp-notify](https://github.com/AJawaher/odoo-sms-whatsapp-notify) | SMS and WhatsApp messages when records are created, change or reach a date | 26 |

**Tunisia**

| Module | What it does | Tests |
|---|---|---|
| [odoo-tn-withholding-tax](https://github.com/AJawaher/odoo-tn-withholding-tax) | Withholding tax on vendor payments, certificates and the monthly TEJ XML file | 21 |
| [odoo-payment-tunisia](https://github.com/AJawaher/odoo-payment-tunisia) | Online payments in dinars with Flouci and Konnect (not yet run against the live services) | 19 |

**Business processes**

| Module | What it does | Tests |
|---|---|---|
| [odoo-approval-engine](https://github.com/AJawaher/odoo-approval-engine) | Multi-level approvals on any button of any model, configured without code | 95 |
| [odoo-employee-loans](https://github.com/AJawaher/odoo-employee-loans) | Loans and salary advances: policy checks, approval, repayment schedules and payroll deductions | 99 |
| [odoo-hr-self-service](https://github.com/AJawaher/odoo-hr-self-service) | Time off, HR document requests and contact details from the employee portal | 28 |
| [odoo-document-expiry](https://github.com/AJawaher/odoo-document-expiry) | Expiry tracker for any record: reminders, renewal chain and PDF report | 36 |
| [odoo-pos-manager-approval](https://github.com/AJawaher/odoo-pos-manager-approval) | Manager PIN for large discounts, price changes, refunds and deleted lines in the POS | 14 |

**Reporting, control and UI**

| Module | What it does | Tests |
|---|---|---|
| [odoo-kpi-dashboard](https://github.com/AJawaher/odoo-kpi-dashboard) | OWL and Chart.js KPI dashboards with period comparisons and targets, computed with the viewer's rights | 81 |
| [odoo-xlsx-report-builder](https://github.com/AJawaher/odoo-xlsx-report-builder) | Excel reports on any model without code, downloaded or emailed on a schedule | 21 |
| [odoo-audit-trail](https://github.com/AJawaher/odoo-audit-trail) | Who changed which field, when, and from what to what | 24 |
| [odoo-field-widgets](https://github.com/AJawaher/odoo-field-widgets) | OWL clock and year pickers | 14 |

Also: [odoo-dev-template](https://github.com/AJawaher/odoo-dev-template) (Docker dev environment and reusable CI).

## ⭐ Featured project

### [claude-odoo-agents](https://github.com/AJawaher/claude-odoo-agents)

Ten AI agents for Claude Code that automate the **Odoo project lifecycle**, each field-tested on real Odoo 19 projects in throwaway databases:

**Development and delivery**
- 🔁 **Module porter**: ports a module across versions (e.g. 15 → 19), installs it and runs functional and UI checks; found runtime crashes a clean install missed
- 🔍 **Code reviewer**: Odoo-specific audit (ACLs, record rules, `sudo()`, SQL, multi-company, accounting rules), each finding with evidence and a fix
- 🧪 **Test writer**: TransactionCase / Form / access-rights tests run until green, with mutation checks to prove they catch bugs; found 3 real bugs
- ✅ **UAT tester**: plain-language scenarios run in a real browser, checked on screen and in the database, with HTML / JSON / JUnit reports
- 🌍 **Translator**: French and Arabic `.po` files validated, loaded in Odoo and checked in the right-to-left UI
- 📝 **Release notes**: client notes with before/after screenshots, plus deployment steps and rehearsed migrations
- 📥 **Data importer**: messy client spreadsheets turned into clean, idempotent imports with zero errors, a data-quality report and a go-live runbook

**Documentation and training**
- 🎬 **Training videos**: captions, click highlights and an offline AI voice-over (Piper TTS + ffmpeg), synced to within one frame, with `.srt` subtitles
- 📄 **Word user guides**: annotated screenshots, a real table of contents, procedures and field tables built from the source code
- 📘 **Module READMEs**: features traced to the code, technical tables and annotated screenshots

[![Demo: the agent filling in an Odoo quotation with captions and highlights](https://raw.githubusercontent.com/AJawaher/claude-odoo-agents/main/docs/media/training-video-demo.gif)](https://github.com/AJawaher/claude-odoo-agents)

## 🧰 Tech stack

![Odoo](https://img.shields.io/badge/Odoo-714B67?style=flat&logo=odoo&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![XML](https://img.shields.io/badge/XML-005FAD?style=flat&logo=xml&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat&logo=gitlab&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=claude&logoColor=white)

## 🎓 Background

Software Engineering degree — ISSAT Sousse (2020)

## 📫 Get in touch

Open to Odoo developer, technical consultant and Python roles, remote or with relocation.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Jawaher_Amara-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jawaher-amara-25aa5b112)
[![Email](https://img.shields.io/badge/Email-jaweheramara%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:jaweheramara@gmail.com)
