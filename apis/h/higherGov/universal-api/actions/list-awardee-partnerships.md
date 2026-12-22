# HigherGov: List Awardee Partnerships

Retrieves awardee partnerships from HigherGov.

```
POST https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-awardee-partnerships/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HigherGov `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-awardee-partnerships/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-awardee-partnerships/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `awardeeKeyPrime` | string | no | HigherGov Awardee Key of the prime recipient |
| `awardeeKeyPrimeParent` | string | no | HigherGov Awardee Key of the prime recipient parent |
| `awardeeKeySub` | string | no | HigherGov Awardee Key of the subawardee |
| `awardeeKeySubParent` | string | no | HigherGov Awardee Key of the subawardee parent |

## Response

```json
{
  "success": true,
  "data": [
    {
      "awardee_key_prime": {},
      "awardee_key_sub": {},
      "most_recent_date": "string",
      "number_of_awards": 1,
      "relationship_type": "string",
      "total_awards": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `awardee_key_prime` | object |  |
| `awardee_key_sub` | object |  |
| `most_recent_date` | string |  |
| `number_of_awards` | number |  |
| `relationship_type` | string |  |
| `total_awards` | number |  |

## Native endpoint

Through the native HigherGov API, this operation is `GET /api-external/awardee-partnership/` (base URL `https://www.highergov.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-awardee-partnerships.md) for the provider-specific parameters and requirements.

