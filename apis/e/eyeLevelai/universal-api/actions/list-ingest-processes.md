# EyeLevel.ai: List Ingest Processes

Retrieves ingest processes from EyeLevel.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/eyeLevelai/actions/list-ingest-processes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EyeLevel.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eyeLevelai/actions/list-ingest-processes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eyeLevelai/actions/list-ingest-processes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `n` | number | no | The maximum number of returned processes. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "processes": [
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
| `processes` | array<object> | Available ingest processes. |

## Native endpoint

Through the native EyeLevel.ai API, this operation is `GET /ingest` (base URL `https://api.groundx.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ingest-processes.md) for the provider-specific parameters and requirements.

