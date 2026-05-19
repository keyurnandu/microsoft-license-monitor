# Microsoft License Monitor

A Power BI report for tracking Microsoft 365 license consumption, assignments, health, and spend across the enterprise.

---

## Report Pages

| Page | Description |
|------|-------------|
| **Page 1** | Summary / overview dashboard |
| **Reservations** | License reservation and allocation tracking |
| **Health & Messages** | Microsoft 365 service health status and admin message center |
| **Users** | Per-user license assignment and consumption breakdown |

---

## Data Model

### Tables

#### `M365 License`
Assigned Microsoft 365 licenses per user.

| Column | Description |
|--------|-------------|
| `UserId` | User identifier |
| `SkuId` | License SKU identifier |
| `ServicePlanID` | Service plan identifier |
| `ServicePlanName` | Name of the service plan |
| `TenantId` | Microsoft tenant identifier |
| `Email` | User email address |
| `TenantName` | Tenant display name |

#### `M365 Consumption`
Monthly license consumption and usage quantities.

#### `M365 Pricing`
License pricing data by SKU.

#### `M365 SKU Mapping`
Mapping of SKU IDs to human-readable product names.

#### `M365_User`
User profile and assignment data.

#### `M365_tenant`
Tenant-level configuration and metadata.

#### `GLB_EMPL_HIERARCHY`
Employee organizational hierarchy (manager chain, BU, cost center).

#### `MS365 Health Overview`
Microsoft 365 service health status snapshots.

#### `MS365 Health Issues`
Active and historical service health incidents.

#### `MS365 Messages`
Microsoft 365 message center announcements.

#### `Last Refresh`
Timestamp of the most recent data refresh.

---

## Data Sources

All tables connect to internal SQL databases. Replace the placeholders below with your environment values after cloning.

| Placeholder | Description |
|-------------|-------------|
| `<YOUR_SQL_SERVER>,<PORT>` | Primary SQL Server for M365 data |
| `<YOUR_HR_SQL_SERVER>,<PORT>` | HR/employee hierarchy SQL Server |
| `<YOUR_DATABASE>` | Primary reporting database |
| `<YOUR_HR_DATABASE>` | Employee hierarchy database |
| `<YOUR_BIZOPS_DATABASE>` | Business operations/cost center database |
| `<your-domain>` | Your organization's email domain |

To update: open the `.tmdl` files under `Microsoft Licenses.SemanticModel/definition/tables/` and replace the placeholders.

---

## Prerequisites

- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (October 2024 or later recommended)
- Access to the SQL Server databases listed above
- Microsoft 365 admin or reporting credentials for tenant data

---

## Getting Started

```bash
git clone https://github.com/<your-username>/microsoft-license-monitor.git
cd microsoft-license-monitor
```

1. Open `Microsoft Licenses.pbip` in Power BI Desktop
2. Sign in with your organizational account
3. Update data source connection strings (replace `<YOUR_SQL_SERVER>` etc.)
4. Click **Refresh** to load the latest data

---

## Repository Structure

```
microsoft-license-monitor/
├── Microsoft Licenses.pbip
├── Microsoft Licenses.Report/
│   ├── .platform
│   ├── definition.pbir
│   └── definition/
│       ├── report.json
│       ├── pages.json
│       └── pages/          ← visual definitions per page
├── Microsoft Licenses.SemanticModel/
│   ├── .platform
│   ├── definition.pbism
│   └── definition/
│       ├── model.tmdl
│       ├── database.tmdl
│       ├── relationships.tmdl
│       ├── expressions.tmdl
│       └── tables/         ← DAX measures + Power Query M code
├── README.md
├── LICENSE
└── .gitignore
```

---

## License

MIT License — see [LICENSE](LICENSE) for details.
