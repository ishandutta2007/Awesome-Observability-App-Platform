# Awesome-Observability-App-Platform

# Top Observability App Platform Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Extensible App Frameworks, Internal Tool Builders & Self-Hosted Developer Portals*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Observability App Platforms**. These tools let engineers build custom applications, internal tools, and dashboards that run *inside* or *alongside* an observability platform—inheriting its data access, authentication, and context—rather than stitching together a separate portal, a BI tool, and a query editor.

**Examples** include Dynatrace AppEngine, Datadog Apps, Grafana Cloud (Assistant/gcx), New Relic One, ServiceNow App Engine, Retool, Backstage, Port, Cortex, OpsLevel, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the portal and app-builder layers**, though the observability-native app frameworks are commercial differentiators. **Backstage** is the established open-source developer portal framework with a software catalog and plugin ecosystem . **Traceway** is the only open-source project surfaced that combines an **Observability platform with app-like capabilities**—dashboards with PromQL, session replay, AI tracing, on-call paging, and MCP for agent debugging—all under MIT license . **Langfuse** provides an open-source LLM engineering platform with tracing, evals, and prompt management that can be self-hosted . The gap versus SaaS is **observability-native app frameworks**—Dynatrace AppEngine is described as "the strongest extensibility story in the category" , and Datadog Apps lets you build internal tools with any AI coding agent embedded directly in Datadog .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace AppEngine](https://www.dynatrace.com/platform/appengine/)**  
  **The strongest extensibility story in the observability category**—launched 2023, it lets teams build custom apps that run natively inside Dynatrace . **AppEngine Functions** are TypeScript backends invoked from apps, Notebooks, Dashboards, Workflows, or APIs; **one invocation = each minute (or part) of execution time**, with 120-second timeout . **Pricing**: **$0.001 per invocation** and **$0.10 per AI unit** for Agentic AppEngine . Apps inherit Dynatrace data access (DQL), authentication, and context—no separate data pipeline needed. **Best for**: Dynatrace customers wanting to build operational apps that query Grail directly and surface insights inside the platform.

- **[Datadog Apps](https://docs.datadoghq.com/apps/)**  
  **Build internal tools with any AI coding agent, embedded in Datadog** . **Code-first**: React and TypeScript with your preferred agent—Claude Code, Cursor, Codex CLI, or Bits Code—in your own editor. **Native data access**: query metrics, logs, traces, reference tables, and app datastores directly. **Inherited access controls**: apps use existing Datadog roles, permissions, and audit trail. **Embed anywhere**: dashboards, notebooks, Developer Homepage, Service Catalog, LLM Observability, Self-Service Actions. **Backend logic**: JavaScript connecting to ServiceNow, PagerDuty, GitLab, or AWS through existing Action Platform connections. **Pricing**: **$20 per monthly active user** (annual billing; $24 month-to-month, $29 on-demand)—**static apps are never metered**; active user = anyone who executes a function in an app . **App Builder**: low-code drag-and-drop starting at **$35 per published app/month** with 1,750+ out-of-the-box actions . **Best for**: Datadog customers wanting custom internal tools that inherit Datadog's data and permissions.

- **[Grafana Cloud (Assistant & gcx)](https://grafana.com/)**  
  **Grafana Cloud** is the managed LGTM stack—Grafana, Loki, Tempo, Mimir, Pyroscope—with **most cost-predictable scaling** and strong OpenTelemetry support . **Grafana Assistant**: AI teammate for building dashboards, running investigations, and automating routine work from Grafana, Slack, terminal, or mobile—**$20 per active AI user** (includes 40M tokens) or **$2 per 1M additional tokens** . **gcx CLI**: public preview bringing Grafana Cloud primitives to the terminal and agentic coding environments—instrumentation, alerting/SLOs/synthetics, and Dashboard-as-Code . **Best for**: teams standardized on Prometheus/OpenTelemetry wanting AI-assisted observability and agent-accessible primitives.

- **[New Relic One](https://newrelic.com/)**  
  **Usage-based pricing**—100GB/month free ingest and one full-access user free forever; pay-as-you-go beyond . **Per-user plus per-GB model scales cheaper than Datadog at mid-market** . **NRQL** queries across all data types; **Applied Intelligence** detects and diagnoses issues. **Best for**: teams wanting one price for all data with a generous free tier.

- **[ServiceNow App Engine](https://www.servicenow.com/)**  
  **Custom application platform** on ServiceNow—charged through an **App Engine (Platform Runtime) license** plus **custom table entitlements** (tables count against quota unless exempt or bundled) . **ISG 2026**: ServiceNow rated **Exemplary** overall (B, 67.6%), with **A- Customer Experience Leader** (49.7% Product Experience) . **Best for**: organizations already on ServiceNow wanting custom workflow apps with enterprise governance.

- **[Retool](https://retool.com/)**  
  **Internal tool builder**—low-code drag-and-drop with JavaScript logic. **ISG 2026**: rated **Assurance** (B-, 62.0% overall; B- Product Experience 45.2%; B+ Customer Experience) . **Best for**: teams wanting fast internal tool development without a full observability platform.

- **[Port](https://www.port.io/)**  
  **Internal developer portal**—software catalog, scorecards, self-service workflows, AI agents. **Closest modern commercial alternative to Backstage**—faster time to value, polished UX, less DIY . **Best for**: platform teams wanting a productized portal with catalog + self-service + scorecards.

- **[Cortex](https://www.cortex.io/)**  
  **Developer portal plus service catalog and ownership management**—emphasizes service maturity, scorecards, and operational standards . **Best for**: platform teams wanting governance and service visibility with strong ownership features.

- **[OpsLevel](https://www.opslevel.com/)**  
  **Service catalog, ownership, scorecards, and compliance-like checks**—easy service inventory and scorecards . **Best for**: teams focused on service health, standards, and discoverability.

## Open-Source GitHub Projects

- **[Backstage](https://github.com/backstage/backstage)**  
  **Open-source developer portal framework** (Apache 2.0) with a **Software Catalog** modeling entities, kinds, relations, specs, types, and annotations . **Plugin architecture**: extensive auth and catalog backend modules; Plugin Marketplace for discovery. **Human-governed metadata**: catalog-info YAML files managed by teams—GitOps approach recommended. **Best for**: platform teams wanting a modular, extensible developer portal with a large open-source plugin ecosystem—accepting more DIY than Port or Cortex.

- **[Traceway](https://github.com/tracewayapp/traceway)**  
  **Open-source observability platform** (MIT—no enterprise edition, no feature held back) combining **logs, traces, metrics, RUM with session replay, exceptions, AI tracing, and on-call paging** in one place . **OpenTelemetry end to end**: point any OTel SDK at it—no Collector, no glue code, no per-language vendor SDK. **App-like capabilities**: dashboards with PromQL and Grafana import, embeddable widgets, AI conversations chat replay with tool calls, AI anomaly alerts for runaway cost or flagged content, background jobs traced, uptime monitors, incidents & post-mortems, on-call schedules with escalations and SMS . **Agent skills, CLI, MCP**: your agent debugs production. **Self-hosting**: one container (SQLite + DuckDB), or ClickHouse + PostgreSQL at scale . **Best for**: teams wanting an open-source observability platform with app-like investigation capabilities and no feature gating—MIT licensed.

- **[Langfuse](https://github.com/langfuse/langfuse)**  
  **Open-source LLM engineering platform** (MIT)—tracing, prompt management, evaluations, and analytics dashboards, with an optional AI Gateway . **OpenTelemetry native**: standard trace format, works with existing OTel instrumentation. **ClickHouse backend**: query millions of traces in milliseconds. **Self-hostable at the same scale as Langfuse Cloud**—Docker Compose, Kubernetes (Helm), or Terraform templates for AWS, GCP, and Azure . **Enterprise self-hosted plan**: project-level RBAC, audit logs, data retention policies, management APIs, dedicated support with SLAs . **Cloud**: SOC 2 Type II, ISO 27001, GDPR, HIPAA-ready region . **Best for**: teams building LLM applications wanting open-source tracing, evals, and prompt management with full self-hosting.

### Additional Strong Open-Source Options

- **Backstage Dynatrace Plugin** — integrates Dynatrace observability and security data into Backstage software components with smart deep links. **Best for**: Backstage users wanting live Dynatrace data in their catalog.
- **OpenChoreo** — CNCF Sandbox Internal Developer Platform with observability as a core pillar—OpenTelemetry Collector, pluggable storage backends, and MCP servers for AI agents. **Best for**: teams wanting an open-source IDP with observability built in.

**Frameworks for building custom systems**: For **observability-native apps that query platform data directly**, **Dynatrace AppEngine** (TypeScript functions, DQL access) and **Datadog Apps** (React/TypeScript, native data access, inherited permissions) are the commercial benchmarks . For **an open-source observability platform with app-like investigation capabilities**, **Traceway** combines logs, traces, metrics, RUM, AI tracing, and on-call paging under MIT—with MCP for agent debugging . For **an open-source developer portal framework**, **Backstage** provides the catalog and plugin ecosystem—accepting more DIY than Port or Cortex . For **LLM application observability**, **Langfuse** offers MIT-licensed tracing, evals, and prompt management with self-hosting at cloud scale . **No open-source project matches Dynatrace AppEngine's integration with Grail and DQL** or **Datadog Apps' inherited permissions and native data access across 28+ SKUs** .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Observability-native app platforms vs. developer portals are distinct**: Dynatrace AppEngine and Datadog Apps are **observability-native app frameworks**—they let you build apps that query platform telemetry and inherit platform auth . Backstage, Port, Cortex, and OpsLevel are **developer portals**—they organize services, ownership, and workflows but do not provide telemetry query engines . Retool and ServiceNow App Engine are **general-purpose app builders**—they can build operational tools but do not inherit observability context . These solve different problems and are often combined.
- **Dynatrace AppEngine is rated the strongest extensibility story in observability**: The 2026 Zendikt ranking explicitly calls AppEngine's app-building model "the strongest extensibility story in the category" . It runs TypeScript functions with DQL access to Grail—**$0.001 per invocation** and **$0.10 per AI unit** .
- **Datadog Apps meters active users, not static apps**: **Static apps are never metered**—only users who execute a function in an app count . Active user = anyone who executes a function, whether builder or user. Monthly rates: **$20 annual, $24 month-to-month, $29 on-demand** .
- **Traceway is MIT with no feature gating**: No enterprise edition, no feature held back—**all of it is MIT** . Self-hosting is one container with SQLite + DuckDB, or ClickHouse + PostgreSQL at scale. This is unusually permissive compared to open-core observability platforms.
- **Port and Cortex are commercial products, not open source**: They are positioned as faster-to-value commercial alternatives to Backstage—polished UX, less DIY—but they are not open-source projects . Backstage is the open-source framework; Port and Cortex are commercial IDPs.

---

**Made for platform engineers, developers, and architects evaluating observability app frameworks and internal developer portal infrastructure.**  
Let's make app platform choices more open, framework-aware, and honestly scoped.
