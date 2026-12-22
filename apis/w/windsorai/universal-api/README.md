# <img src="https://images.mindcloud.co/apps/icons/favicon-1-1_1775158433348.png" alt="Windsor.ai logo" width="28" height="28"> Windsor.ai: Universal API

Access linked-account metadata and connector data from Windsor.ai's analytics ETL platform.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/windsorai/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://windsor.ai/
- **Vendor API docs:** https://windsor.ai/api-documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Co-User Linked Accounts](actions/list-co-user-linked-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/windsorai/actions/list-co-user-linked-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounts For All Data Sources](actions/list-accounts-for-all-data-sources.md) | read | Retrieves connected accounts across all Windsor.ai data sources. |
| [List Co-User Linked Accounts](actions/list-co-user-linked-accounts.md) | read | Retrieves co-user linked accounts from Windsor.ai. |

### Connectors

| Action | Operation | Description |
| --- | --- | --- |
| [List Connectors](actions/list-connectors.md) | read | Retrieves available connectors from Windsor.ai. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves workspace custom fields from Windsor.ai. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Compare Multiple Platforms](actions/compare-multiple-platforms.md) | read | Retrieves cross-platform connector data from Windsor.ai. |
| [Get Connector Data](actions/get-connector-data.md) | read | Retrieves report data from one Windsor.ai connector. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Authorization Link For A Single Data Source](actions/generate-authorization-link-for-a-single-data-source.md) | read | Generates a Windsor.ai authorization link for one data source. |
| [Generate Authorization Link For Any Data Source](actions/generate-authorization-link-for-any-data-source.md) | read | Generates a Windsor.ai authorization link for any data source. |

