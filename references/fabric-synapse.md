# Microsoft Fabric & Azure Synapse Reference

## Architecture Overview

```mermaid
graph LR
    subgraph OneLake
        LH[Lakehouse\nDelta/Parquet]
        WH[Warehouse\nSQL Engine]
    end
    subgraph Fabric Workloads
        DF[Data Factory\nPipelines]
        NB[Notebooks\nSpark]
        ML[ML Models]
        PBI[Power BI\nSemantic Model]
    end
    subgraph Compute
        DL[DirectLake\nMode]
        XL[XMLA\nEndpoint]
    end

    DF --> LH
    NB --> LH
    LH --> WH
    WH --> PBI
    PBI --> DL
    PBI --> XL
    LH --> DL
```

---

## Microsoft Fabric: Key Concepts

| Concept | Description |
|---------|-------------|
| **OneLake** | Single unified data lake; all Fabric items store data here in Delta format |
| **Lakehouse** | Delta table store + SQL analytics endpoint; replaces ADLS + Databricks pattern |
| **Warehouse** | Full T-SQL data warehouse on Fabric; separate from Lakehouse |
| **DirectLake** | Power BI reads Delta files directly from OneLake — no import, no DirectQuery latency |
| **Fabric Capacity** | F-SKU (Fabric) or P-SKU (Premium); required for DirectLake and Fabric workloads |
| **Semantic Model** | Power BI dataset hosted in Fabric workspace; first-class citizen |
| **Dataflow Gen2** | Power Query-based ETL; outputs to Lakehouse or Warehouse |

---

## DirectLake Mode

### When to Use
- Data is in Fabric Lakehouse (Delta tables)
- Need near-real-time freshness without scheduled refresh
- Report performance requirements similar to Import mode
- Have F2+ or P1+ capacity

### Setup Flow
```
1. Create Lakehouse → load Delta tables
2. Create Semantic Model → point to Lakehouse
3. Set storage mode = DirectLake (auto-detected if source is Lakehouse)
4. Framing: model reads directly from Delta parquet files
```

### DirectLake Fallback
If a query can't be served from parquet directly (e.g., complex DAX with no push-down), it falls back to DirectQuery against the SQL analytics endpoint. Monitor with:
```sql
-- In Fabric SQL analytics endpoint or DMV:
SELECT * FROM $SYSTEM.DISCOVER_STORAGE_TABLE_COLUMNS
WHERE [TABLE_ID] LIKE 'DirectLake%'
```

### Limitations
- No composite models (can't mix DirectLake + Import in same model as of 2024)
- Some DAX functions not yet supported in DirectLake mode
- Requires Delta tables in OneLake — external Parquet not supported

---

## Fabric Lakehouse: Python (Notebook) Patterns

```python
# In Fabric Notebook (Spark runtime)
from pyspark.sql import SparkSession
from delta.tables import DeltaTable

spark = SparkSession.builder.getOrCreate()

# Read from Lakehouse table
df = spark.read.format("delta").load("Tables/FactSales")

# Write / upsert to Lakehouse table
(df
    .write
    .format("delta")
    .mode("overwrite")  # or "append" or "merge"
    .option("overwriteSchema", "true")
    .save("Tables/FactSales")
)

# Delta merge (upsert)
target = DeltaTable.forPath(spark, "Tables/DimCustomer")
target.alias("t").merge(
    df.alias("s"),
    "t.CustomerKey = s.CustomerKey"
).whenMatchedUpdateAll().whenNotMatchedInsertAll().execute()
```

---

## Fabric Data Pipeline: JSON Definition Pattern

```json
{
  "name": "PL_Load_FactSales",
  "activities": [
    {
      "name": "Copy_FactSales",
      "type": "Copy",
      "source": {
        "type": "AzureSqlSource",
        "sqlReaderQuery": "SELECT * FROM dbo.FactSales WHERE UpdatedAt >= '@{pipeline().parameters.LastLoadDate}'"
      },
      "sink": {
        "type": "LakehouseTableSink",
        "tableOption": "autoCreate",
        "writeBehavior": "Append"
      }
    },
    {
      "name": "Refresh_SemanticModel",
      "type": "PowerBIActivity",
      "datasetId": "@pipeline().parameters.SemanticModelId",
      "workspaceId": "@pipeline().parameters.WorkspaceId"
    }
  ]
}
```

---

## Azure Synapse Analytics Integration

### Synapse → Power BI via Dedicated SQL Pool

```python
# Connect to Synapse Dedicated Pool
import pyodbc
import pandas as pd

conn_str = (
    "Driver={ODBC Driver 18 for SQL Server};"
    f"Server=tcp:{SYNAPSE_WORKSPACE}.sql.azuresynapse.net,1433;"
    f"Database={DATABASE};"
    "Authentication=ActiveDirectoryServicePrincipal;"
    f"UID={CLIENT_ID}@{TENANT_ID};"
    f"PWD={CLIENT_SECRET};"
    "Encrypt=yes;"
)

with pyodbc.connect(conn_str) as conn:
    df = pd.read_sql("SELECT * FROM dbo.FactSales WHERE Year = 2024", conn)
```

### Synapse Link for Power BI (no-ETL pattern)
```
Azure Cosmos DB / Dataverse
    → Synapse Link (auto-sync)
    → Synapse Analytics workspace (Serverless SQL pool)
    → Power BI DirectQuery
```

---

## Fabric REST API

```python
FABRIC_BASE = "https://api.fabric.microsoft.com/v1"

def list_lakehouses(token: str, workspace_id: str) -> pd.DataFrame:
    r = requests.get(
        f"{FABRIC_BASE}/workspaces/{workspace_id}/lakehouses",
        headers=headers(token)
    )
    r.raise_for_status()
    return pd.DataFrame(r.json()["value"])

def trigger_lakehouse_table_maintenance(token: str, workspace_id: str,
                                         lakehouse_id: str, table_name: str) -> None:
    """Runs OPTIMIZE + VACUUM on a Delta table."""
    r = requests.post(
        f"{FABRIC_BASE}/workspaces/{workspace_id}/lakehouses/{lakehouse_id}"
        f"/tables/{table_name}/optimize",
        headers=headers(token)
    )
    r.raise_for_status()

def run_notebook(token: str, workspace_id: str, notebook_id: str,
                  parameters: dict = None) -> str:
    payload = {"executionData": {"parameters": parameters or {}}}
    r = requests.post(
        f"{FABRIC_BASE}/workspaces/{workspace_id}/notebooks/{notebook_id}/run",
        headers=headers(token),
        json=payload
    )
    r.raise_for_status()
    return r.json().get("runId")
```

---

## Recommended Fabric Architecture for Power BI

```mermaid
graph TD
    SRC[Source Systems\nSQL / APIs / Files]
    DF[Data Factory\nPipeline Gen2]
    BZ[Bronze Lakehouse\nRaw Delta]
    SL[Silver Lakehouse\nCleaned / Conformed]
    GL[Gold Lakehouse\nStar Schema - Fact + Dim]
    SM[Semantic Model\nDirectLake Mode]
    RPT[Power BI Reports]

    SRC --> DF
    DF --> BZ
    BZ --> SL
    SL --> GL
    GL --> SM
    SM --> RPT
```

**Medallion layers:**
- **Bronze**: Raw ingestion, no transformation, append-only
- **Silver**: Cleansed, type-cast, deduped, standardized names
- **Gold**: Star schema — fact and dimension tables ready for BI consumption

---

## Key Differences: Power BI Premium vs Fabric

| Feature | Power BI Premium (P-SKU) | Microsoft Fabric (F-SKU) |
|---------|--------------------------|--------------------------|
| Data engineering | Limited | Full (Spark, Pipelines, Notebooks) |
| Storage | External (ADLS / SQL) | OneLake (built-in) |
| DirectLake | Yes (P1+) | Yes (F2+) |
| Synapse integration | Via linked service | Native (same platform) |
| Pricing model | Per node/month | Capacity units (CU) — pausable |
| Real-time intelligence | No | Yes (Eventstream, KQL DB) |
