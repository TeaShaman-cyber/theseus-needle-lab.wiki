# Experiment traceability

Needle Lab treats an experiment as a causal chain, not a pile of commits.

```text
Issue / research question
        ↓
commit(s) implementing one bounded change
        ↓
workflow run(s)
        ↓
artifact + receipt
        ↓
verification / disposition
```

The main repository remains canonical. The Wiki is a human navigation layer.

## Commit linkage rule

Every experiment-related commit should reference its governing Issue:

```text
ci: add bounded CPU smoke (refs #1)
test: add train-replay diagnostic (refs #4)
fix: preserve null optional metrics (refs #4)
```

Use `refs #N` while an experiment is still open. Reserve `closes #N` / `fixes #N` for a commit or PR that intentionally records the final disposition and should close the Issue.

Already-published commits without an Issue reference should not be rewritten merely to improve bookkeeping. Backfill an **Implementation ledger** comment on the Issue with:

- commit SHA;
- what the commit introduced, fixed, or configured;
- exact workflow/run evidence;
- observed disposition (`VERIFIED`, `NEGATIVE`, `DEGRADED`, `INCONCLUSIVE`, etc.).

## Execution is not disposition

A green workflow means only that its declared execution postconditions passed.

```text
workflow SUCCESS
!= hypothesis accepted
!= model useful
!= experiment complete
```

Negative and inconclusive results remain linked to the same Issue and commit chain.

## Project and Wiki roles

The GitHub Project `Research state` is the coordination view of the lifecycle:

```text
IDEA -> SPECIFIED -> RUNNING -> VERIFYING -> ACCEPTED | REJECTED | INCONCLUSIVE
```

The Project state is not authority for the scientific result. Repository history, receipts, artifacts, and verified Issue evidence are authoritative for the claim they actually establish.

The Wiki explains the chain; it must not become a parallel experiment database.
