# YNAB: List Payee Locations For Payee

Retrieves payee locations for a payee in YNAB.

```
POST https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-payee-locations-for-payee/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YNAB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-payee-locations-for-payee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "planId": "string",
    "payeeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-payee-locations-for-payee/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "planId": "string",
      "payeeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `planId` | string | yes | The id of the plan. You can also use last-used or default when enabled. |
| `payeeId` | string | yes | The id of the payee. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted": true,
      "id": "string",
      "latitude": 1,
      "longitude": 1,
      "payeeId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean | Whether the payee location has been deleted. |
| `id` | string | The payee location ID. |
| `latitude` | number | The latitude for the payee location. |
| `longitude` | number | The longitude for the payee location. |
| `payeeId` | string | The associated payee ID. |

## Native endpoint

Through the native YNAB API, this operation is `GET /plans/:planId/payees/:payeeId/payee_locations` (base URL `https://api.ynab.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-payee-locations-for-payee.md) for the provider-specific parameters and requirements.

