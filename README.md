# Awesome-Enterprise-Integration-Platform-Ipaas

## Top Enterprise Integration Platform (iPaaS) Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Cloud & Hybrid iPaaS Workflow Automation, Enterprise Service Buses (ESBs), Low-Code API & Webhook Orchestration, B2B/EDI Connectivity & Event-Driven Streaming*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Integration Platforms (iPaaS)**. These platforms, workflow orchestrators, and integration runtimes connect cloud SaaS apps, on-premises ERPs (SAP, Oracle, NetSuite, Salesforce), databases, and REST/GraphQL/SOAP/EDI APIs—automating cross-application business processes, payload transformations, API mediation, and real-time event routing.



**Examples** include Oracle Integration 3 (OIC), MuleSoft Anypoint Platform, Boomi Enterprise Platform, Workato, SnapLogic, Jitterbit, Tray.ai (Tray.io), Celigo, Informatica Cloud Data & Application Integration (IICS/IDMC), and TIBCO Cloud Integration (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-featured open-source iPaaS & low-code workflow automation engines (n8n, Activepieces, Kestra, Windmill, Automatisch, Node-RED), enterprise integration frameworks & ESBs (Apache Camel, WSO2 Micro Integrator, Apache NiFi), event-driven stream routers (Redpanda Connect, Apache Kafka), and durable workflow orchestrators (Temporal) — ideal for integration architects, enterprise developers, DevOps/platform teams, and automation engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Free Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Oracle Integration 3 (OIC)](https://oracle.com)** | Cloud-native enterprise iPaaS uniting pre-built ERP/HCM/CX adapters, visual process automation, B2B/EDI trading partner management, and low-code Visual Builder apps. | **$0.645/hour** per Message Pack (Standard Pay-As-You-Go); **$1.29/hour** (Enterprise); **$0.32/hour** (BYOL) | **30-day free trial** with **$300 in OCI credits** (Always Free OCI tier excludes active OIC instances) |
| **[MuleSoft Anypoint Platform (Salesforce)](https://mulesoft.com)** | Enterprise API-led connectivity and iPaaS solution bridging legacy mainframes, SAP, Salesforce, databases, and cloud microservices via reusable Anypoint Connectors and DataWeave transformations. | **$2,000/month** (billed annually at $24,000/year) | **30-day free trial** with full platform portfolio access (no credit card required) |
| **[Boomi Enterprise Platform](https://boomi.com)** | Cloud-native iPaaS suite combining low-code visual integration flows, Master Data Hub synchronization, API management, EDI/B2B connectors, and distributed hybrid runtime Atoms. | **$99/month** (Pay-As-You-Go) + $0.05 per Boomi Message | **30-day free trial** ($0) with core integration features, low-code tools, data mapping, and basic API management |
| **[Workato](https://workato.com)** | Enterprise Integration Platform-as-a-Service uniting 1,200+ pre-built SaaS, ERP, and database connectors with event-driven recipes, RBAC governance, and AI-assisted workflow building. | **$75–$100/month** (Pro self-service plan, credit-based) | **Free forever tier ($0)** with a one-time grant of **50,000 credits** to build and test recipes |
| **[SnapLogic](https://snaplogic.com)** | Generative integration and iPaaS platform featuring 700+ pre-built "Snaps" and SnapGPT AI pipelines for connecting enterprise applications, cloud data warehouses, and APIs. | **~$9,995/year** (entry-level estimate; custom enterprise contracts) | **Sales-assisted PoC / Snap Trial** only (no self-service free tier or public automated trial) |
| **[Jitterbit Harmony](https://jitterbit.com)** | Low-code enterprise iPaaS combining API integration, EDI, app builder capabilities, and pre-built templates for ERP, CRM, and e-commerce synchronization. | **~$15,000/year** (entry-level annual contract; ~$1,000+/month) | **14-day free trial** with access to Harmony cloud studio and core platform capabilities |
| **[Tray.ai (formerly Tray.io)](https://tray.ai)** | Composable AI and universal iPaaS automation platform empowering enterprise teams to build complex multi-step API integrations, AI agent workflows, and embedded customer integrations. | **$500/month** (Tray Pro, includes $100/month usage & 3 workspaces) | **Free forever tier ($0)** with **$100 starter credit**, 1 workspace, and no time limit |
| **[Celigo](https://celigo.com)** | iPaaS platform renowned for pre-built ERP, e-commerce, and CRM integration apps (NetSuite, Shopify, Salesforce, SAP) with visual flow builders and automated error management. | **~$600–$1,200/month** (Standard Edition; ~$6,500–$15,000+/year) | **30-day free trial** (unlimited access, no credit card); transitions to **Free Edition ($0)** limited to **2 endpoints & 1 active flow** |
| **[Informatica Cloud Application & Data Integration (IICS / IDMC)](https://informatica.com)** | Enterprise cloud iPaaS powered by CLAIRE AI uniting real-time API/process orchestration, high-scale ETL/ELT pipelines, API management, and Master Data Management. | **~$40,000–$50,000/year** (baseline IPU consumption commitment) | **30-day free trial** per module (requires work email); limited **Free Data Loader** available |
| **[TIBCO Cloud Integration (Flogo / BusinessWorks)](https://tibco.com)** | Enterprise hybrid integration platform supporting API-led microservices, event-driven messaging, legacy ESB mediation, and ultra-lightweight edge integration flows. | **$400/month** (Basic entry-level tier) | **30-day free trial** for cloud integration and API management evaluation |



## Open-Source GitHub Projects



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Flagship self-hostable workflow and iPaaS automation platform uniting 400+ pre-built SaaS/database integrations, webhook listeners, custom JavaScript/Python code nodes, and LangChain AI agents.



- **[Activepieces (`activepieces/activepieces`)](https://github.com)**  

  Modern, TypeScript-first open-source Workato and Tray alternative featuring an extensible npm-based "Pieces" connector ecosystem, human-in-the-loop approvals, and self-hosted Docker deployment.



- **[Apache Camel (`apache/camel`)](https://github.com)**  

  Industry-standard open-source enterprise integration framework implementing Enterprise Integration Patterns (EIP) across 300+ components (SAP, JMS, Kafka, JDBC, REST, AMQP, AS4, FTP) with Camel K and Kamelets.



- **[WSO2 Micro Integrator (`wso2/micro-integrator`)](https://github.com)**  

  Cloud-native, open-source Enterprise Service Bus (ESB) and integration runtime supporting visual VS Code sequence design, message mediation, B2B/EDI, and legacy SOAP/REST transformation.



- **[Apache NiFi (`apache/nifi`)](https://github.com)**  

  Comprehensive open-source visual dataflow automation platform built for enterprise routing, schema transformation, system mediation, and end-to-end provenance across HTTP, JDBC, Kafka, SFTP, and IoT.



- **[Kestra (`kestra-io/kestra`)](https://github.com)**  

  Declarative, event-driven open-source orchestration and iPaaS platform using YAML workflows and a rich web UI to coordinate APIs, microservices, SQL, Python, and data pipelines.



- **[Windmill (`windmill-labs/windmill`)](https://github.com)**  

  Ultra-fast open-source developer platform and integration engine written in Rust turning Python, TypeScript, Go, Bash, and SQL scripts into scheduled workflows, webhooks, and internal apps.



- **[Automatisch (`automatisch/automatisch`)](https://github.com)**  

  Open-source, self-hosted Zapier and Tray alternative built with Node.js enabling businesses to automate repetitive workflows between cloud apps while keeping full data sovereignty.



- **[Node-RED (`node-red/node-red`)](https://github.com)**  

  Ubiquitous open-source low-code visual event-wiring tool built on Node.js with thousands of community nodes for bridging REST webhooks, MQTT, databases, and enterprise APIs.



- **[Redpanda Connect (formerly Benthos)](https://github.com)**  

  High-performance, single-binary open-source stream processor and integration hub written in Go with stateless Bloblang payload mappings and native connectors for Kafka, S3, HTTP, gRPC, SQL, and NATS.



- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  

  Leading open-source ELT data integration platform offering 350+ containerized connectors, a low-code YAML/UI Connector Builder, and incremental CDC syncs into cloud data warehouses.



- **[Debezium (`debezium/debezium`)](https://github.com)**  

  Standard open-source distributed Change Data Capture (CDC) platform streaming row-level database changes from PostgreSQL, MySQL, Oracle, SQL Server, and MongoDB into event buses.



- **[Apache Kafka (`apache/kafka`) & Redpanda (`redpanda-data/redpanda`)](https://github.com)**  

  Foundational open-source distributed event streaming platforms acting as the central asynchronous messaging backbone for decoupled enterprise application integration.



- **[Temporal (`temporalio/temporal`)](https://github.com)**  

  Mission-critical open-source durable execution engine guaranteeing idempotent, fault-tolerant multi-system API sagas, retries, and long-running business integrations.



- **[Kong Gateway (`Kong/kong`) & Apache APISIX (`apache/apisix`)](https://github.com)**  

  High-performance open-source API gateways managing authentication, rate limiting, protocol transcoding (REST/gRPC/GraphQL), and traffic routing across enterprise iPaaS endpoints.



- **[GraphQL Mesh (The Guild `ardatan/graphql-mesh`)](https://github.com)**  

  Open-source federated API integration gateway unifying REST, OpenAPI, gRPC, SOAP, SQL databases, and Kafka streams behind a single type-safe GraphQL schema.



- **[Apache Hop (`apache/hop`) & KNIME (`knime/knime-core`)](https://github.com)**  

  Enterprise open-source visual ETL and data integration platforms offering drag-and-drop transformation designers as open alternatives to Informatica, Boomi, and SnapLogic.



- **[Trigger.dev (`triggerdotdev/trigger.dev`) & Inngest (`inngest/inngest`)](https://github.com)**  

  Modern open-source event-driven durable workflow engines for building reliable webhook handlers, multi-step API syncs, and background queues in TypeScript and Python.



- **[bots (`bots-edi/bots`) & Smooks (`smooks/smooks`)](https://github.com)**  

  Open-source EDI (EDIFACT, X12, Tradacoms) and structured message transformation engines for automating B2B supply-chain, retail, and logistics trading partner integrations.



- **[Directus (`directus/directus`)](https://github.com)**  

  Open-source composable data platform featuring an event-driven Flows automation engine, incoming/outgoing webhooks, and instant REST/GraphQL APIs over SQL databases.



### Additional Strong Open-Source Options
