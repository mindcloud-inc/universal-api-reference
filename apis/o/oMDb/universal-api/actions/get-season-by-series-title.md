# OMDb: Get Season by Series Title

Retrieves a season from OMDb by series title and season.

```
POST https://connect.mindcloud.co/v2/universal/apps/oMDb/actions/get-season-by-series-title/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OMDb `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oMDb/actions/get-season-by-series-title/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "title": "string",
    "season": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oMDb/actions/get-season-by-series-title/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "title": "string",
      "season": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | yes | Series title to use for the season lookup. |
| `season` | number | yes | Season number to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Episodes": [
        {}
      ],
      "Response": "string",
      "Season": "string",
      "Title": "string",
      "totalSeasons": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Episodes` | array<object> |  |
| `Response` | string |  |
| `Season` | string |  |
| `Title` | string |  |
| `totalSeasons` | string |  |

## Native endpoint

Through the native OMDb API, this operation is `GET /` (base URL `https://www.omdbapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-season-by-series-title.md) for the provider-specific parameters and requirements.

