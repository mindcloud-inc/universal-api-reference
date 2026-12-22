# Strale: Get Capability

Retrieves a capability from Strale.

```
POST https://connect.mindcloud.co/v2/universal/apps/strale/actions/get-capability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Strale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/strale/actions/get-capability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/strale/actions/get-capability/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | yes | Capability slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "dataSource": "string",
      "description": "string",
      "geography": "string",
      "isFreeTier": true,
      "name": "Ava Chen",
      "priceCents": 1,
      "slug": "string",
      "transparencyTag": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | Capability category. |
| `dataSource` | string | Primary data source description. |
| `description` | string | Capability description. |
| `geography` | string | Geography scope. |
| `isFreeTier` | boolean | Whether the capability is available in a free tier. |
| `name` | string | Capability name. |
| `priceCents` | number | Capability price in cents. |
| `slug` | string | Capability slug. |
| `transparencyTag` | string | Transparency classification. |

## Native endpoint

Through the native Strale API, this operation is `GET /v1/capabilities/:slug` (base URL `https://api.strale.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-capability.md) for the provider-specific parameters and requirements.

