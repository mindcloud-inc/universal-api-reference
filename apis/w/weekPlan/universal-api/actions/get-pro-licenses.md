# Week Plan: Get Pro Licenses



```
POST https://connect.mindcloud.co/v2/universal/apps/weekPlan/actions/get-pro-licenses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Week Plan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weekPlan/actions/get-pro-licenses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weekPlan/actions/get-pro-licenses/run', {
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
      "CreatedAt": "string",
      "Email": "ava@example.com",
      "ExpiresAt": "string",
      "LicenseId": 1,
      "UserId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CreatedAt` | string |  |
| `Email` | string |  |
| `ExpiresAt` | string |  |
| `LicenseId` | number |  |
| `UserId` | number |  |

## Native endpoint

Through the native Week Plan API, this operation is `GET users/pro_licenses` (base URL `https://api.weekplan.net/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pro-licenses.md) for the provider-specific parameters and requirements.

