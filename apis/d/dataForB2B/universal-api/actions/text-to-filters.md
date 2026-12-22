# DataForB2B: Text To Filters

Converts text into DataForB2B search filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/text-to-filters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForB2B `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/text-to-filters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "software engineers in San Francisco",
    "category": "people"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/text-to-filters/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "software engineers in San Francisco",
      "category": "people"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Natural-language text to convert into structured filters. Default: `software engineers in San Francisco`. |
| `category` | string | yes | Target category for the generated filters, such as people or company. Default: `people`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "filters": {},
      "requested_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `filters` | object |  |
| `requested_count` | number |  |

## Native endpoint

Through the native DataForB2B API, this operation is `POST /search/llm/filters` (base URL `https://api.dataforb2b.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/text-to-filters.md) for the provider-specific parameters and requirements.

