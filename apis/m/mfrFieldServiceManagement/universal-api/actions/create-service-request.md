# mfr Field Service Management: Create Service Request

Creates a service request in mfr Field Service Management.

```
POST https://connect.mindcloud.co/v2/universal/apps/mfrFieldServiceManagement/actions/create-service-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a mfr Field Service Management `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mfrFieldServiceManagement/actions/create-service-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mfrFieldServiceManagement/actions/create-service-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Service request name. |
| `description` | string | no | Service request description. |
| `externalId` | string | no | External identifier for the service request. |
| `customerId` | string | no | Customer company identifier. |
| `targetTimeInMinutes` | number | no | Planned target time in minutes. |
| `dueDateRangeEnd` | date | no | Due date range end timestamp. |
| `state` | string | no | Service request state. |
| `type` | string | no | Service request type. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "closedAt": "string",
      "costCenterId": "string",
      "createFromServiceRequestTemplateId": "string",
      "currentOwnerId": 1,
      "customerId": 1,
      "customValues": [
        {}
      ],
      "dateModified": "2026-05-07T12:00:00.000Z",
      "dateOfCreation": "string",
      "description": "string",
      "externalId": "string",
      "id": 1,
      "isTemplate": true,
      "isTemplateMobile": true,
      "location": {},
      "name": "Ava Chen",
      "parentServiceRequestId": "string",
      "portalLink": "https://example.com",
      "releasedAt": "string",
      "state": "string",
      "targetTimeInMinutes": "string",
      "type": "string",
      "version": 1,
      "workDoneAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `closedAt` | string |  |
| `costCenterId` | string |  |
| `createFromServiceRequestTemplateId` | string |  |
| `currentOwnerId` | number |  |
| `customerId` | number |  |
| `customValues` | array<object> |  |
| `dateModified` | date |  |
| `dateOfCreation` | string |  |
| `description` | string |  |
| `externalId` | string |  |
| `id` | number |  |
| `isTemplate` | boolean |  |
| `isTemplateMobile` | boolean |  |
| `location` | object |  |
| `name` | string |  |
| `parentServiceRequestId` | string |  |
| `portalLink` | string |  |
| `releasedAt` | string |  |
| `state` | string |  |
| `targetTimeInMinutes` | string |  |
| `type` | string |  |
| `version` | number |  |
| `workDoneAt` | string |  |

## Native endpoint

Through the native mfr Field Service Management API, this operation is `POST ServiceRequests` (base URL `https://portal.mobilefieldreport.com/odata`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-service-request.md) for the provider-specific parameters and requirements.

