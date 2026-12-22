# Easy Redmine: Get Custom Field

Retrieves a custom field from Easy Redmine.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyRedmine/actions/get-custom-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Easy Redmine `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyRedmine/actions/get-custom-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyRedmine/actions/get-custom-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | ID of the custom field to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customizedType": "string",
      "fieldFormat": "string",
      "id": 1,
      "isRequired": true,
      "multiple": true,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customizedType` | string |  |
| `fieldFormat` | string |  |
| `id` | number |  |
| `isRequired` | boolean |  |
| `multiple` | boolean |  |
| `name` | string |  |

## Native endpoint

Through the native Easy Redmine API, this operation is `GET /custom_fields/:id.json` (base URL `https://3f73561b8b.bigus-e5.easy8.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-custom-field.md) for the provider-specific parameters and requirements.

