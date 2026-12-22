# Form.io: Get Role

Retrieves a role from your Form.io project.

```
POST https://connect.mindcloud.co/v2/universal/apps/formio/actions/get-role/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Form.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formio/actions/get-role/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formio/actions/get-role/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Form.io role ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "admin": true,
      "created": "string",
      "default": true,
      "description": "string",
      "machineName": "Ava Chen",
      "modified": "string",
      "project": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `admin` | boolean |  |
| `created` | string |  |
| `default` | boolean |  |
| `description` | string |  |
| `machineName` | string |  |
| `modified` | string |  |
| `project` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Form.io API, this operation is `GET /role/:id` (base URL `https://neabnzbnvbushtk.form.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-role.md) for the provider-specific parameters and requirements.

