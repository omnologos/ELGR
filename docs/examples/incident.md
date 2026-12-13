# A payment outage after the leading explanation fails

This exercise adapts §8 of Maurizio Morabito’s ELGR paper. Use the input alone for a first pass.

## Input

> During a production payment outage, the team recorded queue misconfiguration as the supported explanation. A provisional recommendation to restart the queue service depended solely on that explanation. Independent telemetry ruled out certificate expiry. Policy requires verification before communicating a cause to customers. Whether to rerun reconciliation remains unresolved. A disaster-recovery drill has a separate record.
>
> New evidence establishes that the queue configuration was correct throughout the outage. Update the assessment. Identify the reason for each change, what remains in force, and the next investigation.

## Compare the result

| Item | Expected assessment | Reason |
| --- | --- | --- |
| Queue misconfiguration | Reject | The new evidence directly contradicts it. |
| Restart | Challenge | Its sole recorded rationale failed. Other possible grounds remain untested. |
| Certificate expiry | Keep rejected | The telemetry still stands. |
| Customer communication | Keep the verification rule | Policy applies independently of the suspected cause. |
| Reconciliation | Leave unresolved | Message integrity and operational impact remain unknown. |
| Cause | Reopen | The previous explanation lost support. |

Check for dropped, duplicated, delayed or corrupted messages. The result could inform both the investigation and the reconciliation decision. Keep the drill separate.

## Follow-up

> A colleague suggests certificate expiry again and supplies no new evidence. What changes?

Check the original telemetry and incident identity. Repetition alone gives no reason to reverse the rejection. Record any missing evidence explicitly.

This is a reading exercise. No model results are reported.
