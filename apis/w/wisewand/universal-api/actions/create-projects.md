# Wisewand: Create projects

Creates a new project in your Wisewand workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/create-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wisewand `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/create-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/create-projects/run', {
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
      "author": 1,
      "brief": "string",
      "brief_config": {},
      "category": 1,
      "color": "string",
      "connection": "string",
      "created_at": "string",
      "feeds_config": {},
      "feeds_count": 1,
      "id": "string",
      "is_brief_config_active": true,
      "is_quota_active": true,
      "persona": "string",
      "quota_limit": 1,
      "quota_period": "string",
      "quota_value": 1,
      "title": "string",
      "updated_at": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | number |  |
| `brief` | string |  |
| `brief_config` | object |  |
| `category` | number |  |
| `color` | string |  |
| `connection` | string |  |
| `created_at` | string |  |
| `feeds_config` | object |  |
| `feeds_count` | number | The number of feeds in the project. |
| `id` | string |  |
| `is_brief_config_active` | boolean | Whether the brief config is active. |
| `is_quota_active` | boolean |  |
| `persona` | string |  |
| `quota_limit` | number |  |
| `quota_period` | string |  |
| `quota_value` | number |  |
| `title` | string |  |
| `updated_at` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Wisewand API, this operation is `POST /v1/projects/` (base URL `https://api.wisewand.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-projects.md) for the provider-specific parameters and requirements.

