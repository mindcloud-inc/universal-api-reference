# Doyle HCM: Get dashboard

Retrieves the current admin dashboard definition from Doyle HCM.

```
POST https://connect.mindcloud.co/v2/universal/apps/doyleHCM/actions/get-dashboard/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Doyle HCM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/doyleHCM/actions/get-dashboard/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/doyleHCM/actions/get-dashboard/run', {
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
      "items": [
        {}
      ],
      "type": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> | Dashboard widgets returned for the authenticated Doyle HCM user. |
| `type` | number | Dashboard payload type identifier. |

## Native endpoint

Through the native Doyle HCM API, this operation is `GET /wep/dashboard` (base URL `https://api.worklio.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-dashboard.md) for the provider-specific parameters and requirements.

