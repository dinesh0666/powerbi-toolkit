# Power BI REST API Reference

## Auth Setup

```python
# requirements: pip install msal requests pandas

import msal
import requests
import pandas as pd

TENANT_ID     = "your-tenant-id"
CLIENT_ID     = "your-client-id"
CLIENT_SECRET = "your-client-secret"
BASE_URL      = "https://api.powerbi.com/v1.0/myorg"

def get_token() -> str:
    app = msal.ConfidentialClientApplication(
        CLIENT_ID,
        authority=f"https://login.microsoftonline.com/{TENANT_ID}",
        client_credential=CLIENT_SECRET
    )
    result = app.acquire_token_for_client(
        scopes=["https://analysis.windows.net/powerbi/api/.default"]
    )
    if "access_token" not in result:
        raise RuntimeError(f"Auth failed: {result.get('error_description')}")
    return result["access_token"]

def headers(token: str) -> dict:
    return {"Authorization": f"Bearer {token}", "Content-Type": "application/json"}
```

---

## Workspace (Group) Operations

```python
def list_workspaces(token: str) -> pd.DataFrame:
    r = requests.get(f"{BASE_URL}/groups", headers=headers(token))
    r.raise_for_status()
    return pd.DataFrame(r.json()["value"])

def get_workspace_id(token: str, name: str) -> str:
    df = list_workspaces(token)
    match = df[df["name"] == name]
    if match.empty:
        raise ValueError(f"Workspace '{name}' not found")
    return match.iloc[0]["id"]
```

---

## Dataset (Semantic Model) Operations

```python
def list_datasets(token: str, workspace_id: str) -> pd.DataFrame:
    r = requests.get(
        f"{BASE_URL}/groups/{workspace_id}/datasets",
        headers=headers(token)
    )
    r.raise_for_status()
    return pd.DataFrame(r.json()["value"])

def get_dataset_id(token: str, workspace_id: str, dataset_name: str) -> str:
    df = list_datasets(token, workspace_id)
    match = df[df["name"] == dataset_name]
    if match.empty:
        raise ValueError(f"Dataset '{dataset_name}' not found")
    return match.iloc[0]["id"]

def get_dataset_details(token: str, workspace_id: str, dataset_id: str) -> dict:
    r = requests.get(
        f"{BASE_URL}/groups/{workspace_id}/datasets/{dataset_id}",
        headers=headers(token)
    )
    r.raise_for_status()
    return r.json()

def get_datasources(token: str, workspace_id: str, dataset_id: str) -> pd.DataFrame:
    r = requests.get(
        f"{BASE_URL}/groups/{workspace_id}/datasets/{dataset_id}/datasources",
        headers=headers(token)
    )
    r.raise_for_status()
    return pd.DataFrame(r.json()["value"])
```

---

## Refresh Operations

```python
import time
from datetime import datetime

def trigger_refresh(token: str, workspace_id: str, dataset_id: str,
                    notify_option: str = "NoNotification") -> requests.Response:
    """notify_option: NoNotification | MailOnFailure | MailOnCompletion"""
    r = requests.post(
        f"{BASE_URL}/groups/{workspace_id}/datasets/{dataset_id}/refreshes",
        headers=headers(token),
        json={"notifyOption": notify_option}
    )
    r.raise_for_status()
    return r

def get_refresh_history(token: str, workspace_id: str, dataset_id: str,
                         top: int = 10) -> pd.DataFrame:
    r = requests.get(
        f"{BASE_URL}/groups/{workspace_id}/datasets/{dataset_id}/refreshes?$top={top}",
        headers=headers(token)
    )
    r.raise_for_status()
    return pd.DataFrame(r.json()["value"])

def wait_for_refresh(token: str, workspace_id: str, dataset_id: str,
                     poll_interval: int = 30, timeout: int = 3600) -> str:
    """Polls refresh status. Returns 'Completed' or raises on failure/timeout."""
    trigger_refresh(token, workspace_id, dataset_id)
    start = time.time()
    while time.time() - start < timeout:
        time.sleep(poll_interval)
        history = get_refresh_history(token, workspace_id, dataset_id, top=1)
        if history.empty:
            continue
        status = history.iloc[0]["status"]
        if status == "Completed":
            return "Completed"
        if status == "Failed":
            raise RuntimeError(f"Refresh failed: {history.iloc[0].get('serviceExceptionJson', '')}")
    raise TimeoutError(f"Refresh did not complete within {timeout}s")
```

---

## Report Operations

```python
def list_reports(token: str, workspace_id: str) -> pd.DataFrame:
    r = requests.get(
        f"{BASE_URL}/groups/{workspace_id}/reports",
        headers=headers(token)
    )
    r.raise_for_status()
    return pd.DataFrame(r.json()["value"])

def export_report_to_pdf(token: str, workspace_id: str, report_id: str,
                          output_path: str) -> None:
    """Exports a report to PDF using Power BI Export API."""
    # Step 1: Start export
    r = requests.post(
        f"{BASE_URL}/groups/{workspace_id}/reports/{report_id}/ExportTo",
        headers=headers(token),
        json={"format": "PDF"}
    )
    r.raise_for_status()
    export_id = r.json()["id"]

    # Step 2: Poll until done
    for _ in range(60):
        time.sleep(5)
        status_r = requests.get(
            f"{BASE_URL}/groups/{workspace_id}/reports/{report_id}/exports/{export_id}",
            headers=headers(token)
        )
        if status_r.json()["status"] == "Succeeded":
            break
    else:
        raise TimeoutError("Export timed out")

    # Step 3: Download
    file_r = requests.get(
        f"{BASE_URL}/groups/{workspace_id}/reports/{report_id}/exports/{export_id}/file",
        headers=headers(token)
    )
    with open(output_path, "wb") as f:
        f.write(file_r.content)
    print(f"Report saved to {output_path}")
```

---

## Execute DAX Query via REST

```python
def run_dax(token: str, workspace_id: str, dataset_id: str, dax: str) -> pd.DataFrame:
    r = requests.post(
        f"{BASE_URL}/groups/{workspace_id}/datasets/{dataset_id}/executeQueries",
        headers=headers(token),
        json={
            "queries": [{"query": dax}],
            "serializerSettings": {"includeNulls": True}
        }
    )
    r.raise_for_status()
    rows = r.json()["results"][0]["tables"][0]["rows"]
    return pd.DataFrame(rows)

# Example usage:
# df = run_dax(token, ws_id, ds_id,
#     "EVALUATE SUMMARIZECOLUMNS(DimDate[Year], \"Sales\", [Total Sales])")
```

---

## Workspace User Management

```python
def list_workspace_users(token: str, workspace_id: str) -> pd.DataFrame:
    r = requests.get(
        f"{BASE_URL}/groups/{workspace_id}/users",
        headers=headers(token)
    )
    r.raise_for_status()
    return pd.DataFrame(r.json()["value"])

def add_user_to_workspace(token: str, workspace_id: str,
                           email: str, role: str = "Member") -> None:
    """role: Admin | Member | Contributor | Viewer"""
    r = requests.post(
        f"{BASE_URL}/groups/{workspace_id}/users",
        headers=headers(token),
        json={
            "emailAddress": email,
            "groupUserAccessRight": role,
            "principalType": "User"
        }
    )
    r.raise_for_status()
```

---

## Admin API (Tenant-wide)

```python
ADMIN_URL = "https://api.powerbi.com/v1.0/myorg/admin"

def get_all_workspaces_admin(token: str) -> pd.DataFrame:
    """Requires Power BI admin role."""
    all_ws = []
    skip = 0
    while True:
        r = requests.get(
            f"{ADMIN_URL}/groups?$top=100&$skip={skip}",
            headers=headers(token)
        )
        r.raise_for_status()
        data = r.json()["value"]
        if not data:
            break
        all_ws.extend(data)
        skip += 100
    return pd.DataFrame(all_ws)

def get_dataset_users_admin(token: str, dataset_id: str) -> pd.DataFrame:
    r = requests.get(
        f"{ADMIN_URL}/datasets/{dataset_id}/users",
        headers=headers(token)
    )
    r.raise_for_status()
    return pd.DataFrame(r.json()["value"])
```

---

## Error Handling Pattern

```python
def safe_api_call(func, *args, **kwargs):
    try:
        return func(*args, **kwargs)
    except requests.HTTPError as e:
        print(f"HTTP {e.response.status_code}: {e.response.text}")
        raise
    except requests.ConnectionError:
        print("Connection failed — check network/endpoint")
        raise
```
