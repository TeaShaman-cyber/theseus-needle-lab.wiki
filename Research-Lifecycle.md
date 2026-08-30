# Research lifecycle

Needle Lab uses a small explicit state machine for research work:

```text
IDEA
  -> SPECIFIED
  -> RUNNING
  -> VERIFYING
  -> ACCEPTED | REJECTED | INCONCLUSIVE
```

## Idea

A question worth investigating, before its data, runtime, and success criteria are sufficiently specified.

## Specified

The hypothesis, data/config identity, privacy classification, execution requirements, and success/failure criteria are explicit enough to run responsibly.

## Running

The experiment is executing or collecting its declared evidence.

## Verifying

Execution has completed and the result is being checked against independent postconditions, evaluation criteria, hashes, or reproducibility controls.

## Accepted

The result meets its declared acceptance criteria and has sufficient provenance for its intended claim.

## Rejected

The tested hypothesis or candidate failed its declared criteria. Negative results remain part of the research record.

## Inconclusive

The available evidence cannot support either acceptance or rejection without inventing certainty.

The GitHub Project field **Research state** mirrors these states. Repository history and experiment receipts remain canonical; the Project and Wiki are coordination views.

## Traceability

Every experiment commit references its governing Issue, and every meaningful run is linked back to the exact commit. See [Experiment traceability](Experiment-Traceability).
