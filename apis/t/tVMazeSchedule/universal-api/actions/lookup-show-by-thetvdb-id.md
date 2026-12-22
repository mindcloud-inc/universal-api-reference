# TVMaze Schedule: Lookup Show By TheTVDB ID

Finds a TVMaze show by TheTVDB ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/lookup-show-by-thetvdb-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TVMaze Schedule `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/lookup-show-by-thetvdb-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "thetvdbId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/lookup-show-by-thetvdb-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "thetvdbId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `thetvdbId` | number | yes | Required TheTVDB show ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "externals": {},
      "genres": [
        "string"
      ],
      "id": 1,
      "language": "string",
      "name": "Ava Chen",
      "premiered": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `externals` | object | External provider IDs. |
| `genres` | array<string> | Show genres. |
| `id` | number | TVmaze show ID. |
| `language` | string | Primary language. |
| `name` | string | Show name. |
| `premiered` | date | Premiere date. |
| `status` | string | Show status. |
| `type` | string | Show type. |
| `url` | string | TVmaze show URL. |

## Native endpoint

Through the native TVMaze Schedule API, this operation is `GET /lookup/shows` (base URL `https://api.tvmaze.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-show-by-thetvdb-id.md) for the provider-specific parameters and requirements.

