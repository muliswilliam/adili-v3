# Dictionary: COI registers

Designed, not implemented. Source: architecture pack sections 5.4 and 8.4 and `diagrams/coi-registers/erd-registers.svg`, plus the Schedule to the Conflict of Interest Regulations, 2026. One database, `registers`. Each reporting entity is a tenant.

Every table has `created_at` and `created_by`. Tables whose rows can change also have `updated_at` and `updated_by`. Those four are Internal. User columns hold a person id. `register_entry` is append-only: a correction is a new row whose `supersedes_id` points at the old one.

`CMP` is already used by DIALs compliance determinations. A COI declaration uses `DCL`.

## Tables

| Table | Column | Type as drawn | Class | Source |
|---|---|---|---|---|
| `reporting_entity` | `id` | uuid | Internal | ERD |
| `reporting_entity` | `name` | text | Confidential | ERD, story RS-01 |
| `reporting_entity` | `type` | code | Internal | ERD |
| `reporting_entity` | `kra_pin` | text | Confidential, class unconfirmed | Same open question as a spouse's KRA PIN |
| `reporting_entity` | `eacc_file_no` | text | Internal | ERD |
| `reporting_entity` | `successor_id` | uuid | Internal | ERD |
| `authority` | `id` | uuid | Internal | ERD, RS-02 |
| `authority` | `entity_id` | uuid | Internal | ERD |
| `authority` | `person` | person ref | Internal | ERD |
| `authority` | `kind` | authority or delegate | Internal | ERD |
| `authority` | `covers` | declaration types | Internal | ERD |
| `authority` | `from`, `to` | date | Internal | ERD |
| `authority` | `instrument` | documents ref | Internal | ERD |
| `declaration` | `id` | uuid | Internal | ERD |
| `declaration` | `reference` | `DCL-…` | Internal | ERD |
| `declaration` | `entity_id` | uuid | Internal | ERD |
| `declaration` | `declarant` | person ref | Confidential | ERD |
| `declaration` | `form` | A, B, E, G, J, offer, acceptance, permission | Internal | ERD |
| `declaration` | `event_at` | date | Internal | ERD |
| `declaration` | `returned_to_duty_at` | date | Internal | ERD |
| `declaration` | `submitted_at` | timestamptz | Internal | ERD |
| `declaration` | `late_by` | interval | Internal | ERD |
| `declaration` | `body` | jsonb, encrypted | Highly confidential | ERD. Contents are the form tables below |
| `declaration` | `version` | int | Internal | ERD |
| `declaration` | `status` | state machine | Internal | ERD |
| `related_party` | `declaration_id` | uuid | Internal | ERD, GF-02 |
| `related_party` | `role` | giver, recipient, donor, employer | Internal | ERD |
| `related_party` | `name` | text | Confidential | ERD |
| `related_party` | `id_or_reg_no` | text, encrypted | Highly confidential | ERD |
| `related_party` | `match_key` | text | Confidential | Repeat-giver check |
| `check_flag` | `declaration_id` | uuid | Internal | ERD |
| `check_flag` | `rule` | r8_1, r8_2, r12_2, and the 10% securities rule r.17 | Internal | ERD |
| `check_flag` | `detail` | text | Confidential | ERD |
| `check_flag` | `cleared_by` | person ref | Internal | ERD |
| `recommendation` | `declaration_id` | uuid | Internal | ERD, PR-03 |
| `recommendation` | `action` | acknowledge, direct, advisory, flag, reject | Internal | ERD |
| `recommendation` | `reasons` | text | Confidential | ERD |
| `recommendation` | `by` | person ref | Internal | ERD |
| `decision` | `declaration_id` | uuid | Internal | ERD, PR-04 |
| `decision` | `action` | code | Internal | ERD |
| `decision` | `gift_outcome` | keep, surrender, return | Confidential | ERD |
| `decision` | `reasons` | text | Confidential | ERD |
| `decision` | `decided_by` | person ref | Internal | Not the recommender |
| `decision` | `letter` | correspondence ref | Internal | The text lives in correspondence |
| `direction` | `decision_id` | uuid | Internal | ERD, PR-05 |
| `direction` | `text` | text | Confidential | ERD |
| `direction` | `due_at`, `complied_at` | date | Internal | ERD |
| `direction` | `verified_by` | person ref | Internal | ERD |
| `gift_custody` | `declaration_id` | uuid | Internal | ERD, GF-03, r.8(3)–(4) |
| `gift_custody` | `custody_no` | text | Internal | ERD |
| `gift_custody` | `location` | text | Confidential | ERD |
| `gift_custody` | `movement` | in, store, use, disposal | Internal | ERD |
| `gift_custody` | `disposal_ref` | text | Internal | ERD |
| `register_entry` | `entity_id` | uuid | Internal | ERD |
| `register_entry` | `register` | C, D, F, H, I | Internal | ERD. F is included because r.13(2) requires it |
| `register_entry` | `serial_no` | int | Internal | ERD |
| `register_entry` | `declaration_id` | uuid | Internal | Written from the decision, not typed again |
| `register_entry` | `columns` | jsonb | Confidential or Highly confidential, following the form | The public copy is a projection with closed fields removed |
| `register_entry` | `interest_tag` | Second Schedule code | Internal | ERD |
| `register_entry` | `supersedes_id` | uuid | Internal | Corrections supersede. Rows are not deleted |
| `inspection_request` | `entity_id` | uuid | Internal | ERD, r.18 |
| `inspection_request` | `requester` | text, encrypted | Confidential | ERD |
| `inspection_request` | `received_at` | date | Internal | ERD |
| `inspection_request` | `reply_due` | date | Internal | Seven days, r.18(2) |
| `inspection_request` | `slot` | timestamptz | Internal | ERD |
| `compliance_report` | `entity_id` | uuid | Internal | Form L, r.25(1) |
| `compliance_report` | `year` | text | Internal | ERD |
| `compliance_report` | `answers` | jsonb | Confidential | Form L can name officers and gift values |
| `compliance_report` | `compiled_by`, `confirmed_by` | person ref | Internal | ERD |
| `compliance_report` | `filed_at` | timestamptz | Internal | Within six months after the financial year |
| `compliance_report` | `version` | int | Internal | ERD |
| `exchange_item` | `declaration_id` | uuid | Internal | Outbox to EACC Core |
| `exchange_item` | `kind` | recusal, form_g, advisory, flag, form_l | Internal | EACC does not receive the full register |
| `exchange_item` | `due_at` | date | Internal | Recusal is 60 days, Form J |
| `exchange_item` | `sent_at` | timestamptz | Internal | ERD |
| `exchange_item` | `eacc_receipt` | text | Internal | ERD |
| `exchange_item` | `reply` | jsonb | Confidential | ERD |

## Fields inside `declaration.body`

One schema version per form. A form change is a new version, not a new table. Identity fields are Confidential. Amounts and values are Highly confidential. Signature and date are Internal. Electronic submission does not require a drawn signature (the DIALs rule in the Act's notes is the same practice here).

Form codes `offer` and `acceptance` are the two writings in Act s.15. An offer that could place the officer in conflict is disclosed in writing to the reporting authority within seven days of receiving it. Acceptance is disclosed in writing within seven days of accepting it. The Schedule prints no boxes for either writing, and none are added. The body records that the writing was made, and the date, so lateness can be computed.

`permission` is regulation 14(1): a request in writing to engage in other gainful employment that the Act does not prohibit. The reporting authority answers in writing within fourteen days. Form G is the later declaration of the engagement, not this request.

### Form A, disclosure of a conflict (r.6)

| Field | Class |
|---|---|
| Serial number | Internal |
| Name, designation, employer, personal file or employment number, national ID or passport, telephone, email | Confidential |
| Nature of the interest, including close family and associates | Confidential |
| Name and particulars of the other person | Confidential |
| Estimated value of the interest | Highly confidential |
| Date the conflict arose or became known | Internal |
| Value of any contract or payment due | Highly confidential |
| Amount of shareholding | Highly confidential |
| Remarks | Confidential |
| Declaration that the information is true, and the date | Internal |
| Received by, designation, date | Internal |

### Form B, declaration of a gift (r.9)

| Field | Class |
|---|---|
| Serial number | Internal |
| Officer name, designation, personal file number, national ID or passport, reporting entity | Confidential |
| Name of the giver | Confidential |
| Name of the recipient, and relationship to the officer | Confidential |
| Name and title of the presenter | Confidential |
| Description of the gift | Confidential |
| Occasion | Internal |
| Estimated value | Highly confidential |
| Current location of the gift | Confidential |
| Date received, date declared | Internal |
| Receiving officer and date | Internal |
| Processing officer's decision and date | Confidential |
| Authorising officer's remarks, name, designation, date | Confidential |

The KES 20,000 limit and the twice-a-year rule are `check_flag` rows, not fields the officer types.

### Form E, complimentary treatment (r.13(1))

| Field | Class |
|---|---|
| Officer name, designation, personal file number, national ID or passport | Confidential |
| Nature of the treatment | Confidential |
| Name of the donor | Confidential |
| Name of the person who received it | Confidential |
| Date given | Internal |
| Circumstances | Confidential |
| Remarks | Confidential |
| Receiving officer and date | Internal |

### Form G, other gainful employment (r.14(3))

Filed with the reporting authority and with the Commission.

| Field | Class |
|---|---|
| Officer name, designation, employer, personal file number, national ID or passport | Confidential |
| Entity offering the employment | Confidential |
| Nature of the engagement | Confidential |
| Date permission was granted | Internal |
| Date the engagement commenced | Internal |
| Remarks | Confidential |
| Receiving officer and date | Internal |

### Form J, recusal (r.19(1))

Sent to the Commission within sixty days. That due date is `exchange_item.due_at`, not a second copy of the form.

| Field | Class |
|---|---|
| Name, national ID or passport, personal file number, employer, designation | Confidential |
| Particulars of the conflict disclosed | Confidential |
| Subject matter recused from | Confidential |
| Date | Internal |
| Receiving officer, date, remarks of the reporting entity | Confidential |

## Register views

These are `register_entry.columns`, copied from the decision. They are not typed a second time.

| Register | Columns on the printed form | Class of the value column |
|---|---|---|
| C, gifts received (r.10) | Serial, public officer, person receiving, giver, description, value, date given, date recorded, remarks. Plus the entity name and financial year | Value is Highly confidential |
| D, gifts given (r.11) | Serial, recipient, occasion, description, value, date given, date recorded. Plus the entity name and financial year | Value is Highly confidential |
| F, complimentary treatment (r.13(2)) | No printed form. The Schedule goes from Form E to Form G. The view exists. Its boxes are not invented | — |
| H, other gainful employment (r.14(4)) | Serial, officer name and designation, entity offering the employment, nature, date permission was granted, date of commencement, remarks | Confidential |
| I, conflicts of interest (r.16) | Serial, officer name and designation, date or period, nature of the interest, extent of the interest, decision | Extent is Highly confidential when it is a value or a shareholding. Otherwise Confidential |

## Form L answers

`compliance_report.answers` follows the printed Form L.

| Part | What it holds | Class |
|---|---|---|
| I | Entity name, contacts, physical address, email, period from 1 July to 30 June | Internal |
| II.A | Whether delegated powers are exercised, and the Gazette particulars | Internal |
| II.B | Whether the conflict register is kept and open for inspection, counts of disclosures and inspection requests, and counts by the eleven disclosure types | Internal. A count is not a name |
| II.C | Whether gift registers are kept, then the gift lines, which repeat Forms C and D | Gift lines are Highly confidential where they carry a value or a name |
| III | Whether a complaint register is kept, then each complaint: date, particulars, person complained against, action, outcome | Confidential |
| IV | Compiled by and confirmed by, with designation and date | Internal |
