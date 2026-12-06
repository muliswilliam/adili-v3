# Environment and data-platform plan

Draft for Output A, task 3.2. The platform choices below are the ones already written in the v3 architecture, sections 6, 12 and 13. This draft does not replace them. Alfresco's version and the v2 data volumes are blank because those answers have been asked for and have not arrived.

Environment provisioning is shared with the CI/CD and Security alternate. The split at the end is the scope to agree with that person. It is not a decision already made with them.

## Database platform

PostgreSQL, one database per service. The services that exist today each have their own database. The three designed modules add four: `complaints`, `correspondence`, `registers` and `prevention`. Correspondence is shared by complaints and prevention. It is still its own database.

PgBouncer sits in front of Postgres. In production each cluster is Patroni, three nodes, with automatic failover, and an asynchronous replica in the disaster-recovery site. Temporal uses the same Postgres backup path. It is not the source of truth for a case.

Row-level security is on for tenant data. A backup of a tenant database is classified as the highest class stored in it. For the declaration database that class is Highly confidential.

## Environments

| Environment | What it is | Data |
|---|---|---|
| Local | Compose on a developer machine. The same schema as production | Synthetic. No production copy |
| Demo | The Azure VM stand-in. One host, Compose, Caddy. Not the production design and not a Kenyan data centre | Synthetic |
| Production | Kubernetes (RKE2) in a Kenyan data centre, with a warm standby in a second centre. The architecture names Konza as the example primary and Nairobi as the example recovery site | Live. Highly confidential data does not leave Kenya |

Files in production are stored in EACC's EDRMS. The architecture decision of 27 November 2026 names Alfresco and says only the documents service talks to it. The version, the edition, whether records management is installed, and which API is open are the questions sent to EACC ICT. Until they answer, the plan keeps a document id and a hash, and does not choose an API.

The demo does not have that EDRMS. It uses the object store in Compose. A demo backup is not a production backup.

## Backup and restore

| Store | How it is kept | Backup | Target already stated in the architecture |
|---|---|---|---|
| PostgreSQL | Three-node Patroni cluster, async replica in the second centre | pgBackRest: full, incremental, and continuous WAL to off-site object storage, with point-in-time recovery | RPO within 5 minutes, RTO within 1 hour |
| Files that are legal records or audit archives | Object lock and versioning. In production these are EDRMS records | The locked copy is the backup | RPO within 15 minutes for the object store |
| RabbitMQ | Quorum queues | Definitions exported. A message can be rebuilt from the outbox | No message loss |
| Valkey | Sentinel | None. It is a cache. Drafts are in Postgres | — |
| OpenBao | Three-node Raft | Encrypted snapshots. Keys escrowed under dual control | A restore is tested, because the keys cannot be replaced |
| Audit | Its own cluster, plus object-locked archives | The archive is the backup | Tamper-evident |

Practices already stated, and adopted here: three copies, two media, one off site. Backup encryption uses keys that are not the data keys. Backup freshness and WAL lag are monitored. A restore is rehearsed quarterly, and a failover to the second centre is rehearsed yearly. The runbook itself is task 3.14, in Output C. This plan only chooses the tool and the targets.

A backup is classified as the highest class it contains. A declaration backup is Highly confidential. It is encrypted, access to it is audited, and it is not used as a source for analytics or for an AI task.

## What is left blank

| Blank | Why |
|---|---|
| Adili v2 volumes and the shape of the self-declaration and foreign-account data | No extract. Asked of EACC ICT |
| Alfresco version, records-management module, and API | Asked of EACC ICT |
| The size of the production clusters | The architecture gives design targets of about 500 GB of Postgres per biennial cycle. Those are targets, not a measurement |

## Split with the CI/CD and Security alternate

| This assignment | Shared | The alternate |
|---|---|---|
| Database per service, roles, row-level security, partitioning, backup policy, restore test for data | OpenBao bootstrap, the credentials the backup uses, which environment a migration runs in | Pipelines, image build, cluster bootstrap, network policy, how a secret is injected |

Infrastructure as code for the environments is task 3.15, in Output C. The bootstrap this plan asks the alternate to share is: a Postgres cluster per environment, a backup destination with object lock, and a way for a service to receive its database role without the password sitting in the repository.
