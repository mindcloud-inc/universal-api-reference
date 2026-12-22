# Aqara Home for KR: List Gateway Subdevices

Retrieves subdevices for a gateway in Aqara Home for KR.

```
POST https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForKR/actions/list-gateway-subdevices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aqara Home for KR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForKR/actions/list-gateway-subdevices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "did": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForKR/actions/list-gateway-subdevices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "did": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `did` | string | yes | Gateway ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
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
      "updateTime": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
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
| `updateTime` | number |  |

## Native endpoint

Through the native Aqara Home for KR API, this operation is `POST v3.0/open/api` (base URL `https://open-kr.aqara.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-gateway-subdevices.md) for the provider-specific parameters and requirements.

