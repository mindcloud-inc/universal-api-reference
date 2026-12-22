# serviceminder.io: Find Blogs

Finds blogs in ServiceMinder by search term.

```
POST https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/find-blogs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a serviceminder.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/find-blogs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/find-blogs/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | no | Blog search text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dateSearch": "string",
      "idSearch": "string",
      "matches": [
        {}
      ],
      "message": "string",
      "nameSearch": "Ava Chen",
      "resultCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateSearch` | string |  |
| `idSearch` | string |  |
| `matches` | array<object> |  |
| `message` | string |  |
| `nameSearch` | string |  |
| `resultCode` | number |  |

## Native endpoint

Through the native serviceminder.io API, this operation is `POST /blogs/find` (base URL `https://serviceminder.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-blogs.md) for the provider-specific parameters and requirements.

