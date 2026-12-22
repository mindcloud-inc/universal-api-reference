# timeBuzzer: Search Tiles



```
POST https://connect.mindcloud.co/v2/universal/apps/timeBuzzer/actions/search-tiles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a timeBuzzer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeBuzzer/actions/search-tiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeBuzzer/actions/search-tiles/run', {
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
| `name` | string | no | Optional tile name filter. |
| `archived` | boolean | no | Whether to return archived tiles. |
| `layers[]` | array<number> | no | Optional layer IDs to filter by. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "assignedGroups": [
        {}
      ],
      "assignedUsers": [
        {}
      ],
      "children": [
        1
      ],
      "color": "string",
      "customData": "string",
      "description": "string",
      "favorite": true,
      "id": 1,
      "isAvailableToAllUsers": true,
      "layer": 1,
      "name": "Ava Chen",
      "parents": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the tile is archived. |
| `assignedGroups` | array<object> | Assigned group records. |
| `assignedUsers` | array<object> | Assigned user records. |
| `children` | array<number> | Child tile IDs. |
| `color` | string | Tile color. |
| `customData` | string | Custom tile data when present. |
| `description` | string | Tile description. |
| `favorite` | boolean | Whether the tile is a favorite. |
| `id` | number | Tile ID. |
| `isAvailableToAllUsers` | boolean | Whether the tile is available to all users. |
| `layer` | number | Layer ID. |
| `name` | string | Tile name. |
| `parents` | array<number> | Parent tile IDs. |
| `type` | string | Tile type. |

## Native endpoint

Through the native timeBuzzer API, this operation is `POST /open-api/tiles/filters` (base URL `https://my.timebuzzer.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-tiles.md) for the provider-specific parameters and requirements.

