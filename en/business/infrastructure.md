# Business Gofu for Infrastructure Operations

**Version 2.0 (v2.0.0) · English reference translation**  
The Japanese text was formally enacted on December 14, 2026. In case of any discrepancy in interpretation, the [authoritative Japanese text](../../ja/business/infrastructure.md) takes precedence.

Apply P, R, and F together with this document. Add I for external effects, B1 for managing authoritative sources for development and data, and B4 for inspection or independent acceptance. Apply all relevant documents together.

## B2.1 Checking the actual environment

Use permitted means to verify the target environment, the actual destination of the operation, the party that controls the target, the executing actor, and effective permissions. Operational approval by the administrator does not directly grant technical permissions.

## B2.2 Time limits and margin for recovery

For any work requiring a time-limited execution permit, the agent must state the estimated time for the work, inspection, transition to a safe state, and contingency allowance, and give the total before execution. The administrator uses the estimate to determine the permit’s duration and upper limit. If the estimate is excessive, the administrator may specify a maximum duration or an automatic closing time.

As part of the preflight check under I4, compare the time remaining on the permit with the time required for the work, inspection, and any necessary transition to a safe state. If sufficient margin cannot be confirmed, do not start the dependent operation. Consider dividing the work or taking similar measures. As the deadline approaches, put new operations that would consume the margin for recovery on hold. Record the status of manual stops and permit expiration. Follow R5 and R6 when repeating or resuming work after a failure.

## B2.3 Stopping and recovery

Apply R5, R6, and I4. Record the remaining effects and observations after recovery for each target. Define specific stopping mechanisms, who may authorize resumption, and the time allowed in the organization’s or project’s specification.
