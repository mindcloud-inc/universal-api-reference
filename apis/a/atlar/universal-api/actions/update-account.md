# Atlar: Update account

Updates an existing account in Atlar.

```
POST https://connect.mindcloud.co/v2/universal/apps/atlar/actions/update-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Atlar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atlar/actions/update-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/atlar/actions/update-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string<string> | yes |  |
| `If_Match` | string<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "affiliationId": "string",
      "alias": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "entityId": "string",
      "etag": "string",
      "externalId": "string",
      "fictive": true,
      "id": "string",
      "identifiers": [
        {}
      ],
      "market": "string",
      "metadata": {},
      "name": "Ava Chen",
      "organizationId": "string",
      "paymentOptions": {},
      "routing": [
        {}
      ],
      "status": "string",
      "thirdPartyId": "string",
      "type": "string",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliationId` | string |  |
| `alias` | string |  |
| `created` | date |  |
| `currency` | string |  |
| `entityId` | string |  |
| `etag` | string |  |
| `externalId` | string |  |
| `fictive` | boolean |  |
| `id` | string |  |
| `identifiers` | array<object> |  |
| `market` | string |  |
| `metadata` | object |  |
| `name` | string |  |
| `organizationId` | string |  |
| `paymentOptions` | object |  |
| `routing` | array<object> |  |
| `status` | string |  |
| `thirdPartyId` | string |  |
| `type` | string |  |
| `version` | number |  |

## Native endpoint

Through the native Atlar API, this operation is `PATCH /financial-data/v2/accounts/{id}` (base URL `https://api.atlar.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-account.md) for the provider-specific parameters and requirements.

