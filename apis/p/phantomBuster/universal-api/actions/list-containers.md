# PhantomBuster: List Containers

Retrieves containers from PhantomBuster.

```
POST https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/list-containers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PhantomBuster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/list-containers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/list-containers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | string | yes | Id of the agent to fetch containers from. |
| `beforeEndedAt` | string | no |  |
| `mode` | list | no | One of: `all`, `finalized`. |
| `withRuntimeEvents` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "containers": [
        {}
      ],
      "maxLimitReached": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `containers` | array<object> |  |
| `maxLimitReached` | boolean |  |

## Native endpoint

Through the native PhantomBuster API, this operation is `GET /containers/fetch-all` (base URL `https://api.phantombuster.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-containers.md) for the provider-specific parameters and requirements.

