# Privacy, Backup and Recovery

Privacy and recovery are connected: deleting active data is only one part of the lifecycle. Mail providers, support mailboxes and database backups can contain separate copies with their own retention controls.

## Active account deletion

Account deletion requires fresh email verification. The application then:

- Deletes the account and active account-owned pantry/shopping data transactionally.
- Revokes server sessions and pending authentication state.
- Prevents a concurrent pantry write from surviving the deletion.
- Closes related notification streams after commit.

The application does not keep a dormant pantry snapshot or analytics copy in the active database.

## External copies

Active-database deletion does not immediately erase:

- Transactional-mail provider records
- Messages in the support mailbox
- Existing database backups or exports

Brevo/Titan retention and deletion evidence is tracked separately from database recovery. Public privacy wording must state these boundaries accurately and must not promise instant erasure from every copy.

## Backup and recovery model

```mermaid
flowchart TD
    Backup["Selected production backup"] --> Restore["Restore to separate isolated database"]
    Record["Authoritative post-backup deletion record"] --> Check["Completeness check"]
    Restore --> Check
    Check --> Reconcile["Offline deletion reconciliation"]
    Reconcile --> Auth["Invalidate restored sessions and email challenges"]
    Auth --> Validate["Verify schema, ownership, pantry, shopping and alerts"]
    Validate --> Approve{"Recovery approved?"}
    Approve -->|No| Block["Keep traffic and mail blocked"]
    Approve -->|Yes| Cutover["Reviewed Blueprint/DNS cutover"]
```

The deletion-reconciliation record must live outside the backup it corrects and contain only the minimum recovery fields: stable account ID, deletion time and backup/export scope. It must not contain email addresses, session values, OTPs or pantry data.

## Current boundaries

- Free staging has no managed database backups and must not hold important data.
- A repeatable synthetic PostgreSQL export/restore drill exists for local verification.
- Production coverage is not complete until an actual paid production backup is restored and validated in isolation.
- Recovery must keep user traffic, writes and real-user email disabled until reconciliation and authentication cleanup pass.
- Staging must never be used as the production recovery target.

## Authoritative runbooks

- [Data deletion protocol](https://github.com/chankiahuja/pantry-pal/blob/GS-134/docs/GS-137-DATA-DELETION.md)
- [PostgreSQL backup and recovery readiness](https://github.com/chankiahuja/pantry-pal/blob/GS-134/docs/GS-136-BACKUP-RESTORE.md)
- [Production preparation and rollback plan](https://github.com/chankiahuja/pantry-pal/blob/GS-134/docs/GS-141-PRODUCTION-PLAN.md)

These versioned runbooks—not this summary—control a real deletion or recovery operation.

