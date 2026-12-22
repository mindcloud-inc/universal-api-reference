# Rulebricks: List Rule Tests

Retrieves tests for a Rulebricks rule.

```
POST https://connect.mindcloud.co/v2/universal/apps/rulebricks/actions/list-rule-tests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rulebricks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rulebricks/actions/list-rule-tests/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rulebricks/actions/list-rule-tests/run', {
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
| `slug` | string | yes | Unique slug of the rule whose tests should be listed |

## Response

```json
{
  "success": true,
  "data": [
    {
      "critical": true,
      "id": "string",
      "name": "Ava Chen",
      "request": {},
      "response": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `critical` | boolean | Whether the test is critical |
| `id` | string | Rule test ID |
| `name` | string | Rule test name |
| `request` | object | Rule test request object |
| `response` | object | Rule test response object |

## Native endpoint

Through the native Rulebricks API, this operation is `GET /admin/rules/:slug/tests` (base URL `https://rulebricks.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-rule-tests.md) for the provider-specific parameters and requirements.

