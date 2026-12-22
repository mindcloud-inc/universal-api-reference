# CircleCI: List URL Orb Allow List Entries



```
POST https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/list-url-orb-allow-list-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CircleCI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/list-url-orb-allow-list-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgSlugOrId": "circleci/NheMuBArzQftQimV3Bqqky"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/list-url-orb-allow-list-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgSlugOrId": "circleci/NheMuBArzQftQimV3Bqqky"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgSlugOrId` | string | yes | The CircleCI organization slug or ID. Default: `circleci/NheMuBArzQftQimV3Bqqky`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "auth": "string",
      "id": "string",
      "name": "Ava Chen",
      "prefix": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `auth` | string |  |
| `id` | string |  |
| `name` | string |  |
| `prefix` | string |  |

## Native endpoint

Through the native CircleCI API, this operation is `GET /organization/:org_slug_or_id/url-orb-allow-list` (base URL `https://circleci.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-url-orb-allow-list-entries.md) for the provider-specific parameters and requirements.

