# Robots for Power BI: Execute playlist

Executes a playlist in Robots for Power BI.

```
POST https://connect.mindcloud.co/v2/universal/apps/robotsForPowerBI/actions/execute-playlist/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Robots for Power BI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/robotsForPowerBI/actions/execute-playlist/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "00000000-0000-0000-0000-000000000000"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/robotsForPowerBI/actions/execute-playlist/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "00000000-0000-0000-0000-000000000000"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | PowerBI Robots playlist UUID to execute. Example: `00000000-0000-0000-0000-000000000000`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": "string",
      "message": "string",
      "ok": true,
      "playlist": {
        "cronDescription": "string",
        "cronExpression": "string",
        "id": "string",
        "title": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | string | Provider error code when the operation does not succeed. |
| `message` | string | Provider error message when available. |
| `ok` | boolean | Whether the playlist operation succeeded. |
| `playlist` | object | Playlist returned by PowerBI Robots when available. |
| `playlist.cronDescription` | string | Human-readable playlist schedule. |
| `playlist.cronExpression` | string | Playlist schedule expression. |
| `playlist.id` | string | Playlist UUID. |
| `playlist.title` | string | Playlist title. |

## Native endpoint

Through the native Robots for Power BI API, this operation is `POST /api/v1/playlist.execute` (base URL `https://www.powerbitiles.com/PBIRobots`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/execute-playlist.md) for the provider-specific parameters and requirements.

