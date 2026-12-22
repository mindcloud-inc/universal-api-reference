# Productlane: List Companies

Retrieves companies from your Productlane workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/productlane/actions/list-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Productlane `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productlane/actions/list-companies/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productlane/actions/list-companies/run', {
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
| `domain` | string | no | Filter companies by domain. |
| `name` | string | no | Filter companies by name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "autoAdd": {},
      "Count": {
        "contacts": 1
      },
      "createdAt": "string",
      "domains": [
        "string"
      ],
      "externalIds": [
        "string"
      ],
      "hubspotId": {},
      "id": "string",
      "intercomId": {},
      "isDeleted": true,
      "linearCustomerId": {},
      "logoUrl": {},
      "meta": {},
      "name": "Ava Chen",
      "productboardId": {},
      "revenue": {},
      "size": {},
      "slugId": {},
      "statusColor": {},
      "statusId": {},
      "statusName": {},
      "tierId": {},
      "tierName": {},
      "updatedAt": "string",
      "version": 1,
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoAdd` | object |  |
| `Count.contacts` | number |  |
| `createdAt` | string |  |
| `domains[]` | string |  |
| `externalIds[]` | string |  |
| `hubspotId` | object |  |
| `id` | string |  |
| `intercomId` | object |  |
| `isDeleted` | boolean |  |
| `linearCustomerId` | object |  |
| `logoUrl` | object |  |
| `meta` | object |  |
| `name` | string |  |
| `productboardId` | object |  |
| `revenue` | object |  |
| `size` | object |  |
| `slugId` | object |  |
| `statusColor` | object |  |
| `statusId` | object |  |
| `statusName` | object |  |
| `tierId` | object |  |
| `tierName` | object |  |
| `updatedAt` | string |  |
| `version` | number |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Productlane API, this operation is `GET /companies` (base URL `https://productlane.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-companies.md) for the provider-specific parameters and requirements.

