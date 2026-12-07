# Inspect backups and recover uncertain writes

[Operator guide](Home) / [Management](Management)

## Experimental backup recovery

Backup recovery is separately opt-in. Add this to `management`:

```yaml
backup_store:
  directory: /backup-state
  token: "<unique-backup-token-at-least-32-characters>"
  max_backups: 8
```

The limit must be explicitly set from 1 to 32. The dedicated persistent directory must already
exist, be owned by the proxy's effective user, and have no group or world permissions. Keep it
separate from proposal and target directories, including bind-mount aliases that path checks may
not detect. Do not let unrelated processes change the store or its parent paths. Records are
unencrypted owner-only files and may contain secrets; protect the backing storage accordingly.
This feature currently supports Linux only. Recovery endpoints do not create backups; the configured
limit governs managed writes.

The backup token must differ from preview, proposal, diagnostics, peer, and backend credentials. It
grants metadata access and **irreversible deletion of backups**, not
permission to apply or roll back configuration. `GET /management/v1/backups` returns IDs and
metadata for valid records; an unreadable or malformed record is marked `unreadable_or_invalid`
without returning its contents. `GET /management/v1/backups/{id}` returns metadata for a valid
record. `DELETE /management/v1/backups/{id}` explicitly removes that record, including an
unreadable record or a symlink entry, without following a symlink. No endpoint returns backup
contents. A valid record does not prove that a rollback is currently possible.

The list accepts up to 33 entries, including a possible extra record after an interrupted write.
Unexpected filenames, more entries, or unsafe directories fail closed. An operator must inspect and
recover those cases directly in the protected store; never expose or copy its sensitive contents
to logs. After an unsuccessful deletion, the outcome may be uncertain: list or inspect the store
before retrying. Backup recovery operations never modify the target configuration.
