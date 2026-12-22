# Zoho Assist: List Unattended Groups

Lists existing unattended computer groups in Zoho Assist.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoAssist/actions/list-unattended-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Assist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoAssist/actions/list-unattended-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "departmentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoAssist/actions/list-unattended-groups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "departmentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `departmentId` | string | yes | Department in which the group exists. |
| `q` | string | no | Optional name filter for groups. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "computerCount": 1,
      "createdBy": "string",
      "groupId": "string",
      "groupName": "Ava Chen",
      "options": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `computerCount` | number |  |
| `createdBy` | string |  |
| `groupId` | string |  |
| `groupName` | string |  |
| `options` | boolean |  |

## Native endpoint

Through the native Zoho Assist API, this operation is `GET /unattended_computer/group` (base URL `https://assist.zoho.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-unattended-groups.md) for the provider-specific parameters and requirements.

