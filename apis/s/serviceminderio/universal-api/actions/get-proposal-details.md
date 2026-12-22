# serviceminder.io: Get Proposal Details

Retrieves proposal details from ServiceMinder.

```
POST https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/get-proposal-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a serviceminder.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/get-proposal-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/get-proposal-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Proposal identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bundledProposals": [
        {}
      ],
      "changeOrders": [
        {}
      ],
      "contactId": 1,
      "customFields": [
        {}
      ],
      "id": 1,
      "message": "string",
      "proposalLines": [
        {}
      ],
      "proposalNotes": [
        {}
      ],
      "resultCode": 1,
      "serviceId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bundledProposals` | array<object> |  |
| `changeOrders` | array<object> |  |
| `contactId` | number |  |
| `customFields` | array<object> |  |
| `id` | number |  |
| `message` | string |  |
| `proposalLines` | array<object> |  |
| `proposalNotes` | array<object> |  |
| `resultCode` | number |  |
| `serviceId` | number |  |

## Native endpoint

Through the native serviceminder.io API, this operation is `POST /proposal/details` (base URL `https://serviceminder.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-proposal-details.md) for the provider-specific parameters and requirements.

