# <img src="https://images.mindcloud.co/apps/icons/favicon-25_1777052345603.png" alt="Mews logo" width="28" height="28"> Mews: Universal API

Cloud hospitality platform for managing property operations, reservations, payments, and guest experiences with Mews Operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mews/latest
- **Category:** Commerce / ERP
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mews.com/
- **Vendor API docs:** https://docs.mews.com/connector-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Configuration](actions/get-configuration.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Accounting Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Accounting Categories](actions/get-all-accounting-categories.md) | read | Retrieves accounting categories from Mews. |

### Age Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Age Categories](actions/get-all-age-categories.md) | read | Retrieves age categories from Mews. |

### Business Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Business Segments](actions/get-all-business-segments.md) | read | Retrieves business segments from Mews. |

### Cashier

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Cashiers](actions/get-all-cashiers.md) | read | Retrieves cashiers from Mews. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Companies](actions/get-all-companies.md) | read | Retrieves companies from Mews. |

### Counter

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Counters](actions/get-all-counters.md) | read | Retrieves counters from Mews. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Currencies](actions/get-all-currencies.md) | read | Retrieves currencies from Mews. |

### Department

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Departments](actions/get-all-departments.md) | read | Retrieves departments from Mews. |

### Enterprise Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Configuration](actions/get-configuration.md) | read | Retrieves enterprise configuration from Mews. |

### Exchange Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Exchange Rates](actions/get-all-exchange-rates.md) | read | Retrieves exchange rates from Mews. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Languages](actions/get-all-languages.md) | read | Retrieves languages from Mews. |

### Outlet

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Outlets](actions/get-all-outlets.md) | read | Retrieves outlets from Mews. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Resources](actions/get-all-resources.md) | read | Retrieves resources from Mews. |

### Resource Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Resource Categories](actions/get-all-resource-categories.md) | read | Retrieves resource categories from Mews. |

### Resource Feature

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Resource Features](actions/get-all-resource-features.md) | read | Retrieves resource features from Mews. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Services](actions/get-all-services.md) | read | Retrieves services from Mews. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Sources](actions/get-all-sources.md) | read | Retrieves reservation sources from Mews. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Add Task](actions/add-task.md) | create | Creates a new task in Mews. |
| [Get All Tasks](actions/get-all-tasks.md) | read | Retrieves tasks from Mews. |

### Tax Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Tax Environments](actions/get-all-tax-environments.md) | read | Retrieves tax environments from Mews. |

