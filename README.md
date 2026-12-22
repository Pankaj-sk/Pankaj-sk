# Pankaj Suresh Kumar

**AI Architect | Principal AI Product Manager**
Agentic AI in production: evaluation harnesses, MCP and agent governance, knowledge-graph context engines, and AI-driven delivery with AWS AI-DLC.

A machine-readable version of this page is in [`profile.json`](profile.json).

## About

I own EchoStar's agentic HR assistant, in production and in use across the whole organization. I also build the systems around it: an evaluation harness, a knowledge-graph context engine, MCP-based governed integrations, and the AI-native operating model my team works from. I introduced AWS AI-DLC and brought the team onto it. The through-line is a product owner who works at the code level with AI, ships to production, and raises how the team delivers.

## Highlights

- **Org-wide agentic HR assistant at EchoStar:** 7,000+ employees, 50,000+ conversations, 80%+ case deflection, 4.2/5 satisfaction across 4,500+ ratings. I own the roadmap, requirements, UAT and defect resolution, and the integrations into ITSM, HRIS and payroll and workforce systems.
- **Agentic evaluation harness:** one product-agnostic engine with pluggable execution adapters and an LLM-as-judge, with CI pass/fail gates on every release.
- **Governed agent access to a system of record:** an MCP proof of concept with on-behalf-of OAuth, where a governed write is caught by the system's approval route and a service-account write is denied.
- **AWS AI-DLC adoption:** moved the team from ad-hoc AI use to a governed, human-gated delivery lifecycle, with a mission-control dashboard across products.

## Experience highlights

### Org-wide agentic HR assistant (in production)

The assistant serves 7,000+ employees. It has handled 50,000+ conversations and 130,000+ interactions and opened 8,000+ cases. It deflects 80%+ of cases and holds a 4.2 out of 5 satisfaction score across 4,500+ ratings. I own the roadmap, requirements, user-feedback management, UAT and defect resolution, and the integrations behind them. I also shipped a conversational analytics layer that lets the organization query the assistant's own usage in plain language: case deflection, the top drivers of negative ratings, the most common cases.

**Production-readiness.** I take AI from proof of concept to production-grade: hardening for scale and reliability, CI and containerization, identity, authorization and audit governance, and releases gated on evaluation. The work reaches a live, org-wide deployment rather than stopping at a demo.

### Agentic evaluation harness

I consolidated several separate test and evaluation efforts into one product: a product-agnostic engine with pluggable execution adapters and an LLM-as-judge, with the HR assistant as the first target. The pipeline runs from a case registry through a runner to an execution adapter (browser via Playwright, MCP or API, AWS Bedrock AgentCore with ITSM read-back, or an offline mock), then to the judge, a versioned result schema, and reporters for GitLab Pages, Sheets, Jira and Grafana.

I defined the metric contract (groundedness, tool-selection accuracy, routing, citation grounding, safety refusal, task success) with deterministic checks plus a calibrated judge, and wired CI pass/fail gates. I also ran live RBAC and on-behalf-of authorization campaigns across multiple user roles, adjudicated them against approved workflow documents, logged defects, and verified writes end to end. The campaigns left a documented evidence trail of screenshots and transcripts.

### Context engine for integration architecture

A context engine that reads and visualizes the HR integration architecture across four states: past (as-is), proposed (in requirements), current (system ground truth) and simulated (what-if). It keeps a portable JSON model as the source of truth, with an optional Neo4j projection behind one interface, and answers questions conversationally through a coding agent.

I designed merge-not-overwrite ingestion from authoritative feeds (diagram exports, HRIS integration metadata via RaaS, peer systems) with identity resolution and cleanup. I added blast-radius and PageRank-influence analysis plus what-if simulation that never mutates the canonical model. The Neo4j backend was produced through an AI-DLC workflow that generated the system, security and infrastructure artifacts for internal review.

### AI-native product operating model

I designed and version-controlled the operating model that makes product management AI-driven: always-on product context, one-click hooks for roadmap generation, defect and feedback triage, dependency mapping and testing, plus feature specs and MCP tool wiring. Any AI agent that opens the workspace inherits the full product context and runs the team's standard PM workflows. I also brought order to a sprawling multi-repo portfolio, mapping it across Jira, GitLab and local workspaces and consolidating it into version-controlled products.

### AWS AI-DLC adoption

I introduced AWS AI-DLC as the team's AI-driven engineering workflow and drove its adoption. Work now moves from intent to shipped code through structured, human-gated stages run by specialized agent personas, with sensors and an audit trail, in place of ad-hoc AI usage. I built the onboarding path and operating model, stood up a program-level mission-control dashboard that consolidates runs across products on GitLab Pages, and proved the workflow on real builds: a graph-database backend across all 14 stages, and an MCP proof of concept.

### Governed agentic access to an HR system of record (proof of concept)

I led a build-versus-buy evaluation for agentic access to an HR system. The proof of concept is a self-hosted MCP server that exposes the system to AI agents through on-behalf-of OAuth, governed by an MCP gateway. It proved a live read and a governed on-behalf-of write that the system's approval route caught, and confirmed that a service-account write is correctly denied. The question it answers is whether standard APIs plus MCP meet the need without a vendor-native agent license.

## Skills and tech

**Practice:** agentic-AI system design, LLM-as-judge evaluation, MCP and agent governance, OAuth and on-behalf-of identity, knowledge-graph and data modeling, AI-native product operating models, AI-driven delivery (AWS AI-DLC).

**Tools:** Python, pytest, Playwright, MCP, AWS Bedrock AgentCore, Neo4j, NetworkX, Mermaid, Podman, GitLab CI, GitLab REST API, PowerShell, Grafana, Okta OIDC, TrueFoundry, ServiceNow HRSD, Workday (REST / RaaS), Google Workspace (Sheets/Drive), Jira, Confluence, Kiro.

## Open projects

- [OverlayHub](https://github.com/Pankaj-sk/OverlayHub): browser extension that adds one-click overlay tools to GitHub repo pages.
- [my-ai-dlc-supply-chain](https://github.com/Pankaj-sk/my-ai-dlc-supply-chain): how I run AWS AI-DLC inside Kiro as a product-independent software factory.
