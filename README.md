# CreativeOS on Vault: Secure AI and Chain of Title

Break Through Tech AI Studio, Fall 2026 · Host company: Hollywood Studios

CreativeOS gives screenwriters one place, built on Hollywood Studios' Vault, to write a script, share it securely, see how readers engage with it, and work on it as a team. Alongside it, the AI budgeting workstream estimates production costs from a screenplay.

---

### 👥 **Team Members**

| Name | GitHub Handle | Contribution |
|------|---------------|--------------|
| Yunzhe Zheng | @YunzheOVE | Writing space (screenplay editor, PDF import), secure document sharing, reading analytics, version history, and team collaboration |
| Sharvi Arora | @file-exe-not-evailable | AI budgeting research (Workstation OS), project management, team coordination |
| _Teammate name_ | _@handle_ | _To be filled in_ |
| _Teammate name_ | _@handle_ | _To be filled in_ |

---

## 🎯 **Project Highlights**

- Built a screenplay editor inside Vault that formats pages as you type, suggests character names, and imports existing PDF scripts by reading each line's position on the page.
- Built DocSend-style secure sharing: one private link per reader, with an email gate and one-time codes, passcodes with lockout, NDA signing, reader watermarks, and access revocation that reaches pages already open.
- Gave creators honest reading analytics: active reading time that skips idle and hidden tabs, per-visit detail, and per-page drop-off.
- Added team collaboration: an editor role, conflict-safe saving so one save never overwrites another, line-level comments, and draft backup.
- Verified the work with 317 automated checks against the real database and storage, plus 52 offline checks, all passing.
- _AI budgeting highlights: to be filled in by the budgeting team._

---

## 👩🏽‍💻 **Setup and Installation**

The CreativeOS code lives in Hollywood Studios' private repository, `maherhasannn/hsi` (branch `yun/docsend`, [pull request #2](https://github.com/maherhasannn/hsi/pull/2)). You need access to that repository to run it.

1. Clone the repository and switch to the branch:
   ```bash
   git clone https://github.com/maherhasannn/hsi.git
   cd hsi
   git checkout yun/docsend
   ```
2. Install dependencies (current Node.js LTS):
   ```bash
   npm install
   ```
3. Create `.env.local` from `.env.example` and fill in:
   - `DATABASE_URL`: a Neon Postgres connection string
   - `BLOB_READ_WRITE_TOKEN`: a Vercel Blob token, for file uploads
   - `RESEND_API_KEY`: optional; without it, sign-in codes are printed to the server log
4. Apply the database schema: `npm run db:schema`
5. Start the app: `npm run dev`, then open http://localhost:5173
6. Run the checks, for example `npx tsx scripts/eval-docsend.mts` and `npx tsx scripts/eval-collaboration.mts`, plus `npm run test:pdf` for the offline PDF checks.

_AI budgeting setup (notebooks and data in this repository): to be filled in._

---

## 🏗️ **Project Overview**

This project is part of the Break Through Tech AI Program's AI Studio, where fellows work on a real problem for a host company. Our host, Hollywood Studios, is building a secure AI platform for the creative industry: Vault is the secure repository, and CreativeOS is the workspace on top of it.

**The problem.** Screenwriters write, share and protect their work in separate tools. Scripts live in desktop apps such as Final Draft that other software can't plug into. Once a PDF is emailed, the writer can't see who read it or take it back. Drafts, dates and authorship end up scattered across files and inboxes.

**Our scope.** The team split the work into two workstreams:

- **Writing, sharing and collaboration** (Yunzhe): bring writing, secure sharing, reading analytics, version history and teamwork into Vault, so the script and its full history stay in one place.
- **AI budgeting** (_team members_): estimate production cost from a screenplay using Hollywood Studios' CRG analysis pipeline. _To be filled in._

**Why it matters.** Unreleased scripts are valuable intellectual property. Controlling who can read a script, tracing a leak back to its source, and keeping a dated record of every draft protects writers and supports chain of title.

---

## 📊 **Data Exploration**

**Writing, sharing and collaboration.** This workstream is product engineering rather than modeling, so it uses no training dataset. It works with Vault's own data: scripts stored as plain-text Fountain, uploaded PDFs in private Blob storage, and reading sessions recorded in Postgres (`vault_view_sessions`). Sample scripts used for testing were written for the demo.

**AI budgeting.** _To be filled in by the budgeting team: datasets, preprocessing and insights._

---

## 🧠 **Model Development**

**Writing, sharing and collaboration.** No machine-learning model. The main technical pieces are:

- **PDF import:** pdf.js reads each piece of text with its position. Text at the same height becomes one line, and the line's left indent decides its type (scene heading, action, character, parenthetical, dialogue or transition).
- **Reading time:** the reader's browser counts seconds only while the tab is visible and the reader was active in the last 90 seconds. A heartbeat every 15 seconds reports it, and the server rejects impossible jumps.
- **Access security:** email codes are single-use, expire after 10 minutes, and allow 5 tries. A correct code gives that browser a random viewer token, valid for 24 hours, and the server stores only its hash. Passcodes are hashed with PBKDF2-SHA512.
- **Conflict-safe saving:** each save says which revision it started from, and the database accepts it only if no one has saved since (optimistic locking).

**AI budgeting.** _To be filled in by the budgeting team: models, features and training setup._

---

## 📈 **Results & Key Findings**

**Writing, sharing and collaboration.**

| Test suite | Passing |
|------------|---------|
| Secure sharing (DocSend) | 149 / 149 |
| Collaboration | 59 / 59 |
| Access controls | 32 / 32 |
| Revocation | 24 / 24 |
| PDF (live storage) | 22 / 22 |
| Notifications | 16 / 16 |
| Document updates | 15 / 15 |
| PDF (offline) | 52 / 52 |

- The live suites (317 checks) run against the real Neon database and Vercel Blob storage.
- Every feature was clicked through in a desktop browser as an owner, an editor, a viewer and a link reader.
- Switching views on a long script went from about 20 seconds to about 0.15 seconds after a rendering fix.

**AI budgeting.** _To be filled in by the budgeting team: metrics and findings._

---

## 🚀 **Next Steps**

**Writing, sharing and collaboration.**

- Merge the work into the main app and deploy it, then test on phones and the live site.
- Verify the sending domain so production emails (invites, codes, visit alerts) are delivered.
- Replace the browser's built-in PDF viewer, which lets readers save the file and gives no per-page statistics.
- Test collaboration with two real people at once, and consider live co-editing, which needs a real-time sync service.

**AI budgeting.** _To be filled in by the budgeting team._

---

## 📝 **License**

_To be confirmed with our Challenge Advisor._ The CreativeOS code belongs to Hollywood Studios and is kept in their private repository.

---

## 📄 **References**

- [DocSend: how it works](https://www.docsend.com/how-it-works/) and [DocSend link settings](https://help.dropbox.com/share/dropbox-docsend-link-settings-in-content-library), which shaped the secure-sharing feature set
- [Fountain screenplay format](https://fountain.io/)
- [pdf.js](https://mozilla.github.io/pdf.js/), used for PDF import
- _AI budgeting references: to be added._

---

## 🙏 **Acknowledgements**

Thank you to our Challenge Advisors at Hollywood Studios, Maher Hasan and Sir Steven Saxton, and to our AI Studio Coach, Ishan Patwardhan, for their guidance throughout the project.
