# Sigma: Get Connection Path



```
POST https://connect.mindcloud.co/v2/universal/apps/sigma/actions/get-connection-path/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sigma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sigma/actions/get-connection-path/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inodeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sigma/actions/get-connection-path/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inodeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inodeId` | string | yes | Sigma inodeId. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "connectionId": "string",
      "path": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `connectionId` | string | Sigma connection identifier |
| `path` | array<string> | Fully qualified connection path |

## Native endpoint

Through the native Sigma API, this operation is `GET /v2/connections/paths/{inodeId}` (base URL `https://aws-api.sigmacomputing.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-connection-path.md) for the provider-specific parameters and requirements.

