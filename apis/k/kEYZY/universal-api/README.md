# <img src="https://images.mindcloud.co/apps/icons/k-eyzy_1775575269548.png" alt="KEYZY logo" width="28" height="28"> KEYZY: Universal API

Manage software licenses, activations, and product access

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kEYZY/latest
- **Category:** Commerce
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.keyzy.io
- **Vendor API docs:** https://www.keyzy.io/docs/developers/rest-api/general-requirements/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Status Check](actions/get-status-check.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/get-status-check/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Activation

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Activation](actions/delete-activation.md) | delete | Deletes a license activation from KEYZY. |
| [List Activations](actions/list-activations.md) | read | Retrieves activations for a KEYZY license serial number. |
| [Update Activation](actions/update-activation.md) | update | Updates a license activation in KEYZY. |

### License

| Action | Operation | Description |
| --- | --- | --- |
| [Get License](actions/get-license.md) | read | Retrieves details for a specific KEYZY license. |
| [Register License](actions/register-license.md) | create | Registers a new customer to a KEYZY license. |
| [Update License SKU](actions/update-license-sku.md) | update | Updates the connected SKU for a KEYZY license. |
| [Update License Time](actions/update-license-time.md) | update | Updates start and end times for a KEYZY license. |
| [Upgrade License](actions/upgrade-license.md) | update | Upgrades a KEYZY license from another license. |
| [Validate License](actions/validate-license.md) | read | Validates a software license in KEYZY. |

### License File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Encrypted License File](actions/get-encrypted-license-file.md) | read | Validates a KEYZY license and retrieves an encrypted license file. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List License Products](actions/list-license-products.md) | read | Retrieves products related to a KEYZY license. |

### Registered Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Register Products](actions/list-register-products.md) | read | Checks serial eligibility and previews registered products in KEYZY. |
| [Update Register Products](actions/update-register-products.md) | update | Registers a KEYZY product to a licensee. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Status Check](actions/get-status-check.md) | read | Retrieves the current API server status from KEYZY. |

