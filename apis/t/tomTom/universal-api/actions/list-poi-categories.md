# TomTom: List POI Categories

Retrieves available POI categories from TomTom.

```
POST https://connect.mindcloud.co/v2/universal/apps/tomTom/actions/list-poi-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TomTom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tomTom/actions/list-poi-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tomTom/actions/list-poi-categories/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "childCategoryIds": [
        1
      ],
      "id": 1,
      "name": "Ava Chen",
      "synonyms": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `childCategoryIds` | array<number> | Child category identifiers. |
| `id` | number | TomTom category identifier. |
| `name` | string | Localized category name. |
| `synonyms` | array<string> | Known category synonyms. |

## Native endpoint

Through the native TomTom API, this operation is `GET /search/2/poiCategories.json` (base URL `https://api.tomtom.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-poi-categories.md) for the provider-specific parameters and requirements.

