# <img src="https://images.mindcloud.co/apps/icons/bridge-interactive-platform_1776947664597.png" alt="Bridge Interactive Platform logo" width="28" height="28"> Bridge Interactive Platform: Universal API

Access Bridge Interactive listing data through the Bridge Web API and RESO Web API. This app covers the officially documented read surfaces for listings, agents, offices, open houses, members, properties, and lookup metadata.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bridgeInteractivePlatform/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bridgedataoutput.com/
- **Vendor API docs:** https://bridgedataoutput.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List agents](actions/list-agents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgeInteractivePlatform/actions/list-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataset": "test"
  }
}'
```

## Actions (17)

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get open house](actions/get-open-house.md) | read | Retrieves an open house from Bridge Interactive Platform. |
| [Get open house (OData)](actions/get-open-house-o-data.md) | read | Retrieves an open house from Bridge Interactive Platform. |
| [List open houses](actions/list-open-houses.md) | read | Retrieves open house records from Bridge Interactive Platform. |
| [List open houses (OData)](actions/list-open-houses-o-data.md) | read | Retrieves open house records from Bridge Interactive Platform. |

### Offices

| Action | Operation | Description |
| --- | --- | --- |
| [Get office](actions/get-office.md) | read | Retrieves an office from Bridge Interactive Platform. |
| [Get office (OData)](actions/get-office-o-data.md) | read | Retrieves an office from Bridge Interactive Platform. |
| [List offices](actions/list-offices.md) | read | Retrieves office records from Bridge Interactive Platform. |
| [List offices (OData)](actions/list-offices-o-data.md) | read | Retrieves office records from Bridge Interactive Platform. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get listing](actions/get-listing.md) | read | Retrieves a listing from Bridge Interactive Platform. |
| [Get property (OData)](actions/get-property-o-data.md) | read | Retrieves a property from Bridge Interactive Platform. |
| [List listings](actions/list-listings.md) | read | Retrieves listing records from Bridge Interactive Platform. |
| [List lookups (OData)](actions/list-lookups-o-data.md) | read | Retrieves lookup records from Bridge Interactive Platform. |
| [List properties (OData)](actions/list-properties-o-data.md) | read | Retrieves property records from Bridge Interactive Platform. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get agent](actions/get-agent.md) | read | Retrieves an agent from Bridge Interactive Platform. |
| [Get member (OData)](actions/get-member-o-data.md) | read | Retrieves a member from Bridge Interactive Platform. |
| [List agents](actions/list-agents.md) | read | Retrieves agent records from Bridge Interactive Platform. |
| [List members (OData)](actions/list-members-o-data.md) | read | Retrieves member records from Bridge Interactive Platform. |

