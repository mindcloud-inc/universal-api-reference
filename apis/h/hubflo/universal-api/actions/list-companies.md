# Hubflo: List Companies

Retrieves all company records from Hubflo.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubflo/actions/list-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hubflo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubflo/actions/list-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubflo/actions/list-companies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | string | no |  |
| `name` | string | no |  |
| `ownerId` | string | no |  |
| `page` | number | no |  |
| `parentId` | string | no |  |
| `projectId` | string | no |  |
| `perPage` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "business_description": "string",
      "city": "string",
      "country": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "hubspot_id": "string",
      "id": "string",
      "name": "Ava Chen",
      "owner_id": "string",
      "parent_id": "string",
      "postal_code": "string",
      "siret": "string",
      "staff": "string",
      "state": "string",
      "tags": [
        "string"
      ],
      "url_linkedin": "https://example.com",
      "vat_number": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `business_description` | string |  |
| `city` | string |  |
| `country` | string |  |
| `created_at` | date |  |
| `email` | string |  |
| `hubspot_id` | string |  |
| `id` | string |  |
| `name` | string |  |
| `owner_id` | string |  |
| `parent_id` | string |  |
| `postal_code` | string |  |
| `siret` | string |  |
| `staff` | string |  |
| `state` | string |  |
| `tags` | array<string> |  |
| `url_linkedin` | string |  |
| `vat_number` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Hubflo API, this operation is `GET /companies` (base URL `https://app.hubflo.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-companies.md) for the provider-specific parameters and requirements.

