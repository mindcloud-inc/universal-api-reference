# Teamgate: List Deal Companies

Retrieves companies for a deal in Teamgate.

```
POST https://connect.mindcloud.co/v2/universal/apps/teamgate/actions/list-deal-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teamgate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamgate/actions/list-deal-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dealId": "79"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teamgate/actions/list-deal-companies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dealId": "79"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dealId` | string | yes | Deal ID whose linked companies should be listed. Example: `79`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "isDeleted": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `isDeleted` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Teamgate API, this operation is `GET /deals/:deal_id/companies` (base URL `https://api.teamgate.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-deal-companies.md) for the provider-specific parameters and requirements.

