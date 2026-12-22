# eWeLink: Get Device OTA Update Information

Retrieves device OTA update information from eWeLink.

```
POST https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/get-device-ota-update-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eWeLink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/get-device-ota-update-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/get-device-ota-update-information/run', {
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
      "otaInfoList": [
        {
          "binList": [
            {
              "digest": "string",
              "downloadUrl": "https://example.com",
              "name": "Ava Chen"
            }
          ],
          "deviceid": "string",
          "forceTime": "string",
          "type": "string",
          "version": "string"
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
| `otaInfoList[].binList[].digest` | string |  |
| `otaInfoList[].binList[].downloadUrl` | string |  |
| `otaInfoList[].binList[].name` | string |  |
| `otaInfoList[].deviceid` | string |  |
| `otaInfoList[].forceTime` | string |  |
| `otaInfoList[].type` | string |  |
| `otaInfoList[].version` | string |  |

## Native endpoint

Through the native eWeLink API, this operation is `POST /v2/device/ota/query` (base URL `https://{{credentials.authorizeRequest.region}}-apia.coolkit.cc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-device-ota-update-information.md) for the provider-specific parameters and requirements.

