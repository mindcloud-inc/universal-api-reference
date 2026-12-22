# eWeLink: Batch Update Device Or Group Status

Updates device or group statuses in batch in eWeLink.

```
POST https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/batch-update-device-or-group-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eWeLink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/batch-update-device-or-group-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/batch-update-device-or-group-status/run', {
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
      "respList": [
        {
          "error": 1,
          "id": "string",
          "type": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `respList[].error` | number |  |
| `respList[].id` | string |  |
| `respList[].type` | number |  |

## Native endpoint

Through the native eWeLink API, this operation is `POST /v2/device/thing/batch-status` (base URL `https://{{credentials.authorizeRequest.region}}-apia.coolkit.cc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/batch-update-device-or-group-status.md) for the provider-specific parameters and requirements.

