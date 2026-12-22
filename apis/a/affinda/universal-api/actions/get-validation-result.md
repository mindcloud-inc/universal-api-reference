# Affinda: Get specific validation result

Retrieves a specific validation result from Affinda.

```
POST https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-validation-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Affinda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-validation-result/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-validation-result/run', {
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
| `id` | string | yes | Validation result's ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "annotations": [
        1
      ],
      "document": "string",
      "id": 1,
      "message": "string",
      "passed": true,
      "ruleSlug": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `annotations` | array<number> |  |
| `document` | string |  |
| `id` | number |  |
| `message` | string |  |
| `passed` | boolean |  |
| `ruleSlug` | string |  |

## Native endpoint

Through the native Affinda API, this operation is `GET /v3/validation_results/:id` (base URL `https://api.us1.affinda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-validation-result.md) for the provider-specific parameters and requirements.

