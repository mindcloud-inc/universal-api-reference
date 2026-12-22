# Pipedrive: Get Deal Stage

Retrieves a deal from Pipedrive.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/get-deal-stage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedrive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/get-deal-stage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/get-deal-stage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customFields` | string | no | Comma-separated custom field hashes to include. |
| `id` | number | yes | Unique ID of the stage. |
| `includeFields` | string | no | Comma-separated additional fields to include. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addTime": "string",
      "archiveTime": {},
      "channel": 1,
      "channelId": "string",
      "closeTime": {},
      "creatorUserId": 1,
      "currency": "string",
      "customFields": {},
      "expectedCloseDate": {},
      "id": 1,
      "isArchived": true,
      "isDeleted": true,
      "localCloseDate": {},
      "localLostDate": {},
      "localWonDate": {},
      "lostReason": {},
      "lostTime": {},
      "orgId": {},
      "origin": "string",
      "originId": "string",
      "ownerId": 1,
      "personId": {},
      "pipelineId": 1,
      "probability": {},
      "stageChangeTime": {},
      "stageId": 1,
      "status": "string",
      "title": "string",
      "updateTime": "string",
      "value": 1,
      "visibleTo": 1,
      "wonTime": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addTime` | string |  |
| `archiveTime` | object |  |
| `channel` | number |  |
| `channelId` | string |  |
| `closeTime` | object |  |
| `creatorUserId` | number |  |
| `currency` | string |  |
| `customFields` | object |  |
| `expectedCloseDate` | object |  |
| `id` | number |  |
| `isArchived` | boolean |  |
| `isDeleted` | boolean |  |
| `localCloseDate` | object |  |
| `localLostDate` | object |  |
| `localWonDate` | object |  |
| `lostReason` | object |  |
| `lostTime` | object |  |
| `orgId` | object |  |
| `origin` | string |  |
| `originId` | string |  |
| `ownerId` | number |  |
| `personId` | object |  |
| `pipelineId` | number |  |
| `probability` | object |  |
| `stageChangeTime` | object |  |
| `stageId` | number |  |
| `status` | string |  |
| `title` | string |  |
| `updateTime` | string |  |
| `value` | number |  |
| `visibleTo` | number |  |
| `wonTime` | object |  |

## Native endpoint

Through the native Pipedrive API, this operation is `GET v2/stages/:id` (base URL `{{credentials.accessTokenRequest.api_domain}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-deal-stage.md) for the provider-specific parameters and requirements.

