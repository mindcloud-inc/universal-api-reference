# Codeberg: Get Repository Settings



```
POST https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/get-repository-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codeberg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/get-repository-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/get-repository-settings/run', {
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
      "forks_disabled": true,
      "http_git_disabled": true,
      "lfs_disabled": true,
      "migrations_disabled": true,
      "mirrors_disabled": true,
      "stars_disabled": true,
      "time_tracking_disabled": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `forks_disabled` | boolean |  |
| `http_git_disabled` | boolean |  |
| `lfs_disabled` | boolean |  |
| `migrations_disabled` | boolean |  |
| `mirrors_disabled` | boolean |  |
| `stars_disabled` | boolean |  |
| `time_tracking_disabled` | boolean |  |

## Native endpoint

Through the native Codeberg API, this operation is `GET /settings/repository` (base URL `https://codeberg.org/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-repository-settings.md) for the provider-specific parameters and requirements.

