# Aqara Home for KR: List Devices

Retrieves devices from Aqara Home for KR.

```
POST https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForKR/actions/list-devices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aqara Home for KR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForKR/actions/list-devices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForKR/actions/list-devices/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dids[]` | array<string> | no | Device ID array. Up to 100 device IDs can be queried at a time. |
| `positionId` | string | no | Position ID. Leave empty to query all devices under the user. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pageNum` | number | no | Page number. Default is 1. Default: `1`. |
| `pageSize` | number | no | Number of items per page. Default is 50. Default: `50`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createTime": 1,
      "deviceName": "Ava Chen",
      "did": "string",
      "firmwareVersion": "string",
      "model": "string",
      "modelType": 1,
      "parentDid": "string",
      "positionId": "string",
      "state": 1,
      "success": true,
      "timeZone": "string",
      "totalCount": 1,
      "updateTime": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createTime` | number |  |
| `deviceName` | string |  |
| `did` | string |  |
| `firmwareVersion` | string |  |
| `model` | string |  |
| `modelType` | number |  |
| `parentDid` | string |  |
| `positionId` | string |  |
| `state` | number |  |
| `success` | boolean |  |
| `timeZone` | string |  |
| `totalCount` | number |  |
| `updateTime` | number |  |

## Native endpoint

Through the native Aqara Home for KR API, this operation is `POST v3.0/open/api` (base URL `https://open-kr.aqara.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-devices.md) for the provider-specific parameters and requirements.

