# Influencers.club: Find Similar Creators

Finds creators similar to a reference creator in Influencers.club.

```
POST https://connect.mindcloud.co/v2/universal/apps/influencersclub/actions/find-similar-creators/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Influencers.club `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/influencersclub/actions/find-similar-creators/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filterKey": "string",
    "filterValue": "string",
    "limit": 1,
    "page": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/influencersclub/actions/find-similar-creators/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filterKey": "string",
      "filterValue": "string",
      "limit": 1,
      "page": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filterKey` | string | yes | Field key to match for similar creators. |
| `filterValue` | string | yes | Field value to match for similar creators. |
| `limit` | number | yes | Page size for similar creators response. |
| `page` | number | yes | 0-indexed page number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accounts": [
        {}
      ],
      "credits_cost": 1,
      "credits_left": 1,
      "limit": 1,
      "total": 1,
      "trial_searches_left": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accounts` | array<object> | Creator rows returned by the query. |
| `credits_cost` | number | Credits consumed by this request. |
| `credits_left` | number | Remaining account credits after this request. |
| `limit` | number | Page size returned by this response. |
| `total` | number | Total matching creators for the similarity query. |
| `trial_searches_left` | number | Remaining trial searches available. |

## Native endpoint

Through the native Influencers.club API, this operation is `POST /public/v1/discovery/creators/similar/` (base URL `https://api-dashboard.influencers.club`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-similar-creators.md) for the provider-specific parameters and requirements.

