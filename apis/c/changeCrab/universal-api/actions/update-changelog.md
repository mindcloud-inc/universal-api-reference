# ChangeCrab: Update Changelog

Updates an existing changelog in ChangeCrab.

```
POST https://connect.mindcloud.co/v2/universal/apps/changeCrab/actions/update-changelog/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChangeCrab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/changeCrab/actions/update-changelog/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "e.g. product-updates"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/changeCrab/actions/update-changelog/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "e.g. product-updates"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The ChangeCrab changelog access ID. Example: `e.g. product-updates`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accent": "string",
      "accessid": "string",
      "autonotify": true,
      "created_at": "string",
      "domain": "string",
      "id": 1,
      "name": "Ava Chen",
      "private": true,
      "showbrand": true,
      "showfilters": true,
      "siteurl": "https://example.com",
      "subdomain": "string",
      "subscribeactive": true,
      "suggestion": true,
      "team": 1,
      "team_name": "Ava Chen",
      "teamdetails": {},
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accent` | string |  |
| `accessid` | string |  |
| `autonotify` | boolean |  |
| `created_at` | string |  |
| `domain` | string |  |
| `id` | number |  |
| `name` | string |  |
| `private` | boolean |  |
| `showbrand` | boolean |  |
| `showfilters` | boolean |  |
| `siteurl` | string |  |
| `subdomain` | string |  |
| `subscribeactive` | boolean |  |
| `suggestion` | boolean |  |
| `team` | number |  |
| `team_name` | string |  |
| `teamdetails` | object |  |
| `updated_at` | string |  |

## Native endpoint

Through the native ChangeCrab API, this operation is `PUT /changelogs/:id` (base URL `https://changecrab.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-changelog.md) for the provider-specific parameters and requirements.

