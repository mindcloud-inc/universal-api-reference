# HigherGov: List State And Local Contracts

Retrieves state and local contract awards from HigherGov.

```
POST https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-state-and-local-contracts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HigherGov `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-state-and-local-contracts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-state-and-local-contracts/run', {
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
| `capturedDate` | string | no | Date the award was added to HigherGov |
| `endDate` | string | no | Latest end date for the award in YYYY-MM-DD format |
| `searchId` | string | no | HigherGov SearchID |
| `startDate` | string | no | Earliest start date for the award in YYYY-MM-DD format |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agency_raw": "string",
      "award_amount": "string",
      "awardee_raw": "string",
      "awarding_agency": {},
      "end_date": "string",
      "highergov_key": "string",
      "solicitation_key": "string",
      "source_id": "string",
      "start_date": "string",
      "state_abr": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agency_raw` | string |  |
| `award_amount` | string |  |
| `awardee_raw` | string |  |
| `awarding_agency` | object |  |
| `end_date` | string |  |
| `highergov_key` | string |  |
| `solicitation_key` | string |  |
| `source_id` | string |  |
| `start_date` | string |  |
| `state_abr` | string |  |
| `url` | string |  |

## Native endpoint

Through the native HigherGov API, this operation is `GET /api-external/sl-contract/` (base URL `https://www.highergov.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-state-and-local-contracts.md) for the provider-specific parameters and requirements.

