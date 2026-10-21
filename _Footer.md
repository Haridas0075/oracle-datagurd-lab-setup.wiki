## Post-Duplication Verification and Redo Apply

After RMAN duplication completes, connect to the **standby** as a user with `SYSDBA` privileges and verify its identity and state:

```sql
SELECT name, open_mode, database_role, protection_mode
FROM   v$database;
```

Confirm that the database name is `PROD` and its role is `PHYSICAL STANDBY`. Choose the operating mode below; do not run both sequences indiscriminately.

### Option 1: Keep the standby mounted (standard physical standby)

Start managed recovery while the standby is mounted:

```sql
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;
```

### Option 2: Open read-only while applying redo

Use this option only when Oracle Active Data Guard is licensed and configured. If the standby is mounted, open it read-only and then start managed recovery:

```sql
ALTER DATABASE OPEN READ ONLY;
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;
```

If managed recovery is already running, stop it before changing the standby's open state:

```sql
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE CANCEL;
ALTER DATABASE OPEN READ ONLY;
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;
```

### Check redo receipt and apply

Run these checks on the standby:

```sql
SELECT name, open_mode, database_role, protection_mode
FROM   v$database;

SELECT thread#, MAX(sequence#) AS last_archived_sequence
FROM   v$archived_log
GROUP BY thread#
ORDER BY thread#;

SELECT *
FROM   v$archive_gap;

SELECT message
FROM   v$dataguard_status
ORDER BY timestamp DESC;
```

An empty `V$ARCHIVE_GAP` result means there is no currently reported archive gap. Review the Data Guard status messages and confirm that redo continues to arrive and apply. Investigate any reported gaps or errors before treating the standby as ready.

![Standby database status after duplication](https://github.com/user-attachments/assets/bd00965e-feb3-44fa-951c-6aff10912554)

![Standby redo recovery status](https://github.com/user-attachments/assets/62f7310d-2a56-4ddf-b879-819df43b4def)

![Standby archive gap and Data Guard status checks](https://github.com/user-attachments/assets/e238b49a-6d51-443d-b0c5-a55cdb60a4bd)
