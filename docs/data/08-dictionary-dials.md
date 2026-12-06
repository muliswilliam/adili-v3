# Dictionary: DIALs, as implemented

Source: `declaration.v1`, `form-k.v1`, `form-m.v1`, and the v3 tables `declarations`, `declaration_versions`, `declaration_items`, `access_requests` and `lea_requests`. This is the module that exists in the database. The other three dictionaries are the designed modules.

The legal declaration is one encrypted document in `declaration_versions.snapshot_ciphertext`. Description and amount are also encrypted on `declaration_items`. Identity inside the document is Confidential. Amounts, parcel numbers and bank details are Highly confidential. The snapshot column is Highly confidential because it holds both.

## `declarations`

The live aggregate. It does not hold the financial statement.

| Column | Class | Notes |
|---|---|---|
| `id`, `tenant`, `obligation_id`, `roster_record_id` | Internal | |
| `person_id` | Confidential | The declarant |
| `type` | Internal | initial, biennial, final |
| `statement_date`, `income_period_from`, `income_period_to` | Internal | Derived from the obligation |
| `previous_statement_date_source` | Internal | declared or assumed |
| `status` | Internal | draft, amending, submitted, discarded |
| `schema_version`, `draft_version`, `last_section` | Internal | |
| `reference`, `current_version`, `amending_from_version` | Internal | Reference is allocated at first submission |
| `created_at`, `updated_at` | Internal | |

## `declaration_versions`

Insert-only, partitioned by `cycle_year`. A trigger allows changes only to supersession, the acknowledgement columns and `verified_count`.

| Column | Class | Notes |
|---|---|---|
| `snapshot_ciphertext`, `envelope` | Highly confidential | The whole `declaration.v1` document, Commission's OpenBao key |
| `canonical_sha256` | Highly confidential | Identifies the legal record. The document cannot be recovered from it |
| `reference`, `version`, `cycle_year`, `submitted_at`, `late` | Internal | |
| `step_up_acr`, `step_up_auth_time` | Internal | |
| `step_up_token_id_hash`, `idempotency_key_hash` | Internal | Hashes |
| `ack_status`, `ack_document_id`, `ack_verification_id`, `ack_verify_url`, `ack_issued_at`, `ack_requested_at`, `verified_count` | Internal | The slip is public by design. The document it points at is not |
| `superseded_at` | Internal | Set once |

## `declaration_items`

Description and value are encrypted. The other columns stay clear so a comparison can select without decrypting.

| Column | Class |
|---|---|
| `description_ciphertext`, `value_ciphertext`, `envelope` | Highly confidential |
| `person_key` | Confidential. `officer`, `spouse:<id>` or `child:<id>` |
| `category`, `type` | Confidential |
| `in_kenya`, `county`, `country` | Confidential. County is a code, not a parcel |
| `is_joint`, `share_percent` | Confidential |
| `change_kind` | Confidential |
| `item_id`, `version_id`, `cycle_year`, `tenant` | Internal |

## Fields inside `declaration.v1`

| Path | Class | Also stored in the clear |
|---|---|---|
| `schemaVersion`, `type`, `statementDate`, `incomePeriod` | Internal | Yes, on `declarations` |
| `officer.name` surname, first name, other names | Confidential | `persons.full_name` |
| `officer.birth.date`, `officer.birth.place` | Confidential | No |
| `officer.maritalStatus`, `maritalStatusChange` | Confidential | No |
| `officer.address.postal`, `physical` | Confidential | No |
| `officer.employment` designation, employer, nature, personnel file number, job group, appointment date, work station, responsible Commission | Confidential | Roster holds designation, employer and file number |
| `spouses` name, national ID or passport, KRA PIN | Confidential. KRA PIN's class is unconfirmed | No |
| `children` name, date of birth, national ID | Confidential | No |
| `statements` income description and amount | Highly confidential | Ciphertext on `declaration_items` |
| `statements` asset description, value, parcel, size, registration, make, issuer, quantity, institution, account type, debtor, co-owner | Highly confidential | Description and value only, as ciphertext. The schema has no account number |
| `statements` liability description, creditor, outstanding amount | Highly confidential | Description and outstanding amount as ciphertext |
| `statements` location, joint share, change kind | Confidential | Yes, on `declaration_items` |
| `otherInformation.materialChanges` | Confidential | |
| `otherInformation.registrableInterests` directorships, memberships, dual citizenship, pending cases | Confidential | |
| `otherInformation.freeText` | Confidential. An amount typed on this line is Highly confidential, as a statement amount is. The First Schedule leaves item 9 open and requires the amounts in paragraph 8 | |
| `attestation` text, time, reference | Internal | Reference is on the version |

The user-story sheet also asks for gender and nationalities on the officer, and for a child's age rather than a date of birth. `declaration.v1` has neither gender nor nationalities, and it has the child's date of birth. Those two story fields are not added. The implemented schema is the dictionary.

## Form K, `access_requests`

The `form-k.v1` document is `form_k_ciphertext`. Its fields:

| Path | Class |
|---|---|
| `partI` name, identity document, postal and physical address, telephone, email, occupation | Highly confidential, because they sit in the ciphertext. Name is also clear in `applicant_name` and is Confidential there |
| `partII` officer name, entity, work station, personnel file number | Confidential. Also clear in `officer_sought` |
| `partIII` information sought, reason, other information | Highly confidential, inside the ciphertext |
| `partIV` declaration and date | Internal |
| `scope` years, spouses, children, sections, clarifications | Confidential. Also clear in `scope` |
| `meta.reference`, `submittedAt` | Internal |

Clear columns around the ciphertext: `applicant_person_id`, `applicant_subject`, `applicant_identity_status`, `status`, the resolved roster and person ids, `notified_at`, `window_ends_at`, `decision_deadline_at`, and the package pointer. The package file is Highly confidential when it contains a declaration. `decision` holds the outcome and the Regulation 24 ground. That text is Confidential.

## Law enforcement, `lea_requests`

No Form K. Highly confidential: `reason`, `case_reference`. Confidential: `officer_sought` (name, entity, work station, file number), `officer_name`, `agency_name`, `scope`, `decision`. Internal: reference, status, provenance, deadlines, package pointer. The same package rule applies.

## Form M

Counts (`expected`, `declared`, `notDeclared`, access requests received, granted and declined) are Internal.

Each `nonFilers` row is Confidential: `name`, `designation`, `identifier` (staff, file, ID or passport), `date`, `actionTaken`, `complied`, `remarks`.

`partI` commission name, contacts and period are Internal. `partIII` compiled by and confirmed by, with designation and date, are Internal. A complaint line that names a person is Confidential.

`compliance_reports` holds this document per Commission and period. The column-level split above is the dictionary. The table as a whole is Confidential because of the non-filer rows.
