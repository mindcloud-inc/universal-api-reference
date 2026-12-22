# HigherGov: List Subcontracts

Retrieves subcontract awards from HigherGov.

```
POST https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-subcontracts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HigherGov `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-subcontracts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-subcontracts/run', {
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
| `awardeeKey` | string | no | HigherGov Awardee Key |
| `awardeeUei` | string | no | Awardee UEI |
| `awardingAgencyKey` | string | no | HigherGov Awarding Agency key |
| `fundingAgencyKey` | string | no | HigherGov Funding Agency key |
| `lastModifiedDate` | string | no | Last modified date filter in YYYY-MM-DD format |

## Response

```json
{
  "success": true,
  "data": [
    {
      "last_modified_date": "string",
      "path": "string",
      "prime_contract_award_id": {},
      "sub_awardee": {},
      "sub_awardee_parent": {},
      "subaward_action_date": "string",
      "subaward_amount_total": 1,
      "subaward_description": "string",
      "subaward_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `last_modified_date` | string |  |
| `path` | string |  |
| `prime_contract_award_id` | object |  |
| `sub_awardee` | object |  |
| `sub_awardee_parent` | object |  |
| `subaward_action_date` | string |  |
| `subaward_amount_total` | number |  |
| `subaward_description` | string |  |
| `subaward_id` | string |  |

## Native endpoint

Through the native HigherGov API, this operation is `GET /api-external/subcontract/` (base URL `https://www.highergov.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-subcontracts.md) for the provider-specific parameters and requirements.

