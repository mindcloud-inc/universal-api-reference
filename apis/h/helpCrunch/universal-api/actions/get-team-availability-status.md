# HelpCrunch: Get Team Availability Status

Retrieves team availability status from HelpCrunch.

```
POST https://connect.mindcloud.co/v2/universal/apps/helpCrunch/actions/get-team-availability-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HelpCrunch `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpCrunch/actions/get-team-availability-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helpCrunch/actions/get-team-availability-status/run', {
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
      "chatEnabled": true,
      "domain": "string",
      "id": 1,
      "teamOnline": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chatEnabled` | boolean |  |
| `domain` | string |  |
| `id` | number |  |
| `teamOnline` | boolean |  |

## Native endpoint

Through the native HelpCrunch API, this operation is `GET /organization` (base URL `https://api.helpcrunch.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-team-availability-status.md) for the provider-specific parameters and requirements.

