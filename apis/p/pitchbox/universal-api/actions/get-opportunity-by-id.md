# Pitchbox: Get Opportunity By Id



```
POST https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/get-opportunity-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pitchbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/get-opportunity-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/get-opportunity-by-id/run', {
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
| `id` | string | no | The opportunity id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaign": {
        "id": 1,
        "name": "Ava Chen",
        "status": "string"
      },
      "contactFormUrl": "https://example.com",
      "contacts": [
        {
          "email": "ava@example.com",
          "firstName": "Ava",
          "id": 1,
          "lastName": "Chen"
        }
      ],
      "createdAt": "2026-05-07T12:00:00.000Z",
      "domain": {
        "name": "Ava Chen"
      },
      "id": 1,
      "outreachInProgress": true,
      "project": {
        "id": 1,
        "name": "Ava Chen",
        "status": "string"
      },
      "stageStatus": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com",
      "workflowStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaign.id` | number |  |
| `campaign.name` | string |  |
| `campaign.status` | string |  |
| `contactFormUrl` | string |  |
| `contacts[].email` | string |  |
| `contacts[].firstName` | string |  |
| `contacts[].id` | number |  |
| `contacts[].lastName` | string |  |
| `createdAt` | date |  |
| `domain.name` | string |  |
| `id` | number |  |
| `outreachInProgress` | boolean |  |
| `project.id` | number |  |
| `project.name` | string |  |
| `project.status` | string |  |
| `stageStatus` | string |  |
| `updatedAt` | date |  |
| `url` | string |  |
| `workflowStatus` | string |  |

## Native endpoint

Through the native Pitchbox API, this operation is `GET /api/opportunities/:id` (base URL `https://apiv2.pitchbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-opportunity-by-id.md) for the provider-specific parameters and requirements.

