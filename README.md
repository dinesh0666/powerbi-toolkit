# powerbi-toolkit

> A Claude Skill for Power BI data modeling, DAX authoring, DMV metadata extraction, REST API automation, and Microsoft Fabric / Azure Synapse integration.

---

## What Is This?

**powerbi-toolkit** is a Claude Skill — a knowledge module you install into [Claude.ai](https://claude.ai) that makes Claude deeply aware of Power BI concepts, patterns, and best practices. Once installed, Claude automatically uses this skill whenever you ask anything related to Power BI, DAX, data modeling, Microsoft Fabric, or Azure Synapse.

Think of it as giving Claude a specialized Power BI brain — it stops giving generic answers and instead gives you production-ready DAX measures, runnable Python scripts for the REST API, correct star schema designs, working DMV queries, and proper Fabric/Synapse architecture guidance.

---

## What Does It Cover?

| Domain | What You Can Ask |
|--------|-----------------|
| **Data Modeling** | Star schema design, fact/dimension tables, relationships, SCD Type 2, date dimension generation, Import vs DirectQuery vs DirectLake |
| **DAX** | Measure authoring, time intelligence (YTD, LY, Rolling 12M, MoM), CALCULATE patterns, iterators (SUMX, RANKX, TOPN), RLS expressions, performance optimization |
| **DMV Queries** | Metadata extraction (tables, columns, measures, relationships), cardinality/size analysis, dependency tracing, model audit queries |
| **REST API** | Dataset/workspace/report management, refresh automation, DAX query execution, export-to-PDF, admin-level API, Service Principal auth |
| **Fabric & Synapse** | Microsoft Fabric Lakehouse, DirectLake mode, Medallion architecture, Synapse SQL pool integration, Fabric REST API, OneLake patterns |

---

## Installation

### Step 1 — Download the skill file

Download [`powerbi-toolkit.skill`](./powerbi-toolkit.skill) from this repo.

### Step 2 — Install in Claude.ai

1. Go to [claude.ai](https://claude.ai)
2. Open **Settings** → **Skills**
3. Click **Install from file**
4. Upload `powerbi-toolkit.skill`
5. Done ✅

### Step 3 — Start using it

Just start a conversation and ask anything Power BI related. The skill triggers automatically — no special commands needed.

---

## How to Use — Examples

### Data Modeling

```
Design a star schema for an e-commerce platform with orders, products, customers, and time.
```

Claude will generate:
- Full Mermaid ER diagram of the schema
- Table definitions with correct data types and surrogate keys
- Relationship configuration (cardinality, cross-filter direction)
- M Query for the date dimension

---

```
I have a FactOrders table with OrderDate, ShipDate, and DueDate columns. How do I handle role-playing dimensions?
```

Claude will explain the inactive relationship pattern and generate the correct `USERELATIONSHIP()` DAX measures for each date role.

---

### DAX Measures

```
Write DAX measures for: Total Sales, Sales YTD, Sales Last Year, YoY Growth %, Rolling 12 Month Sales, and Market Share %.
```

Claude generates all measures with proper formatting, VAR usage, error handling (DIVIDE, ISBLANK), and inline comments.

---

```
Optimize this slow DAX measure: [paste your measure here]
```

Claude reviews it for anti-patterns (FILTER over fact tables, missing VAR, bidirectional filters) and rewrites it with explanation.

---

### DMV Metadata Extraction

```
Write Python code to extract all tables, columns, measures, and relationships from my Power BI semantic model via DMV queries.
```

Claude produces a complete Python script using `pyadomd` with XMLA connection, all DMV queries, and a pandas-based model inventory export.

---

```
Which measures in my model are referencing the column [FactSales].[Discount]?
```

Claude writes the `$SYSTEM.DISCOVER_CALC_DEPENDENCY` DMV query and a Python filter helper to trace the dependencies.

---

### REST API Automation

```
Write Python code to trigger a dataset refresh and poll until it completes, with error handling.
```

Claude generates a full script with MSAL auth, `trigger_refresh()`, `wait_for_refresh()` with polling, timeout handling, and status reporting.

---

```
I want to list all datasets across all workspaces in my tenant and export the info to a CSV.
```

Claude uses the Power BI Admin API with pagination to build a complete tenant audit script.

---

### Microsoft Fabric & Synapse

```
Design a Medallion architecture for my Fabric Lakehouse that feeds into a Power BI semantic model using DirectLake.
```

Claude produces:
- Architecture diagram (Bronze → Silver → Gold)
- Spark/Delta Python code for each layer
- Semantic model setup guidance for DirectLake
- A note on capacity requirements (F2+ / P1+)

---

```
What's the difference between DirectLake, DirectQuery, and Import mode? Which should I use for 50M rows updated hourly?
```

Claude gives a comparison table and a recommendation based on your specific data volume and freshness requirement.

---

## Skill File Structure

```
powerbi-toolkit/
├── SKILL.md                        # Main skill entry point — routing logic, standards, auth patterns
├── powerbi-toolkit.skill           # Packaged skill file (install this in Claude.ai)
└── references/
    ├── data-modeling.md            # Star schema, relationships, M Query, SCD, date dim
    ├── dax.md                      # Measures, time intelligence, iterators, RLS, perf checklist
    ├── dmv.md                      # All DMV queries, Python helpers, dependency analysis
    ├── rest-api.md                 # Full Python REST API wrapper library
    └── fabric-synapse.md           # Fabric Lakehouse, DirectLake, Synapse, Medallion arch
```

Claude reads only the reference file(s) relevant to your question — it doesn't load everything at once.

---

## How the Skill Works Internally

When you install this skill, Claude gets access to `SKILL.md` on every Power BI-related conversation. That file contains:

1. **Trigger logic** — keyword list that tells Claude when to load the skill
2. **Domain router** — maps your question to the right reference file
3. **Output standards** — how to format Python code, DAX, M Query, Mermaid diagrams
4. **Common patterns** — auth scaffolding, XMLA connection strings, API base URLs

Reference files are loaded on-demand based on domain. For a DAX question, only `dax.md` is loaded. For a Fabric architecture question, only `fabric-synapse.md` is loaded. This keeps responses fast and focused.

---

## Requirements

| Requirement | Details |
|-------------|---------|
| Claude.ai account | Free or Pro — skill install available on both |
| Power BI | Any licence (REST API features need Power BI Pro or Premium per user) |
| Python (for REST/DMV scripts) | 3.9+ recommended |
| Python packages | `msal`, `requests`, `pandas`, `pyadomd` (for DMV via XMLA) |
| Fabric / DirectLake | Requires F2+ or P1+ capacity SKU |
| XMLA endpoint | Must be enabled in Power BI admin portal for your tenant |

---

## Author

Built by [Dinesh](https://github.com/dinesh0666) as a Claude Skill for Power BI practitioners, BI engineers, and data modelers.

---

## License

MIT
