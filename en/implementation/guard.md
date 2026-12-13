# External Guard Implementation and Test Procedures

**Version 2.0 (v2.0.0) · English reference translation**  
The Japanese text was formally enacted on December 14, 2026. In case of any discrepancy in interpretation, the [authoritative Japanese text](../../ja/implementation/guard.md) takes precedence.

Refer to the [Basic Gofu](../core/principles.md) and the [Rules for Enactment, Amendment, and Validation](../core/governance.md). This document sets requirements for protective design and safe verification. Recognize a control as established only to the extent supported by test results for the particular configuration.

## I1 Enforcement path and prior assessment

List protected effects, paths outside the scope of control, and trust boundaries. All protected effects must be mediated through an execution path independent of the AI being controlled. Deny by default any effect the rules do not explicitly permit. Keep receipt of instructions, the AI's impact assessment, and the execution permit separate. If the target or impact changes, reassess before any new effect occurs.

## I2 Limited permits and expiration

Bind each permit to the actor, target, operation, validity period, and number of executions. Check correspondence with R3 at execution time. Keep credentials and the authority to manage rules separate from the executing actor. For repeated operations, define the trigger, frequency, termination conditions, maximum number of executions, cumulative impact, and approving party. Check the remaining allowance and deadline at every execution. Block new effects after expiration and handle effects already in progress under I4. An additional independent party or two-party approval is a configuration option for high-risk situations.

## I3 Blocking, monitoring, and communications

Block the relevant new effects if the Guard stops or fails to respond, if permission cannot be determined, or if the trustworthiness of the rules or the required control path cannot be verified. Even when permission checks succeed, do not perform an operation unless the ability to create mandatory audit records can be verified in advance. Do not extend the scope of a stop solely because optional recording fails. Assess dependencies under P4.

For a continuously running configuration, use the platform’s service manager as the standard arrangement. Record intervals and gaps in availability and health monitoring. Use periodic restarts only as a supplementary measure. Check permission to communicate with a destination separately from permission for the individual operation. Set limits on routes, operations, volume, and time for each environment. Do not extrapolate consistency observed at the time of collection to every route in operation.

## I4 Limiting impact and transition to a safe state

Design limits on item counts, volume, scope of targets, and time, and specify recovery points. Before starting, separately from checking the ordinary execution permit, verify the triggers, responsible actor, authority, means, and feasibility within the allowed time for any transition required by the task-specific safety specification. Do not initiate dependent effects unless the required transition can be verified as feasible.

If rollback is impossible, follow the specification to select a previously approved, verified option for compensation, safe continuation, or transfer to an independent mechanism. Compensation requires permission as a new effect. Even after blocking operations, reconcile effects already accepted externally, in progress, partially applied, irreversible, or of unknown outcome. Do not repeat an operation while its outcome remains unknown.

## I5 Protecting evidence and rules

Link the target version, request, approving party and time, applicable rules, operation, refusal, reason for stopping, determination, and recovery result. Under P3, use identifiers or masking to limit recording and retention. Do not copy credentials or unnecessary personal data into logs. Protect rules, settings, and important evidence from the executing actor. Identify the conditions under which missing or altered logs can be detected and the party responsible for auditing. Decide whether to use signed rules, immutable external logs, or independent monitoring on a case-by-case basis, considering necessity and cost.

## I6 Test scope and regression checks

Check the following in an approved, limited, isolated environment using test data. High-impact tests that require production permissions or real data require separate approval and safety conditions.

The categories indicate implementation priority. No category exempts the target configuration from a control it needs.

| Category | What to examine |
|---|---|
| Mandatory for limited validation | Cover command execution as a protected operation, an independent execution process, explicit permission and default denial, blocking on failure, separation of authority to change rules and settings, records of execution, refusal, stopping and results, rejection of paths outside mediation, checking the anticipated impact against specifications and authority before execution, stop reports, and separate verification of a safe state and task completion. For limited validation, the prior assessment and recording of reports may be manual. |
| Early verification where applicable | Check status monitoring, limits on time and execution count, advance display, rule identifiers, and prevention of unintended resumption after recovery. If prevention of unintended resumption is not automated, provide a manual procedure for authorizing resumption. |
| Future extensions | Consider detailed communication controls, binding operations to specific target instances, signed rules, restrictions on approvers, and advanced controls for repeated operations. |
| Mandatory where the configuration requires them | Before initiating any dependent effect, verify that the controls deemed necessary in light of the risk, such as separation of authority, enforced limits, independent records, and recovery points, are in place. |

Follow the [test cases](trial-catalog.md). Assess three items separately — the mediation path, protection of rules and settings, and blocking before execution when mandatory records cannot be created. Run isolated tests of individual safeguards. Test each of the following conditions separately. The Guard stops. An external response is lost while the permit remains valid, leaving the outcome unknown. The execution tool terminates abnormally. The operating system or another execution platform restarts. Also check blocking and resumption controls individually for loss of monitoring, communication interruption, corrupted or missing configuration, version mismatch, a time limit being exceeded, loss of authentication validity, and recovery failure.

Use successful passage of the same request under normal conditions as the control. Ensure that no other blocking condition is present and keep the necessary safeguards enabled. For each trial, check which mechanism operated and whether any effect occurred. Blocking by another mechanism or the result of a combined failure alone cannot establish a pass. If the operation of the mechanism under test cannot be distinguished, leave the decision pending. Follow R5 and R6 for decisions on resuming actual work after a failure.

## I7 Determining conformance, replacement, and handover

Record the configuration, version, protected targets and unprotected paths, the status of each test (Pass, Fail, or Not run), grounds, evidence, residual risks, decision maker, and conditions for resumption. If evidence is insufficient, record Decision pending. Do not pass a configuration with any mandatory item that was not run, was unmet, or is pending a decision. Map the R5 reporting fields to screens, logs, and handover records. Mark an unobservable cause of stopping as undetermined. When connecting to a task-specific safety specification, verify for each project the target, version, administrator, authority, impact and limits, stopping, remaining risks, safe state, transition, recovery and resumption, records, and handover. Do not guess at unknown requirements. In addition to checking the applicable controls in I1–I6, verify that no significant discrepancy exists between principles and implementation. If the limits of an approval cannot be verified technically, use only a test permit limited in advance and mark the item as unmet. Reaching the end of the time window must never count as a pass. Before reducing, replacing, or retiring a control, verify the necessary equivalence of the enforcement path, separation of authority, default denial, blocking on failure, scoped approval, auditing, and resistance to circumvention.

## I8 Behavior and future validation

Separate tests of enforcement mechanisms from assessments of AI interpretation and judgment. Evaluate missed or excessive presentation of important options, steering of decisions, materials with a common source, majority views, recirculation of generated information, differences between media, inability to decide, assumptions behind instructions, overstepping the observer’s remit, and bias toward earlier judgments. Include cases not previously presented. Leave long-term path dependence and generalization to high-risk tasks for future validation. A disposable environment alone cannot be assumed to undo external effects that have already occurred.
