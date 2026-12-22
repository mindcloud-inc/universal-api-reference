# BetterContact: Get Lead Finder Search Results

Retrieves BetterContact lead finder search results by request ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/betterContact/actions/get-lead-finder-search-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BetterContact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterContact/actions/get-lead-finder-search-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/betterContact/actions/get-lead-finder-search-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | yes | The BetterContact lead finder request ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creditsConsumed": "string",
      "creditsLeft": "string",
      "id": "string",
      "status": "string",
      "summary": {
        "leadsFound": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditsConsumed` | string |  |
| `creditsLeft` | string |  |
| `id` | string |  |
| `status` | string |  |
| `summary.leadsFound` | number |  |

## Native endpoint

Through the native BetterContact API, this operation is `GET /lead_finder/async/:request_id` (base URL `https://app.bettercontact.rocks/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-lead-finder-search-results.md) for the provider-specific parameters and requirements.

