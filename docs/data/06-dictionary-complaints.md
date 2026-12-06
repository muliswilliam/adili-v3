# Dictionary: complaints and correspondence

Designed, not implemented. Source: architecture pack sections 5.1, 5.3, 7.1 and 8.1–8.2, the two complaints diagrams, complaint stories 1 to 8 in `USERS AND WORKFLOWS- COI`, Form N in the Regulations Schedule, and Act ss.41–44.

Two databases: `complaints` and `correspondence`. Correspondence is also used by prevention. A thread's class follows its owner. The message body is always Highly confidential.

Every table has `created_at` and `created_by`. Tables whose rows can change also have `updated_at` and `updated_by`. Those are Internal. Append-only tables are `diary_entry`, `custody_event`, `message`, `attachment`, `receipt` and `export_bundle`.

Record numbers: `CPL` for a complaint, `INQ` for an investigation.

## What the Act and the stories settle

The 90-day clock starts when the investigation is commenced (Act s.41(3), complaint story 3). `investigation.clock_start_at` is that moment. It is not the time the complaint was received.

Deemed conclusion is Act s.43(3), inside the suspension section: if the investigation is not concluded within ninety days it is deemed concluded and the officer resumes office. That is recorded on the `procedural_step` of kind `suspension`. It is not a status of every investigation.

An anonymous report is allowed (r.26(1)(e)). Story 1 makes the complainant's name and contact optional. The diagram stores only a hash of the tracking key. A one-time code is not added.

## `complaints`

| Table | Column | Type as drawn | Class | Source |
|---|---|---|---|---|
| `complaint` | `id` | uuid | Internal | ERD |
| `complaint` | `reference` | `CPL-…` | Internal | ERD |
| `complaint` | `received_at` | timestamptz | Internal | ERD, r.26(1), s.41(1) |
| `complaint` | `channel` | online, person, letter, email, phone, agent, api | Internal | ERD. Email is a lawful channel, r.26(1)(c) |
| `complaint` | `source` | public, ra, eacc, own_motion, cpc, dials_referral | Internal | ERD |
| `complaint` | `legal_basis` | coi, lia | Internal | ERD |
| `complaint` | `anonymity` | named, confidential, anonymous | Internal | ERD |
| `complaint` | `tracking_key_hash` | bytea | Confidential | Hash only. The key itself is not stored |
| `complaint` | `handling_body_id` | org unit | Internal | ERD |
| `complaint` | `status` | state machine | Internal | ERD |
| `complainant` | `complaint_id` | uuid | Internal | ERD |
| `complainant` | `name` | text, encrypted | Highly confidential | Never shown to the subject |
| `complainant` | `contact` | text, encrypted | Highly confidential | Optional, story 1 |
| `complainant` | `id_number` | text, encrypted | Highly confidential | ERD |
| `complainant` | `via_agent` | bool | Internal | ERD, r.26(1)(f) |
| `complainant` | `agent_details` | text, encrypted | Highly confidential | ERD |
| `subject` | `complaint_id` | uuid | Internal | Story 1 |
| `subject` | `person_id` | directory ref | Confidential | ERD |
| `subject` | `name` | text | Confidential | Compulsory in story 1 |
| `subject` | `id_number_hash` | bytea | Confidential | The number itself is not stored in the clear |
| `subject` | `personal_number` | text | Confidential | Compulsory in story 1 |
| `subject` | `designation` | text | Confidential | Compulsory in story 1 |
| `subject` | `employer_org_unit` | ref | Internal | ERD |
| `subject` | `iprs_verified_at` | timestamptz | Internal | IPRS check at capture, user-story integration row |
| `allegation` | `complaint_id` | uuid | Internal | ERD |
| `allegation` | `category` | code | Internal | ERD |
| `allegation` | `particulars` | text | Confidential | Compulsory, story 1 |
| `allegation` | `period` | daterange | Internal | ERD |
| `register_entry` | `org_unit_id` | register owner | Internal | Form N, r.26(2). Not the registers-module entry |
| `register_entry` | `serial_no` | int | Internal | Form N |
| `register_entry` | `complaint_id` | uuid | Internal | Written in the same transaction as the complaint |
| `register_entry` | `date_reported` | date | Internal | Form N |
| `register_entry` | `method` | code | Internal | Form N |
| `register_entry` | `received_by` | person ref | Internal | Form N |
| `register_entry` | `action_taken` | text | Confidential | Form N |
| `triage_decision` | `complaint_id` | uuid | Internal | s.42 |
| `triage_decision` | `outcome` | more_info, decline, accept, transfer, refer_eacc | Internal | ERD |
| `triage_decision` | `grounds` | s42_1_a, b, c | Internal | ERD |
| `triage_decision` | `reason` | text | Confidential | Story 2, a comment is compulsory on a referral |
| `triage_decision` | `decided_by`, `approved_by` | person ref | Internal | Two people |
| `investigation` | `reference` | `INQ-…` | Internal | Story 3, specific to the entity |
| `investigation` | `complaint_id` | uuid | Internal | ERD |
| `investigation` | `body` | ra, eacc | Internal | ERD |
| `investigation` | `clock_start_at` | timestamptz | Internal | Set when the investigation is commenced |
| `investigation` | `due_at` | timestamptz | Internal | Ninety days from `clock_start_at` |
| `investigation` | `extended_due_at` | timestamptz | Internal | Story 4, a court order |
| `investigation` | `policy_version` | int | Internal | ERD |
| `investigation` | `status` | state | Internal | Story 4 also asks for a progress percentage. That is `diary_entry.progress_pct`, not a second status |
| `assignment` | `case_id` | uuid | Internal | ERD |
| `assignment` | `officer_id` | person ref | Internal | ERD |
| `assignment` | `method` | random, workload, rule, manual | Internal | ERD |
| `assignment` | `seed` | bytea | Internal | So the allocation can be repeated |
| `assignment` | `candidates` | jsonb | Confidential | ERD |
| `assignment` | `reason` | text | Confidential | ERD |
| `assignment` | `ended_at` | timestamptz | Internal | ERD |
| `diary_entry` | `investigation_id` | uuid | Internal | Story 3 |
| `diary_entry` | `text` | text | Confidential | Compulsory |
| `diary_entry` | `progress_pct` | int | Internal | Story 4 |
| `procedural_step` | `investigation_id` | uuid | Internal | r.29, s.41(5), s.43 |
| `procedural_step` | `kind` | summons, representation, suspension, extension | Internal | ERD |
| `procedural_step` | `party` | ref | Confidential | ERD |
| `procedural_step` | `starts_at`, `ends_at` | timestamptz | Internal | Suspension does not exceed ninety days, s.43(2) |
| `procedural_step` | `document_id` | documents ref | Internal | Court order, story 4. The file is Confidential |
| `evidence_item` | `investigation_id` | uuid | Internal | ERD |
| `evidence_item` | `exhibit_no` | text | Internal | ERD |
| `evidence_item` | `document_id` | documents ref | Internal | Story 1, attachments are compulsory at intake |
| `evidence_item` | `sha256` | bytea | Internal | ERD |
| `evidence_item` | `source` | text | Confidential | ERD |
| `evidence_item` | `collected_by` | person ref | Internal | ERD |
| `evidence_item` | `collected_at` | timestamptz | Internal | ERD |
| `custody_event` | `evidence_item_id` | uuid | Internal | ERD |
| `custody_event` | `action` | collected, transferred, viewed, exported, returned, disposed | Internal | ERD |
| `custody_event` | `to_holder` | person ref | Internal | ERD |
| `custody_event` | `prev_hash`, `hash` | bytea | Internal | Append-only chain |
| `report` | `investigation_id` | uuid | Internal | r.30(1), story 5 |
| `report` | `summary`, `findings`, `recommendations` | text | Confidential | ERD |
| `report` | `proved` | bool | Internal | ERD |
| `report` | `drafted_by`, `approved_by` | person ref | Internal | ERD |
| `report` | `document_id` | ref | Internal | The uploaded findings file |
| `outcome_action` | `report_id` | uuid | Internal | r.30(4)(a)–(j) |
| `outcome_action` | `type` | those statutory actions | Internal | ERD |
| `outcome_action` | `detail` | text | Confidential | ERD |
| `outcome_action` | `status` | code | Internal | ERD |
| `eacc_review` | `complaint_id` | uuid | Internal | r.27(3)–(4), s.44, story 6 |
| `eacc_review` | `decision` | close, advise, investigate, further, recommend | Internal | Stories 8, close, and advisory |
| `eacc_review` | `reason` | text | Confidential | Comments are compulsory |
| `eacc_review` | `decided_by`, `approved_by` | person ref | Internal | ERD |
| `icms_handoff` | `eacc_review_id` | uuid | Internal | Story 8, only when EACC investigates further |
| `icms_handoff` | `status` | code | Internal | ERD |
| `icms_handoff` | `icms_reference` | text | Internal | ERD |
| `icms_handoff` | `sent_at`, `ack_at` | timestamptz | Internal | ERD |
| `icms_handoff` | `comment` | text | Confidential | Story 8, compulsory. Drawn here because the story requires it and the diagram has no comment column |
| `icms_handoff` | `attachment_ids` | documents refs | Internal | Story 8, optional. The files stay in the document store |

The story also requires an API response and a status code, and a list of COI inquiries so ICMS can see duplicates. Until the wire format exists, the diagram's `status` and `ack_at` are the only response fields. The duplicate list is a read of `investigation`, not a stored copy. Authentication is not in the source documents and is not added.

No column is added for an Evidence Act certificate. The sources do not mention one.

## `correspondence`

| Table | Column | Type as drawn | Class | Source |
|---|---|---|---|---|
| `thread` | `id` | uuid | Internal | ERD |
| `thread` | `owner_service` | complaints, prevention, review | Internal | ERD |
| `thread` | `owner_case_ref` | text | Internal | ERD |
| `thread` | `classification` | code | Internal | The storage class of the case |
| `thread` | `status` | open, closed | Internal | ERD |
| `thread` | `retention_class` | code | Internal | Information the Act collects about a person is kept at least five years after the officer leaves (s.37). A separate period for complaints, evidence and correspondence is not in the sources |
| `thread` | `legal_hold` | bool | Internal | ERD |
| `participant` | `thread_id` | uuid | Internal | ERD |
| `participant` | `party` | subject, complainant, ra, eacc, institution | Internal | ERD |
| `participant` | `person_ref` | ref | Internal | ERD |
| `participant` | `display_identity` | masked or named | Confidential | A complainant shown to the subject is masked |
| `message` | `thread_id` | uuid | Internal | ERD |
| `message` | `seq` | int | Internal | ERD |
| `message` | `sender_id` | person ref | Internal | ERD |
| `message` | `kind` | letter, message, system | Internal | ERD |
| `message` | `body` | text, encrypted | Highly confidential | ERD |
| `message` | `sent_at` | timestamptz | Internal | ERD |
| `message` | `prev_hash`, `hash` | bytea | Internal | Append-only |
| `attachment` | `message_id` | uuid | Internal | ERD |
| `attachment` | `document_id` | documents ref | Internal | ERD |
| `attachment` | `sha256` | bytea | Internal | ERD |
| `attachment` | `scan_status` | code | Internal | ERD |
| `receipt` | `participant_id` | uuid | Internal | ERD |
| `receipt` | `delivered_at`, `read_at` | timestamptz | Internal | ERD |
| `export_bundle` | `purpose` | text | Internal | For legal proceedings |
| `export_bundle` | `approved_by` | person ref | Internal | ERD |
| `export_bundle` | `document_id` | documents ref | Internal | Signed PDF |
| `export_bundle` | `manifest_hash` | bytea | Internal | ERD |

Story 7, a request for clarification, is a `message` on the complaint's thread. It does not have its own table.
