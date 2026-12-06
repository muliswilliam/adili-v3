# Dictionary: prevention

Designed, not implemented. Source: architecture pack sections 5.2, 6.3, 6.4, 7.2, 7.3 and 8.3, `diagrams/prevention/erd-prevention.svg`, the reviews-and-advisories sheet in `Adili-Review.docx`, and the four sub-indicators in `PC Indicator - MVP Task`.

One database, `prevention`. Institutions and people are references to `directory` and to correspondence. Names are not copied, except a role title where the diagram already has one.

Every table has `created_at` and `created_by`. Tables whose rows can change also have `updated_at` and `updated_by`. Those are Internal.

Record numbers: `SRV` for an engagement, `REC` for a recommendation, `ADV` for an advisory.

Nothing on this diagram is encrypted. A free-text column is Highly confidential only when the text quotes a declaration amount or a complainant's identity. The columns are otherwise as classed below. Letters are a correspondence reference. The words live in `message.body`.

The four sub-indicators are reference rows in `scoring_rule`, not columns: approved procedure (10), risk assessment (15), mitigation plan (15), implementation (60). A later cycle adds rows. It does not add columns.

## Performance contracting

| Table | Column | Type as drawn | Class | Source |
|---|---|---|---|---|
| `portfolio` | `institution` | directory ref | Internal | PV01 |
| `portfolio` | `officer` | person ref | Internal | PV01 |
| `portfolio` | `financial_year` | text | Internal | PV01 |
| `portfolio` | `from`, `to` | date | Internal | PV01 |
| `portfolio` | `kind` | assigned, cover | Internal | PV01 |
| `pc_cycle` | `number` | int | Internal | 23rd cycle |
| `pc_cycle` | `financial_year` | text | Internal | ERD |
| `pc_cycle` | `guidelines` | documents ref | Internal | ERD |
| `pc_cycle` | `annual_due` | date | Internal | ERD |
| `pc_cycle` | `quarter_due_days` | int | Internal | ERD |
| `pc_cycle` | `status` | draft, published, closed | Internal | ERD |
| `scoring_rule` | `cycle_id` | uuid | Internal | ERD |
| `scoring_rule` | `item` | code | Internal | The four sub-indicators, and later ones |
| `scoring_rule` | `quarter` | 1–4 | Internal | ERD |
| `scoring_rule` | `points` | numeric | Internal | 10, 15, 15, 60 in the MVP task |
| `participation` | `cycle_id` | uuid | Internal | ERD |
| `participation` | `institution` | directory ref | Internal | ERD |
| `participation` | `included` | bool | Internal | ERD |
| `participation` | `reason` | text | Confidential | Why an institution is in or out |
| `submission` | `participation_id` | uuid | Internal | ERD |
| `submission` | `kind` | procedures, risk_assessment, plan, quarterly | Internal | ERD |
| `submission` | `quarter` | 1–4 | Internal | ERD |
| `submission` | `version` | int | Internal | Versioned. The received date drives scoring |
| `submission` | `received_at` | timestamptz | Internal | ERD |
| `submission` | `captured_by_eacc` | bool | Internal | ERD |
| `submission` | `status` | state machine | Internal | ERD |
| `score` | `participation_id` | uuid | Internal | ERD |
| `score` | `breakdown` | jsonb | Internal | ERD |
| `score` | `total` | numeric | Internal | ERD |
| `score` | `final` | numeric, of 2 | Internal | Published to the entity at the end of the period. The stored row stays Internal |
| `score` | `adjusted_by` | person ref | Internal | ERD |
| `score` | `reason` | text | Confidential | Why an officer changed a provisional score |
| `risk` | `submission_id` | uuid | Internal | Appendix iii(a) of the reviews material |
| `risk` | `functional_area` | text | Internal | ERD |
| `risk` | `area_type` | core, support | Internal | ERD |
| `risk` | `risk` | text | Confidential | ERD |
| `risk` | `source` | text | Confidential | ERD |
| `risk` | `probability` | 1–5 | Internal | ERD |
| `risk` | `impact` | 1–5 | Internal | ERD |
| `risk` | `score` | 1–25, computed | Internal | ERD |
| `plan_row` | `submission_id`, `risk_id` | uuid | Internal | Appendix iii(b) |
| `plan_row` | `strategy`, `activities`, `output`, `kpi` | text | Confidential | Reviews sheet, step 3 |
| `plan_row` | `budget` | numeric | Confidential | An institution's figure, not an officer's asset |
| `plan_row` | `timeframe` | text | Internal | Reviews sheet, timelines |
| `plan_row` | `responsible` | text | Confidential | Reviews sheet, responsible officer |
| `quarterly_row` | `submission_id`, `plan_row_id` | uuid | Internal | Appendix v |
| `quarterly_row` | `implemented`, `outputs`, `issues`, `actions` | text | Confidential | MVP columns: output achieved, emerging issues, remarks |
| `minutes` | `submission_id` | uuid | Internal | PC 23 section 3(iii) |
| `minutes` | `committee` | cpc, iao | Internal | ERD |
| `minutes` | `meeting_date` | date | Internal | ERD |
| `minutes` | `document` | documents ref | Internal | The file is Confidential |
| `feedback` | `submission_id` | uuid | Internal | PC 23 section 4(iii) |
| `feedback` | `outcome` | accepted, advice, resubmit | Internal | ERD |
| `feedback` | `advice` | text | Confidential | ERD |
| `feedback` | `due_at` | date | Internal | ERD |
| `feedback` | `letter` | correspondence ref | Internal | Approved as a batch |
| `feedback` | `reviewed_by`, `approved_by` | person ref | Internal | Two people |

## Engagements, recommendations and advisories

| Table | Column | Type as drawn | Class | Source |
|---|---|---|---|---|
| `engagement` | `reference` | `SRV-…` | Internal | PV07, PV08, PV10, PV12 |
| `engagement` | `kind` | examination, risk_assessment, programme, visit, follow_up, empowerment | Internal | ERD |
| `engagement` | `lead_institution` | directory ref | Internal | ERD |
| `engagement` | `follows_id` | uuid | Internal | A follow-up points at the earlier engagement |
| `engagement` | `status` | code | Internal | ERD |
| `engagement` | `approved_by` | person ref | Internal | ERD |
| `team_member` | `engagement_id` | uuid | Internal | ERD |
| `team_member` | `person` | person ref | Internal | ERD |
| `team_member` | `role` | coordinator, supervisor, team_leader, member | Internal | ERD |
| `team_member` | `no_conflict_at` | timestamptz | Internal | The declaration of no conflict is a registers `declaration`, not a copy of it |
| `fieldwork_item` | `engagement_id` | uuid | Internal | ERD |
| `fieldwork_item` | `kind` | interview, observation, walkthrough, spot_check, document | Internal | ERD |
| `fieldwork_item` | `at` | timestamptz | Internal | ERD |
| `fieldwork_item` | `note` | text | Confidential | Becomes Highly confidential if it quotes a declaration or a complainant |
| `fieldwork_item` | `document` | documents ref | Internal | The file is Confidential |
| `finding` | `engagement_id` | uuid | Internal | Reviews sheet, step 1 |
| `finding` | `number` | int | Internal | ERD |
| `finding` | `functional_area` | text | Internal | ERD |
| `finding` | `observation`, `risk` | text | Confidential | Same Highly confidential exception as a fieldwork note |
| `recommendation` | `reference` | `REC-…` | Internal | One register for every source |
| `recommendation` | `source` | engagement, advisory, visit, s44 | Internal | ERD |
| `recommendation` | `finding_id` | uuid | Internal | ERD |
| `recommendation` | `institution` | directory ref | Internal | ERD |
| `recommendation` | `addressee` | role text | Internal | ERD |
| `recommendation` | `text` | text | Confidential | Reviews sheet, step 1 |
| `recommendation` | `status` | state machine | Internal | Overdue is a flag, not a dead end. Partly implemented and not implemented are the follow-up values |
| `matrix_row` | `recommendation_id` | uuid | Internal | Reviews sheet, step 3 |
| `matrix_row` | `strategy`, `activities` | text | Confidential | ERD |
| `matrix_row` | `budget` | numeric | Confidential | ERD |
| `matrix_row` | `responsible` | text | Confidential | ERD |
| `matrix_row` | `timeline` | date | Internal | ERD |
| `matrix_row` | `approved_at` | timestamptz | Internal | ERD |
| `progress_update` | `recommendation_id` | uuid | Internal | Reviews sheet, steps 6 and 7 |
| `progress_update` | `claimed` | implemented, partly, not | Internal | ERD |
| `progress_update` | `narrative` | text | Confidential | ERD |
| `progress_update` | `evidence` | documents refs | Internal | The files are Confidential |
| `progress_update` | `verified` | accepted, rejected | Internal | ERD |
| `progress_update` | `verified_by` | person ref | Internal | ERD |
| `advisory` | `reference` | `ADV-…` | Internal | PV11 |
| `advisory` | `kind` | general, on_request, own_initiative, recusal, from_triage | Internal | ERD |
| `advisory` | `recipients_rule` | categories | Internal | ERD |
| `advisory` | `signed_by` | person ref | Internal | ERD |
| `advisory` | `issued_at` | timestamptz | Internal | ERD |
| `advisory` | `requires_plan` | bool | Internal | ERD |
| `advisory` | `start_quarter` | text | Internal | ERD |
| `advisory_recipient` | `advisory_id` | uuid | Internal | ERD |
| `advisory_recipient` | `institution` | directory ref | Internal | ERD |
| `advisory_recipient` | `letter` | correspondence ref | Internal | ERD |
| `advisory_recipient` | `delivered_at` | timestamptz | Internal | ERD |
| `directive` | `issuer` | OP, AG, other | Internal | PV13 |
| `directive` | `reference` | text | Internal | ERD |
| `directive` | `issued_at` | date | Internal | ERD |
| `directive` | `requirements` | text | Confidential | ERD |
| `directive` | `deadline` | date | Internal | ERD |

A report uploaded at step 1 of the reviews sheet also has a title, a category, an EACC contact and an organisation contact. The title and category are the `finding` number and `functional_area` plus the engagement reference. The contacts are directory references, not new columns.
