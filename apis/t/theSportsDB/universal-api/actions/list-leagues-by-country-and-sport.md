# TheSportsDB: List Leagues By Country And Sport

Retrieves leagues in TheSportsDB by country and sport.

```
POST https://connect.mindcloud.co/v2/universal/apps/theSportsDB/actions/list-leagues-by-country-and-sport/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TheSportsDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theSportsDB/actions/list-leagues-by-country-and-sport/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "c": "string",
    "s": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/theSportsDB/actions/list-leagues-by-country-and-sport/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "c": "string",
      "s": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `c` | string | yes |  |
| `s` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "countries": [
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
| `countries` | array<object> |  |

## Native endpoint

Through the native TheSportsDB API, this operation is `GET /search_all_leagues.php` (base URL `https://www.thesportsdb.com/api/v1/json/123`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-leagues-by-country-and-sport.md) for the provider-specific parameters and requirements.

