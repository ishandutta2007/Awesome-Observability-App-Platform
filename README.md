![Awesome Observability App Platform](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discordggg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Observability-App-Platform/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Observability-App-Platform?style=flat-square" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-Observability-App-Platform

## 🌐 Top Observability App Platform Ecosystem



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



## 📊 Sector Overview & Market Dynamics

The global observability and internal developer platform (IDP) market is estimated at **$25B–$35B+**, growing rapidly as enterprises consolidate telemetry, AI-assisted operations, and custom internal tooling. The sector is **moderately fragmented**: hyperscalers and incumbents (ServiceNow, Datadog, Dynatrace, Grafana, New Relic) dominate full-stack telemetry, while specialized developer portals (Port, Cortex, OpsLevel) and app builders (Retool, Appsmith, ToolJet) carve out strong niches—leaving no single winner-take-all player.

## ☁️ SaaS/Hosted Platforms

| Platform | Company Size (Revenue / Valuation) | Pricing | Free Tier Limit | Description |
| :--- | :--- | :--- | :--- | :--- |
| **[ServiceNow App Engine](https://www.servicenow.com/)** | ~$15.4B TTM revenue ($13.28B FY25) | Fulfiller-based enterprise licensing (custom quotes; Requesters free) | No free-forever plan; 30-day trial via ServiceNow Store / PoC instance | Custom application platform on ServiceNow—charged through an App Engine (Platform Runtime) license plus custom table entitlements. ISG 2026: Exemplary overall (B, 67.6%). **Best for**: organizations already on ServiceNow wanting custom workflow apps with enterprise governance. |
| **[Datadog Apps](https://docs.datadoghq.com/apps/)** | ~$60B+ market cap ($4.27B TTM revenue) | $20/active user/mo (annual), $24/mo (monthly), $29/mo (on-demand); static apps free; App Builder from $35/published app/mo | Free forever: up to 5 hosts, 1-day metric retention, 5 containers & 100 custom metrics/host (plus 14-day full platform trial) | Build internal tools with any AI coding agent, embedded in Datadog (React/TypeScript). Native data access to metrics, logs, traces, and inherited access controls. **Best for**: Datadog customers wanting custom internal tools that inherit Datadog's data and permissions. |
| **[Dynatrace AppEngine](https://www.dynatrace.com/platform/appengine/)** | ~$13.5B market cap ($2.02B FY26 revenue) | $0.001/AppEngine Function invocation + $0.10/AI unit (requires Dynatrace Platform Subscription) | No free-forever plan; 14–30 day free trial (typically capped at ~200,000 DDUs) | The strongest extensibility story in observability—build custom apps with TypeScript backends (120s timeout) that query Grail directly via DQL and inherit auth. **Best for**: Dynatrace customers wanting operational apps that query Grail directly. |
| **[Grafana Cloud (Assistant & gcx)](https://grafana.com/)** | $9B valuation ($600M+ ARR) | Pro starts at $19/mo base + usage ($6.50/1k series, $0.05/GB logs/traces, $8/extra user); Assistant $20/active AI user/mo | Free forever: 10,000 active series, 50 GB each logs/traces/profiles, 3 active users, 14-day retention | Managed LGTM stack (Grafana, Loki, Tempo, Mimir, Pyroscope) with Grafana Assistant (AI teammate) and `gcx` CLI for terminal/agentic workflows. **Best for**: teams standardized on Prometheus/OpenTelemetry wanting AI-assisted observability. |
| **[New Relic One](https://newrelic.com/)** | $6.5B acquisition valuation (~$1B annual revenue) | Standard: $10 first user, $99/additional user/mo (up to 5) + $0.40/GB beyond 100 GB; Pro: $349/user/mo (annual) | Free forever: 100 GB/mo data ingest, 1 full-platform user, unlimited basic users, 8-day retention, 500 synthetic checks/mo | Full-stack observability with NRQL queries across all data types and Applied Intelligence for issue diagnosis. **Best for**: teams wanting one price for all data with a generous free tier. |
| **[Retool](https://retool.com/)** | $3.2B valuation (~$120M ARR) | Team starts at $10–$12/builder/mo + $5/end user/mo (annual); Business $50–$65/builder/mo | Free forever: up to 5 users, unlimited web/mobile apps, 500 workflow runs/mo, 5 GB storage, ~250 AI credits | Low-code drag-and-drop internal tool builder with JavaScript logic. ISG 2026: Assurance (B-, 62.0% overall). **Best for**: teams wanting fast internal tool development without a full observability platform. |
| **[Port](https://www.port.io/)** | $800M valuation ($160M total funding) | Per-seat SaaS (Basic, Standard, Enterprise; custom quotes) | Free forever: up to 5 seats with capped catalog entities and core blueprints | Internal developer portal with software catalog, scorecards, self-service workflows, and AI agents. Closest modern commercial alternative to Backstage. **Best for**: platform teams wanting a productized portal with catalog + self-service + scorecards. |
| **[Cortex](https://www.cortex.io/)** | $470M valuation ($113M total funding; ~$90.5k median ACV) | Custom per-seat enterprise quotes (median ACV ~$90,500/yr) | No free-forever plan; sales-led free trial / PoC upon request | Developer portal plus service catalog and ownership management emphasizing service maturity, scorecards, and operational standards. **Best for**: platform teams wanting governance and service visibility with strong ownership features. |
| **[OpsLevel](https://www.opslevel.com/)** | Private ($22.2M total funding; ~$28.8k median ACV) | Custom per-developer quotes (~$35–$39/developer/mo; median ACV ~$28,800/yr) | No free-forever plan; sales-led guided demo / custom PoC window | Service catalog, ownership, scorecards, and compliance-like checks for easy service inventory. **Best for**: teams focused on service health, standards, and discoverability. |



## 🔓 Open-Source GitHub Projects

- **[Grafana](https://github.com/grafana/grafana)** <a href="https://github.com/grafana/grafana/stargazers"><img src="https://img.shields.io/github/stars/grafana/grafana?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Open-source observability & data visualization platform** (AGPLv3) with an extensible **plugin and app framework** for building custom dashboards, data sources, and embedded operational apps. **Best for**: teams wanting a battle-tested visualization and app ecosystem across Prometheus, Loki, Tempo, and 100+ data sources.

- **[ToolJet](https://github.com/ToolJet/ToolJet)** <a href="https://github.com/ToolJet/ToolJet/stargazers"><img src="https://img.shields.io/github/stars/ToolJet/ToolJet?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Open-source low-code internal tool builder** (AGPLv3) with drag-and-drop UI, JavaScript/Python workflows, and 50+ native database/API connectors. **Best for**: engineering teams building custom internal operational dashboards and admin panels self-hosted.

- **[Appsmith](https://github.com/appsmithorg/appsmith)** <a href="https://github.com/appsmithorg/appsmith/stargazers"><img src="https://img.shields.io/github/stars/appsmithorg/appsmith?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Open-source internal application platform** (Apache 2.0) for building admin panels, CRUD apps, and operational workflows with Git sync and RBAC. **Best for**: teams wanting an Apache-2.0 self-hosted alternative to Retool.

- **[Langfuse](https://github.com/langfuse/langfuse)** <a href="https://github.com/langfuse/langfuse/stargazers"><img src="https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Open-source LLM engineering platform** (MIT)—tracing, prompt management, evaluations, and analytics dashboards, with an optional AI Gateway. **OpenTelemetry native** with a **ClickHouse backend** for querying millions of traces in milliseconds. **Best for**: teams building LLM applications wanting open-source tracing, evals, and prompt management with full self-hosting.

- **[Backstage](https://github.com/backstage/backstage)** <a href="https://github.com/backstage/backstage/stargazers"><img src="https://img.shields.io/github/stars/backstage/backstage?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Open-source developer portal framework** (Apache 2.0) with a **Software Catalog** modeling entities, kinds, relations, specs, types, and annotations. **Plugin architecture**: extensive auth and catalog backend modules; Plugin Marketplace for discovery. **Best for**: platform teams wanting a modular, extensible developer portal with a large open-source plugin ecosystem—accepting more DIY than Port or Cortex.

- **[SigNoz](https://github.com/SigNoz/signoz)** <a href="https://github.com/SigNoz/signoz/stargazers"><img src="https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Open-source OpenTelemetry-native APM & observability platform** (MIT/Enterprise) powered by ClickHouse, unifying logs, traces, metrics, and exceptions in a single UI. **Best for**: teams seeking an open-source Datadog/New Relic alternative built natively on OpenTelemetry.

- **[OpenObserve](https://github.com/openobserve/openobserve)** <a href="https://github.com/openobserve/openobserve/stargazers"><img src="https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Cloud-native, Rust-based observability platform** (Apache 2.0) for logs, metrics, traces, RUM, and dashboards with low storage footprint and SQL/PromQL support. **Best for**: teams wanting high-efficiency, low-cost self-hosted observability.

- **[Traceway](https://github.com/tracewayapp/traceway)** <a href="https://github.com/tracewayapp/traceway/stargazers"><img src="https://img.shields.io/github/stars/tracewayapp/traceway?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Open-source observability platform** (MIT—no enterprise edition, no feature held back) combining **logs, traces, metrics, RUM with session replay, exceptions, AI tracing, and on-call paging** in one place. **Agent skills, CLI, MCP**: your agent debugs production. **Best for**: teams wanting an open-source observability platform with app-like investigation capabilities and no feature gating.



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



## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Observability-App-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Observability-App-Platform&type=date&legend=top-left)

## ☕ Support

Thank you for exploring **Awesome-Observability-App-Platform**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new platforms or updates
- 📢 **Sharing** it with your engineering & platform teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

**Made for platform engineers, developers, and architects evaluating observability app frameworks and internal developer portal infrastructure.**  

Let's make app platform choices more open, framework-aware, and honestly scoped.
