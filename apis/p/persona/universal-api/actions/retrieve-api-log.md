# Persona: Retrieve API Log



```
POST https://connect.mindcloud.co/v2/universal/apps/persona/actions/retrieve-api-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Persona `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/persona/actions/retrieve-api-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "apiLogId": "rksqxwfebpxn"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/persona/actions/retrieve-api-log/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "apiLogId": "rksqxwfebpxn"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `apiLogId` | string | yes | API Log ID Example: `rksqxwfebpxn`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {},
      "id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | object |  |
| `id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Persona API, this operation is `GET /api-logs/[:api-log-id]` (base URL `https://api.withpersona.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-api-log.md) for the provider-specific parameters and requirements.

