# Previsto: Create Service Agreement

Creates a new service agreement in Previsto.

```
POST https://connect.mindcloud.co/v2/universal/apps/previsto/actions/create-service-agreement/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Previsto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/previsto/actions/create-service-agreement/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "description": "string",
    "contactId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/previsto/actions/create-service-agreement/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "description": "string",
      "contactId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | string | yes | Service agreement description. |
| `contactId` | string | yes | Previsto contact ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "amount": 1,
      "archived": true,
      "completionDuePeriod": {},
      "contactId": "string",
      "createdBy": "string",
      "createdDate": "string",
      "description": "string",
      "duration": 1,
      "endDate": {},
      "flexibleRecurrence": true,
      "id": "string",
      "lastModifiedBy": "string",
      "lastModifiedDate": "string",
      "message": {},
      "note": {},
      "planningDate": {},
      "planningDateType": "string",
      "planningTime": {},
      "priorMessage": {},
      "recurrenceRule": {},
      "stage": "string",
      "type": "string",
      "workType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `amount` | number |  |
| `archived` | boolean |  |
| `completionDuePeriod` | object |  |
| `contactId` | string |  |
| `createdBy` | string |  |
| `createdDate` | string |  |
| `description` | string |  |
| `duration` | number |  |
| `endDate` | object |  |
| `flexibleRecurrence` | boolean |  |
| `id` | string |  |
| `lastModifiedBy` | string |  |
| `lastModifiedDate` | string |  |
| `message` | object |  |
| `note` | object |  |
| `planningDate` | object |  |
| `planningDateType` | string |  |
| `planningTime` | object |  |
| `priorMessage` | object |  |
| `recurrenceRule` | object |  |
| `stage` | string |  |
| `type` | string |  |
| `workType` | string |  |

## Native endpoint

Through the native Previsto API, this operation is `POST /agreements` (base URL `https://api.previsto.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-service-agreement.md) for the provider-specific parameters and requirements.

