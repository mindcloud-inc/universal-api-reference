# OneDesk: Get Organization Lifecycle Status

Retrieves organization lifecycle status from OneDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneDesk/actions/get-organization-lifecycle-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneDesk/actions/get-organization-lifecycle-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneDesk/actions/get-organization-lifecycle-status/run', {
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
      "externalId": "string",
      "iconColor": 1,
      "iconStyleName": "Ava Chen",
      "name": "Ava Chen",
      "state": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `externalId` | string |  |
| `iconColor` | number |  |
| `iconStyleName` | string |  |
| `name` | string |  |
| `state` | string |  |
| `type` | string |  |

## Native endpoint

Through the native OneDesk API, this operation is `GET /rest/public/organization/lifecycleStatus` (base URL `https://app.onedesk.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-lifecycle-status.md) for the provider-specific parameters and requirements.

