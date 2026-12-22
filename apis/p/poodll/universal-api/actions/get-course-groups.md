# Poodll: Get Course Groups

Retrieves groups from a Poodll course.

```
POST https://connect.mindcloud.co/v2/universal/apps/poodll/actions/get-course-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Poodll `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/poodll/actions/get-course-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "courseid": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/poodll/actions/get-course-groups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "courseid": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `courseid` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "courseid": 1,
      "description": "string",
      "id": 1,
      "name": "Ava Chen",
      "participation": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `courseid` | number |  |
| `description` | string |  |
| `id` | number |  |
| `name` | string |  |
| `participation` | boolean |  |

## Native endpoint

Through the native Poodll API, this operation is `POST {{credentials.baseUrl}}/webservice/rest/server.php` (base URL `{{credentials.baseUrl}}/webservice/rest/server.php`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-course-groups.md) for the provider-specific parameters and requirements.

