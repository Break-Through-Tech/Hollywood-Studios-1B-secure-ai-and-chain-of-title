# CreativeOS on Vault: Secure AI and Chain of Title

Break Through Tech AI Studio, Fall 2026 · Host company: Hollywood Studios

CreativeOS gives screenwriters one place, built on Hollywood Studios' Vault, to write a script, share it securely, see how readers engage with it, and work on it as a team. Alongside it, the AI budgeting workstream estimates production costs from a screenplay.

---

### 👥 **Team Members**

| Name | GitHub Handle | Contribution |
|------|---------------|--------------|
| Yunzhe Zheng | @YunzheOVE | Writing space (screenplay editor, PDF import), secure document sharing, reading analytics, version history, and team collaboration |
| Sharvi Arora | @file-exe-not-evailable | AI budgeting research (Workstation OS), project management, team coordination |
| Han Le          | @han-hangoc-le          | AI budgeting: made the CRG script analysis reliable, and tested it on real screenplays |
| Carolyn Lu | @carolynlu | Dataset exploration, initial CRG model testing and AI budgeting research |
| Sreenidhi Palaniappan| @SreenidhiP | Dataset exploration, CRG model testing, workstation OS research, and initial fine-tuning|

---

## 🎯 **Project Highlights**

- Built a screenplay editor inside Vault that formats pages as you type, suggests character names, and imports existing PDF scripts by reading each line's position on the page.
- Built DocSend-style secure sharing: one private link per reader, with an email gate and one-time codes, passcodes with lockout, NDA signing, reader watermarks, and access revocation that reaches pages already open.
- Gave creators honest reading analytics: active reading time that skips idle and hidden tabs, per-visit detail, and per-page drop-off.
- Added team collaboration: an editor role, conflict-safe saving so one save never overwrites another, line-level comments, and draft backup.
- Verified the work with 317 automated checks against the real database and storage, plus 52 offline checks, all passing.
- Made the CRG script analysis reliable: a failed AI answer is now reported as an error instead of a made-up score of 50, the same script gets the same scores every run, and a full-length script is read in batches of scenes so no part is cut off.
- Updated the CRG scores to the weights in the CRG spec, and added one overall CRG score.
- Ran the full pipeline on two feature-length screenplays: each finished in 3 to 6 minutes, and 138 offline checks pass.
- _AI budgeting highlights (production breakdown): to be filled in._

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

**AI budgeting: CRG script analysis.** The code is in the same private repository, on branch `hanle/crg`.

1. Follow steps 1 to 5 above, but check out `hanle/crg` instead of `yun/docsend`.
2. In `.env.local`, set the AI model the analysis uses: `LLM_PROVIDER`, `LLM_HOST`, `LLM_MODEL` and `LLM_API_KEY`. Optional: `LLM_SEED` (fixed seed for repeatable answers) and `LLM_CONTEXT_TOKENS` (the model's context size, needed for small local models).
3. In the app, open a project with a screenplay (PDF, Final Draft, Fountain or plain text) and run the analysis.
4. Run the offline checks, which need no database, network or API key: `node --experimental-strip-types scripts/test-analysis.mjs`

_AI budgeting setup (production breakdown): to be filled in._

---

## 🏗️ **Project Overview**

This project is part of the Break Through Tech AI Program's AI Studio, where fellows work on a real problem for a host company. Our host, Hollywood Studios, is building a secure AI platform for the creative industry: Vault is the secure repository, and CreativeOS is the workspace on top of it.

**The problem.** Screenwriters write, share and protect their work in separate tools. Scripts live in desktop apps such as Final Draft that other software can't plug into. Once a PDF is emailed, the writer can't see who read it or take it back. Drafts, dates and authorship end up scattered across files and inboxes.

**Our scope.** The team split the work into two workstreams:

- **Writing, sharing and collaboration** (Yunzhe): bring writing, secure sharing, reading analytics, version history and teamwork into Vault, so the script and its full history stay in one place.
- **AI budgeting** (Sharvi, Han Le, Carolyn, _team members_): estimate production cost from a screenplay using Hollywood Studios' CRG analysis pipeline. The pipeline reads a script, breaks it into scenes, analyses its four acts, and scores it on Coverage (story quality), Relativity (market fit) and Greenlight (readiness to produce). Han Le made this pipeline reliable and able to read full-length scripts. _Production breakdown: to be filled in._

**Why it matters.** Unreleased scripts are valuable intellectual property. Controlling who can read a script, tracing a leak back to its source, and keeping a dated record of every draft protects writers and supports chain of title.

---

## 📊 **Data Exploration**

**Writing, sharing and collaboration.** This workstream is product engineering rather than modeling, so it uses no training dataset. It works with Vault's own data: scripts stored as plain-text Fountain, uploaded PDFs in private Blob storage, and reading sessions recorded in Postgres (`vault_view_sessions`). Sample scripts used for testing were written for the demo.

**AI budgeting: CRG script analysis.** No training dataset: the pipeline uses an existing AI model. It was tested on two public screenplays, kept out of the repository:

| Script | PDF pages | Scenes found |
| --- | --- | --- |
| Whiplash (2014) | 114 | 117 |
| The Truman Show (1998) | 109 | 182 |

- **Preprocessing:** the text is pulled from the PDF, then code (not the AI) splits it into scenes at each scene heading. Page counts are estimated from text length (1,250 characters per page).
- **Unreadable files are refused with a clear message:** Word files (.docx) and end-to-end encrypted projects. Images are skipped.
- **Insight:** the AI recognises famous scripts from its training data. For The Truman Show it quoted the film's real $60 million budget, so famous films are not a fair test of estimating cost from the pages.

_AI budgeting (production breakdown): to be filled in._

---

## 🧠 **Model Development**

**Writing, sharing and collaboration.** No machine-learning model. The main technical pieces are:

- **PDF import:** pdf.js reads each piece of text with its position. Text at the same height becomes one line, and the line's left indent decides its type (scene heading, action, character, parenthetical, dialogue or transition).
- **Reading time:** the reader's browser counts seconds only while the tab is visible and the reader was active in the last 90 seconds. A heartbeat every 15 seconds reports it, and the server rejects impossible jumps.
- **Access security:** email codes are single-use, expire after 10 minutes, and allow 5 tries. A correct code gives that browser a random viewer token, valid for 24 hours, and the server stores only its hash. Passcodes are hashed with PBKDF2-SHA512.
- **Conflict-safe saving:** each save says which revision it started from, and the database accepts it only if no one has saved since (optimistic locking).

**AI budgeting: CRG script analysis.** No model is trained. The pipeline sends prompts to a large language model; tests used Google's Gemini Flash-Lite. One run works in three stages:

1. **Read the script in batches.** Up to 8 scenes per AI call. If an answer is cut off, the batch is split in half and tried again. Progress is saved after each batch, so a stopped run picks up where it left off.
2. **Overview and acts.** One call finds the title, genre, characters and the four acts, and code checks that the acts cover every scene in order. Then one call analyses each act.
3. **Scores.** 19 calls score the script: 8 Coverage, 6 Relativity and 5 Greenlight categories. Code combines them into the overall CRG score: Coverage 40%, Relativity 30%, Greenlight 30%.

A run makes about 24 calls plus one per batch of scenes. Changes made to the original pipeline:

- **No fake scores:** an unusable AI answer used to count as 50. Now it is retried once, then reported as an error.
- **Repeatable:** calls run at temperature 0 with a fixed seed, so the same script gets the same scores.
- **Nothing cut off silently:** if a prompt is too big for the model or the answer is cut short, the run stops with a clear error instead of scoring part of the script.
- **Full-length scripts:** the whole script used to go into one call. It is now read in batches of scenes, as above.
- **Weights from the CRG spec:** for example, Dialogue went from 12% to 17.5% of Coverage, and Greenlight's "Overall Recommendation" category was removed.
- **Short scripts:** a script with fewer than 4 scenes can now share a scene between acts. Before, its overview always failed.

_AI budgeting (production breakdown): to be filled in._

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

**AI budgeting: CRG script analysis.** One full run per script, on Gemini Flash-Lite:

| Script | AI calls | Time | CRG score | AI's budget estimate | Real budget |
| --- | --- | --- | --- | --- | --- |
| Whiplash | 40 | 3 min 18 s | 94 | $3M-$5M | about $3.3M |
| The Truman Show | 48 | 6 min 9 s | 96 | $60M-$90M | about $60M |

- Running the same short script 3 times gave the same score (92) and the same text each time.
- 138 offline checks pass, covering scene splitting (33), batched reading and recovery (39), safe AI calls (39), prompt size and file types (16), and CRG weights (11).
- The budget estimates are close, but the AI likely recalled these famous films rather than estimating from the pages. Today the budget is one range written inside a score, not a separate, itemised estimate.

_AI budgeting (production breakdown): to be filled in._

---

## 🚀 **Next Steps**

**Writing, sharing and collaboration.**

- Merge the work into the main app and deploy it, then test on phones and the live site.
- Verify the sending domain so production emails (invites, codes, visit alerts) are delivered.
- Replace the browser's built-in PDF viewer, which lets readers save the file and gives no per-page statistics.
- Test collaboration with two real people at once, and consider live co-editing, which needs a real-time sync service.

**AI budgeting: CRG script analysis.**

- Send each act's full text to the act analysis. Today only the first 20,000 characters of each act are sent, so most acts of a feature-length script lose their second half.
- Add a separate budget step: the AI lists what the script needs (locations, cast, night shoots, effects), and code prices it from a rate table by budget level (indie to studio) and filming approach (such as virtual sets). Updating the table keeps prices current as technology changes.
- Test on scripts the AI has never seen, so results show estimation rather than memory.
- Check that the AI's scene summaries match the script, since the scores are based on those summaries, not the script itself.

_AI budgeting (production breakdown): to be filled in._

---

## 📝 **License**

_To be confirmed with our Challenge Advisor._ The CreativeOS code belongs to Hollywood Studios and is kept in their private repository.

---

## 📄 **References**

- [DocSend: how it works](https://www.docsend.com/how-it-works/) and [DocSend link settings](https://help.dropbox.com/share/dropbox-docsend-link-settings-in-content-library), which shaped the secure-sharing feature set
- [Fountain screenplay format](https://fountain.io/)
- [pdf.js](https://mozilla.github.io/pdf.js/), used for PDF import
- Hollywood Studios' CRG specification, the source of the category weights (internal)
- [Gemini API: OpenAI compatibility](https://ai.google.dev/gemini-api/docs/openai), used to run the tests on Gemini
- [unpdf](https://github.com/unjs/unpdf), used to read text from PDF scripts
- _AI budgeting references (production breakdown): to be added._

---

## 🙏 **Acknowledgements**

Thank you to our Challenge Advisors at Hollywood Studios, Maher Hasan and Sir Steven Saxton, and to our AI Studio Coach, Ishan Patwardhan, for their guidance throughout the project.
