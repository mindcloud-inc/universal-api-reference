# Common Ninja: Get Widget Type

Retrieves a widget type from Common Ninja.

```
POST https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/get-widget-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Common Ninja `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/get-widget-type/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/get-widget-type/run', {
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
| `id` | string | yes | The widget type ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "buttonText": "string",
      "categories": [
        "string"
      ],
      "id": "string",
      "logo": "string",
      "name": "Ava Chen",
      "promotionImage": "string",
      "slug": "string",
      "teaser": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `buttonText` | string |  |
| `categories` | array<string> |  |
| `id` | string |  |
| `logo` | string |  |
| `name` | string |  |
| `promotionImage` | string |  |
| `slug` | string |  |
| `teaser` | string |  |

## Native endpoint

Through the native Common Ninja API, this operation is `GET /widget-types/:id` (base URL `https://api.commoninja.com/platform/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-widget-type.md) for the provider-specific parameters and requirements.

