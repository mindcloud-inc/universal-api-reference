# <img src="https://images.mindcloud.co/apps/icons/9086360_1774549403719.png" alt="SimpleKPI logo" width="28" height="28"> SimpleKPI: Universal API

SimpleKPI is a KPI tracking and reporting platform for managing users, groups, KPIs, reports, and KPI entry data through the SimpleKPI REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/simpleKPI/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 42
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.simplekpi.com
- **Vendor API docs:** https://support.simplekpi.com/Developers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleKPI/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (42)

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in SimpleKPI. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from SimpleKPI. |
| [Get Group](actions/get-group.md) | read | Retrieves a group record from SimpleKPI. |
| [List Groups](actions/list-groups.md) | read | Retrieves group records from a SimpleKPI account. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in SimpleKPI. |

### Group Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group Item](actions/create-group-item.md) | create | Creates a new group item in SimpleKPI. |
| [Delete Group Item](actions/delete-group-item.md) | delete | Deletes an existing group item from SimpleKPI. |
| [Get Group Item](actions/get-group-item.md) | read | Retrieves a group item from SimpleKPI. |
| [List Group Items](actions/list-group-items.md) | read | Retrieves group items from a SimpleKPI group. |
| [Update Group Item](actions/update-group-item.md) | update | Updates an existing group item in SimpleKPI. |

### Kpi

| Action | Operation | Description |
| --- | --- | --- |
| [Create KPI](actions/create-kpi.md) | create | Creates a new KPI in SimpleKPI. |
| [Delete KPI](actions/delete-kpi.md) | delete | Deletes an existing KPI from SimpleKPI. |
| [Get KPI](actions/get-kpi.md) | read | Retrieves a KPI record from SimpleKPI. |
| [List KPI Category KPIs](actions/list-kpi-category-kpis.md) | read | Retrieves KPIs from a SimpleKPI KPI category. |
| [List KPIs](actions/list-kpis.md) | read | Retrieves KPI records from a SimpleKPI account. |
| [Update KPI](actions/update-kpi.md) | update | Updates an existing KPI in SimpleKPI. |

### Kpi Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get KPI Category](actions/get-kpi-category.md) | read | Retrieves a KPI category from SimpleKPI. |
| [List KPI Categories](actions/list-kpi-categories.md) | read | Retrieves KPI category records from SimpleKPI. |

### Kpi Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create KPI Entry](actions/create-kpi-entry.md) | create | Creates a new KPI entry in SimpleKPI. |
| [Delete KPI Entry](actions/delete-kpi-entry.md) | delete | Deletes an existing KPI entry from SimpleKPI. |
| [Get KPI Entry](actions/get-kpi-entry.md) | read | Retrieves a KPI entry from SimpleKPI. |
| [List KPI Entries](actions/list-kpi-entries.md) | read | Retrieves KPI entries from a SimpleKPI account. |
| [Update KPI Entry](actions/update-kpi-entry.md) | update | Updates an existing KPI entry in SimpleKPI. |

### Kpi Frequency

| Action | Operation | Description |
| --- | --- | --- |
| [Get KPI Frequency](actions/get-kpi-frequency.md) | read | Retrieves a KPI frequency from SimpleKPI. |
| [List KPI Frequencies](actions/list-kpi-frequencies.md) | read | Retrieves KPI frequency records from SimpleKPI. |

### Kpi Icon

| Action | Operation | Description |
| --- | --- | --- |
| [Get KPI Icon](actions/get-kpi-icon.md) | read | Retrieves a KPI icon from SimpleKPI. |
| [List KPI Icons](actions/list-kpi-icons.md) | read | Retrieves KPI icon records from SimpleKPI. |

### Kpi Unit

| Action | Operation | Description |
| --- | --- | --- |
| [Get KPI Unit](actions/get-kpi-unit.md) | read | Retrieves a KPI unit from SimpleKPI. |
| [List KPI Units](actions/list-kpi-units.md) | read | Retrieves KPI unit records from SimpleKPI. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Reports](actions/list-reports.md) | read |  |

### Report Data Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Report Data Entries](actions/list-report-data-entries.md) | read | Retrieves report data entries from SimpleKPI. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user record from SimpleKPI. |
| [List Users](actions/list-users.md) | read | Retrieves user records from a SimpleKPI account. |

### User Group Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Group Item](actions/create-user-group-item.md) | create | Creates a group item for a SimpleKPI user. |
| [Delete User Group Item](actions/delete-user-group-item.md) | delete | Deletes a group item from a SimpleKPI user. |
| [Get User Group Item](actions/get-user-group-item.md) | read | Retrieves a user's group item from SimpleKPI. |
| [List User Group Items](actions/list-user-group-items.md) | read | Retrieves group items assigned to a SimpleKPI user. |

### User Kpi

| Action | Operation | Description |
| --- | --- | --- |
| [Create User KPI](actions/create-user-kpi.md) | create | Creates a KPI for a SimpleKPI user. |
| [Delete User KPI](actions/delete-user-kpi.md) | delete | Deletes a KPI from a SimpleKPI user. |
| [Get User KPI](actions/get-user-kpi.md) | read | Retrieves a KPI assigned to a SimpleKPI user. |
| [List User KPIs](actions/list-user-kpis.md) | read | Retrieves KPIs assigned to a SimpleKPI user. |
| [Update User KPI](actions/update-user-kpi.md) | update | Updates a KPI for a SimpleKPI user. |

