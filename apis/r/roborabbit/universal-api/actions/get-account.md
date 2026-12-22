# Roborabbit: Get Account

Retrieves account status and quota usage from Roborabbit.

```
POST https://connect.mindcloud.co/v2/universal/apps/roborabbit/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Roborabbit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/roborabbit/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/roborabbit/actions/get-account/run', {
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
      "apiQuota": 1,
      "apiUsage": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "plan": "string",
      "uid": "string",
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiQuota` | number |  |
| `apiUsage` | number |  |
| `createdAt` | date |  |
| `plan` | string |  |
| `uid` | string |  |
| `workspace` | string |  |

## Native endpoint

Through the native Roborabbit API, this operation is `GET /v1/account` (base URL `https://api.roborabbit.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

