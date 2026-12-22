# Mighty Networks: List Plans

Retrieves plans from a Mighty Networks network.

```
POST https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/list-plans/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mighty Networks `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/list-plans/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "networkId": "{{credentials.networkId}}"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/list-plans/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "networkId": "{{credentials.networkId}}"
    },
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
| `networkId` | string | yes | The Mighty Networks network ID or subdomain for the request path. Default: `{{credentials.networkId}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "external": true,
      "id": 1,
      "multiple": true,
      "name": "Ava Chen",
      "permalink": "https://example.com",
      "pricingType": "string",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "visibleToMembers": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `description` | string |  |
| `external` | boolean |  |
| `id` | number |  |
| `multiple` | boolean |  |
| `name` | string |  |
| `permalink` | string |  |
| `pricingType` | string |  |
| `status` | string |  |
| `updatedAt` | date |  |
| `visibleToMembers` | boolean |  |

## Native endpoint

Through the native Mighty Networks API, this operation is `GET /networks/:network_id/plans` (base URL `https://api.mn.co/admin/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-plans.md) for the provider-specific parameters and requirements.

