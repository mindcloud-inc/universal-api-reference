# Scrape do: Get Google trends data

Retrieves Google Trends data with Scrape do.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/get-google-trends-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrape do `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/get-google-trends-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/get-google-trends-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | The Google Trends keyword. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "interest_by_region": [
        {}
      ],
      "interest_over_time": {},
      "related_queries": {},
      "related_topics": {},
      "search_parameters": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `interest_by_region` | array<object> | Regional trend breakdown. |
| `interest_over_time` | object | Interest-over-time timeseries data. |
| `related_queries` | object | Related query groups when requested. |
| `related_topics` | object | Related topic groups when requested. |
| `search_parameters` | object | Echo of Google Trends request parameters. |

## Native endpoint

Through the native Scrape do API, this operation is `GET /plugin/google/trends` (base URL `https://api.scrape.do`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-google-trends-data.md) for the provider-specific parameters and requirements.

