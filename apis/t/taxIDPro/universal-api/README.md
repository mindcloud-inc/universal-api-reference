# <img src="https://images.mindcloud.co/apps/icons/tax-id-pro-icon_1777931134903.png" alt="Tax ID Pro logo" width="28" height="28"> Tax ID Pro: Universal API

Validate individual, entity, and VAT tax identification numbers across more than 100 countries using the Tax ID Pro API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/taxIDPro/latest
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://taxid.pro/
- **Vendor API docs:** https://taxid.pro/docs/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Tax ID](actions/validate-tax-id.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/taxIDPro/actions/validate-tax-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "country": "string",
    "tin": "string"
  }
}'
```

## Actions (2)

### Tax Id Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Tax ID](actions/validate-tax-id.md) | read | Retrieves a tax ID validation from Tax ID Pro. |

### Tax Id Validation Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Validate Tax IDs](actions/batch-validate-tax-ids.md) | create | Creates batch tax ID validations in Tax ID Pro. |

