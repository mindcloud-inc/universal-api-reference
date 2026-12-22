# Testomato: Get test

Retrieves a test from Testomato.

```
POST https://connect.mindcloud.co/v2/universal/apps/testomato/actions/get-test/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Testomato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testomato/actions/get-test/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testomato/actions/get-test/run', {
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
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "areaId": "string",
      "enabled": true,
      "flags": [
        "string"
      ],
      "id": "string",
      "name": "Ava Chen",
      "notice": "string",
      "options": {},
      "response": {},
      "run": "string",
      "status": {},
      "templateId": "string",
      "templateVars": [
        "string"
      ],
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `areaId` | string |  |
| `enabled` | boolean |  |
| `flags` | array<string> |  |
| `id` | string |  |
| `name` | string |  |
| `notice` | string |  |
| `options` | object |  |
| `response` | object |  |
| `run` | string |  |
| `status` | object |  |
| `templateId` | string |  |
| `templateVars` | array<string> |  |
| `type` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Testomato API, this operation is `GET /tests/:id` (base URL `https://testomato.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-test.md) for the provider-specific parameters and requirements.

