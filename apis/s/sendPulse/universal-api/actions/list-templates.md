# SendPulse: List Templates

Retrieves a list of templates from SendPulse.

```
POST https://connect.mindcloud.co/v2/universal/apps/sendPulse/actions/list-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SendPulse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendPulse/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendPulse/actions/list-templates/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "category_info": [
        [
          "string"
        ]
      ],
      "created": "string",
      "id": "string",
      "is_structure": true,
      "lang": "string",
      "name": "Ava Chen",
      "name_slug": "Ava Chen",
      "owner": "string",
      "preview": "string",
      "real_id": 1,
      "tags": [
        [
          "string"
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `category_info[]` | array |  |
| `created` | string |  |
| `id` | string |  |
| `is_structure` | boolean |  |
| `lang` | string |  |
| `name` | string |  |
| `name_slug` | string |  |
| `owner` | string |  |
| `preview` | string |  |
| `real_id` | number |  |
| `tags[]` | array |  |

## Native endpoint

Through the native SendPulse API, this operation is `GET /templates` (base URL `https://api.sendpulse.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-templates.md) for the provider-specific parameters and requirements.

