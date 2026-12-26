# Snowflake Guides & Tutorials Coverage Inventory

**Purpose:** Track Snowflake's official Guides and Tutorials as source material for original Snowflake Simplified (SS) learning, decision and implementation content.

**Status:** Initial category-level inventory and mapping. This is not yet a claim that every individual guide or tutorial has been reviewed or mapped. Snowflake's Tutorials catalogue is dynamic and currently presents hundreds of entries; the catalogue should be re-sampled periodically and individual items recorded in a detailed tracker.

## Source-of-truth links

- [Snowflake Documentation — Guides](https://docs.snowflake.com/en/guides)
- [Snowflake Documentation — Tutorials catalogue](https://docs.snowflake.com/en/tutorials)
- [Snowflake Documentation — Getting-started tutorials](https://docs.snowflake.com/en/learn-tutorials)
- [Snowflake Documentation — Get started](https://docs.snowflake.com/en/user-guide-getting-started)
- [Snowflake Documentation — Using Snowflake](https://docs.snowflake.com/en/user-guide)
- [Snowflake Documentation — Key concepts and architecture](https://docs.snowflake.com/en/user-guide/intro-key-concepts)
- [Snowflake Developer Guides](https://www.snowflake.com/en/developers/guides/)
- [Snowflake Quickstarts / Guides authoring repository](https://github.com/Snowflake-Labs/sfquickstarts)

Snowflake describes its Guides as instructions for performing operations and its Tutorials as hands-on learning. The developer guide collection also includes quickstarts, industry use cases, best practices and reference architectures. SS should map these source types while maintaining its own taxonomy and editorial purpose.

## SS mapping and coverage status

Status definitions:
- **Mapped — category:** Official source area identified and assigned to an SS category. Individual assets still need inventory.
- **Planned:** SS content area identified; source-level mapping and article creation not complete.
- **In progress:** An SS page or hub exists, but detailed guide/tutorial coverage is incomplete.
- **Published:** An SS page exists; do not infer full official-source coverage from page existence.
- **Verified:** Specific official source asset reviewed, SS content checked against it, source link and review date recorded.

| Official source area / learning theme | SS destination | SS value-add intended | Initial status |
|---|---|---|---|
| Getting started, account access, Snowsight, worksheets and workspaces | Fundamentals | First concepts, navigation, practical learning path and common setup choices | In progress |
| Snowflake key concepts, architecture and data lifecycle | Fundamentals; Architecture & Design | Mental model, architecture diagrams, design implications and decision points | In progress |
| Warehouses, compute, multi-cluster, query acceleration | Architecture & Design; Performance; Cost & Consumption | Sizing and scaling decisions, workload isolation, trade-offs and cost guardrails | Mapped — category |
| Tables, views, secure views, table design and storage | Fundamentals; Architecture & Design; Security | Object selection, modeling choices, access patterns and operational considerations | Mapped — category |
| Data loading, stages, COPY, file formats and unloading | Data Engineering | Batch ingestion patterns, error handling, validation and cost/performance choices | Mapped — category |
| Snowpipe, Snowpipe Streaming, streaming ingestion and connectors | Data Engineering; Integration & Ecosystem | Select ingestion approach by latency, source, volume and operational needs | Mapped — category |
| Transformations, streams, tasks, task graphs and dynamic tables | Data Engineering; Data Operations & Reliability | Orchestration and incremental processing decisions, monitoring and recovery | Mapped — category |
| Snowpark, Python, Java, Scala, APIs and developer tooling | Development & Deployment; Data Engineering | Build/deploy patterns, testing, runtime choices and enterprise controls | Mapped — category |
| dbt and ecosystem integrations | Integration & Ecosystem; Development & Deployment | Responsibility boundaries, deployment workflow and platform integration patterns | Mapped — category |
| Security, users, roles, grants, authentication and network controls | Security & Governance | RBAC patterns, least privilege, secure connectivity and governance implementation | Mapped — category |
| Data sharing, Marketplace, collaboration and clean rooms | Integration & Ecosystem; Security & Governance | Sharing models, provider/consumer decisions, privacy and operational governance | Mapped — category |
| Cortex AI, LLM functions, Cortex Search, Analyst, Agents and Intelligence | Cortex & AI | Capability explanation, use-case selection, agent architecture, evaluation, governance and consumption control | Mapped — category |
| ML functions, model development, Feature Store and ML lineage | Cortex & AI; Data Engineering | Lifecycle, feature/model design, evaluation and operationalization | Mapped — category |
| Streamlit, dashboards, Native Apps and application development | Development & Deployment; Integration & Ecosystem | App architecture, security boundary, deployment and user experience decisions | Mapped — category |
| Observability, logs, traces, query history, monitoring and data quality | Data Operations & Reliability; Performance | Monitoring strategy, actionable signals, troubleshooting and service health | Mapped — category |
| Backup, recovery, Time Travel, cloning and resilience | Data Operations & Reliability; Architecture & Design | Recovery objectives, protection patterns, validation and operational runbooks | Planned |
| Cost management, resource monitors, budgets and consumption analysis | Cost & Consumption | Cost attribution, controls, workload economics and operating practices | In progress |
| Snowflake CLI, Git, CI/CD, DevOps and deployment automation | Development & Deployment | Source control, environment promotion, release controls and repeatable delivery | Mapped — category |
| Industry guides, solution guides and reference architectures | Architecture & Design; Implementation Playbooks | Translate examples into reusable patterns, assess assumptions and identify production gaps | Mapped — category |
| SQL language, functions, operators and command reference | Reference; Fundamentals; Data Engineering | Explain usage and decision context; link to official syntax/reference rather than duplicate it | Planned |
| Release notes, feature availability and preview/GA changes | Documentation & Release Radar | Impact analysis, maturity and risk, adoption decisions and change tracking | Planned |

## Tutorial catalogue: first-pass themes

The official Tutorials catalogue uses categories and product tags and includes both Snowflake-authored tutorials and partner/community material. The following themes are a first-pass sampling, not an exhaustive list of individual tutorial titles.

| Tutorial theme sampled in official catalogue | SS mapping | Intended SS learning artifact |
|---|---|---|
| Snowflake in 20 minutes; create database/schema/table/warehouse; JSON basics | Fundamentals | Concept-first walkthrough plus a small practice drill |
| Load data from cloud storage; load/unload Parquet; ingestion guides | Data Engineering | Choose a loading path, implement it and validate results |
| Dynamic Tables; orchestration; pipeline/data quality monitoring | Data Engineering; Data Operations & Reliability | Pattern comparison, runnable lab and production checklist |
| Query Acceleration Service; clustering methodology | Performance Engineering | Diagnose first, then evaluate optimization trade-offs |
| Cortex Search; Cortex AI; Cortex Agents; AI functions and agent evaluation | Cortex & AI | Build, evaluate, secure and govern an AI workload |
| Snowflake CLI; DevOps; CI/CD integrations | Development & Deployment | Git-to-deployment learning path and environment promotion drill |
| Snowpark; Python APIs; notebooks; container runtime | Data Engineering; Development & Deployment | Development workflow, testing and runtime decision guide |
| Native Apps; React/data applications; Streamlit and dashboards | Development & Deployment; Integration & Ecosystem | Application architecture and delivery walkthrough |
| Users and role grants; security tutorial; clean rooms and sharing | Security & Governance; Integration & Ecosystem | Least-privilege exercise and sharing/privacy decision guide |
| ML projects, forecasting/classification, Feature Store and lineage | Cortex & AI; Data Engineering | ML lifecycle lab and governance/operational checklist |
| Openflow CDC, external connectors and partner integration examples | Integration & Ecosystem; Data Engineering | Integration selection matrix and end-to-end implementation pattern |
| Logging, tracing and observability tutorials | Data Operations & Reliability | Instrumentation lab, operational dashboard concepts and troubleshooting playbook |

## Required asset-level tracker

For each individual official Guide or Tutorial, create a row with these fields:

| Field | What to record |
|---|---|
| Source type | Official documentation guide, Snowflake developer guide, tutorial, partner/community guide or lab |
| Source title | Exact title as published |
| Canonical URL | Direct source URL |
| Source category / tags | Official category and product tags |
| SS category | One primary SS taxonomy destination and optional secondary destinations |
| Audience / prerequisites | Skill level, account, roles, tools and sample data required |
| Source status | Current, archived, deprecated, preview-specific or needs verification |
| SS treatment | Concept explainer, decision guide, implementation walkthrough, lab/drill, architecture pattern, checklist or reference link |
| Coverage status | Planned, mapped, drafted, verified or published |
| Differentiation | What SS adds beyond the official step-by-step guide |
| Related SS pages | Existing or planned URLs |
| Review date | Last checked against official source |
| Notes / risks | Version, feature availability, region, permissions, cost or other caveats |

## Editorial rules for coverage

1. **Do not copy official tutorials.** Use them as source material and create original explanations, diagrams, decisions, enterprise patterns, validation and operations guidance.
2. **Keep official behavior authoritative.** Supported syntax, prerequisites, limits, availability and product behavior must be checked against Snowflake documentation.
3. **Separate facts from SS analysis.** Label recommendations and trade-offs as SS guidance rather than official Snowflake requirements.
4. **A source link is not coverage.** A topic is Verified only after the source is reviewed and the SS treatment is checked.
5. **Track tutorials individually.** The category-level tables above are an initial map; they do not establish complete coverage of the current catalogue.
6. **Revisit dynamic sources.** Recheck catalogue entries and feature status regularly, especially AI, developer tooling and preview features.
7. **Prefer learning journeys over isolated pages.** Where useful, group source assets into Understand → Explore → Decide → Design → Implement → Validate → Operate → Reference.

## Suggested next steps

1. Capture the current official Guides catalogue as an asset-level list.
2. Capture Tutorials catalogue entries and their category/product tags in batches.
3. Normalize duplicate, partner and overlapping entries while retaining source URLs.
4. Map every asset to the SS taxonomy and flag source gaps.
5. Prioritize by audience value, enterprise relevance, feature maturity and existing SS content.
6. Publish an SS learning roadmap and then work through the highest-value clusters.
7. Add links to this inventory from `DOC_COVERAGE_MAP.md` and the SS content navigation.

## Source notes

This inventory was prepared from the official Snowflake documentation and developer guides landing pages, plus a first-pass sample of the live Tutorials catalogue. Snowflake's tutorial listing is dynamic; counts and titles may change. A complete source-by-source audit is a follow-on task.
