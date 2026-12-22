# xMatters: Delete a device

Deletes a device from your xMatters instance.

```
POST https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/delete-a-device/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a xMatters `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/delete-a-device/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/delete-a-device/run', {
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
| `deviceId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "defaultDevice": true,
      "delay": 1,
      "description": "string",
      "deviceType": "string",
      "externallyOwned": true,
      "id": "string",
      "links": {
        "self": "https://example.com"
      },
      "name": "Ava Chen",
      "owner": {
        "id": "string",
        "links": {
          "self": "https://example.com"
        },
        "targetName": "Ava Chen"
      },
      "phoneNumber": "string",
      "priorityThreshold": "string",
      "recipientType": "string",
      "sequence": 1,
      "status": "string",
      "targetName": "Ava Chen",
      "testStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `defaultDevice` | boolean |  |
| `delay` | number |  |
| `description` | string |  |
| `deviceType` | string |  |
| `externallyOwned` | boolean |  |
| `id` | string |  |
| `links.self` | string |  |
| `name` | string |  |
| `owner.id` | string |  |
| `owner.links.self` | string |  |
| `owner.targetName` | string |  |
| `phoneNumber` | string |  |
| `priorityThreshold` | string |  |
| `recipientType` | string |  |
| `sequence` | number |  |
| `status` | string |  |
| `targetName` | string |  |
| `testStatus` | string |  |

## Native endpoint

Through the native xMatters API, this operation is `DELETE devices/{deviceId}` (base URL `https://mindcloud.xmatters.com/api/xm/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-a-device.md) for the provider-specific parameters and requirements.

