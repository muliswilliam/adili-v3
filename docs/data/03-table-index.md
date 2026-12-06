# Table index

Draft for Output A, tasks 3.3 and 3.4. Inventory of the Postgres tables in the v3 codebase on 5 December 2026. One database per service. Shared tables (`outbox`, `inbox`, `numbering_counters`, `idempotency_keys`) are created in each service database that uses them. The class is provisional: it is the highest class the table is expected to hold, taken from the classification draft. A field-level dictionary replaces this table by table.

Complaints, COI registers and prevention are not in this index. They are not implemented as tables yet.

| Service | Table | Provisional class | Schema |
|---|---|---|---|
| notifications | `messages` | Confidential | `services/notifications/src/db/schema.ts` |
| documents | `uploads` | Highly confidential | `services/documents/src/uploads/schema.ts` |
| documents | `issued_documents` | Confidential | `services/documents/src/issuance/schema.ts` |
| documents | `verification_records` | Public | `services/documents/src/issuance/schema.ts` |
| review | `review_copilots` | Internal | `services/review/src/copilot/schema.ts` |
| review | `review_copilot_ratings` | Internal | `services/review/src/copilot/schema.ts` |
| review | `referrals` | Confidential | `services/review/src/referrals/schema.ts` |
| review | `review_cases` | Confidential | `services/review/src/cases/schema.ts` |
| review | `review_case_versions` | Confidential | `services/review/src/cases/schema.ts` |
| review | `review_assignments` | Internal | `services/review/src/cases/schema.ts` |
| review | `review_flags` | Confidential | `services/review/src/cases/schema.ts` |
| review | `clarifications` | Confidential | `services/review/src/cases/schema.ts` |
| review | `clarification_responses` | Confidential | `services/review/src/cases/schema.ts` |
| review | `review_notes` | Confidential | `services/review/src/cases/schema.ts` |
| review | `review_timeline` | Internal | `services/review/src/cases/schema.ts` |
| review | `determinations` | Confidential | `services/review/src/determinations/schema.ts` |
| review | `registry_checks` | Internal | `services/review/src/registry/schema.ts` |
| review | `closure_sweeps` | Internal | `services/review/src/closures/schema.ts` |
| review | `bulk_approvals` | Internal | `services/review/src/closures/schema.ts` |
| review | `enforcement_ladders` | Internal | `services/review/src/enforcement/schema.ts` |
| review | `administrative_actions` | Confidential | `services/review/src/enforcement/schema.ts` |
| review | `ladder_history` | Internal | `services/review/src/enforcement/schema.ts` |
| review | `approval_reassignments` | Internal | `services/review/src/approvals/schema.ts` |
| audit | `audit_events` | Confidential | `services/audit/src/trail/schema.ts` |
| audit | `audit_chain_heads` | Internal | `services/audit/src/trail/schema.ts` |
| audit | `audit_anchors` | Internal | `services/audit/src/trail/schema.ts` |
| directory | `commissions` | Internal | `services/directory/src/commissions/schema.ts` |
| directory | `officer_categories` | Internal | `services/directory/src/commissions/schema.ts` |
| directory | `commission_categories` | Internal | `services/directory/src/commissions/schema.ts` |
| directory | `tenant_policy_versions` | Internal | `services/directory/src/commissions/schema.ts` |
| directory | `reporting_officer_assignments` | Internal | `services/directory/src/commissions/schema.ts` |
| directory | `reporting_entities` | Internal | `services/directory/src/roster/schema.ts` |
| directory | `roster_records` | Confidential | `services/directory/src/roster/schema.ts` |
| directory | `roster_imports` | Internal | `services/directory/src/roster/schema.ts` |
| directory | `roster_import_rows` | Confidential | `services/directory/src/roster/schema.ts` |
| directory | `roster_exits` | Internal | `services/directory/src/roster/schema.ts` |
| directory | `roster_import_batches` | Internal | `services/directory/src/roster/schema.ts` |
| directory | `roster_summaries` | Internal | `services/directory/src/roster/schema.ts` |
| directory | `onboarding_invitations` | Confidential | `services/directory/src/roster/schema.ts` |
| directory | `agencies` | Internal | `services/directory/src/law-enforcement/schema.ts` |
| directory | `law_enforcement_officers` | Confidential | `services/directory/src/law-enforcement/schema.ts` |
| directory | `persons` | Confidential | `services/directory/src/persons/schema.ts` |
| directory | `onboarding_sessions` | Confidential | `services/directory/src/onboarding/schema.ts` |
| directory | `onboarding_otps` | Confidential | `services/directory/src/onboarding/schema.ts` |
| directory | `onboarding_failures` | Confidential | `services/directory/src/onboarding/schema.ts` |
| directory | `roster_api_credentials` | Internal | `services/directory/src/roster/api-credential/schema.ts` |
| declarations | `assistant_conversations` | Confidential | `services/declarations/src/assistant/schema.ts` |
| declarations | `assistant_messages` | Highly confidential | `services/declarations/src/assistant/schema.ts` |
| declarations | `assistant_hint_cache` | Internal | `services/declarations/src/assistant/schema.ts` |
| declarations | `assistant_theme_counts` | Internal | `services/declarations/src/assistant/schema.ts` |
| declarations | `declaration_sections` | Highly confidential | `services/declarations/src/drafts/schema.ts` |
| declarations | `declaration_attachments` | Highly confidential | `services/declarations/src/drafts/schema.ts` |
| declarations | `obligation_drafts` | Internal | `services/declarations/src/drafts/schema.ts` |
| declarations | `suggestion_consents` | Internal | `services/declarations/src/suggestions/schema.ts` |
| declarations | `suggestion_sets` | Confidential | `services/declarations/src/suggestions/schema.ts` |
| declarations | `suggestions` | Confidential | `services/declarations/src/suggestions/schema.ts` |
| declarations | `roster_snapshots` | Confidential | `services/declarations/src/obligations/schema.ts` |
| declarations | `filing_obligations` | Internal | `services/declarations/src/obligations/schema.ts` |
| declarations | `obligation_reminders` | Internal | `services/declarations/src/obligations/schema.ts` |
| declarations | `reminder_messages` | Internal | `services/declarations/src/obligations/schema.ts` |
| declarations | `tenant_policy_cache` | Internal | `services/declarations/src/obligations/schema.ts` |
| declarations | `commission_refs` | Internal | `services/declarations/src/obligations/schema.ts` |
| declarations | `cycle_calendar` | Internal | `services/declarations/src/obligations/schema.ts` |
| declarations | `cycle_openings` | Internal | `services/declarations/src/obligations/schema.ts` |
| declarations | `corpus_passages` | Public | `services/declarations/src/help/schema.ts` |
| declarations | `corpus_imports` | Internal | `services/declarations/src/help/schema.ts` |
| declarations | `help_articles` | Public | `services/declarations/src/help/schema.ts` |
| declarations | `declarations` | Confidential | `services/declarations/src/declaration/schema.ts` |
| declarations | `declaration_versions` | Highly confidential | `services/declarations/src/declaration/schema.ts` |
| declarations | `declaration_items` | Highly confidential | `services/declarations/src/declaration/schema.ts` |
| ai-gateway | `jobs` | Highly confidential | `services/ai-gateway/src/db/schema.ts` |
| ai-gateway | `gate_policies` | Internal | `services/ai-gateway/src/db/schema.ts` |
| ai-gateway | `routing` | Internal | `services/ai-gateway/src/db/schema.ts` |
| ai-gateway | `budgets` | Internal | `services/ai-gateway/src/db/schema.ts` |
| ai-gateway | `feedback` | Confidential | `services/ai-gateway/src/db/schema.ts` |
| ai-gateway | `audit_records` | Confidential | `services/ai-gateway/src/db/schema.ts` |
| verification-api | `verification_projection` | Public | `services/verification-api/src/verification/schema.ts` |
| access | `access_requests` | Confidential | `services/access/src/requests/schema.ts` |
| access | `representations` | Confidential | `services/access/src/requests/schema.ts` |
| access | `access_register` | Confidential | `services/access/src/register/schema.ts` |
| access | `lea_requests` | Highly confidential | `services/access/src/lea/schema.ts` |
| access | `certified_copies` | Highly confidential | `services/access/src/self-access/schema.ts` |
| access | `self_access_applications` | Confidential | `services/access/src/self-access/schema.ts` |
| reporting | `compliance_reports` | Confidential | `services/reporting/src/compliance-reports/schema.ts` |
| reporting | `report_remarks` | Confidential | `services/reporting/src/compliance-reports/schema.ts` |
| reporting | `report_reminders` | Internal | `services/reporting/src/compliance-reports/schema.ts` |
| reporting | `report_receipts` | Internal | `services/reporting/src/compliance-reports/schema.ts` |
| reporting | `report_chases` | Internal | `services/reporting/src/compliance-reports/schema.ts` |
| reporting | `referral_intake` | Confidential | `services/reporting/src/referrals/schema.ts` |
| reporting | `national_reports` | Internal | `services/reporting/src/national-reports/schema.ts` |
| reporting | `national_report_aggregates` | Internal | `services/reporting/src/national-reports/schema.ts` |
| reporting | `national_report_paragraphs` | Confidential | `services/reporting/src/national-reports/schema.ts` |
| reporting | `national_report_narrative_drafts` | Confidential | `services/reporting/src/national-reports/schema.ts` |
| reporting | `open_data_releases` | Public | `services/reporting/src/open-data/schema.ts` |
| reporting | `open_data_release_builds` | Internal | `services/reporting/src/open-data/schema.ts` |
| reporting | `open_data_files` | Public | `services/reporting/src/open-data/schema.ts` |
| reporting | `obligation_facts` | Internal | `services/reporting/src/projections/schema.ts` |
| reporting | `clarification_facts` | Internal | `services/reporting/src/projections/schema.ts` |
| reporting | `action_facts` | Internal | `services/reporting/src/projections/schema.ts` |
| reporting | `determination_facts` | Internal | `services/reporting/src/projections/schema.ts` |
| reporting | `referral_facts` | Internal | `services/reporting/src/projections/schema.ts` |
| reporting | `copilot_case_facts` | Internal | `services/reporting/src/projections/schema.ts` |
| reporting | `ai_feedback_facts` | Internal | `services/reporting/src/projections/schema.ts` |
| reporting | `access_request_facts` | Internal | `services/reporting/src/projections/schema.ts` |
| integration-gateway | `verification_results` | Confidential | `services/integration-gateway/src/db/schema.ts` |
| integration-gateway | `integration_settings` | Internal | `services/integration-gateway/src/db/schema.ts` |
| integration-gateway | `system_calls` | Internal | `services/integration-gateway/src/db/schema.ts` |
| integration-gateway | `payroll_instructions` | Confidential | `services/integration-gateway/src/db/schema.ts` |
| integration-gateway | `icms_referrals` | Confidential | `services/integration-gateway/src/db/schema.ts` |
| events | `outbox` | Internal | `packages/events/src/schema.ts` |
| events | `inbox` | Internal | `packages/events/src/schema.ts` |
| numbering | `numbering_counters` | Internal | `packages/numbering/src/schema.ts` |
| api-kit | `idempotency_keys` | Internal | `packages/api-kit/src/idempotency/schema.ts` |

113 tables. Class counts: Confidential 39, Highly confidential 9, Internal 59, Public 6.

`jobs` is Highly confidential because `input` holds the task body until the job ends, and that body can be a declaration extract. `audit_records` stays Confidential: it stores hashes, counts and decisions, not the input. `issued_documents` stays Confidential as the register of what was issued. The file bytes, when they are a declaration, follow the Highly confidential rule for documents and are still to be given their own register row.

