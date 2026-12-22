# BASIC: Report a user connection to this project

Records a user connection in a BASIC project.

```
POST https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/report-a-user-connection-to-this-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BASIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/report-a-user-connection-to-this-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/report-a-user-connection-to-this-project/run', {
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
      "ok": true,
      "pds_url": "https://example.com",
      "user_did": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ok` | boolean |  |
| `pds_url` | string |  |
| `user_did` | string |  |

## Native endpoint

Through the native BASIC API, this operation is `POST /project/{id}/user/connect` (base URL `https://api.basic.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/report-a-user-connection-to-this-project.md) for the provider-specific parameters and requirements.

