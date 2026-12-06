# Classification levels and handling rules

Draft for Output A, task 3.1. Source: the data-classification table in the v3 architecture (section 6), the handling already implemented in the v3 services, and the Kenya Data Protection Act, 2019, as a constraint on purpose, minimisation and security. EACC has not yet confirmed these levels.

Two scales are in use. They are not the same thing.

The **storage class** is what this register uses. It decides who may read a field, whether it is encrypted, and whether it may be logged. Four levels: Public, Internal, Confidential, Highly confidential.

The **AI data class** is a separate label on a task sent to the AI gateway (`synthetic`, `restricted`, `highly-confidential`). It decides which provider may see that task. It is not a storage class. A field keeps its storage class whether or not an AI task ever reads it.

## Storage classes

| Class | What belongs here | Who may read it | Storage | Logs, events, analytics | AI |
|---|---|---|---|---|---|
| Public | Open-data aggregates after small-group suppression, public verification fields on an acknowledgement, glossary and reference labels with no person attached | Anyone | Plain | May be cached and published | Not sent as personal data |
| Internal | Policy versions, cycle dates, workflow status, reference codes, routing and budget configuration, technical identifiers that are not a person | Authenticated staff of the platform | Plain, access-controlled | Operational logs may carry the identifier | Synthetic or restricted, by the task |
| Confidential | Identity and household: name, national ID, passport, date of birth, address, marital status, employment, spouse and child particulars, access-request particulars | The person's own Commission, under row-level security, and the person. EACC sees aggregates and the cases referred to it, not a standing copy of every declaration | Plain columns where the service must select on them. Reads of the record are audited | National ID and amount patterns are redacted from application logs. The value itself is not written to a log or a domain event | `restricted`. An external provider sees it only when that Commission's gate has an explicit allow |
| Highly confidential | Income, asset and liability descriptions and amounts, parcel numbers, vehicle registration, bank institution and account type, liability creditor and outstanding balance, the submitted declaration as a whole, declaration documents, law-enforcement access requests | Decrypted in the service process for a reader the policy allows. The key is the Commission's key in OpenBao | Envelope encryption. The legal snapshot is one ciphertext. Description and amount are also stored as their own ciphertexts so a comparison can decrypt one item | Never written in the clear to a log, a domain event, or an analytics column | `highly-confidential`. The default gate blocks an external provider. A document image cannot be minimised, so extraction uses this class only |

A column is classified by the most sensitive value it can hold. The submitted declaration is one encrypted document, so the snapshot column is Highly confidential even though the document also contains Confidential biography.

## Rules that apply to every class

1. Collect the field only when a section, regulation or Administrative Mechanism requires it, or when the service cannot perform that duty without it.
2. Store a person as a person id. Name, national ID and contact stay on the person record. Other tables do not copy them to make a screen easier to build.
3. Times are stored in UTC. The service sets `created_by` and `updated_by` from the signed-in user, never from the request body.
4. A correction to an append-only legal record is a new row. Submitted declaration versions and items do not update their legal content. A database trigger already refuses that update.
5. Retention follows the class. Information the Act collects about a person is kept at least five years after the officer leaves (s.37). When a period has lapsed, Administrative Mechanism 36 allows the information to be kept, archived in an archival register, or deleted through a deletion register. Drafts are deleted after submission. The workflows for archival and deletion are task 3.8, in Output D. A separate period for complaints, evidence and correspondence is not in the sources.
6. A backup is classified as the highest class it contains. Restore is tested. That procedure is task 3.2 and task 3.14. It is not written yet.
7. Cross-border processing is out of scope for a storage class. The platform is self-hosted in Kenya. An external AI provider is a processing decision of the gate, not a licence to move Highly confidential data.

## How the AI gate sits on top

| Storage class of the input | AI data class to send | Default for an external provider |
|---|---|---|
| Public, or a fixture with no real person | `synthetic` | Allowed |
| Internal or Confidential | `restricted` | Blocked unless the Commission's rule allows it |
| Highly confidential | `highly-confidential` | Blocked |

The gate is per Commission. A Commission with no rule is treated as Highly confidential and is not sent to an external provider. That behaviour is already in the v3 AI gateway. This framework does not change it.

## What is deliberately not a fifth class

`synthetic` is a handling mode for demonstrations and tests. It is not a class of production data. Production rows are never labelled synthetic to make a provider accept them.
