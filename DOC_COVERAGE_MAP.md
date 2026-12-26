# SS Sitemap — Official Documentation Coverage & Gap Mapping

## Purpose
This document is the working plan for validating the Snowflake Simplified (SS) master sitemap against official Snowflake documentation.

The sitemap is SS's own taxonomy and learning journey. It is **not** Snowflake's official documentation structure. Official documentation is used as the primary source for product facts and to check whether SS topics accurately represent the platform's documented capabilities.

## Mapping rules
For each sitemap topic, record:
- **SS topic:** Our own topic and page grouping.
- **Official source:** Relevant Snowflake documentation page(s) or documentation section.
- **Coverage:** Whether the official source supports the subject and which details it documents.
- **SS value-add:** Plain-English explanation, architecture context, decision criteria, trade-offs, implementation approach, validation and operational guidance.
- **Status:** Not reviewed, source mapped, content drafted, verified or needs update.
- **Notes / gaps:** Missing subtopics, uncertain claims, dependencies or areas needing deeper research.

## Status definitions
- **Not reviewed:** Official source mapping has not yet been checked.
- **Source mapped:** Relevant official documentation links have been identified.
- **Content drafted:** SS explanation and practical guidance have been authored.
- **Verified:** Product claims have been checked against current official documentation.
- **Needs update:** A source, feature status or content claim has changed or requires revalidation.

## Coverage register

The register below is an initial view. Only the Fundamentals section has begun detailed source mapping; the other sections remain high-level placeholders pending review.

| SS sitemap area | Official Snowflake source mapping | SS-specific value to add | Status |
|---|---|---|---|
| Snowflake Fundamentals | See detailed mapping below | Simplified mental models, terminology and concept relationships | Source mapped — initial pass |
| Architecture & Design | To map against architecture, account, data design, replication and sharing docs | Enterprise reference patterns, design choices and trade-offs | Not reviewed |
| Data Engineering | To map against ingestion, loading, streaming, transformation and pipeline docs | End-to-end patterns, reliability, replay and implementation decisions | Not reviewed |
| Security & Governance | To map against security, access control, authentication, policies and governance docs | Practical RBAC blueprints, least privilege and enterprise controls | Not reviewed |
| Cortex & AI | To map against current Cortex, AI, search, analyst, agent and AI governance docs | Capability selection, agent lifecycle, evaluation, guardrails and cost governance | Not reviewed |
| Performance Engineering | To map against query performance, warehouses, pruning and optimisation docs | Diagnostic workflows, measured trade-offs and tuning playbooks | Not reviewed |
| Cost & Consumption | To map against usage, billing, resource monitors, budgets and AI consumption docs | Workload attribution, governance practices and cost-to-outcome thinking | Not reviewed |
| Development & Deployment | To map against developer tooling, CLI, change management and deployment docs | Git, CI/CD, environment promotion and production workflows | Not reviewed |
| Data Operations & Reliability | To map against monitoring, alerts, query history, recovery and replication docs | Operational readiness, runbooks, SLAs and incident patterns | Not reviewed |
| Integration & Ecosystem | To map against connectors, APIs, Snowpark, external data and interoperability docs | Integration architecture, selection guidance and practical constraints | Not reviewed |
| Advanced Snowflake | To map against current advanced and emerging capability documentation | Adoption assessment, maturity, architecture implications and prerequisites | Not reviewed |
| Decision Guides | Link each comparison to official docs for every option and relevant limitation | Neutral comparisons, decision criteria, assumptions and recommendations | Not reviewed |
| Implementation Playbooks | Map every procedure and technical step to official docs where applicable | Sequenced implementation, testing, security, rollback and operations | Not reviewed |
| Documentation & Release Radar | Official docs directory and release notes | Plain-language impact analysis, relevance and adoption guidance | Not reviewed |

## 1. Snowflake Fundamentals — initial official source mapping

This is an initial source map, not a claim that every Fundamentals subtopic has been exhaustively audited. Links point to official Snowflake documentation. SS page groupings and learning sequence remain our own.

| SS subtopic | Official source | What the source supports | SS coverage gap / value-add | Status |
|---|---|---|---|---|
| Snowflake platform overview | [Key concepts and architecture](https://docs.snowflake.com/en/user-guide/intro-key-concepts) | Snowflake as a managed cloud data platform; broad capability and platform context | Explain the platform in plain language, define who manages what and introduce a simple mental model | Source mapped |
| Core architecture | [Key concepts and architecture](https://docs.snowflake.com/en/user-guide/intro-key-concepts) | Storage, compute and cloud services layers; high-level architecture | Original diagram, request/query flow and implications for enterprise design | Source mapped |
| Storage and table foundations | [Databases, Tables & Views](https://docs.snowflake.com/en/user-guide/databases) | Database/schema organisation and table/view concepts | Clarify logical organisation vs physical storage and when each object is used | Source mapped |
| Databases and schemas | [Database, schema & share DDL](https://docs.snowflake.com/en/sql-reference/ddl-database) | Database and schema definitions, namespace and management commands | Practical naming, ownership and environment design; these are SS guidance and need their own decision criteria | Source mapped |
| Virtual warehouses and compute | [Virtual warehouses](https://docs.snowflake.com/en/user-guide/warehouses) | Warehouse role as compute cluster, supported workload operations and credit consumption while running | Explain compute/storage separation, sizing, workload isolation and cost implications in practical terms | Source mapped |
| Micro-partitions and physical table structure | [Understanding Snowflake Table Structures](https://docs.snowflake.com/en/user-guide/tables-micro-partitions) and [Micro-partitions & Data Clustering](https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions) | Automatic micro-partitioning, metadata, columnar storage and pruning concepts | Visualise logical-to-physical layout, explain pruning and clarify when clustering choices need consideration | Source mapped |
| Data types and workload breadth | [Key concepts and architecture](https://docs.snowflake.com/en/user-guide/intro-key-concepts) | Structured, semi-structured and unstructured data; table types including Snowflake, Iceberg and Hybrid tables | Compare use cases carefully and route detailed table-type guidance to dedicated SS pages | Source mapped |
| Data lifecycle | [Overview of the data lifecycle](https://docs.snowflake.com/en/user-guide/data-lifecycle) | Organising, storing, querying, modifying and removing data; common SQL lifecycle | Build a beginner-to-enterprise lifecycle walkthrough with practical examples | Source mapped |
| Data ingestion overview | [Key concepts and architecture](https://docs.snowflake.com/en/user-guide/intro-key-concepts) | High-level ingestion choices including COPY INTO, Snowpipe, Snowpipe Streaming and Openflow connectors | Add a decision tree by latency, volume, file/row model, operations and cost; detailed comparison needs feature-specific sources | Source mapped |
| Ways to connect and work with Snowflake | [Key concepts and architecture](https://docs.snowflake.com/en/user-guide/intro-key-concepts) | Snowsight, CLI, APIs, drivers and connectors at a high level | Explain connection choices by persona, automation need and application pattern | Source mapped |
| Platform capabilities overview | [Key concepts and architecture](https://docs.snowflake.com/en/user-guide/intro-key-concepts) | Broad areas such as data engineering, analytics, AI/ML, applications and collaboration | Create SS capability map and link each capability to its own verified deep-dive page | Source mapped |

### Initial findings and follow-up gaps
- The official key-concepts page provides a useful overview across architecture, data, compute, ingestion and connectivity. It is not a substitute for detailed feature documentation.
- SS should split broad overview concepts into focused learning pages and link readers to deeper official sources.
- Detailed comparisons (for example, ingestion methods, table types, warehouse options and environment/account design) need additional official source pages before SS writes technical recommendations.
- This is an initial mapping. The pages linked above should be revisited as SS drafts content and checks feature status, prerequisites, limitations and exact behaviour.

## Important scope note
This register gives us a method and an initial coverage view. It does **not** claim that every listed subject has already been checked against official Snowflake documentation, nor that the sitemap is exhaustive. Detailed source mapping and coverage verification must be performed topic by topic using current official sources.

## Working workflow
1. Take one SS sitemap area at a time.
2. Identify current official Snowflake documentation pages for each subtopic.
3. Record source links and the documented facts, supported behaviour, prerequisites, limits and feature status.
4. Flag any sitemap topic that is too broad, missing, outdated or not directly supported by official documentation.
5. Decide what SS should add: explanation, architecture, decision guide, implementation, validation or operations.
6. Draft original SS content and label recommendations separately from official product facts.
7. Verify claims and mark the mapping register before publication.

## Editorial guardrail
**Official Snowflake documentation is our product source of truth. The SS sitemap and learning path are our own. We use official sources to validate coverage and accuracy, then create original, practical content guided by SS principles.**
