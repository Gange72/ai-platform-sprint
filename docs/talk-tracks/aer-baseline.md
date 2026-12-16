# AER baseline answers (locked 16 Dec 2026)

Pattern: design, assumption, question back. Short answer, then offer more. Never open with "it depends."
Positioning: EA strength is standards that scale. I design and review the Terraform; I'm not the fastest module author.

## Q1: Rolling out a template change (secret scanning example)
- Org push protection blocks secrets from day one, on every version.
- Version 1: scan is warn-only. Version 2: blocking.
- Version 1 gets a sunset date; track who's still on it; the prod check refuses it after.

## Q2: State, pipelines, who applies
- Each platform layer and app landing zone has its own code, pipeline and state. Limits blast radius.
- Only pipelines deploy, via RBAC and scoped identity. People: read, plus PIM for emergencies.
- Policy = what. RBAC = who. Management groups = where.
- Platform layers: management (logging, monitoring), connectivity (hub, firewall, private DNS), identity (if needed), security (Sentinel). Management groups and policy sit above them with their own state.
- Ask: "How are you set up today?"

## Q3: ADO vs GitHub
- Lean GitHub long term; it's Microsoft's direction.
- GitHub cloud has no Canadian residency; ADO does. Protected code stays in ADO, or self-hosted GitHub.
- Rules out of the YAML, into modules, scanner configs and Azure Policy. Single source of truth.
- Say residency, not sovereignty.
- Ask: "What's your split, and where does protected code sit?"

## Q4: AI landing zone for Protected A, B, C
- One landing zone per tier; a workload goes in its highest classification.
- Zones: Unclassified (Global models OK), Protected A, Protected B (tightest policy), Protected C (likely no public-cloud AI; ask).
- Policy: Canadian regional models only, private endpoints.
- Identity: each agent gets its own Entra agent identity, scoped to its tier. APIM gateway in front.
- Unlabelled data defaults to Protected B. Purview is a safety net.
- Ask: "How far along is classification? Where's Protected C?"

## Q5: A landing zone for private endpoints?
- No. Private endpoints are a pattern inside every landing zone: central Private DNS zones plus a DeployIfNotExists policy.

## Known gaps (16 Dec)
- Q4: Canada Central has no regional pay-as-you-go deployment for any model, and Canada East has no models. Protected B in Canada means provisioned throughput or self-hosting; embeddings have no in-Canada option. Fix in week 3.
- Q1 to Q3 are answers, not experience yet. Week 2 builds them.
