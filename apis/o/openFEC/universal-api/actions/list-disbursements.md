# OpenFEC: List Disbursements

Retrieves disbursements from OpenFEC.

```
POST https://connect.mindcloud.co/v2/universal/apps/openFEC/actions/list-disbursements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenFEC `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openFEC/actions/list-disbursements/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openFEC/actions/list-disbursements/run', {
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
| `committeeId` | string | no | Filter disbursements by FEC committee ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "committee_id": "string",
      "committee_name": "Ava Chen",
      "disbursement_amount": 1,
      "disbursement_date": "2026-05-07T12:00:00.000Z",
      "disbursement_description": "string",
      "memo_text": "string",
      "recipient_city": "string",
      "recipient_name": "Ava Chen",
      "recipient_state": "string",
      "sub_id": "string",
      "transaction_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `committee_id` | string |  |
| `committee_name` | string |  |
| `disbursement_amount` | number |  |
| `disbursement_date` | date |  |
| `disbursement_description` | string |  |
| `memo_text` | string |  |
| `recipient_city` | string |  |
| `recipient_name` | string |  |
| `recipient_state` | string |  |
| `sub_id` | string |  |
| `transaction_id` | string |  |

## Native endpoint

Through the native OpenFEC API, this operation is `GET /schedules/schedule_b/` (base URL `https://api.open.fec.gov/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-disbursements.md) for the provider-specific parameters and requirements.

