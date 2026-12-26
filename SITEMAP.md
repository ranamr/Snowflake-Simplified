# Snowflake Simplified (SSVI) — Master Sitemap & Content Blueprint

**Purpose:** Build Snowflake Simplified as a Snowflake knowledge, architecture and decision platform—not a documentation copy site. Help readers move from understanding a concept to making an informed choice, implementing it and operating it safely.

**Status:** Proposed master taxonomy. Topic pages, subtopics and implementation content are not all built yet. Validate feature details against current official Snowflake documentation before publishing technical guidance.

## Primary navigation

1. Learn Snowflake
2. Architecture & Design
3. Data Engineering
4. Security & Governance
5. Cortex & AI
6. Performance Engineering
7. Cost & Consumption
8. Development & Deployment
9. Data Operations & Reliability
10. Integration & Ecosystem
11. Advanced Snowflake
12. Decision Guides
13. Implementation Playbooks
14. Documentation & Release Radar

## 1. Snowflake Fundamentals

- Snowflake platform overview and architecture
- Cloud services, compute and storage
- Virtual warehouses and workload execution
- Databases, schemas, tables, views and objects
- Micro-partitions, metadata and pruning
- Caching concepts and layers
- Snowflake editions, regions and cloud providers
- Core capabilities, constraints and platform terminology

## 2. Architecture & Design

- Enterprise Snowflake reference architecture
- Account strategy: single account, multiple accounts and organisational boundaries
- Environment design: DEV, TEST, UAT and PROD
- Database and schema design
- Data layers: RAW, integration, curated and serving layers
- Medallion architecture and alternatives
- Data product architecture and domain ownership
- Data mesh concepts and Snowflake implementation choices
- Multi-region, replication and failover architecture
- Data sharing, centralisation and decentralisation
- Workload isolation and platform tenancy
- Architecture patterns, anti-patterns and decision records

## 3. Data Engineering

- Ingestion patterns: batch, micro-batch, streaming and event-driven
- External stages, file formats and COPY INTO
- Snowpipe and Snowpipe Streaming
- Kafka and other ingestion integrations
- Streams, Tasks and task graphs
- Dynamic Tables and refresh patterns
- SQL transformations and incremental processing
- dbt integration and transformation engineering
- Data quality, validation and reconciliation
- Idempotency, error handling and replay
- Orchestration, scheduling and dependency management
- Data product pipelines and delivery contracts

## 4. Security & Governance

- Snowflake security model and shared responsibility
- RBAC fundamentals and privilege inheritance
- Account roles, database roles, functional roles and access roles
- Role hierarchy design and least privilege
- Schema-level access strategy and ownership
- User provisioning, authentication, SSO and MFA
- Network policies and private connectivity
- Data classification, tagging and governance
- Dynamic masking, row access policies and tag-based masking
- Secure views, sharing and consumer access
- Secrets, integrations and credential handling
- Encryption, key management and Tri-Secret concepts
- Audit, access history and security monitoring
- Governance operating models and compliance considerations

## 5. Cortex & AI

- Snowflake AI and Cortex capability map
- Cortex AI functions and model usage
- Cortex Search: retrieval, indexing and search design
- Cortex Analyst: semantic models and natural-language analytics
- Cortex Agents: planning, tools, orchestration and execution
- Cortex Code and AI-assisted development
- Snowflake Intelligence and conversational experiences
- LLM fundamentals, selection and evaluation
- Retrieval-Augmented Generation (RAG) patterns
- Context engineering and grounding
- Agent tool design, permissions and safe execution
- Evaluation, testing and quality measurement
- AI observability, tracing and monitoring
- AI security, governance and responsible use
- AI consumption, quotas, budgets and cost attribution
- Prototype-to-production architecture and lifecycle
- Human oversight and enterprise adoption patterns

## 6. Performance Engineering

- Query lifecycle and execution fundamentals
- Query Profile and query history analysis
- Micro-partition pruning and scan reduction
- Warehouse sizing, scaling and concurrency
- SQL tuning and query design
- Data layout, clustering and reclustering
- Search Optimization Service
- Materialized views and performance use cases
- Caching: what helps, limitations and measurement
- Workload isolation and resource contention
- Performance troubleshooting playbooks
- Performance, latency and cost trade-offs

## 7. Cost & Consumption Management

- Snowflake credit and consumption model
- Compute, storage and cloud services costs
- Warehouse sizing and auto-suspend/auto-resume
- Serverless services and consumption considerations
- Resource monitors, budgets and alerts
- Cost visibility, tagging and workload attribution
- Usage dashboards and consumption analysis
- Cost optimisation patterns and anti-patterns
- AI/Cortex consumption management
- Cost per workload, product and business outcome
- FinOps roles, governance and operating cadence

## 8. Development & Deployment

- Development workflow and environment strategy
- Git fundamentals and repository structure
- SQL and configuration version control
- Snowflake CLI and developer tooling
- CI/CD principles and pipeline design
- Infrastructure as Code and Terraform
- Database change management and migrations
- DEV → TEST → PROD promotion patterns
- Automated testing, data tests and regression checks
- Release approvals, governance and separation of duties
- Deployment, rollback and recovery patterns
- Secrets and environment-specific configuration

## 9. Data Operations & Reliability

- Monitoring and observability foundations
- Query, warehouse and pipeline monitoring
- Data freshness, completeness and quality signals
- Operational dashboards and alert design
- Incident response and troubleshooting runbooks
- SLAs, SLOs and service ownership
- Failure handling, retries and recovery
- Disaster recovery and business continuity
- Replication, failover and recovery objectives
- Operational readiness and platform maturity

## 10. Integration & Ecosystem

- AWS, Azure and Google Cloud integration
- Cloud storage and external stages
- APIs, connectors and application integration
- Snowpark Python, Java and other supported runtimes
- BI, reporting and semantic layer integration
- Informatica, DataStage, dbt and ETL ecosystem
- Kafka and event-platform integration
- Data sharing and Marketplace
- Iceberg and open table formats
- External data platforms and interoperability patterns

## 11. Advanced Snowflake

- Native application development
- Snowpark Container Services
- Unistore and hybrid workloads
- Apache Iceberg tables and interoperability
- Openflow and ingestion ecosystem
- Data clean rooms
- Advanced data sharing patterns
- Advanced ML and AI workloads
- Emerging capabilities and feature adoption assessment

## 12. Decision Guides

Each guide should compare alternatives, constraints, trade-offs, risks and a recommendation with assumptions.

- Single account vs multiple accounts
- Separate accounts vs separate databases/schemas for environments
- Database vs schema as an access boundary
- Functional roles vs access roles and role hierarchy choices
- Streams & Tasks vs Dynamic Tables
- COPY INTO vs Snowpipe vs Snowpipe Streaming
- Batch vs streaming vs event-driven ingestion
- Standard warehouse vs serverless compute
- Clustering vs Search Optimization vs other tuning options
- Materialized views vs Dynamic Tables vs scheduled transformations
- Cortex Search vs Cortex Analyst vs Cortex Agents
- Cortex Agent vs custom orchestration
- Native Snowflake AI vs external AI platform
- dbt vs native SQL transformation
- Terraform vs SQL-driven provisioning
- Private connectivity options and architecture trade-offs
- Snowflake-managed vs customer-managed key strategy
- Data sharing vs copying data to consumers
- Cost controls: budgets, monitors, quotas and workload policies
- Performance vs cost vs concurrency choices

## 13. Implementation Playbooks

- Greenfield Snowflake account setup
- Enterprise RBAC implementation blueprint
- Secure environment and deployment setup
- RAW → integration → curated data product implementation
- Batch ingestion and incremental pipeline implementation
- Kafka-to-Snowflake ingestion pattern
- dbt and Snowflake CI/CD starter implementation
- Terraform-based platform provisioning
- Cortex Search implementation
- Cortex Analyst semantic model implementation
- Cortex Agent development and tool integration
- AI evaluation and governance implementation
- Monitoring, observability and cost management setup
- Production readiness, release and rollback checklist

## 14. Documentation & Release Radar

- Official documentation directory by topic
- Feature overview and source links
- Release-note summaries and impact analysis
- Preview vs GA vs deprecated feature status
- What changed, why it matters and who should care
- Architecture implications and adoption considerations
- SSVI editorial backlog and duplicate-topic checks
- Source verification and last-reviewed date

## Standard drill-down model

Every subject should be navigable through these levels where appropriate:

1. **Understand** — plain-language overview, purpose, terminology and how it works
2. **Explore** — subtopics, feature details, examples and dependencies
3. **Decide** — options, comparison, trade-offs, constraints and recommendation
4. **Design** — architecture patterns, workflows, diagrams and enterprise implications
5. **Implement** — practical steps, SQL/configuration, prerequisites and examples
6. **Validate** — tests, security checks, performance checks and expected outcomes
7. **Operate** — monitoring, troubleshooting, cost, recovery and lifecycle
8. **Reference** — official Snowflake sources, related SSVI pages and review date

## Standard page template

- Plain-language summary
- Why it matters / when to use it
- How Snowflake works (with official source links for factual claims)
- Concepts and terminology
- Architecture or workflow diagram
- Options and patterns
- Decision criteria and trade-offs
- Recommended approach with stated assumptions
- Implementation walkthrough and examples
- Security and governance considerations
- Performance and cost implications
- Testing and operational considerations
- Common mistakes and anti-patterns
- FAQ
- Related topics and next drill-down
- Official documentation and release-note references
- Last verified date and feature availability status

## Content integrity standard

- Do not present paraphrased explanations as official Snowflake wording.
- Link and cite official documentation for product facts, syntax, limits and feature behaviour.
- Label SSVI analysis, recommendations and architecture opinions as SSVI guidance.
- Clearly indicate when examples are illustrative or synthetic.
- Verify current availability and release status before publication.
- Keep content original, practical and decision-oriented rather than reproducing documentation.
