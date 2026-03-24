# DMV Queries Reference — Power BI / XMLA

DMV (Dynamic Management Views) queries run against the XMLA endpoint to extract metadata, inspect models, analyze dependencies, and audit usage.

---

## Connection Methods

### Option 1: Python via pyadomd (Windows)
```python
# pip install pyadomd
from pyadomd import Pyadomd

conn_str = (
    "Provider=MSOLAP;"
    "Data Source=powerbi://api.powerbi.com/v1.0/myorg/{WORKSPACE_NAME};"
    f"Initial Catalog={DATASET_NAME};"
    f"User ID=app:{CLIENT_ID}@{TENANT_ID};"
    f"Password={CLIENT_SECRET};"
)

with Pyadomd(conn_str) as conn:
    with conn.cursor().execute(dmv_query) as cur:
        df = pd.DataFrame(cur.fetchall(), columns=[col.name for col in cur.description])
```

### Option 2: REST API (XMLA via Execute endpoint)
```python
import requests

def run_dax_query(workspace_id: str, dataset_id: str, dax_query: str, token: str) -> dict:
    url = f"https://api.powerbi.com/v1.0/myorg/groups/{workspace_id}/datasets/{dataset_id}/executeQueries"
    payload = {
        "queries": [{"query": dax_query}],
        "serializerSettings": {"includeNulls": True}
    }
    resp = requests.post(url, headers=HEADERS(token), json=payload)
    resp.raise_for_status()
    return resp.json()
```

---

## Schema Discovery Queries

### List All Tables
```sql
SELECT
    [ID]            AS TableId,
    [Name]          AS TableName,
    [Description]   AS Description,
    [IsHidden]      AS IsHidden,
    [ModifiedTime]  AS LastModified
FROM $SYSTEM.TMSCHEMA_TABLES
ORDER BY [Name]
```

### List All Columns
```sql
SELECT
    t.[Name]        AS TableName,
    c.[Name]        AS ColumnName,
    c.[DataType]    AS DataType,
    c.[IsHidden]    AS IsHidden,
    c.[Description] AS Description,
    c.[FormatString] AS Format,
    c.[Type]        AS ColumnType
FROM $SYSTEM.TMSCHEMA_COLUMNS c
JOIN $SYSTEM.TMSCHEMA_TABLES  t ON c.[TableID] = t.[ID]
ORDER BY t.[Name], c.[Name]
```

### List All Measures
```sql
SELECT
    t.[Name]        AS TableName,
    m.[Name]        AS MeasureName,
    m.[Expression]  AS DAXExpression,
    m.[Description] AS Description,
    m.[DisplayFolder] AS Folder,
    m.[FormatString] AS Format,
    m.[IsHidden]    AS IsHidden
FROM $SYSTEM.TMSCHEMA_MEASURES m
JOIN $SYSTEM.TMSCHEMA_TABLES   t ON m.[TableID] = t.[ID]
ORDER BY t.[Name], m.[Name]
```

### List All Relationships
```sql
SELECT
    r.[ID]                  AS RelationshipId,
    ft.[Name]               AS FromTable,
    fc.[Name]               AS FromColumn,
    tt.[Name]               AS ToTable,
    tc.[Name]               AS ToColumn,
    r.[CrossFilteringBehavior] AS CrossFilter,
    r.[IsActive]            AS IsActive,
    r.[Cardinality]         AS Cardinality
FROM $SYSTEM.TMSCHEMA_RELATIONSHIPS r
JOIN $SYSTEM.TMSCHEMA_TABLES   ft ON r.[FromTableID]   = ft.[ID]
JOIN $SYSTEM.TMSCHEMA_COLUMNS  fc ON r.[FromColumnID]  = fc.[ID]
JOIN $SYSTEM.TMSCHEMA_TABLES   tt ON r.[ToTableID]     = tt.[ID]
JOIN $SYSTEM.TMSCHEMA_COLUMNS  tc ON r.[ToColumnID]    = tc.[ID]
```

### List All Hierarchies
```sql
SELECT
    t.[Name]    AS TableName,
    h.[Name]    AS HierarchyName,
    hl.[Name]   AS LevelName,
    hl.[Ordinal] AS LevelOrdinal,
    c.[Name]    AS ColumnName
FROM $SYSTEM.TMSCHEMA_HIERARCHY_LEVELS hl
JOIN $SYSTEM.TMSCHEMA_HIERARCHIES h ON hl.[HierarchyID] = h.[ID]
JOIN $SYSTEM.TMSCHEMA_TABLES      t ON h.[TableID]      = t.[ID]
JOIN $SYSTEM.TMSCHEMA_COLUMNS     c ON hl.[ColumnID]    = c.[ID]
ORDER BY t.[Name], h.[Name], hl.[Ordinal]
```

---

## Performance & Storage Queries

### Table Row Counts and Size
```sql
SELECT
    [DIMENSION_NAME]       AS TableName,
    [ROWS_COUNT]           AS RowCount,
    [DICTIONARY_SIZE]      AS DictionarySizeBytes,
    [USED_SIZE]            AS UsedSizeBytes,
    [DATA_SIZE]            AS DataSizeBytes
FROM $SYSTEM.DISCOVER_STORAGE_TABLE_COLUMNS
WHERE [COLUMN_TYPE] = 'BASIC_DATA'
ORDER BY [USED_SIZE] DESC
```

### Column Cardinality (for compression analysis)
```sql
SELECT
    [TABLE_ID]             AS TableName,
    [COLUMN_ID]            AS ColumnName,
    [DICTIONARY_SIZE]      AS DictionaryBytes,
    [USED_SIZE]            AS UsedBytes,
    [COLUMN_CARDINALITY]   AS Cardinality,
    [ISRLE]                AS IsRLEEncoded,
    [ISAVAILABLE]          AS IsAvailable
FROM $SYSTEM.DISCOVER_STORAGE_TABLE_COLUMN_SEGMENTS
ORDER BY [USED_SIZE] DESC
```

### Query Performance (recent queries)
```sql
SELECT TOP 50
    [SPID]          AS SessionId,
    [START_TIME]    AS StartTime,
    [END_TIME]      AS EndTime,
    [DURATION]      AS DurationMs,
    [CPU_TIME]      AS CpuMs,
    [TEXT]          AS QueryText,
    [SUCCESS]       AS Success
FROM $SYSTEM.DISCOVER_TRACES
WHERE [EVENT_CLASS] = 'DAXQueryPlan'
ORDER BY [DURATION] DESC
```

---

## Dependency Analysis

### Measure Dependencies (which measures reference which)
```sql
SELECT
    [OBJECT_TYPE]       AS ObjectType,
    [TABLE]             AS SourceTable,
    [OBJECT]            AS SourceObject,
    [REFERENCED_TABLE]  AS RefTable,
    [REFERENCED_OBJECT] AS RefObject,
    [REFERENCED_OBJECT_TYPE] AS RefType
FROM $SYSTEM.DISCOVER_CALC_DEPENDENCY
ORDER BY [TABLE], [OBJECT]
```

### Find All Measures Using a Specific Column
```python
# Python helper to filter dependency results
def find_measures_using_column(df_deps, table_name: str, column_name: str):
    mask = (
        (df_deps["RefTable"] == table_name) &
        (df_deps["RefObject"] == column_name) &
        (df_deps["ObjectType"] == "MEASURE")
    )
    return df_deps[mask][["SourceTable", "SourceObject"]].drop_duplicates()
```

---

## Model Audit Queries

### Hidden vs Visible Objects Summary
```sql
SELECT
    'Column' AS ObjectType,
    t.[Name] AS TableName,
    c.[Name] AS ObjectName,
    c.[IsHidden] AS IsHidden
FROM $SYSTEM.TMSCHEMA_COLUMNS c
JOIN $SYSTEM.TMSCHEMA_TABLES t ON c.[TableID] = t.[ID]
UNION ALL
SELECT
    'Measure',
    t.[Name],
    m.[Name],
    m.[IsHidden]
FROM $SYSTEM.TMSCHEMA_MEASURES m
JOIN $SYSTEM.TMSCHEMA_TABLES t ON m.[TableID] = t.[ID]
ORDER BY IsHidden DESC, ObjectType, TableName
```

### Measures Without Descriptions (documentation audit)
```sql
SELECT
    t.[Name]    AS TableName,
    m.[Name]    AS MeasureName,
    m.[Expression] AS DAXExpression
FROM $SYSTEM.TMSCHEMA_MEASURES m
JOIN $SYSTEM.TMSCHEMA_TABLES   t ON m.[TableID] = t.[ID]
WHERE (m.[Description] IS NULL OR m.[Description] = '')
  AND m.[IsHidden] = FALSE
ORDER BY t.[Name], m.[Name]
```

---

## Python Helper: Full Model Inventory

```python
import pandas as pd
from pyadomd import Pyadomd

DMV_QUERIES = {
    "tables":        "SELECT [ID], [Name], [IsHidden] FROM $SYSTEM.TMSCHEMA_TABLES",
    "columns":       """SELECT t.[Name] AS TableName, c.[Name] AS ColumnName,
                        c.[DataType], c.[IsHidden] FROM $SYSTEM.TMSCHEMA_COLUMNS c
                        JOIN $SYSTEM.TMSCHEMA_TABLES t ON c.[TableID]=t.[ID]""",
    "measures":      """SELECT t.[Name] AS TableName, m.[Name] AS MeasureName,
                        m.[Expression] FROM $SYSTEM.TMSCHEMA_MEASURES m
                        JOIN $SYSTEM.TMSCHEMA_TABLES t ON m.[TableID]=t.[ID]""",
    "relationships": """SELECT ft.[Name] AS FromTable, fc.[Name] AS FromCol,
                        tt.[Name] AS ToTable, tc.[Name] AS ToCol, r.[IsActive]
                        FROM $SYSTEM.TMSCHEMA_RELATIONSHIPS r
                        JOIN $SYSTEM.TMSCHEMA_TABLES ft ON r.[FromTableID]=ft.[ID]
                        JOIN $SYSTEM.TMSCHEMA_COLUMNS fc ON r.[FromColumnID]=fc.[ID]
                        JOIN $SYSTEM.TMSCHEMA_TABLES tt ON r.[ToTableID]=tt.[ID]
                        JOIN $SYSTEM.TMSCHEMA_COLUMNS tc ON r.[ToColumnID]=tc.[ID]"""
}

def extract_model_inventory(conn_str: str) -> dict[str, pd.DataFrame]:
    results = {}
    with Pyadomd(conn_str) as conn:
        for name, query in DMV_QUERIES.items():
            with conn.cursor().execute(query) as cur:
                results[name] = pd.DataFrame(
                    cur.fetchall(), columns=[col.name for col in cur.description]
                )
    return results
```
