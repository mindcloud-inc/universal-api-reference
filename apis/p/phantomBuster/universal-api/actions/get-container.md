# PhantomBuster: Get Container

Retrieves a container from PhantomBuster.

```
POST https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-container/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PhantomBuster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-container/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-container/run', {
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
| `id` | string | yes | The PhantomBuster container ID to fetch. |
| `withNewerAndOlderContainerId` | string | no |  |
| `withOutput` | string | no |  |
| `withResultObject` | string | no |  |
| `withRuntimeEvents` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "endedAt": 1,
      "endType": "string",
      "exitCode": 1,
      "id": "string",
      "launchedAt": 1,
      "launchType": "string",
      "newerContainerId": "string",
      "olderContainerId": "string",
      "output": "string",
      "resultObject": "string",
      "retryNumber": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number |  |
| `endedAt` | number |  |
| `endType` | string |  |
| `exitCode` | number |  |
| `id` | string |  |
| `launchedAt` | number |  |
| `launchType` | string |  |
| `newerContainerId` | string |  |
| `olderContainerId` | string |  |
| `output` | string |  |
| `resultObject` | string |  |
| `retryNumber` | number |  |
| `status` | string |  |

## Native endpoint

Through the native PhantomBuster API, this operation is `GET /containers/fetch` (base URL `https://api.phantombuster.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-container.md) for the provider-specific parameters and requirements.

