# RD Station CRM: Get Organization

Retrieves organization details from RD Station CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/rDStationCRM/actions/get-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RD Station CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rDStationCRM/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rDStationCRM/actions/get-organization/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Organization identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "address": {},
        "createdAt": "string",
        "customFields": {},
        "description": "string",
        "followerIds": [
          [
            "string"
          ]
        ],
        "id": "string",
        "name": "Ava Chen",
        "ownerId": "string",
        "segmentIds": [
          [
            "string"
          ]
        ],
        "updatedAt": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `data.address` | object |  |
| `data.createdAt` | string |  |
| `data.customFields` | object |  |
| `data.description` | string |  |
| `data.followerIds[]` | array<string> |  |
| `data.id` | string |  |
| `data.name` | string |  |
| `data.ownerId` | string |  |
| `data.segmentIds[]` | array<string> |  |
| `data.updatedAt` | string |  |

## Native endpoint

Through the native RD Station CRM API, this operation is `GET /organizations/:id` (base URL `https://api.rd.services/crm/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization.md) for the provider-specific parameters and requirements.

