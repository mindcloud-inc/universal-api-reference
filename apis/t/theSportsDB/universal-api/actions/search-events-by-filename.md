# TheSportsDB: Search Events By Filename

Finds events in TheSportsDB by event filename.

```
POST https://connect.mindcloud.co/v2/universal/apps/theSportsDB/actions/search-events-by-filename/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TheSportsDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theSportsDB/actions/search-events-by-filename/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "f": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/theSportsDB/actions/search-events-by-filename/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "f": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `f` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "event": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `event` | array<object> |  |

## Native endpoint

Through the native TheSportsDB API, this operation is `GET /searchevents.php` (base URL `https://www.thesportsdb.com/api/v1/json/123`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-events-by-filename.md) for the provider-specific parameters and requirements.

