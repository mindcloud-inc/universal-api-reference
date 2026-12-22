# Oneflow: Get Template Type

Retrieves template type details from Oneflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneflow/actions/get-template-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Oneflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneflow/actions/get-template-type/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneflow/actions/get-template-type/run', {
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
| `id` | string | yes | The Oneflow template type ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": {},
      "active": true,
      "created_time": "string",
      "data_fields": [
        {}
      ],
      "description": "string",
      "extension_type": "string",
      "id": 1,
      "name": "Ava Chen",
      "updated_time": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links` | object |  |
| `active` | boolean |  |
| `created_time` | string |  |
| `data_fields` | array<object> |  |
| `description` | string |  |
| `extension_type` | string |  |
| `id` | number |  |
| `name` | string |  |
| `updated_time` | string |  |

## Native endpoint

Through the native Oneflow API, this operation is `GET /template_types/:id` (base URL `https://api.oneflow.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template-type.md) for the provider-specific parameters and requirements.

