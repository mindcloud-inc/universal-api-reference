# Classe365: Get Academic Item

Retrieves an academic item from Classe365 by type and ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/classe365/actions/get-academic-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Classe365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classe365/actions/get-academic-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/classe365/actions/get-academic-item/run', {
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
| `id` | string | no | Academic entity id to fetch. |
| `type` | string | no | Entity type such as class, section, or subject. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "classCode": "string",
      "classId": "string",
      "className": "Ava Chen",
      "departmentId": 1,
      "departmentName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `classCode` | string |  |
| `classId` | string |  |
| `className` | string |  |
| `departmentId` | number |  |
| `departmentName` | string |  |

## Native endpoint

Through the native Classe365 API, this operation is `GET /rest/getAcademicDataForParticular` (base URL `https://{{credentials.username}}.classe365.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-academic-item.md) for the provider-specific parameters and requirements.

