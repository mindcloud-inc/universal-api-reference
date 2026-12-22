# HubSpot: Batch Read Engagements

Retrieves engagement records from HubSpot in a batch.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/batch-read-engagements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HubSpot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/batch-read-engagements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "engagementType": "notes",
    "inputs[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/batch-read-engagements/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "engagementType": "notes",
      "inputs[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `engagementType` | list | yes | The CRM activity object type to batch read, such as notes, tasks, calls, emails, or meetings. One of: `calls`, `communications`, `emails`, `meetings`, `notes`, `postal_mail`, `tasks`. Example: `notes`. |
| `inputs[]` | array<object> | yes | The records to batch read. |
| `inputs[].id` | string | no | The record ID to batch read. Example: `21628658812`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `properties[]` | array<string> | no | Properties to include in each returned activity record. |
| `propertiesWithHistory[]` | array<string> | no | Properties to include with history values in each returned activity record. |
| `idProperty` | string | no | The unique property to use instead of the default record ID. Example: `hs_object_id`. |
| `archived` | boolean | no | Whether to read archived records. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "properties": {},
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `createdAt` | date |  |
| `id` | string |  |
| `properties` | object |  |
| `updatedAt` | date |  |
| `url` | string |  |

## Native endpoint

Through the native HubSpot API, this operation is `POST crm/v3/objects/:engagementType/batch/read` (base URL `https://api.hubapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/batch-read-engagements.md) for the provider-specific parameters and requirements.

