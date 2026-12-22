# Codeberg: Get Current User Settings



```
POST https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/get-current-user-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codeberg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/get-current-user-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/get-current-user-settings/run', {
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
      "description": "string",
      "diff_view_style": "string",
      "enable_repo_unit_hints": true,
      "full_name": "Ava Chen",
      "hide_activity": true,
      "hide_email": true,
      "hide_pronouns": true,
      "language": "string",
      "location": "string",
      "pronouns": "string",
      "theme": "string",
      "website": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `diff_view_style` | string |  |
| `enable_repo_unit_hints` | boolean |  |
| `full_name` | string |  |
| `hide_activity` | boolean |  |
| `hide_email` | boolean |  |
| `hide_pronouns` | boolean |  |
| `language` | string |  |
| `location` | string |  |
| `pronouns` | string |  |
| `theme` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Codeberg API, this operation is `GET /user/settings` (base URL `https://codeberg.org/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user-settings.md) for the provider-specific parameters and requirements.

