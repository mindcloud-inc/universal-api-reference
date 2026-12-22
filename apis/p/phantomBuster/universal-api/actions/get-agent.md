# PhantomBuster: Get Agent

Retrieves an agent from PhantomBuster.

```
POST https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-agent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PhantomBuster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-agent/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-agent/run', {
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
| `id` | string | yes | The PhantomBuster agent ID to fetch. |
| `withAgentObject` | string | no |  |
| `withCode` | string | no |  |
| `withManifest` | string | no |  |
| `withSlaves` | string | no |  |
| `withSubSlaves` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "fileMgmt": "string",
      "id": "string",
      "launchType": "string",
      "nbLaunches": 1,
      "orgS3Folder": "string",
      "s3Folder": "string",
      "updatedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `fileMgmt` | string |  |
| `id` | string |  |
| `launchType` | string |  |
| `nbLaunches` | number |  |
| `orgS3Folder` | string |  |
| `s3Folder` | string |  |
| `updatedAt` | number |  |

## Native endpoint

Through the native PhantomBuster API, this operation is `GET /agents/fetch` (base URL `https://api.phantombuster.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agent.md) for the provider-specific parameters and requirements.

