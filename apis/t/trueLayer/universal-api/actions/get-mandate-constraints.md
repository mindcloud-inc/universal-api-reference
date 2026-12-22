# TrueLayer: Get Mandate Constraints

Retrieves mandate constraints from TrueLayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/get-mandate-constraints/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TrueLayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/get-mandate-constraints/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/get-mandate-constraints/run', {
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
| `id` | string | yes | TrueLayer mandate ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "expires_at": "string",
      "id": "string",
      "maximum_individual_amount": {},
      "periodic_limits": [
        {}
      ],
      "valid_from": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expires_at` | string |  |
| `id` | string |  |
| `maximum_individual_amount` | object |  |
| `periodic_limits` | array<object> |  |
| `valid_from` | string |  |

## Native endpoint

Through the native TrueLayer API, this operation is `GET /v3/mandates/:id/constraints` (base URL `https://api.truelayer-sandbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-mandate-constraints.md) for the provider-specific parameters and requirements.

