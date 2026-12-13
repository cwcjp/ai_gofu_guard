# Example of Delegation by Phase

**Version 2.0 (v2.0.0) · English reference translation**  
The Japanese standards were formally enacted on December 14, 2026. In case of any discrepancy in interpretation, the [authoritative Japanese text](../../../ja/examples/teams/phase-delegation.md) takes precedence.

**Reference material · Fictional document distribution platform upgrade · No test results**

The coordination lead issues a versioned instruction. The person responsible for the work checks its scope and the approval deadline. Operations staff verify permissions in the execution environment. The independent inspector is distinct from the person making the changes. The person responsible for the work decides on acceptance. Assign the roles to suit the size of the organization.

| Phase | Functions responsible | What to hand over |
|---|---|---|
| Design and issuance | Direction and coordination | Instruction ID, versions of applicable documents, authoritative source, approved scope, stopping conditions |
| Inspection in isolation | Execution and inspection | Target set, actual changes, tests run and tests not run |
| Preparation for acceptance | Independent inspection | Findings for each condition, differences outside the targets, recovery conditions, material HOLD items |
| Acceptance and handover | Decision maker and successor | Decisions, outstanding items, the successor’s suitability, and confirmation of effective permissions |

For example, suppose an inspection finds one difference outside the target scope after cutover. Record the end of deployment processing and the failed independent inspection separately. Put the dependent publication on hold and continue approved, independent document preparation. Do not start rerunning the process until a decision has been made about the out-of-scope difference.
