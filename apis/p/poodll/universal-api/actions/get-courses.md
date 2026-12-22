# Poodll: Get Courses

Retrieves course records from Poodll.

```
POST https://connect.mindcloud.co/v2/universal/apps/poodll/actions/get-courses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Poodll `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/poodll/actions/get-courses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/poodll/actions/get-courses/run', {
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
| `options` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categoryid": 1,
      "displayname": "Ava Chen",
      "fullname": "Ava Chen",
      "id": 1,
      "shortname": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categoryid` | number |  |
| `displayname` | string |  |
| `fullname` | string |  |
| `id` | number |  |
| `shortname` | string |  |

## Native endpoint

Through the native Poodll API, this operation is `POST {{credentials.baseUrl}}/webservice/rest/server.php` (base URL `{{credentials.baseUrl}}/webservice/rest/server.php`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-courses.md) for the provider-specific parameters and requirements.

