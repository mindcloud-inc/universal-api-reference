# Strale: Get Solution

Retrieves a solution from Strale.

```
POST https://connect.mindcloud.co/v2/universal/apps/strale/actions/get-solution/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Strale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/strale/actions/get-solution/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/strale/actions/get-solution/run', {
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
| `slug` | string | yes | Solution slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agentDescription": "string",
      "category": "string",
      "componentSumCents": 1,
      "description": "string",
      "geography": "string",
      "longDescription": "string",
      "marketingName": "Ava Chen",
      "name": "Ava Chen",
      "priceCents": 1,
      "slug": "string",
      "targetAudience": "string",
      "transparencyTag": "string",
      "valueTier": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agentDescription` | string | Search-oriented agent description. |
| `category` | string | Solution category. |
| `componentSumCents` | number | Combined price of component capabilities. |
| `description` | string | Short solution description. |
| `geography` | string | Geography scope. |
| `longDescription` | string | Detailed solution description. |
| `marketingName` | string | Optional marketing-facing name. |
| `name` | string | Solution name. |
| `priceCents` | number | Solution price in cents. |
| `slug` | string | Solution slug. |
| `targetAudience` | string | Primary target audience. |
| `transparencyTag` | string | Transparency classification. |
| `valueTier` | string | Provider value tier label. |

## Native endpoint

Through the native Strale API, this operation is `GET /v1/solutions/:slug` (base URL `https://api.strale.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-solution.md) for the provider-specific parameters and requirements.

