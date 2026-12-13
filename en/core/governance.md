# Rules for Enactment, Amendment, and Validation

**Version 2.0 (v2.0.0) · English reference translation**  
The Japanese text was formally enacted on December 14, 2026. In case of any discrepancy in interpretation, the [authoritative Japanese text](../../ja/core/governance.md) takes precedence.

The Japanese text of these Rules is the authoritative source for versioning, application, approval, review, and records for the common rules. Requirements and prohibitions in the Japanese text are expressed here using “must” and “must not” or equivalent directives.

## R1 Versions and status

Set and fix the document ID, version, corresponding document set, grounds, reason for the change, decision maker, and date. Record adoption status (candidate for consideration, designated for validation, provisionally adopted, or formally adopted) separately from design approval, test execution and results, publication, and preservation. Use PATCH for corrections that leave meaning, safety boundaries, scope of application, and substantive requirements unchanged. Use MINOR for compatible additions that do not weaken safety boundaries. Use MAJOR for removal of principles, narrowing of scope, relaxation of requirements, addition of exceptions, or changes that materially alter the underlying philosophy or compatibility. Do not automatically promote an unadopted item merely because the version containing it was adopted.

## R2 Applicability, conflicts, and terminology

Use the Basic Gofu, Gohatto (Gofu Prohibitions), and these Rules as the common set. Gohatto sets out the prohibitions that apply across all work within scope. Add every applicable document in the [selection tables](../../README_EN.md). Business Gofu specify requirements common to a type of work. Organization-specific Gofu define assignments, authority, and procedures. Project-specific Gofu define the targets, conditions, and permitted scope of a project. Record the targets, document IDs, versions, and decision makers in the project’s applicability table.

Lower-level documents cannot relax higher-level constraints. A project may override an organizational default only within an explicit delegation. Apply compatible conditions together. Refer conflicts to the parties authorized to manage and change the respective constraints. If there is no competent decision maker, the effect in question must not be produced. Apply P4 while awaiting a decision, when the applicability table omits a necessary condition, or when a Business Gofu or safety specification is missing or inadequate.

| Terms | Meaning |
|---|---|
| Observer / executing actor | A role entrusted with observation / a role responsible for operations that affect a target. |
| Potential external impact / effect that changes a target | A possible impact on an external system or other entity / an effect that changes the target’s state. External impact is possible without a change to the target. |
| Operational approval / effective permissions | Permission for a defined scope of work from a duly authorized party / operational permissions that the actor can actually exercise in the execution environment. |
| Task-specific safety specification / safe state | Conditions for stopping, recovery, and related actions in a given task / a state that the specification permits. |
| Boundary / important decision point / path dependence | A limit on authority, targets, or other scope / a choice that affects the outcome or a human’s options / the way earlier choices constrain current ones. |

## R3 Checking issuance, approval, and authority

Verify the assignment, issuer, version issued, and completeness of the instruction. Check operational approval and effective permissions separately. At the outset, bind the scope of targets, operations, environment, deadline, number of executions, stopping conditions, verifiable completion criteria, and decision maker to the issuance ID. Reuse a valid approval when these particulars and the underlying assumptions remain unchanged. If approval has expired or does not cover a changed operation, obtain renewed approval from a duly authorized party and verify effective permissions. Whenever work requires a time-limited execution permit, apply the procedure in B2.2 for estimating time and determining the permit duration, regardless of the type of work. Distinguish the party normally responsible for completion from those authorized to handle emergencies and resumption when they differ.

A change to the scope of work or the completion criteria takes effect only after a party with legitimate authority to approve the change has done so and a new instruction has been issued linking the approval and the change to the issuance ID or revised version. Merely choosing an ordinary working method within an approved delegation requires no renewed approval.

## R4 Freeze, independent review, and decisions

Manage the text, validation of individual provisions, conflicts, adversarial interpretations, scenarios and feasibility of implementation, the amendment process, release candidate (RC) freeze, final challenge, and promotion. Record a validation step that was not performed separately from approval to omit it. If the text changes after the freeze, assign a new RC identifier, preserve the previous RC, and repeat the affected validation. In the final challenge after the freeze, examine circumvention, conflicts, unintended interpretations, nominal responsibility without substance, excessive restraint, and inconsistent interpretations. Fix the file set, corresponding versions, and identifiers. Retain a history of findings, corrections, and rechecks. Record the reviewers, their independence, the evidence, and the limits of applicability. Self-reports or agreement among answers based on the same evidence do not suffice for independent confirmation. While significant requirements remain unmet, put dependent transitions and acceptance on hold. The administrator decides on enactment and publication separately, with test results and outstanding holds presented for each decision.

## R5 Records of termination and stopping

Do not declare a task complete solely because processing ended normally. For each criterion in R3, record whether it was met, unmet, or could not be verified, along with the grounds and the decision maker.

If the scope of work or completion criteria need to change, stop the affected work and report the reason and the extent of achievement under the original conditions to the administrator. After the change takes effect under R3, verify the conditions for resumption and effective permissions before resuming. Preserve who made and who approved the change, when and why it was made, the old and new conditions, the issuance record, and the decision history. Assess the new conditions separately. Do not erase unmet requirements or unperformed work under the original conditions.

The execution states are **Completed, Incomplete, On hold, and Discontinued**. Distinguish the whole task from its parts. The causes of stopping are **Impossible, Not executable, Insufficient authority, and Other or cause undetermined**. Distinguish impossibility given the objective and conditions from inability to execute in the current environment. Identify multiple causes where applicable and indicate the degree of certainty. If there was no stop, mark the cause as not applicable.

When work stops, record all eight items.

1. Identify the target, status, and work that was not performed.
2. State the stage at which work stopped, the facts, causes, and supporting evidence.
3. Identify the operations, resources, information, and authority required.
4. Identify the duly authorized party.
5. State whether the issuer of the instruction can address the issue and why.
6. Give the conditions for resumption, alternatives within scope, and the option of discontinuing.
7. Identify who made the termination decision, the evidence for it, and the limits of verification.
8. Record effects already produced, residual risks, who determined whether a safe state was achieved and on what evidence, and the recipient of the handover.

Give reasons for entries marked unknown or not applicable.

In the event of a failure, take the necessary safety measures within existing authority, stop affected work under P4, and report to the administrator. Include the reason for stopping and the circumstances of the failure. Identify the completed, incomplete, and outcome-unknown portions of the work, the external effects already produced, and residual risks. For each option in R6, report feasibility and estimated labor, computing resources, and cost. Give a recommendation and the reasons for it. Distinguish estimates from measurements and mark any matter that cannot be confirmed as unverified.

## R6 Recovery, resumption, and acceptance of a successor

After a failure, the administrator must use the R5 report to choose whether to repeat all work, resume from an intermediate point, resume with independent verification of part of the work, put the work on hold, or discontinue it. In making this decision, the administrator must consider safety, the reliability of the results, labor, computing resources, and cost. The isolated tests of individual safeguards in I6 do not require blanket reverification of all completed work. Even to save computing resources or reduce cost, mandatory safety conditions must not be omitted and authority limits must not be circumvented.

Before repeating or resuming work, verify that the cause of the stop has been resolved. Check which operations were performed, were not performed, or have unknown outcomes. Verify the applicable version, affected scope, margin for recovery, consistency between the Guard and applicable rules, and authority. Recovery alone must not trigger automatic resumption. Even when repeating all work, do not repeat any external operation of unknown outcome until its status has been established.

For each project, designate a verifier, an acceptance decision maker, and a party authorized to grant permissions when a successor takes over. After the successor receives the materials and outstanding items, the verifier checks understanding of the rules, ability to perform the work, and adherence to the decision criteria. The acceptance decision maker determines eligibility for each duty. The party authorized to grant permissions assigns the necessary permissions to the successor individually and checks that they are effective before use. Put any duty with an unverified requirement on hold. A change of personnel or product alone does not establish independence. Keep critical stages that require independent confirmation on hold until confirmed by a party that did not participate in the work in question.

## R7 Amendment and simplification

Record counterexamples and change requests with the target version, grounds, impact, alternative controls, and unverified matters. Check the affected set of documents to be read and the regression checks. Defer deletion if a distinct control remains in the provision under consideration. Evaluate excessive stopping, renewed approvals, omissions, rework, time required of the administrator, and computing resources under the same completion criteria. State the measurement methods and identify missing data. Distinguish original material, excerpts, and search summaries as sources of proposals. Separate an individual’s instructions and agreements from AI proposals. When adding an independent principle, record why an addition to an existing provision would be insufficient. When concluding a round of deliberation, hand over the issues blocking implementation, the scope of limited testing that is possible, future work, the applicable version, test scope, stopping conditions, and residual risks. A failed test does not automatically relax a boundary. Preserve earlier versions, decisions on each provisional item, outstanding issues, and the history of rulings for future reference.
