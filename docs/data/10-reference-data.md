# Reference data

Draft for Output A, task 3.4. These are the codes, clocks and thresholds the Act, the Regulations, the Administrative Mechanisms and the performance-contracting task already fix. They are administered as versioned rows, not as constants in application code. The architecture already puts statutory periods in versioned policy tables. Loading the first set is done with EACC. It has not been loaded.

A change to a threshold or a period is a new version with an effective date. Rows already filed keep the version that was in force when they were filed. `investigation.policy_version` and `declaration.version` exist for that reason.

## Clocks

| Key | Period | Starts | Source |
|---|---|---|---|
| `declaration.initial` | 30 days | Appointment. The statement covers the year before | Act s.34(1), Mechanism 10(1) |
| `declaration.biennial` | Filed on or before 31 December of the declaration year | Statement date is 1 November | Mechanism 10(2) |
| `declaration.final` | 30 days | The day the officer ceases to hold office | Mechanism 10(3) |
| `clarification.request` | 6 months | Receipt of the declaration | Act s.35(2) |
| `clarification.reply` | 30 days | Receipt of the request | Act s.35(3) |
| `offer.disclose` | 7 days | The offer is received | Act s.15(1)(b) |
| `acceptance.disclose` | 7 days | The offer is accepted | Act s.15(2) |
| `permission.decision` | 14 days | The written request is received | Regulation 14(2) |
| `recusal.transmit` | 60 days | The day of the recusal | Act s.30(2)(b), Form J |
| `investigation.limit` | 90 days | The investigation is commenced | Act s.41(3) |
| `suspension.limit` | 90 days | The suspension starts. If it is not concluded, s.43(3) deems it concluded and the officer resumes | Act s.43(2) and (3) |
| `complaint.reminders` | Days 30 and 60 | The same start as `investigation.limit` | Complaint story 3. A reminder, not a statutory deadline |
| `form-l.file` | 6 months after the financial year | 30 June | Act s.49, Regulation 25(1) |
| `form-m.file` | 31 July | The declaration year, or the financial year for initial and final declarations | Regulation 25(2) |
| `register.inspect` | 7 days | The written request is received | Regulation 18(2) |
| `access.lea` | 14 days | The written request is received | Mechanism 33(3) |
| `access.copy` | 14 days | The declarant's request for their own copy is received | Mechanism 32(4) |

The v3 access service uses a thirty-day decision period as its own policy default (`access.decisionDays`). That number is not in the Act or the Regulations. It stays a policy row, marked as a product default, until EACC confirms it.

Retention of information the Act collects about a person is at least five years after the officer leaves (s.37). When a period lapses, Mechanism 36 allows the record to be kept, archived, or deleted. A period for complaints, evidence and correspondence is not in the sources.

## Thresholds

| Key | Value | Source |
|---|---|---|
| `gift.max` | KES 20,000 | Regulation 8(1) |
| `gift.sameDonor` | Twice in a financial year | Regulation 8(2) |
| `complimentary.max` | KES 20,000, and twice in a financial year from the same person | Regulation 12(2) |
| `securities.report` | Above 10 percent of the nominal or market value | Regulation 17 |
| `materialChange.value` | 25 percent increase or decrease | Act s.31(4)(a) |
| `delegation.jobGroup` | PSC may delegate only below job group M, or its equivalent | Act s.33(2) |

A breach of a gift or securities rule is a `check_flag`. It does not decide the case.

## Form codes

| Code | What it is | Printed boxes |
|---|---|---|
| A | Conflict of interest | Schedule, Form A |
| B | Gift | Schedule, Form B |
| C | Register of gifts received | A view, not a filing |
| D | Register of gifts given | A view |
| E | Complimentary treatment | Schedule, Form E |
| F | Register of complimentary treatment | Required by r.13(2). Not printed |
| G | Other gainful employment | Schedule, Form G |
| H | Register of other gainful employment | A view |
| I | Register of conflicts | A view |
| J | Recusal | Schedule, Form J |
| K | Access to a declaration | Schedule, Form K. Implemented |
| L | Reporting-entity compliance report | Schedule, Form L |
| M | Responsible-Commission compliance report | Schedule, Form M. Implemented |
| N | Register of complaints | Schedule, Form N. A view |
| `offer` | Written disclosure of an offer | Act s.15(1)(b). No printed form |
| `acceptance` | Written disclosure of an acceptance | Act s.15(2). No printed form |
| `permission` | Written request to take other gainful employment | Regulation 14(1). No printed form |

## Declaration types and statement dates

`initial`, `biennial`, `final`. The statement date and the income period are derived from the type and the appointment or exit. The officer does not choose them.

## Responsible Commissions

From Act s.32. Regulation 5 fills the officers s.32(15) leaves to regulations. A body that has disciplinary control remains the responsible Commission after it delegates that control (s.32(16)).

| Body | Officers |
|---|---|
| National Assembly ethics committee | Cabinet, Members of the National Assembly, the Director of Public Prosecutions, the Secretary to the Cabinet, members of the Judicial Service Commission, members of Chapter Fifteen commissions and independent offices, EACC members and EACC staff at Deputy Director and above |
| Senate ethics committee | Senators |
| County assembly ethics committee | That county's executive committee, members of the assembly, and members and the secretary of its County Public Service Board |
| Public Service Commission | Principal secretaries, high commissioners, ambassadors and diplomatic and consular representatives, officers under its appointive and disciplinary control, and officers of state corporations that are public bodies |
| County Public Service Board | Officers under its control, and officers of county corporations that are public bodies |
| Judicial Service Commission | Judges, magistrates, and officers under its disciplinary control |
| Parliamentary Service Commission | Officers under its disciplinary control |
| County Assembly Service Board | Officers under its disciplinary control |
| Teachers Service Commission | Teachers registered under its Act |
| Defence Council | Members of the Kenya Defence Forces |
| National Intelligence Service Council | Members of the National Intelligence Service |
| National Police Service Commission | Members of the National Police Service |
| Witness Protection Advisory Board | Members of the Witness Protection Agency |
| Regulation 5 | Where s.32 names no one else: EACC for its staff below Deputy Director, Commission for University Education for a public university, the Central Bank board for the Bank and for state-owned banks, a Chapter Fifteen commission for its own employees, and the Public Service Commission for the Office of the Director of Public Prosecutions, the Controller of Budget, the Auditor-General, and any reporting entity still unassigned |

## Performance-contracting weights

Seed rows for `scoring_rule`, from the MVP task. A later cycle adds rows. It does not change the table.

| Item | Points |
|---|---|
| Approved procedure for prevention of bribery and corruption | 10 |
| Bribery and corruption risk assessment | 15 |
| Mitigation plan | 15 |
| Implementation of the strategies | 60 |

## How a row is administered

Reference rows live in the directory service, versioned, with `effective_from` and `ended_on`. A Commission may not edit a statutory value. It may add a local label, such as a job title, without changing the code. The first load is a reviewed script. It is not run until EACC has seen this list.
