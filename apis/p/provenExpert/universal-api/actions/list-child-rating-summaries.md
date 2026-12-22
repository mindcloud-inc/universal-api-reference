# ProvenExpert: List Child Rating Summaries

Lists child profile rating summaries in ProvenExpert.

```
POST https://connect.mindcloud.co/v2/universal/apps/provenExpert/actions/list-child-rating-summaries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProvenExpert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/provenExpert/actions/list-child-rating-summaries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/provenExpert/actions/list-child-rating-summaries/run', {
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
      "email": "ava@example.com",
      "ratingValue": 1,
      "reviewCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Email address for the child profile. |
| `ratingValue` | number | Overall rating for the child profile. |
| `reviewCount` | number | Number of ratings for the child profile. |

## Native endpoint

Through the native ProvenExpert API, this operation is `GET /rating/summary/children` (base URL `https://www.provenexpert.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-child-rating-summaries.md) for the provider-specific parameters and requirements.

