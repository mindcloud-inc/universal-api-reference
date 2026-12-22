# Nightfall.ai: Search Violations

Finds violations in Nightfall.ai by search filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/search-violations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nightfall.ai `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/search-violations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/search-violations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Nightfall search query string, for example state:pending. |
| `sort` | list | no | Optional sort order such as TIME_DESC, TIME_ASC, RELEVANCE, RISK_ASC, or RISK_DESC. One of: `Relevance`, `Risk Asc`, `Risk Desc`, `Time Asc`, `Time Desc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "violations": [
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
| `violations` | array<object> | Violation results matching the supplied Nightfall query. |

## Native endpoint

Through the native Nightfall.ai API, this operation is `GET /dlp/v1/violations/search` (base URL `https://api.nightfall.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-violations.md) for the provider-specific parameters and requirements.

