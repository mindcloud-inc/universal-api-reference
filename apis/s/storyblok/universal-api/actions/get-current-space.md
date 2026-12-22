# Storyblok: Get Current Space

Retrieves the current space from Storyblok.

```
POST https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-current-space/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Storyblok `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-current-space/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-current-space/run', {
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
      "space": {
        "domain": "string",
        "id": 1,
        "languageCodes": [
          "string"
        ],
        "name": "Ava Chen",
        "version": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `space` | object | The current Storyblok space. |
| `space.domain` | string | The Storyblok space domain. |
| `space.id` | number | The Storyblok space ID. |
| `space.languageCodes` | array<string> | Configured language codes for the space. |
| `space.name` | string | The Storyblok space name. |
| `space.version` | number | The current cache version for the space. |

## Native endpoint

Through the native Storyblok API, this operation is `GET /spaces/me` (base URL `https://api.storyblok.com/v2/cdn`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-space.md) for the provider-specific parameters and requirements.

