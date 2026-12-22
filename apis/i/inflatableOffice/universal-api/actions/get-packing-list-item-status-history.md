# InflatableOffice: Get Packing List Item Status History

Retrieves packing list item status history from InflatableOffice.

```
POST https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/get-packing-list-item-status-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InflatableOffice `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/get-packing-list-item-status-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leadId": "1",
    "rentalId": "3330975"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/get-packing-list-item-status-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leadId": "1",
      "rentalId": "3330975"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leadId` | number | yes | Lead ID to retrieve packing list history for. Example: `1`. |
| `rentalId` | number | yes | Rental ID to retrieve packing list history for. Example: `3330975`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native InflatableOffice API returns.

## Native endpoint

Through the native InflatableOffice API, this operation is `GET /packinglists` (base URL `https://rental.software/api6`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-packing-list-item-status-history.md) for the provider-specific parameters and requirements.

