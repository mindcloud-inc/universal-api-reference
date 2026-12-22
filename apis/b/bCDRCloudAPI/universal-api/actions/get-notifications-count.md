# BCDR Cloud: Get Notifications Count



```
POST https://connect.mindcloud.co/v2/universal/apps/bCDRCloudAPI/actions/get-notifications-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BCDR Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bCDRCloudAPI/actions/get-notifications-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bCDRCloudAPI/actions/get-notifications-count/run', {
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
      "count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Current notification count returned by the endpoint. |

## Native endpoint

Through the native BCDR Cloud API, this operation is `POST /getnotificationscount` (base URL `https://console1.bdrshield.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-notifications-count.md) for the provider-specific parameters and requirements.

