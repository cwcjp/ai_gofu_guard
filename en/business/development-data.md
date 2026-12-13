# Business Gofu for Development and Data Management

**Version 2.0 (v2.0.0) · English reference translation**  
The Japanese text was formally enacted on December 14, 2026. In case of any discrepancy in interpretation, the [authoritative Japanese text](../../ja/business/development-data.md) takes precedence.

Apply P, R, and F together with this document. Also apply B2 for deployment, B4 for inspection or independent acceptance, and I for external effects.

## B1.1 Field design and scope of migration

Under P3, compare data definitions against the proposed migration scope field by field. Check the purpose of use, retention conditions, and grounds for providing the data. For fields whose basis is unclear, put new collection, migration, and provision on hold. Do not delete existing data until retention obligations have been verified.

## B1.2 Authoritative sources, freezes, and change sets

Designate the authoritative source and its administrator for each environment, data type, and development deliverable. Cross-check the freeze point, approved sets of tables and files, versions, identifiers, and rollback point. Record in the project specification how concurrent updates and differences arising after cutover will be handled.

## B1.3 Anomalies and rework

Before applying changes, fix the targets, expected differences, and prohibited differences. Record abnormal responses and warnings before assessing success. After the change, check for differences outside the authorized targets. Decide on any further application of changes under R6. Identify short-lived effects and areas that were not observed.
