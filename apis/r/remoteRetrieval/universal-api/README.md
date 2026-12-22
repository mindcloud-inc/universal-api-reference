# <img src="https://images.mindcloud.co/apps/icons/remote-retrieval_1775577531678.png" alt="Remote Retrieval logo" width="28" height="28"> Remote Retrieval: Universal API

Remote Retrieval helps IT, HR, and operations teams recover company-owned devices from remote employees through secure equipment-return logistics, order tracking, company details, and device-pricing APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/remoteRetrieval/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.remoteretrieval.com
- **Vendor API docs:** https://www.remoteretrieval.com/api-integration

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate User](actions/validate-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/remoteRetrieval/actions/validate-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Details](actions/get-company-details.md) | read | Retrieves company details from Remote Retrieval. |

### Device Price

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device Prices](actions/get-device-prices.md) | read | Retrieves device prices from Remote Retrieval. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Validate User](actions/validate-user.md) | read | Validates a user in Remote Retrieval. |

