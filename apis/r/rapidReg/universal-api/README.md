# <img src="https://images.mindcloud.co/apps/icons/rapid-reg_1775159169729.png" alt="RapidReg logo" width="28" height="28"> RapidReg: Universal API

RapidReg API wrapper for account, registration, inventory, and brand management endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rapidReg/latest
- **Category:** Commerce
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.rapidreg.com/
- **Vendor API docs:** https://rapidreg.com/developers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rapidReg/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from RapidReg. |

### Brand

| Action | Operation | Description |
| --- | --- | --- |
| [List Brands](actions/list-brands.md) | read | Retrieves brands from RapidReg. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Items](actions/list-items.md) | read | Retrieves items from RapidReg. |

### Registration

| Action | Operation | Description |
| --- | --- | --- |
| [List Registrations](actions/list-registrations.md) | read | Retrieves registrations from RapidReg. |

