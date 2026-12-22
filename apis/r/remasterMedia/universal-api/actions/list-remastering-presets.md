# RemasterMedia: List Remastering Presets

Retrieves remastering presets from RemasterMedia.

```
POST https://connect.mindcloud.co/v2/universal/apps/remasterMedia/actions/list-remastering-presets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RemasterMedia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/remasterMedia/actions/list-remastering-presets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/remasterMedia/actions/list-remastering-presets/run', {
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
      "categories": [
        {
          "presets": [
            {
              "definition_file": "string",
              "description": "string",
              "name": "Ava Chen",
              "title": "string",
              "updated_at": "2026-05-07T12:00:00.000Z"
            }
          ],
          "title": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categories` | array<object> | Preset categories. |
| `categories[].presets` | array<object> |  |
| `categories[].presets[].definition_file` | string |  |
| `categories[].presets[].description` | string |  |
| `categories[].presets[].name` | string |  |
| `categories[].presets[].title` | string |  |
| `categories[].presets[].updated_at` | date |  |
| `categories[].title` | string |  |

## Native endpoint

Through the native RemasterMedia API, this operation is `GET /actions/remaster/presets` (base URL `https://api-sandbox.remastermedia.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-remastering-presets.md) for the provider-specific parameters and requirements.

