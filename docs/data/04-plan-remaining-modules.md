# Plan: complaints, registers, and prevention

Output A still has to classify and describe three modules that are not tables in v3. The source for all three is the architecture pack (draft v0.3, 30 November 2026), section 8 and the four entity diagrams. Story workbooks are indexed there and are not in the pack folder, so a row is written only when the diagram or the section text names the field.

The classification rules in `01-classification-and-handling.md` stay as they are. These modules do not get new classes. Each module adds rows to the protected-field register and a logical dictionary. Every row is marked **designed, not implemented**. Physical indexes, partitioning, and a review with EACC and the Backend Lead stay in task 3.3 and happen after the logical model is written.

Shared rules already fixed in the pack, and used as-is:

- One Postgres database per service: `complaints`, `correspondence`, `registers`, `prevention`.
- `created_at` and `created_by` on every table. `updated_at` and `updated_by` only where a row can change. Append-only tables get a new row instead of an update.
- User columns hold a person id, never a name or an email.
- Record numbers use the pack's codes: `CPL`, `INQ`, `DCL`, `SRV`, `REC`, `ADV`. `CMP` is already used by DIALs compliance determinations and is not reused.

Correspondence is one service used by complaints and by prevention. It is written once, with the complaints pass.

## Order

Registers first, then complaints (with correspondence and Form N), then prevention.

Registers are the smallest statutory set and they sit next to the declaration work already drafted. Complaints carry the sensitive identity rules and the open legal points, so they should be written while those points are still listed rather than guessed. Prevention is the largest model and is mostly institutional, so it is last and mostly Internal or Confidential.

## 1. Registers

Source: architecture pack section 5.4 and 8.4, `diagrams/coi-registers/erd-registers.svg`. Stories R01–R12.

One `declaration` table holds every form. The form code is a column (`A`, `B`, `E`, `G`, `J`, `offer`, `acceptance`, `permission`). The form's own fields sit in an encrypted `body`. A form change is a new schema version, not a new table. Registers C, D, F, H and I are views over `register_entry`, written from a decision, never typed twice, never deleted. A correction supersedes the entry.

| Entity | What it is | Class to apply |
|---|---|---|
| `reporting_entity` | The entity's own list. Name, type, KRA PIN, EACC file number, successor | Name and identifiers Confidential. KRA PIN stays on the same open question as a spouse's KRA PIN in the DIALs register |
| `authority` | Who may process which declaration types, and the instrument | Internal |
| `declaration` | Any COI form. `body` is encrypted | The ciphertext column is Highly confidential. Status, form code, dates and lateness are Internal |
| `related_party` | Giver, recipient, donor, employer. Name in the clear, registration or ID encrypted | Highly confidential for the encrypted identifier. Name Confidential |
| `check_flag` | Rule result (gift limit, twice a year, securities threshold). A person clears it | Confidential |
| `recommendation`, `decision`, `direction` | Recommend, then decide. The recommender is not the decider | Confidential. The letter is a correspondence reference, not a copy of the text |
| `gift_custody` | Where a surrendered gift is, and its disposal | Confidential |
| `register_entry` | The statutory register projection. `columns` is jsonb. Forms C, D, F, H, I | Stored row is Confidential or Highly confidential, following the form. The public inspection copy is a separate projection with closed fields removed, and is not classed Public at rest |
| `inspection_request` | Written request to inspect. Requester is encrypted. Seven-day reply | Confidential |
| `compliance_report` | Form L, compiled and confirmed | Confidential |
| `exchange_item` | What is sent to EACC Core: recusal, Form G, advisory, flag, Form L. Not the full register | Confidential. The payload is the minimum the pack allows |

Form F is included because regulation 13(2) requires a register of complimentary treatment. The printed Schedule omits it. The dictionary row says so, and the form code `F` is allowed on `register_entry` even though the `declaration.form` list on the diagram does not show a Form E's companion as a filed form. Form E is the declaration. Form F is the register view.

Administrative Mechanism 39 already lets each responsible Commission choose a standalone module, the central multi-tenant platform, or its own system built to EACC's guidelines. The registers model is the same in all three. The choice is deployment, not a different set of fields.

## 2. Complaints and correspondence

Source: sections 5.1, 5.3, 7.1 and 8.1–8.2, `diagrams/coi-complaints/erd-complaints.svg` and `erd-correspondence.svg`. Stories E01–E07, E11–E13, E15.

| Entity | What it is | Class to apply |
|---|---|---|
| `complaint` | Intake. Channel, source, legal basis, anonymity, status. Tracking key stored only as a hash | The row is Confidential. The tracking-key hash is Confidential |
| `complainant` | Name, contact, ID number, agent details. All four are marked encrypted on the diagram, and the diagram says they are never shown to the subject | Highly confidential |
| `subject` | The officer. Name and designation in the clear, national ID as a hash, optional directory person id | Confidential |
| `allegation` | Category, particulars, period | Confidential |
| `register_entry` | Form N for this entity. This is not the registers-module `register_entry` | Confidential. Complainant name and contact are copied only when the person provided them, and those copies follow the complainant class |
| `triage_decision` | More information, decline, accept, transfer, or refer to EACC. Two people: decided and approved | Confidential |
| `investigation` | Inquiry number, which body, clock start, due date, extension, policy version | Internal for the clock columns. The case they point at is Confidential |
| `assignment` | Officer, method, seed, candidates | Confidential |
| `diary_entry` | Progress note. Append-only | Confidential |
| `procedural_step` | Summons, representation, suspension, extension | Confidential |
| `evidence_item`, `custody_event` | Exhibit, hash, collector. Custody is append-only | Confidential. The file bytes follow the document rule: Highly confidential when the file is a declaration or contains one |
| `report`, `outcome_action` | Findings and the statutory actions | Confidential |
| `eacc_review`, `icms_handoff` | EACC decision and the hand-off. ICMS reference is an identifier | Confidential. The ICMS payload is not invented. The diagram has status, reference, sent time and acknowledgement only |
| `thread`, `participant`, `message`, `attachment`, `receipt`, `export_bundle` | Correspondence. Message body is encrypted. A thread's owner is complaints, prevention, or review | Highly confidential for `message.body`. The thread's class follows its owner |

Open, copied onto the rows and not resolved:

- Whether "deemed concluded" applies when nobody is suspended (s.43(3)). The status value is listed as unconfirmed.
- Whether the 90-day clock starts when the complaint is received or when the investigation is opened (s.41(3)). `clock_start_at` is defined. The event that sets it is not.
- Anonymous complainant: tracking key alone, or also a one-time code.
- ICMS authentication and payload.
- Evidence Act certificate for computer output.
- Retention periods, pending EACC records management.
- Who approves a reporting authority's first users.

## 3. Prevention

Source: sections 5.2, 6.3, 6.4, 7.2, 7.3 and 8.3, `diagrams/prevention/erd-prevention.svg`. Stories PV01–PV17 and PV19.

Two halves, written in that order.

The performance-contracting half: `portfolio`, `pc_cycle`, `scoring_rule`, `participation`, `submission`, `score`, `risk`, `plan_row`, `quarterly_row`, `minutes`, `feedback`.

The engagement half: `engagement`, `team_member`, `fieldwork_item`, `finding`, `recommendation`, `matrix_row`, `progress_update`, `advisory`, `advisory_recipient`, `directive`.

| Kind of column | Class |
|---|---|
| Cycle, scoring template, participation flag, portfolio, due dates, status | Internal |
| Submission text, risk description, plan, quarterly narrative, minutes, feedback advice | Confidential. This is an institution's compliance file, not a public report |
| `plan_row.budget` and `matrix_row.budget` | Confidential. An institution's budget figure, not an officer's asset |
| Score breakdown and totals | Internal. Scores are published to the entity at the end of the period. The stored row stays Internal. A published extract is Public only after EACC releases it |
| Findings, recommendations, progress evidence | Confidential |
| Letters | A correspondence reference. The text lives in `message.body`, already classed with correspondence |

Nothing in this diagram is encrypted. Nothing is classed Highly confidential unless a free-text column quotes a declaration amount or a complainant's identity. The dictionary says that rule in one place, on `finding.observation`, `recommendation.text` and `fieldwork_item.note`, instead of pretending those columns are always Highly confidential.

Institutions and people are references to `directory` and to correspondence, not copies of their names, except where the diagram already stores a role title or an addressee role.

## What each pass writes

For each module, in the order above:

1. A section in `02-protected-field-register.md` listing only Confidential and Highly confidential fields, with the diagram as the source.
2. A logical dictionary, one file per service (`05-dictionary-registers.md`, `06-dictionary-complaints.md`, `07-dictionary-prevention.md`). One row per column on the diagram: name, type as drawn, class, and the legal or story citation printed on the diagram. Columns the diagram does not draw are not added.
3. A short list of open points for that module, unchanged from the pack.

`03-table-index.md` is the v3 inventory and stays unchanged. The new dictionaries are the logical model. Mixing designed tables into the implemented index would make Output A claim tables that do not exist.

## What the challenge documents settle

Checked against the files in `DIALS Innovation Challenge` on 5 December 2026. The 456-story workbooks are not in that folder. What is there is the Regulations Schedule, the Act, a short user-story paper (10 complaint stories, 22 DIALs stories, 10 access stories), the reviews-and-advisories sheet, and the performance-contracting MVP task.

| Gap | Result |
|---|---|
| Form interiors for registers | The Schedule prints Forms A, B, C, D, E, G, H, I, J, K, L, M and N. Those boxes can be copied into `declaration.body` and into the register views. |
| Form F | Regulation 13(2) says Form F is in the Schedule. The Schedule goes from Form E to Form G. There is no Form F. The register of complimentary treatment has no printed boxes. |
| When the 90-day clock starts | Act s.41(3) says an investigation that has been commenced shall be concluded within ninety days. Complaint story 3 starts the timer when the inquiry is registered. `clock_start_at` is set at commencement of the investigation, not at receipt of the complaint. |
| Deemed concluded | Act s.43(3) sits in the suspension section: if the investigation is not concluded within ninety days it is deemed concluded and the officer resumes office. That sentence applies where a suspension is in force. It does not add a status for an investigation where nobody was suspended. |
| Anonymous complainant | Regulation 26(1)(e) allows an anonymous reporting system. Complaint story 1 makes the complainant's name and contact optional. Form N says name and contact "if provided". None of these documents chooses between a tracking key and a one-time code. |
| ICMS payload | Complaint story 8 and its integration row require a comment, the inquiry file and its attachments, an API response and status code, and a list of COI inquiries so ICMS can see duplicates. The DIALs row adds a report serial number, suspect data, and 5W+2H. There is no field list for the wire format, and no authentication scheme. |
| Evidence Act certificate | Not in these documents. |
| Prevention columns | The reviews sheet names organisation, findings, recommendation, report title and category, contact persons, implementation strategy, budget, responsible officer, timelines, evidence and completion date. The MVP task names four sub-indicators (procedure 10, risk assessment 15, mitigation plan 15, implementation 60) and a quarterly row: deliverable, output achieved, emerging issues, remarks. These match the prevention diagram. They are reference data for `scoring_rule`, not new tables. |

## What this plan does not do

- It does not profile Adili v2. That is still blocked on an extract.
- It does not design backups, environments, or infrastructure as code. Those are tasks 3.2 and 3.15, after the classes are stable.
- It does not close the pack's open points. A row that depends on one of them says "unconfirmed" and names the point.
