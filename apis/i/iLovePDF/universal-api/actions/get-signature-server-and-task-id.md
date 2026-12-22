# iLovePDF: Get Signature Server and Task ID

Creates a signature task and server assignment in iLovePDF.

```
POST https://connect.mindcloud.co/v2/universal/apps/iLovePDF/actions/get-signature-server-and-task-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a iLovePDF `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iLovePDF/actions/get-signature-server-and-task-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iLovePDF/actions/get-signature-server-and-task-id/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "remaining_credits": 1,
      "server": "string",
      "task": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `remaining_credits` | number |  |
| `server` | string |  |
| `task` | string |  |

## Native endpoint

Through the native iLovePDF API, this operation is `GET /start/sign` (base URL `https://api.ilovepdf.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-signature-server-and-task-id.md) for the provider-specific parameters and requirements.

