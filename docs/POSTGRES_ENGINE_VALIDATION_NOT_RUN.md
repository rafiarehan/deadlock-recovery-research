# PostgreSQL deadlock validation — runbook (not executed)

This provides a reproducible database deadlock trigger for infrastructure validation only. PostgreSQL's own deadlock detector and victim choice are exercised; this does **not** test the proposed OS victim-selection policy or establish a comparison.

## Prerequisites
- A disposable PostgreSQL instance and two interactive sessions.
- Create table and rows:

```sql
CREATE TABLE deadlock_probe (id integer PRIMARY KEY, value integer NOT NULL);
INSERT INTO deadlock_probe VALUES (1, 0), (2, 0);
```

## Session A

```sql
BEGIN;
UPDATE deadlock_probe SET value=value+1 WHERE id=1;
-- Wait until Session B has locked row 2, then:
UPDATE deadlock_probe SET value=value+1 WHERE id=2;
-- Expect one transaction to be aborted by PostgreSQL's detector.
```

## Session B

```sql
BEGIN;
UPDATE deadlock_probe SET value=value+1 WHERE id=2;
-- Wait until Session A has locked row 1, then:
UPDATE deadlock_probe SET value=value+1 WHERE id=1;
-- Expect a deadlock error in one session.
```

Record PostgreSQL version, deadlock log details, transaction duration, which session was aborted, server settings, repetitions, and instrumentation overhead. Re-run at least 100 paired repetitions with controlled transaction order and workload before treating this as a reproducible engine observation. This runbook is not evidence until actually executed and logged.
