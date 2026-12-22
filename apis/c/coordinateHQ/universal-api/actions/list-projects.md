# CoordinateHQ: List Projects



```
POST https://connect.mindcloud.co/v2/universal/apps/coordinateHQ/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoordinateHQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coordinateHQ/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coordinateHQ/actions/list-projects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lastModifiedDt` | string | no |  |
| `sort` | list<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customers": [
        {
          "customerId": "string",
          "customerName": "Ava Chen"
        }
      ],
      "customFields": {
        "jurisdiction": "string",
        "scopeOfWork": "string"
      },
      "entityType": "string",
      "entityUrl": "https://example.com",
      "externalObjectId": {},
      "lastModifiedDt": "string",
      "projectActive": true,
      "projectDescription": {},
      "projectEstimatedEffort": {},
      "projectEstimatedEndDate": {},
      "projectEstimatedStartDate": {},
      "projectId": "string",
      "projectManagerEmail": "ava@example.com",
      "projectManagerFullName": "Ava Chen",
      "projectName": "Ava Chen",
      "projectStatus": "string",
      "projectSummary": {},
      "vendorId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customers[].customerId` | string |  |
| `customers[].customerName` | string |  |
| `customFields.jurisdiction` | string |  |
| `customFields.scopeOfWork` | string |  |
| `entityType` | string |  |
| `entityUrl` | string |  |
| `externalObjectId` | object |  |
| `lastModifiedDt` | string |  |
| `projectActive` | boolean |  |
| `projectDescription` | object |  |
| `projectEstimatedEffort` | object |  |
| `projectEstimatedEndDate` | object |  |
| `projectEstimatedStartDate` | object |  |
| `projectId` | string |  |
| `projectManagerEmail` | string |  |
| `projectManagerFullName` | string |  |
| `projectName` | string |  |
| `projectStatus` | string |  |
| `projectSummary` | object |  |
| `vendorId` | string |  |

## Native endpoint

Through the native CoordinateHQ API, this operation is `GET /projects` (base URL `https://app.coordinatehq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

