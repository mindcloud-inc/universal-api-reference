# Cerebras AI: List Endpoints

Retrieves endpoints from Cerebras AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/list-endpoints/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cerebras AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/list-endpoints/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/list-endpoints/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgName` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "endpoints": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `endpoints` | array<object> |  |

## Native endpoint

Through the native Cerebras AI API, this operation is `GET /management/v1/orgs/:orgName/endpoints` (base URL `https://api.cerebras.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-endpoints.md) for the provider-specific parameters and requirements.

