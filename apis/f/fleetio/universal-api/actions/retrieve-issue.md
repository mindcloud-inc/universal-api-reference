# Fleetio: Retrieve Issue

Retrieves a specific issue from Fleetio.

```
POST https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/retrieve-issue/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fleetio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/retrieve-issue/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/retrieve-issue/run', {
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
| `id` | string | yes | The id of the relevant record |
| `includes` | string | no | A comma-separated list of additional attributes to include in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asset": {
        "id": 1
      },
      "assetType": "string",
      "closedAt": {},
      "closedBy": {},
      "closedNote": "string",
      "commentsCount": 1,
      "createdAt": "string",
      "creationType": "string",
      "description": "string",
      "documentsCount": 1,
      "dueDate": {},
      "dueMeterValue": {},
      "dueSecondaryMeterValue": {},
      "fault": {},
      "id": 1,
      "imagesCount": 1,
      "isOverdue": true,
      "issuePriority": {
        "alias": {},
        "default": true,
        "description": "string",
        "enabled": true,
        "id": 1,
        "name": "Ava Chen",
        "position": 1,
        "slug": "string"
      },
      "isWatched": true,
      "number": 1,
      "reportedAt": "string",
      "reportedBy": {
        "id": 1
      },
      "resolvable": {},
      "resolvableType": {},
      "resolvedAt": {},
      "resolvedBy": {},
      "resolvedNote": "string",
      "state": "string",
      "submittedInspectionForm": {
        "id": 1
      },
      "summary": "string",
      "updatedAt": "string",
      "watchersCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asset.id` | number |  |
| `assetType` | string |  |
| `closedAt` | object |  |
| `closedBy` | object |  |
| `closedNote` | string |  |
| `commentsCount` | number |  |
| `createdAt` | string |  |
| `creationType` | string |  |
| `description` | string |  |
| `documentsCount` | number |  |
| `dueDate` | object |  |
| `dueMeterValue` | object |  |
| `dueSecondaryMeterValue` | object |  |
| `fault` | object |  |
| `id` | number |  |
| `imagesCount` | number |  |
| `isOverdue` | boolean |  |
| `issuePriority.alias` | object |  |
| `issuePriority.default` | boolean |  |
| `issuePriority.description` | string |  |
| `issuePriority.enabled` | boolean |  |
| `issuePriority.id` | number |  |
| `issuePriority.name` | string |  |
| `issuePriority.position` | number |  |
| `issuePriority.slug` | string |  |
| `isWatched` | boolean |  |
| `number` | number |  |
| `reportedAt` | string |  |
| `reportedBy.id` | number |  |
| `resolvable` | object |  |
| `resolvableType` | object |  |
| `resolvedAt` | object |  |
| `resolvedBy` | object |  |
| `resolvedNote` | string |  |
| `state` | string |  |
| `submittedInspectionForm.id` | number |  |
| `summary` | string |  |
| `updatedAt` | string |  |
| `watchersCount` | number |  |

## Native endpoint

Through the native Fleetio API, this operation is `GET issues/:id` (base URL `https://secure.fleetio.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-issue.md) for the provider-specific parameters and requirements.

