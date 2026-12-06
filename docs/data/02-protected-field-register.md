# Protected-field register

Draft for Output A, task 3.1. First slice: the declaration of income, assets and liabilities, because that model is already built and its encryption boundary is visible in the schema.

A field is on this register when its storage class is Confidential or Highly confidential. Internal and Public fields are in the data dictionary, not here.

Source of the columns: `services/declarations/src/declaration/schema.ts` and `packages/schemas/forms/declaration.v1.json` (`declaration.v1`). "Where it lives" is the implemented store, not a proposal.

## How the declaration is stored

The legal record is the whole `declaration.v1` document, encrypted, in `declaration_versions.snapshot_ciphertext`. Description and money amount are copied into `declaration_items` as separate ciphertexts so a comparison can decrypt those two without treating the rest as query columns.

These item facts stay in the clear, because the service selects and compares on them: category, type, whether it is in Kenya, county, country, whether it is joint, share percent, and the kind of change. They are still Confidential. They describe a person's wealth even without the amount.

Parcel number, vehicle registration, bank institution, account type, and the co-owner's name exist in the document schema and therefore inside the encrypted snapshot. They are not columns. The schema refuses an account number on an asset (`details` is documented as "no account numbers").

## Highly confidential

| Field | Document path | Where the value lives | Handling now |
|---|---|---|---|
| Submitted declaration | the whole `declaration.v1` document | `declaration_versions.snapshot_ciphertext`, with `envelope` | Commission's OpenBao key. Insert-only |
| Canonical hash of that document | — | `declaration_versions.canonical_sha256` | Hash only. The document cannot be recovered from it. Classed with the snapshot because it identifies the legal record |
| Income description | `statements[].income[].description` | `declaration_items.description_ciphertext` | Encrypted per item |
| Income amount | `statements[].income[].amount` | `declaration_items.value_ciphertext` | Encrypted per item. Minor units |
| Asset description | `statements[].assets[].description` | same ciphertext pair | Encrypted per item |
| Asset value | `statements[].assets[].value` | same | Encrypted per item |
| Asset parcel, size, registration, make, issuer, quantity, institution, account type, debtor | `statements[].assets[].details.*` | Inside the snapshot only | No clear column |
| Co-owner name | `statements[].assets[].joint.coOwner` | Inside the snapshot only | No clear column |
| Liability description, creditor, outstanding amount | `statements[].liabilities[]` | Description and outstanding amount in the item ciphertexts. Creditor inside the snapshot | Outstanding amount is the value ciphertext |
| Declaration attachment (supporting document) | `attachments` | Documents service, quarantine then clean. Not yet given its own row in this register | Next slice |

## Confidential

These sit inside the same encrypted snapshot. They are listed at Confidential, not Highly confidential, so that minimisation, analytics and a future pseudonymised extract do not treat a name as if it were an amount. The column that holds the snapshot is still Highly confidential, because the column also holds the amounts.

| Field | Document path | Notes |
|---|---|---|
| Officer surname, first and other names | `officer.name` | Also on `persons.full_name`, which is a clear column |
| Date and place of birth | `officer.birth` | |
| Marital status and the explanation of a change | `officer.maritalStatus`, `officer.maritalStatusChange` | |
| Postal and physical address | `officer.address` | |
| Designation, employer, nature of employment | `officer.employment` | Employer and designation are also on the roster, which this register does not cover yet |
| Spouse name, birth, national ID or passport, KRA PIN | `spouses[]` | KRA PIN is an identifier. Confirm with EACC whether it should move to Highly confidential |
| Child name, date of birth, national ID | `children[]` | A child is included only when under 18 on the statement date |
| Directorships and other paragraph 9 particulars | `otherInformation` | Wording can describe a financial interest. Review when the dictionary row is written |
| National ID of the declarant | `persons.national_id` | Clear column, unique per person kind. Application logs redact the national-ID pattern |
| Passport number and issuing country | `persons.passport_number`, `persons.passport_country` | Applicants who did not use a national ID |
| Person key on an item | `declaration_items.person_key` | `officer`, `spouse:<id>` or `child:<id>`. Clear, so a comparison knows whose item it is without the name |

## Clear selectors on a protected item

| Column on `declaration_items` | Class | Why it is not inside the ciphertext |
|---|---|---|
| `category`, `type` | Confidential | Material-change comparison and Form M aggregates group by them |
| `in_kenya`, `county`, `country` | Confidential | The Act requires location, including assets outside Kenya. County is a code, not a parcel |
| `is_joint`, `share_percent` | Confidential | Joint holding is a legal fact of the item. The co-owner's name is not in this column |
| `change_kind` | Confidential | Records that an item was acquired, disposed of, or changed in value. The amount of the change is in the ciphertext |

## Not on this register

| Item | Why |
|---|---|
| Declaration status, statement date, cycle year, reference number, acknowledgement status | Internal. The reference number is on the public acknowledgement slip by design |
| Step-up token id | Stored as a hash (`step_up_token_id_hash`) |
| Idempotency key | Stored as a hash |
| Adili v2 self-declaration and foreign bank accounts | No extract. Blocked |

## Open confirmations

1. KRA PIN of a spouse: Confidential, as identity, or Highly confidential, as a financial identifier.
2. Whether county of an asset may be used in an aggregate that is published, or only inside the Commission.
3. Paragraph 9 is an open line on the First Schedule. Amounts belong in paragraph 8. An amount typed on the open line is Highly confidential. The rest of the line stays Confidential.
4. A reporting entity's KRA PIN, on the registers list, is the same open question as a spouse's KRA PIN.
5. Anonymous complaints: the diagram stores a tracking-key hash. No source chooses a one-time code as well.
6. An Evidence Act certificate for an electronic exhibit is not in the source documents, so `evidence_item` has no such column.
7. ICMS authentication and the wire-format field list are not in the source documents. The user-story payload is recorded in the complaints dictionary. It is not expanded into a guessed schema.

## Form K and law-enforcement requests

Implemented in v3. Source: `form-k.v1`, `services/access/src/requests/schema.ts`, `services/access/src/lea/schema.ts`. Act s.36, Regulations r.22 and r.23.

| Field | Where it lives | Class |
|---|---|---|
| Form K document | `access_requests.form_k_ciphertext` | Highly confidential. The document holds the applicant's identity, address, telephone, email and the reason |
| Applicant name | `access_requests.applicant_name` | Confidential. Clear, because the access officer and, once notified, the declarant see it |
| Officer sought, scope | `officer_sought`, `scope` | Confidential |
| Granted package | `package_document_id` | The pointer is Internal. The file is Highly confidential when it contains a declaration |
| Law-enforcement reason and case reference | `lea_requests.reason`, `case_reference` | Highly confidential |
| Officer sought by a law-enforcement agency | `lea_requests.officer_sought` | Confidential |
| Filing officer's name and agency | `officer_name`, `agency_name` | Confidential |

The declarant is not told of a law-enforcement request made after 5 October 2026. `declarant_notified_at` remains for grants made before that decision.

## Form M

Implemented in v3 as `form-m.v1`. Counts of expected, declared and not declared are Internal. Each non-filer row is Confidential: name, designation, staff or file or identity number, the date, the action taken and whether they have since complied. A complaint line on Form M that names a person is Confidential. The compiled report as a whole is Confidential because it contains those rows.

## Registers, complaints and prevention

These are designed, not implemented. The column lists are in `05-dictionary-registers.md`, `06-dictionary-complaints.md` and `07-dictionary-prevention.md`. The protected fields are:

| Module | Highly confidential | Confidential |
|---|---|---|
| Registers | `declaration.body`. Estimated value, contract value, shareholding and gift value inside that body. `related_party.id_or_reg_no` | Officer identity on every form. `inspection_request.requester`. `register_entry.columns`. Form L answers |
| Complaints | `complainant` name, contact, ID number and agent details. `message.body` | The complaint, the allegation, the subject, Form N, the report and the evidence register. A file that is or contains a declaration follows the document rule and is Highly confidential |
| Prevention | None of the drawn columns. A free-text column becomes Highly confidential only if it quotes a declaration amount or a complainant's identity | Submission narrative, risk text, findings, recommendations, plan and budget figures, progress evidence |
