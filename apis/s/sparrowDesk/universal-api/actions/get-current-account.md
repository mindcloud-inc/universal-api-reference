# SparrowDesk: Get Current Account

Retrieves the current account from SparrowDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/sparrowDesk/actions/get-current-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SparrowDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sparrowDesk/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sparrowDesk/actions/get-current-account/run', {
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
      "companyName": "Ava Chen",
      "domain": "string",
      "id": 1,
      "language": "string",
      "name": "Ava Chen",
      "timeZone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyName` | string | Company display name. |
| `domain` | string | Workspace domain. |
| `id` | number | Account ID. |
| `language` | string | Workspace language. |
| `name` | string | Workspace name. |
| `timeZone` | string | Workspace time zone. |

## Native endpoint

Through the native SparrowDesk API, this operation is `GET /me` (base URL `https://api.sparrowdesk.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-account.md) for the provider-specific parameters and requirements.

