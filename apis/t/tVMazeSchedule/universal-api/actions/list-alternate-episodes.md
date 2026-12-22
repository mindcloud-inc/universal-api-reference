# TVMaze Schedule: List Alternate Episodes

Retrieves alternate episodes for a TVMaze list.

```
POST https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/list-alternate-episodes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TVMaze Schedule `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/list-alternate-episodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/list-alternate-episodes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Required TVmaze alternate list ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `embed` | string | no | Optional embedded resource name, such as episodes. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_embedded": {},
      "airdate": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "name": "Ava Chen",
      "number": 1,
      "season": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_embedded` | object | Optional embedded resources. |
| `airdate` | date | Air date. |
| `id` | number | Alternate episode ID. |
| `name` | string | Episode name. |
| `number` | number | Episode number. |
| `season` | number | Season number. |
| `url` | string | Episode URL. |

## Native endpoint

Through the native TVMaze Schedule API, this operation is `GET /alternatelists/{{id}}/alternateepisodes` (base URL `https://api.tvmaze.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-alternate-episodes.md) for the provider-specific parameters and requirements.

