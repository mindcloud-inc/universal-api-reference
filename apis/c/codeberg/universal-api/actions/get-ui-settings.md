# Codeberg: Get UI Settings



```
POST https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/get-ui-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codeberg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/get-ui-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/get-ui-settings/run', {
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
      "allowed_reactions": [
        "string"
      ],
      "custom_emojis": [
        "string"
      ],
      "default_theme": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowed_reactions` | array<string> |  |
| `custom_emojis` | array<string> |  |
| `default_theme` | string |  |

## Native endpoint

Through the native Codeberg API, this operation is `GET /settings/ui` (base URL `https://codeberg.org/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ui-settings.md) for the provider-specific parameters and requirements.

