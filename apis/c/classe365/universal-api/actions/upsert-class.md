# Classe365: Upsert Class

Creates or updates a class in Classe365.

```
POST https://connect.mindcloud.co/v2/universal/apps/classe365/actions/upsert-class/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Classe365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classe365/actions/upsert-class/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/classe365/actions/upsert-class/run', {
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
| `code` | string | no | Class code. |
| `department_id` | string | no | Department id. |
| `name` | string | no | Class name. |
| `type` | string | no | Fixed value class. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "departmentId": 1,
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `departmentId` | number |  |
| `id` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Classe365 API, this operation is `POST /rest/academic` (base URL `https://{{credentials.username}}.classe365.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upsert-class.md) for the provider-specific parameters and requirements.

