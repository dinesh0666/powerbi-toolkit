---
name: powerbi-toolkit
description: >
  Use this skill for ANY task involving Power BI, Microsoft Fabric, or Azure Synapse Analytics.
  Trigger whenever the user mentions: Power BI, DAX, M query, Power Query, datasets, data modeling,
  star schema, fact tables, dimension tables, relationships, DMV queries, XMLA endpoint, Power BI REST API,
  workspaces, reports, semantic models, tabular models, Microsoft Fabric, Lakehouse, Synapse, DirectQuery,
  Import mode, or anything related to BI data architecture. Also trigger for: "help me build a report",
  "connect to Power BI", "extract metadata", "optimize my DAX", "model my data", "publish dataset",
  "refresh dataset via API", or any query about business intelligence pipelines. When in doubt, use this skill.
---

# Power BI Skill

Comprehensive skill for Power BI data modeling, DAX authoring, DMV metadata extraction, REST API automation, and Microsoft Fabric / Azure Synapse integration.

---

## Domains Covered

| Domain | Reference File | When to Read |
|--------|---------------|--------------|
| Data Modeling | `references/data-modeling.md` | Star schema, relationships, table design, best practices |
| DAX | `references/dax.md` | Measure authoring, calculated columns, query optimization, time intelligence |
| DMV Queries | `references/dmv.md` | Metadata extraction, model inspection, dependency analysis |
| REST API | `references/rest-api.md` | Datasets, reports, workspaces, refresh automation, Python integration |
| Fabric & Synapse | `references/fabric-synapse.md` | Microsoft Fabric Lakehouse, Synapse pipelines, DirectLake, XMLA |

**Always read the relevant reference file(s) before producing output.**  
Multiple reference files may apply — read all that are needed.

---

## General Workflow

### Step 1 — Identify the Domain(s)
Map the user's request to one or more domains above. Look for keywords:
- "model", "schema", "relationship", "fact", "dimension" → data-modeling.md
- "DAX", "measure", "CALCULATE", "FILTER", "time intelligence" → dax.md
- "DMV", "metadata", "$SYSTEM", "DISCOVER_", "dependency" → dmv.md
- "REST", "API", "refresh", "publish", "workspace", "Python" → rest-api.md
- "Fabric", "Lakehouse", "Synapse", "DirectLake", "XMLA", "OneLake" → fabric-synapse.md

### Step 2 — Read Reference File(s)
Use the `view` tool to read all relevant reference files before writing any code or documentation.

### Step 3 — Produce Output
Output should always be a **mix** unless the user specifies otherwise:
- **Code** (Python / DAX / M / REST calls) — always runnable, never pseudocode
- **Explanation** — concise rationale for design decisions
- **Docs** — table/schema definitions, relationship diagrams in Mermaid, or architecture notes where relevant

### Step 4 — Offer Next Steps
After delivering output, suggest 1–2 natural follow-up actions (e.g., "Want me to generate the DMV queries to validate these relationships?" or "Should I add time intelligence measures for this model?")

---

## Output Standards

### Python Code
- Use `requests` for REST API calls; use `msal` for Azure AD auth
- Use `pandas` for data manipulation
- Always include auth scaffolding even if the user doesn't ask — never leave auth as a TODO
- Include error handling for 4xx/5xx responses

### DAX
- Format measures with proper indentation (each clause on its own line)
- Always include a `_` prefix convention for variables (e.g., `_FilteredSales`)
- Add a comment block above complex measures explaining intent

### M Query (Power Query)
- Use `let...in` structure
- Name each step descriptively
- Prefer native connectors over manual HTTP calls when available

### Mermaid Diagrams
- Use `erDiagram` for data model relationships
- Use `graph LR` for pipeline / data flow diagrams
- Always label relationship cardinality (||--o{, etc.)

---

## Common Patterns

### Auth Pattern (Python → Power BI REST API)
```python
import msal, requests

def get_pbi_token(tenant_id: str, client_id: str, client_secret: str) -> str:
    authority = f"https://login.microsoftonline.com/{tenant_id}"
    app = msal.ConfidentialClientApplication(
        client_id, authority=authority, client_credential=client_secret
    )
    result = app.acquire_token_for_client(
        scopes=["https://analysis.windows.net/powerbi/api/.default"]
    )
    if "access_token" not in result:
        raise ValueError(f"Auth failed: {result.get('error_description')}")
    return result["access_token"]

HEADERS = lambda token: {"Authorization": f"Bearer {token}", "Content-Type": "application/json"}
BASE_URL = "https://api.powerbi.com/v1.0/myorg"
```

### XMLA / DMV Connection Pattern (Python)
```python
import pyodbc  # or use adomd via .NET interop / pyadomd

XMLA_ENDPOINT = "powerbi://api.powerbi.com/v1.0/myorg/{workspace_name}"
conn_str = (
    f"Provider=MSOLAP;Data Source={XMLA_ENDPOINT};"
    f"Initial Catalog={dataset_name};"
    f"User ID=app:{client_id}@{tenant_id};Password={client_secret};"
)
```

---

## Constraints & Watch-outs

- **Import vs DirectQuery vs DirectLake**: Always confirm mode before modeling — relationships and DAX behavior differ
- **Row-level security (RLS)**: Note when a design requires RLS; provide the DAX filter expression
- **Dataset vs Semantic Model**: Microsoft renamed "dataset" to "semantic model" in 2023 — use both terms for clarity
- **Service Principal vs User auth**: Prefer Service Principal for automation; note tenant admin requirements
- **Fabric capacity**: DirectLake requires Fabric F-SKU or P-SKU; flag this when relevant

---

## Quick Reference: Key API Endpoints

| Action | Method | Endpoint |
|--------|--------|----------|
| List workspaces | GET | `/groups` |
| List datasets | GET | `/groups/{groupId}/datasets` |
| Trigger refresh | POST | `/groups/{groupId}/datasets/{datasetId}/refreshes` |
| Get refresh history | GET | `/groups/{groupId}/datasets/{datasetId}/refreshes` |
| List reports | GET | `/groups/{groupId}/reports` |
| Export report | POST | `/groups/{groupId}/reports/{reportId}/ExportTo` |
| Get tables (XMLA) | DMV | `SELECT * FROM $SYSTEM.TMSCHEMA_TABLES` |
| Get measures | DMV | `SELECT * FROM $SYSTEM.TMSCHEMA_MEASURES` |
