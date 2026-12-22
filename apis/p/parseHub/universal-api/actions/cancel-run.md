# ParseHub: Cancel Run



```
POST https://connect.mindcloud.co/v2/universal/apps/parseHub/actions/cancel-run/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ParseHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parseHub/actions/cancel-run/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "runToken": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/parseHub/actions/cancel-run/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "runToken": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `runToken` | string | yes | The ParseHub token of the run to cancel. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dataReady": true,
      "endTime": "string",
      "md5sum": "string",
      "pages": 1,
      "projectToken": "string",
      "runToken": "string",
      "startTemplate": "string",
      "startTime": "string",
      "startUrl": "https://example.com",
      "startValue": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataReady` | boolean |  |
| `endTime` | string |  |
| `md5sum` | string |  |
| `pages` | number |  |
| `projectToken` | string |  |
| `runToken` | string |  |
| `startTemplate` | string |  |
| `startTime` | string |  |
| `startUrl` | string |  |
| `startValue` | string |  |
| `status` | string |  |

## Native endpoint

Through the native ParseHub API, this operation is `POST /runs/{run_token}/cancel` (base URL `https://www.parsehub.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-run.md) for the provider-specific parameters and requirements.

