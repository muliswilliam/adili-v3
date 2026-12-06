# Output A — working draft

Contract 2500415217. Database Engineer, Adili Online v3. This folder is the working draft of Output A (tasks 3.1 to 3.4), due 28 December 2026. It is not the report UNODC will certify. Nothing here has been reviewed by EACC or the Backend Lead.

The draft is taken from the v3 codebase and from the architecture already written for DIALs. It does not invent volumes for Adili Online v2.

## What is in this folder

| File | Task | State |
|---|---|---|
| [01-classification-and-handling.md](01-classification-and-handling.md) | 3.1 classification levels and handling rules | Draft, ready for EACC review |
| [02-protected-field-register.md](02-protected-field-register.md) | 3.1 protected-field register | DIALs declaration, Form K, Form M, law-enforcement requests, and the protected fields of the three designed modules |
| [03-table-index.md](03-table-index.md) | 3.3 and 3.4, the inventory the dictionary hangs on | Every Postgres table in v3, with a provisional class |
| [04-plan-remaining-modules.md](04-plan-remaining-modules.md) | 3.1 and 3.3 for the other three challenge modules | Plan, plus what the challenge documents settled |
| [05-dictionary-registers.md](05-dictionary-registers.md) | 3.3 and 3.4 | Logical dictionary. Designed, not implemented |
| [06-dictionary-complaints.md](06-dictionary-complaints.md) | 3.3 and 3.4 | Logical dictionary, including correspondence. Designed, not implemented |
| [07-dictionary-prevention.md](07-dictionary-prevention.md) | 3.3 and 3.4 | Logical dictionary. Designed, not implemented |
| [08-dictionary-dials.md](08-dictionary-dials.md) | 3.3 and 3.4 | Field dictionary of the DIALs module that is already in v3 |
| [09-environment-and-backup.md](09-environment-and-backup.md) | 3.2 environment and data-platform plan | Draft from the existing architecture. Alfresco version and v2 volumes left blank |
| [10-reference-data.md](10-reference-data.md) | 3.4 reference data | Clocks, thresholds, form codes and responsible Commissions. Not loaded |

## What is blocked

Task 3.1 also requires a profile of Adili Online v2 volumes and quality, and task 3.9 (Output B) needs the same extract for the migration. There is no v2 dump in the materials reviewed. The self-declaration service and the bank-accounts-outside-Kenya service cannot be profiled until EACC provides one.

## What comes next in this output

The remaining gaps are the ones already sent out: a v2 extract, the Alfresco version and API, the ICMS interface, the anonymous follow-up method, an Evidence Act certificate, who approves a reporting authority's first users, the class of a KRA PIN, whether a county may be published, and a retention period for complaints, evidence and correspondence. Form F has no printed boxes. That is recorded, not waiting on a hidden page.
