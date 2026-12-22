# Zoho Assist: List Unattended Computers

Lists unattended computers configured in Zoho Assist.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoAssist/actions/list-unattended-computers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Assist `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoAssist/actions/list-unattended-computers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "departmentId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoAssist/actions/list-unattended-computers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "departmentId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `departmentId` | string | yes |  |
| `source` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addedBy": "string",
      "addedTime": "string",
      "deviceInfo": {},
      "displayName": "Ava Chen",
      "platformDetails": {},
      "resourceId": "string",
      "updatedTime": "string",
      "ursKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedBy` | string |  |
| `addedTime` | string |  |
| `deviceInfo` | object |  |
| `displayName` | string |  |
| `platformDetails` | object |  |
| `resourceId` | string |  |
| `updatedTime` | string |  |
| `ursKey` | string |  |

## Native endpoint

Through the native Zoho Assist API, this operation is `GET /devices` (base URL `https://assist.zoho.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-unattended-computers.md) for the provider-specific parameters and requirements.

