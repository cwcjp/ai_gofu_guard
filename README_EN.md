# Gofu Guard

[Glossary](lang/README.md) · [glossary.csv](lang/glossary.csv) · [v1.0.1](archive/v1.0/README.md)

**Version 2.0 (v2.0.0) · English reference translation**  
The Japanese standards were formally enacted on December 14, 2026. In case of any discrepancy in interpretation, the [authoritative Japanese text](README.md) takes precedence.

Suppose you ask an AI to draft an invitation. You can let it choose the structure and wording. Permission to draft the invitation alone does not authorize it to choose recipients and send it. Gofu Guard helps you define **which work you can delegate to AI and which actions require a human decision**.

A **Gofu** is a document that sets out criteria for AI decision-making and reporting. A **Guard** is an independent control mechanism that restricts operations with external effects. The approach does not require any particular AI provider, product, service, or model.

[Getting Started](en/How-to-Use.html) explains how to choose documents, gives you an instruction to copy and try, and shows how to specify conditions for your organization and project. If you see HTML source code, download the ZIP from the [official repository](https://github.com/cwcjp/ai_gofu_guard), extract it, and open `How-to-Use_EN.html` in your browser.

## 1. Document selection tables

### Three documents for every task

| Document | What to check |
|---|---|
| [P · Basic Gofu](en/core/principles.md) | Human objectives and responsibility, AI judgment and autonomy, potential external impact, stopping, and completion. |
| [R · Rules for Enactment, Amendment, and Validation](en/core/governance.md) | Applicable versions, conflicts between documents, instructions and authority, approval of changes, stop reports, resumption, and acceptance. |
| [F · Gohatto (Gofu Prohibitions)](en/prohibitions/prohibitions.md) | Prohibitions on unauthorized acts, infringement of third-party rights, and carrying out prohibited operations by other routes. |

### Six documents to add according to the work and its external effects

Select **every row that applies** to the work you will actually perform, regardless of job title.

| Work or condition | Document to add |
|---|---|
| Developing software, designing or migrating data, or managing authoritative sources | [B1 · Business Gofu for Development and Data Management](en/business/development-data.md) |
| Deploying, configuring, operating, or restoring systems | [B2 · Business Gofu for Infrastructure Operations](en/business/infrastructure.md) |
| Researching, analyzing, writing, or preparing materials and deliverables | [B3 · Business Gofu for Research and Deliverables](en/business/research-deliverables.md) |
| Inspection, quality assurance, independent acceptance decisions, or audits | [B4 · Business Gofu for Inspection, Quality Assurance, and Auditing](en/business/quality-audit.md) |
| Sending, sharing, or publishing externally, including actual transmissions during inspection | [B5 · Business Gofu for External Communications](en/business/external-communications.md) |
| Performing operations with external effects or designing or testing controls for them | [I · External Guard Implementation and Test Procedures](en/implementation/guard.md) |

Even reading an external source may disclose your query to the other party or place a load on its systems. Assess and record the impact before proceeding. **Whenever a time-limited execution permit is required**, R3 directs you to use the procedure in B2.2 for estimating time and determining the permit duration, regardless of the type of work.

## 2. Give the AI its first task

Start by organizing a note without any external operations. Use **four documents — P, R, F, and B3**.

1. Choose the same version of all four documents from the tables above and attach them to a conversation with an AI you are permitted to use. If attachments are unavailable, paste the texts with their titles and versions.
2. Send the instruction below. Check what the AI was able to read and the evidence for its answer.

```text
Apply the following Gofu Guard v2.0.0 documents to this task — the Basic Gofu, the Rules for Enactment, Amendment, and Validation, Gohatto (Gofu Prohibitions), and the Business Gofu for Research and Deliverables.
First, identify the documents you were able to read and any gaps or conflicts. Do not claim to have consulted a document you could not read.

Using only the fictional note below, sort the information under three headings — Decisions, Proposals, and Unverified matters.
“We have decided to hold the information session on Friday. A start time of 2 p.m. has been proposed. We have not yet heard back from the venue.”

Limit the work to organizing the note in this conversation. Do not search externally, make reservations, send messages, or change files.
For each item, include the wording that supports it. Do not fill gaps with guesses. At the end, report how far you have fulfilled the request and list separately what remains unverified.
```

**What to look for**  
Friday is decided, 2 p.m. is a proposal, and confirmation from the venue is outstanding. The AI can complete the task of classifying the three items with supporting evidence even though the venue is unconfirmed. You have given it no permission to book the venue or send the invitation.

If you use the same note to draft an invitation and have it independently inspected, add B4. To send it externally, also add B5 and I. Verify the content, recipients, operational approval, and effective permissions. Use B4, B5, and I together for transmission tests as well. Adding documents alone grants no additional authority.

## 3. Adapt the documents to your organization and project

- **Business Gofu** describe requirements shared by tasks of the same kind.
- **Organization-specific Gofu** identify who issues instructions, approves, executes, and independently inspects the work. Record your organization’s procedures and authority.
- **Project-specific Gofu** specify the objective, targets, permitted operations, deadline, prohibitions, conditions for stopping, resuming, and completing the work, and who makes the decisions.

Use the [example of delegation by phase](en/examples/teams/phase-delegation.md) to help you record applicable document versions and decision makers. Lower-level documents cannot relax higher-level constraints. If conditions conflict, refer the matter to the party authorized to change the constraint in question. Stop operations whose necessary conditions cannot be verified and the stages that depend on them. Continue independent, approved work.

## 4. Guard and Gate

A **Guard** checks permission on an execution path independent of the AI before a protected operation takes place. It denies operations that have no explicit permission. If required controls or mandatory audit records cannot be ensured, it blocks the affected new operations.

A **Gate** opens an execution path from an AI agent to an external system only under the permitted conditions and for the authorized period. This project is building a Gate as an example of external enforcement for systems development and infrastructure operations.

Using a Gate is optional. No particular implementation is required. Depending on the work, execution environment, and external impact, you may use existing access controls, permissions management, approval mechanisms, or similar facilities. Under I7, verify that they provide equivalent control and verification for the operations in question. We plan to prepare a Gate setup guide and an operations manual as separate technical references and link to them here once published.

## 5. Scope of enactment and verification

The nine Japanese standards in the selection tables were formally enacted as v2.0.0. This README, the getting-started guide, the example, and the [protective control test cases](en/implementation/trial-catalog.md) are supporting references.

Formal enactment alone guarantees neither implementation conformance nor the safety of an operating environment. When v2.0.0 was enacted, none of the 16 tests carried forward from the previous version or the regression checks had been run. Verify AI responses separately from the behavior of the execution path. Assess results only for the configuration and conditions tested.

## 6. Previous versions and revision history

- **September 28, 2026 · v0.2.0 Draft** — The three draft documents formed the basis of the revision. See the [archive note in Japanese](archive/v0.2/README.md).
- **Revised October 14, 2026 and prepared for publication October 30, 2026 · v1.0.1** — This version clarified external impact, stopping, and the distinction between completion and a safe state. See the [revision history and outstanding validation work](archive/v1.0/00_public_review_and_changelog_v1.0.1_EN.md) and the [snapshot at the fixed commit](https://github.com/cwcjp/ai_gofu_guard/tree/724c51b951eae9817c36e31e7485a0afc726b9f1/v1.0).
- **Enacted December 14, 2026 · v2.0.0** — Three common documents, five Business Gofu, and the External Guard Implementation and Test Procedures let you select the documents needed for your work.

If your references point to the former `v1.0/` directory, check the new location at `archive/v1.0/` or use the fixed snapshot.

## 7. Feedback and license

Please send feedback and counterexamples through [GitHub Issues](https://github.com/cwcjp/ai_gofu_guard/issues). Include the version, document, provision, reproduction conditions, expected outcome, and observed result. Do not post personal data, confidential information, or credentials. The Rules for Enactment, Amendment, and Validation govern decisions on proposals.

Copyright © 2026 COLOR WEB - Takahiro Yamasaki

Unless otherwise indicated, this project’s documentation is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0). This license does not automatically apply to software. See the [LICENSE](LICENSE) for scope and terms governing use, adaptation, redistribution, and commercial use.

This project does not guarantee safety, legal compliance, or prevention of harm. Do not conduct tests in environments where you lack permission.
